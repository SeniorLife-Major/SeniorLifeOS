# SeniorLife OS backend

A FastAPI server around three LangGraph `StateGraph` workflows:

1. **Document intake** (`graphs/document_graph.py`): check the file → read it → work out its type → read the values
   → check them → the owner reviews → mask ID numbers → publish a confirmed vault record. A document can also be typed
   in, with no file.
2. **Doctor search** (`graphs/health_graph.py`): emergency rules → understand the request → kind of doctor → where to
   look → doctors near there → registration → ranking → the answer in plain words. A search can also start from a
   saved lab report.
3. **Benefits** (`graphs/benefits_graph.py`): screen every demo scheme (or check one) → collect confirmed facts →
   link papers (a death certificate naming the owner, a ration card listing them) → evaluate rules → match documents
   in a subgraph → say what to add → draft and approve a manual handoff package.

The design uses `TypedDict` states, small node functions, conditional edges, a subgraph, `invoke()`, and `interrupt()`.
Each result carries an `events` list showing the node path. The graphs never touch the database: the services in
`storage/` run them and save what they return.

## Setup

With Python 3.11 on Windows PowerShell. Create the venv inside `backend/`, then run everything **from the repository root** (the code is imported as the `backend` package):

```powershell
py -3.11 -m venv backend\.venv
backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
backend\.venv\Scripts\python.exe backend\run_demo.py
backend\.venv\Scripts\python.exe -m unittest discover -s backend\tests -v
```

If `py` is unavailable, create the venv with another installed Python 3.11 executable. `backend/.venv` is Git-ignored. Docker and CI use Python 3.12.

`requirements.txt` still lists `paddleocr` and `paddlepaddle`. The code no longer uses them (photos are read by the
vision model, see "The vision model" below), but they bring in OpenCV and Pillow, which the code does use. If Paddle
is ever removed from the list, add `opencv-contrib-python` and `pillow` in its place.

### Folder layout

| Folder | What is in it |
|---|---|
| `graphs/` | the three LangGraph workflows (`document_graph.py`, `health_graph.py`, `benefits_graph.py`) |
| `tools/` | file checks, opening files (`ocr.py`), the vision model, value parsing, layout rules, medical lists, emergency rules, specialties, place search, the doctor list and live fetch, ranking and explanation, the lab report table, the demo schemes |
| `agents/` | LLM calls with structured answers, and the model providers (Groq, OpenAI, mock) |
| `utils/` | privacy (masking, hashing, redaction), encrypted checkpoints, tracing filter, rate limits, `.env` loading |
| `storage/` | database tables, migrations, encrypted file store, and the services that run the graphs and save the results (documents, accounts, doctor search, benefits, limits) |
| `api/` | the HTTP routes (sign-in, profile, documents, doctor search, benefits, demo) and the web app |
| `demo/` | sample states for the graphs |
| `core/`, `config/` | settings from `config/application.yml`, filled from environment variables; passwords and tokens |
| `errors/`, `common/` | standard error responses, the response envelope, request IDs |
| `tests/` | unit tests and the dataset scripts |

### API server

```powershell
backend\.venv\Scripts\python.exe backend\run_server.py
```

This applies the database migrations (when `DATABASE_URL` is set), then starts FastAPI on port 8000 (`SERVER_PORT`). API docs are at `http://localhost:8000/docs`, and the demo routes are under `/api/v1/demo` (when `DEMO_MODE` is on, the default). Settings come from `backend/config/application.yml`; each `${NAME:default}` there is read from the environment or `.env`. The `/actuator` admin routes are on by default (`ACTUATOR_ENABLED`) and have no login, so do not expose a development server outside your machine; with `APP_ENV=production` they are never on. Neither are the raw `/api/v1/workflows/*/run` routes, which run any state they are sent.

**The web app.** When `frontend/dist` is built (`npm run build` in `frontend/`; the Docker image always builds it), this server also serves the web app (`api/web_app.py`): `/` and every page address (`/doctor/abc`) answer the app's `index.html`, `/assets/...` its files (kept a year: their names change with their content). It is the router's last step, so every API route, the 405 answer and the slash redirect come first, and `/api/...`, `/docs`, `/redoc`, `/actuator` never get the app: an unknown one stays a 404. Without a build, `/` opens the API docs as before. `SENIORLIFE_WEB_DIR` names another folder. In development use Vite (`npm run dev`, port 5173), which passes `/api` here.

## The three graphs

### Document intake

```
validate_upload ─┬─ check_file → read_file → classify_document → extract_content ─┬─ validate_candidates
                 │                                                                 ├─ vision_extract → validate_candidates
                 │                                                                 ├─ llm_extract → validate_candidates
                 │                                                                 └─ extract_content (simulated retry)
                 └─ take_manual_entry → validate_candidates
validate_candidates → confidence_gate ─┬─ human_field_review → protect_identifiers → publish_confirmed_version
                                       └─ (auto accept) ──────→ protect_identifiers → publish_confirmed_version
every early stop → mask_on_stop
```

| Node | What it does |
|---|---|
| `validate_upload` | the owner is the actor, the type is allowed, the file is 1 byte to 5 MB, file or page fixtures (not both); `manual_fields` routes to typing in |
| `check_file` | real type, risky PDFs, size bombs, virus scan (`tools/file_safety.py`); page fixtures skip it |
| `read_file` | a PDF's stored text, or a picture page for each photo or scanned page (`tools/ocr.py`) |
| `classify_document` | the claimed type; else the file name, the words on the page, the text LLM (with `use_llm`), or the vision model for a photo (with both consents); else `needs_classification` |
| `extract_content` | labelled values from page text (`tools/demo_tools.py`, `tools/layout.py`), medical lists, heading fields; routes a photo to `vision_extract` and missing fields in text to `llm_extract` |
| `vision_extract` | the Groq vision model reads the picture straight into fields (`tools/vision_extract.py`) |
| `llm_extract` | the text model looks for required fields the rules missed; an answer is kept only if it is on the page |
| `take_manual_entry` | values the owner typed in, checked like read ones; typing in counts as the owner's confirmation |
| `validate_candidates` | normalizes every value, repairs look-alike characters, adds review flags |
| `confidence_gate` | anything flagged or below 0.9 confidence goes to review; otherwise accepted automatically |
| `human_field_review` | the owner's decision (a prefilled `review_decision`, or a real `interrupt()`): confirm with edits, or reject |
| `protect_identifiers` | masks ID numbers in fields, edits and page text, and makes keyed hashes; fails closed without `SENIORLIFE_HASH_KEY` |
| `publish_confirmed_version` | the `vault_record` the other graphs use |
| `mask_on_stop` | every early stop except a review pause masks ID fields, edits and page text |

### Doctor search

```
validate_request ─┬─ safety_check → understand_request ─┬─ emergency
                  │                                     ├─ confirm_emergency ─┬─ emergency
                  │                                     │                     └─ map_specialty / ask_clarification
                  │                                     ├─ ask_clarification → safety_check (once)
                  │                                     └─ map_specialty
                  └─ read_lab_report → map_specialty
map_specialty → locate ─┬─ search_doctors ─┬─ verify → rank → explain
                        │                  └─ (none found) end
                        └─ ask_location → locate (once)
```

| Node | What it does |
|---|---|
| `validate_request` | words of at most 2000 characters, or a lab report with test results |
| `safety_check` | fixed emergency rules in English, Hindi and Hindi in English letters (`tools/red_flags.py`); no model, no network |
| `understand_request` | the AI model (with `use_llm` and `medical_cloud_consent`, redacted, name hidden) gives intent, specialty from the fixed list, urgency, wishes and where to look; without it, a few local words per specialty (`tools/specialties.py`). The model can add an emergency, never clear one |
| `confirm_emergency` | the rules found a red flag but the model doubts it: the person decides; only a clear "no" goes on |
| `ask_clarification` | one question; the answer is added and checked again from `safety_check` |
| `read_lab_report` | results outside the printed range → the kind of doctor by a fixed table (`tools/lab_specialty.py`); very abnormal values make it urgent |
| `map_specialty` | always one of `SPECIALTIES`; a vague need gets a general physician |
| `locate` | the phone's location, the saved home, or a place looked up on Geoapify (`tools/geocode.py`) |
| `ask_location` | one question: a place, "near me", "home", or one of the places offered |
| `search_doctors` | live from Practo through Apify (`tools/doctor_refresh.py`), else the saved list; 5, 10, then 20 km; a general physician when no specialist is near (`tools/doctor_search.py`) |
| `verify` | registration level as Practo lists it (`tools/doctor_verify.py`) |
| `rank` | a fixed weighted formula and the top 3 (`tools/doctor_rank.py`) |
| `explain` | reasons, labels and flags in fixed sentences, and the whole answer as plain text (`tools/doctor_explain.py`) |

### Benefits

Two modes. **screen** checks every listed scheme for the person's state and ends with one assessment per scheme.
**apply** (the default) checks one scheme and, if it passes, drafts a handoff package for the owner to approve.

```
load_case_context → resolve_scheme → retrieve_scheme_evidence → validate_rule_set → collect_confirmed_facts
  → link_documents → evaluate_criteria → match_documents (subgraph: match_document_requirements → summarize_gaps)
  → reconcile_assessment ─┬─ screen: end
                          └─ apply:  draft_handoff → quality_gate → human_review → revalidate_review
                                     → commit_handoff → finalize_case
```

Facts cite the confirmed field they came from. Names are never corrected: a near match is sent to the person to check.
A scheme's source must be approved for the demo and at most a year old. The graph uploads nothing and submits nothing.

## Direct `invoke()` examples

The fixture functions in [demo_cases.py](demo/demo_cases.py) return ordinary dictionaries you can inspect and edit:

```python
from pprint import pprint
from backend.graphs.document_graph import build_document_graph
from backend.graphs.benefits_graph import build_benefits_graph
from backend.demo.demo_cases import document_success_state, benefits_success_state

document_graph = build_document_graph()
benefits_graph = build_benefits_graph()

initial_state = document_success_state()
document_result = document_graph.invoke(initial_state)
print(document_result["status"])
pprint(document_result["events"])
pprint(document_result["vault_record"])

benefits_state = benefits_success_state(document_result["vault_record"])
benefits_result = benefits_graph.invoke(benefits_state)
print(benefits_result["status"])
pprint(benefits_result["events"])
pprint(benefits_result["criterion_results"])
pprint(benefits_result["application_package"])
```

To watch node updates as they happen, use the same handwritten state with `stream()`:

```python
for update in document_graph.stream(initial_state, stream_mode="updates"):
    print(update)
```

Call `stream()` **instead of** `invoke()` for a given demonstration run; running both executes the workflow twice. `run_demo.py` uses `invoke()` and prints the accumulated node path plus intermediate extraction, assessment, and document-match fields.

`demo_cases.py` also has states for an insurance card, a passbook, a disability certificate, a death certificate, a ration card, a lab report, a prescription and a medical bill.

### Handwritten Document Intake state

`pages[].text` simulates the text of a page. The malformed date exercises human correction. Prefilling `review_decision` is an explicit senior decision for a one-call demo.

```python
initial_state = {
    "actor_id": "senior-meera",
    "document_id": "doc-income-001",
    "claimed_type": "income_certificate",
    "document": {
        "owner_id": "senior-meera",
        "owner_name": "Meera Rao",
        "filename": "income_certificate_photo.jpg",
        "mime_type": "image/jpeg",
        "size_bytes": 145000,
        "as_of": "2026-09-22",
        "pages": [{
            "page": 1,
            "quality": 0.92,
            "text": "Name: Meera Rao\nAnnual income: ₹1,20,000\nIssue date: 2026/06/01\nIssuer: Demo District Office",
        }],
    },
    "review_decision": {
        "action": "confirm",
        "reviewer_id": "senior-meera",
        "edits": {"issue_date": "2026-06-01"},
    },
    "simulate_ocr_failures": 1,
}
result = document_graph.invoke(initial_state)
print(result["status"], result["events"])
```

**Document edge case:** Change `initial_state["document"]["pages"][0]["quality"]` to `0.25`. Result: `needs_reupload`; there is no `vault_record`. Remove `review_decision` instead to see `needs_review` with no publication.

### Handwritten Benefits state

The income record is the exact output of Document Intake. Two other previously reviewed documents supply identity and residence evidence. `demo_senior_support` is the first demo scheme, kept for these examples; it is not listed on "Schemes for me".

```python
income_record = document_graph.invoke(initial_state)["vault_record"]
identity_record = {
    "document_id": "doc-identity-001", "owner_id": "senior-meera",
    "type": "identity", "status": "confirmed", "expiry_date": None,
    "confirmed_fields": {
        "name": {"value": "Meera Rao", "source_ref": "document:doc-identity-001:page:1:line:1"},
        "date_of_birth": {"value": "1958-05-15", "source_ref": "document:doc-identity-001:page:1:line:2"},
    },
}
residence_record = {
    "document_id": "doc-residence-001", "owner_id": "senior-meera",
    "type": "residence_proof", "status": "confirmed", "expiry_date": None,
    "confirmed_fields": {
        "name": {"value": "Meera Rao", "source_ref": "document:doc-residence-001:page:1:line:1"},
        "residence_state": {"value": "MH", "source_ref": "document:doc-residence-001:page:1:line:2"},
        "issue_date": {"value": "2026-02-01", "source_ref": "document:doc-residence-001:page:1:line:3"},
    },
}
benefits_state = {
    "actor_id": "senior-meera", "case_id": "benefit-case-001",
    "case_version": 1, "expected_case_version": 1,
    "scheme_id": "demo_senior_support", "jurisdiction": "MH",
    "as_of": "2026-09-22", "profile_facts": {},
    "documents": [identity_record, residence_record, income_record],
    "review_decision": {"action": "approve", "reviewer_id": "senior-meera"},
}
result = benefits_graph.invoke(benefits_state)
print(result["status"], result["events"])
```

**Benefits edge case:** Remove `income_record` from `documents`. The income criterion becomes `unknown`, the requirement becomes `missing`, status is `needs_input`, and no package is created. For a conflict, add a different confirmed `annual_income` to `profile_facts`; the run stops with `blocked_conflict`. For the screen mode, add `"mode": "screen"` and leave out `scheme_id`.

### Doctor search state

Without `use_llm` the request is read on this machine with a few words per specialty, and without `medical_cloud_consent` no live fetch is made, so this run needs no key. It searches the saved list (`var/providers/doctors.json`, see "The doctor list" below): `doctors_found` when it holds doctors of that kind within 20 km, `no_doctors_nearby` when it doesn't, and `search_unavailable` without the file.

```python
from backend.graphs.health_graph import build_health_graph

result = build_health_graph().invoke({
    "actor_id": "senior-meera",
    "query": "I need a heart doctor near me",
    "current_location": {"lat": 19.1197, "lon": 72.8468},
})
print(result["status"], result["events"])
print(result.get("answer"))
```

Try `"query": "seene mein dard ho raha hai"` (chest pain) to see `emergency`. With `"lab_report": {"tests": [...]}` instead of `query`, the search starts from a lab report's rows.

## Actual pause and resume at review

Omit a prefilled `review_decision`, set `use_interrupt=True`, and compile with an **encrypted** checkpointer. Use the same `thread_id` to resume.

The paused state holds page text, names and full ID numbers, so the document graph (and the doctor search graph) refuses a plain checkpointer. `make_checkpointer()` encrypts every checkpoint with AES using `SENIORLIFE_CHECKPOINT_KEY` (64 hex characters) from the environment or `.env`. Make a key with `python -c "import secrets; print(secrets.token_hex(32))"`. Without a key, no checkpointer is made. A checkpoint saved without encryption, or with another key, can't be read. `run_and_forget(graph, input, config)` deletes a run's checkpoints once it ends.

```python
from langgraph.types import Command
from backend.graphs.document_graph import build_document_graph
from backend.demo.demo_cases import document_success_state
from backend.utils.checkpoints import make_checkpointer

graph = build_document_graph(checkpointer=make_checkpointer())
state = document_success_state()
state.pop("review_decision")
state["use_interrupt"] = True
config = {"configurable": {"thread_id": "doc-demo-1"}}

pending = graph.invoke(state, config)
print(pending["__interrupt__"])
result = graph.invoke(Command(resume={
    "action": "confirm", "reviewer_id": "senior-meera",
    "edits": {"issue_date": "2026-06-01"},
}), config)
print(result["status"])
```

The Benefits graph supports the same pattern with `build_benefits_graph(checkpointer=InMemorySaver())` and does not require encryption; resume with `{"action": "approve", "reviewer_id": "senior-meera"}`. The benefits service never pauses it: it runs each check in one call and approves with a second run (see "Benefit schemes" below). Without a decision or `use_interrupt`, the graphs stop at `needs_review`/`awaiting_review` without publishing or committing.

## Document vault (database, stored files, API)

Uploads are kept in PostgreSQL plus an encrypted file folder, and paused reviews survive a restart.

**Setup (once):**

1. Create two databases in your PostgreSQL, e.g. `seniorlife_os` and `seniorlife_os_test` (the test one must end in `_test`; its tests empty it).
2. Add to `.env` (or the environment):

   | Setting | What it is |
   |---|---|
   | `DATABASE_URL` | `postgresql+asyncpg://USER:PASSWORD@localhost:5432/seniorlife_os` (any `postgresql` URL works; psycopg is used) |
   | `TEST_DATABASE_URL` | the same for `seniorlife_os_test`; without it the database tests are skipped |
   | `SENIORLIFE_STORAGE_KEY` | 64 hex characters, encrypts stored files: `python -c "import secrets; print(secrets.token_hex(32))"` |
   | `SENIORLIFE_STORAGE_DIR` | optional; default `var/documents` in the repository (git-ignored) |
   | `SENIORLIFE_CHECKPOINT_KEY`, `SENIORLIFE_HASH_KEY` | as above (paused reviews, ID hashes) |
   | `DATABASE_POOL_SIZE`, `DATABASE_MAX_OVERFLOW`, `DATABASE_ECHO` | optional; connections kept open (5) and extra under load (10), and SQL logging (off; values are never logged). Read through `config/application.yml` (`database:`), which has no built-in URL or password |

   Never change the storage or checkpoint key after data is stored: old files and paused reviews can't be read with a new key.
3. Create the tables: `backend\.venv\Scripts\alembic.exe -c backend\alembic.ini upgrade head` (`run_server.py` also does this on start). LangGraph's checkpoint tables are created by the checkpointer on first start; migrations never touch them.

| Migration | Adds |
|---|---|
| `0001_document_vault` | documents, versions, fields, pages, ID hashes, runs, audit events |
| `0002_manual_entry` | typed-in versions (`entry`) |
| `0003_versions_hold_files` | each version holds its own file details |
| `0004_accounts_profiles` | users and profiles |
| `0005_graph_runs` | runs of the doctor search and benefits graphs |
| `0006_workflow_run_updated` | `updated_at` on document runs, to find runs left by a stopped server |
| `0007_request_counts` | the counts behind the limits |

**Sign-in** (`api/auth.py`; needs `JWT_SECRET`, at least 32 characters, and in production not the `change-me...` placeholder). The login is a 10-digit mobile number (kept as `+91XXXXXXXXXX`; `98765 43210`, `+91 98765-43210`, `09876543210` are all the same) or an e-mail address. Passwords: 8 to 128 characters, stored only as a scrypt hash.

| Call | What it does |
|---|---|
| `POST /api/v1/auth/register` | `{"login", "password", "displayName", "role": "senior" or "family"}`: makes the account and signs in |
| `POST /api/v1/auth/login` | `{"login", "password"}` → `{"user", "accessToken", "tokenType": "bearer", "expiresIn"}` (seconds; `JWT_TTL_MINUTES`, 12 hours by default) |
| `POST /api/v1/auth/logout` | ends every token of the account at once |
| `GET /api/v1/auth/me` | who is signed in |
| `GET /api/v1/me/profile` | language, home, accessibility (`fontScale`, `highContrast`, `voice`), consents (`useLlm`, `medicalCloud`, `cloudOcr`), used for documents only (doctor search always uses the model) |
| `PATCH /api/v1/me/profile` | change only what is sent. Home: `{"homeLocation": {"place": "Andheri West, Mumbai"}}` (looked up with place search, needs `GEOAPIFY_API_KEY`) or `{"homeLocation": {"lat": .., "lon": ..}}` from the phone; kept rounded to about 100 m. A name that fits far-apart places answers 422 with `details.options` to choose from; `"homeLocation": null` forgets it |

Every other call sends the token: `Authorization: Bearer <accessToken>`. A wrong password and an unknown login get the same answer.

**Limits** (`storage/limits.py`; counts kept in the database, so every server shares them; needs the `0007` migration). Over a limit the answer is 429 `TOO_MANY_REQUESTS`, with a `Retry-After` header and `details.retryAfterSeconds`; the message says how long to wait.

| What | Default | Setting (`config/application.yml`, `limits:`) |
|---|---|---|
| sign-in attempts per login | 5 in 15 minutes; a right password starts the count again. Unknown logins are counted too; over the limit the password is not even checked. The count is kept under a keyed hash of the login, never the login | `SIGN_IN_ATTEMPTS`, `SIGN_IN_WINDOW_MINUTES` |
| doctor searches per account | 30 an hour (a question's answer counts too). **An emergency is never held back**: a request that shows danger signs, and the "call emergency" answer, always go through | `DOCTOR_SEARCHES_PER_HOUR` |
| uploads per account | 20 an hour (also renewals; refused before anything is stored). Typing a document in is not counted | `UPLOADS_PER_HOUR` |

Counts are per login or per account, not per address: behind nginx the server sees nginx's address for every caller.

**Request IDs.** Every answer has an `X-Request-ID` header, and the envelope repeats it in `meta.requestId` (errors too, also an unexpected 500). A caller may send its own `X-Request-ID` (8 to 64 letters, digits, `.`, `_`, `-`); anything else is replaced by a new random one. Every log line shows it as `[id]` (`-` outside a request), also from doctor search's streaming worker and a background document reading, so one problem can be followed through the log. Quote it when reporting a problem.

**Documents API** (`api/documents.py`; the caller is the signed-in person. In development, a call without a token may name the caller with the `X-Actor-Id` header instead; that header is refused when `APP_ENV=production`):

| Call | What it does |
|---|---|
| `POST /api/v1/documents?filename=card.png&claimedType=identity` | upload; the file is the raw body, its type the `Content-Type` (PDF, PNG, JPEG, at most 5 MB). Options: `ownerName`, `cloudOcrConsent` (the vision model may read a photo), `medicalCloudConsent` (also a medical paper), `useLlm`, `background`. Without `background` the call waits for the reading and answers 201 with the outcome. With `background=true` it answers 202 at once with `status: "processing"`; follow it with `GET /api/v1/documents/{id}` until the status changes (`needs_review`, `confirmed`, or a failure). Each server reads 2 at a time and holds at most 6 (read or waiting); more answer 503 `READER_BUSY`, try again in a few minutes. A reading cut off by a server stopping shows as failed ("interrupted") within about 30 minutes; add the document again. Needs the `0006` migration |
| `GET /api/v1/documents?type=identity` | my documents (no field values) |
| `GET /api/v1/documents/{id}` | one document with its confirmed fields (ID numbers masked) |
| `POST /api/v1/documents/match` | which of my documents meet a list of needs (e.g. a scheme's): `{"requirements": ["identity", "income_certificate"], "proofs": ["proof_of_age"], "asOf": "2026-12-01"}` → for each, the best document and `usable` (confirmed, complete, not expired on `asOf`), `unconfirmed` (being read or waiting for my review), `expired` or `missing`. `asOf` defaults to today in India. A rejected or failed document counts as missing. No values are returned, only ids and statuses |
| `GET /api/v1/documents/{id}/file` | the original file I uploaded (the version in use, or `?version=N`, e.g. a renewal waiting for review), shown in the browser; not cached. A typed-in version has no file, and a replaced or refused version's file is no longer kept (404) |
| `GET /api/v1/documents/{id}/review` | the values waiting for my review, with full ID numbers so I can compare them with the card |
| `POST /api/v1/documents/{id}/review` | `{"action": "confirm" or "reject", "edits": {...}}` |
| `POST /api/v1/documents/manual` | type the details in, no file: `{"documentType": "identity", "fields": {...}, "ownerName": "..."}` (see below) |
| `POST /api/v1/documents/{id}/versions?filename=new.png` | replace a confirmed document with a newer copy (e.g. a renewed certificate); raw body and options as for upload |
| `POST /api/v1/documents/{id}/versions/manual` | replace it by typing in the new details: `{"fields": {...}}` |
| `DELETE /api/v1/documents/{id}` | delete the document and everything stored for it |

```powershell
curl.exe -X POST "http://localhost:8000/api/v1/documents?filename=card.png&claimedType=identity" -H "X-Actor-Id: senior-meera" -H "Content-Type: image/png" --data-binary "@card.png"
```

Someone else's document is always "not found". Responses carry `Cache-Control: no-store`. A refused review (for example a required field left empty) can be sent again without reading the file again.

During review the owner can also **fill in a field the reader missed**: a required one (listed as `missingFields`, such as a name printed without a label) or an optional one typing in allows (listed as `optionalFields`, such as the Aadhaar number on an ID card). Send them in `edits` like any correction. The value is checked like a read one, and is stored with `source_ref` `document:<id>:entered_by_owner` and `correctedByUser: true`. Anything else is refused.

**Typing a document in, with no file** (`POST /api/v1/documents/manual`): for when a photo isn't possible or typing is easier.
- Allowed fields: the type's required fields, plus `aadhaar_number`, `pan_number` and `gender` for `identity`, `issuing_authority` and `expiry_date` for income and residence certificates, `expiry_date` for a disability certificate, `spouse_name`, `age_at_death`, `place_of_death` and `registration_number` for a death certificate, `ration_card_number`, `family_members` and `issue_date` for a ration card. Medical lists (`tests`, `medicines`, `items`) are sent as lists of rows.
- The two papers the pensions need: a **death certificate** (`deceased_name`, `date_of_death`, `issue_date`, `issuing_authority`; it is about someone else, so it has no `name` and is never compared with the owner's name; the date of death can't be after the issue date) and a **ration card** (`head_of_family`, `card_category` as `AAY`, `PHH`, `BPL`, `APL` or `NPHH`, `residence_state`). The civil death certificate carries no cause of death.
- Each value gets the same checks as a value read from a page (Aadhaar checksum, PAN shape, dates, amounts, no future dates). Anything wrong gives `422` with the reasons in `details.errors` (never the values) and nothing is stored.
- Typing in counts as the owner's confirmation: the document is saved `confirmed` at once, ID numbers masked and hashed, with `entry: "manual"`, no file, and every field's `source_ref` ending in `entered_by_owner`. A scheme that needs the paper itself can still ask for it.
- A card already in the vault (same ID hash) is reported in `warnings`, as for uploads.
- Needs the `0002_manual_entry` migration (`alembic ... upgrade head`).

**Renewing a document** (`POST /{id}/versions`, or `/versions/manual` to type it in): for a renewed income certificate, a new insurance year, and so on.
- Only a confirmed document, and only when no newer version is already being read or waiting for review (`409` otherwise). The document type stays the same.
- The new copy is read and reviewed like an upload. Until it is confirmed, the old version stays in use: the document shows the old fields, and the new one under `replacement` (its version, status, flags, warnings, errors).
- Once the new one is confirmed, the old version is marked `replaced`, and its fields, page text, ID hashes and file are removed. Only its version number, dates and status are kept.
- If the new copy is rejected, unreadable or fails, its file is removed and the old version stays in use. The same card is not reported as "already in the vault" for its own renewal.

**Deleting a document** (`DELETE /{id}`): removes every version, field, page text, ID hash, run, paused checkpoint and stored file. The audit trail keeps that it was deleted (audit events hold no values). Refused with `409` only while the file is being read at that moment.
- Needs the `0003_versions_hold_files` migration: each version now holds its own file details, so a renewal's file can sit next to the old one until it is confirmed.

**What is kept where:**

| Where | What |
|---|---|
| file folder | the upload, AES-256-GCM encrypted under a random name; only decrypted to a private temporary folder while it is read. Deleted when the run ends without a confirmed version (rejected, unreadable, unknown type, failed) |
| database | documents, versions, status, review flags, warnings, events; confirmed fields and page text with ID numbers masked; keyed ID hashes (duplicates are only looked for among the same owner's documents); an audit trail without values. SQL errors never show the values sent |
| encrypted checkpoint (PostgreSQL) | everything a paused review needs, including unmasked page text and full ID numbers. Deleted when the run ends |

The owner's earlier confirmed documents are passed to the graph, so a repeated ID card and an organization name one or two letters away from an earlier one are flagged.

## Doctor search

`api/health_requests.py` and `storage/health_service.py`. Needs `DATABASE_URL`, `SENIORLIFE_CHECKPOINT_KEY`, `GROQ_API_KEY` (the request is read by the model), `GEOAPIFY_API_KEY` (to look places up) and `APIFY_API` (live doctors); tables from `alembic upgrade head`.

| Call | What it does |
|---|---|
| `POST /api/v1/health-requests` | exactly one of `{"query": "mujhe dil ke doctor ko dikhana hai"}` or `{"labReportId": "<a confirmed lab report>"}`, with `"currentLocation": {"lat", "lon"}` optional. The AI model always reads the words, and the doctor list may be refreshed for it: the profile's consents are for documents only. A request may still send `useLlm` / `medicalCloudConsent` false (the app never does). The account's name is hidden from the model. "Near my home" / "ghar ke paas" (or answering "home") uses the profile's home, shown as "your home"; it is never guessed when nothing was said about where |
| `POST /api/v1/health-requests/{id}/answer` | the one question it asked: `{"callEmergency": false}`, `{"clarification": "knee pain"}`, or `{"location": "Andheri West, Mumbai"}` / `{"location": {"lat", "lon"}}`. Applied once (409 after); the wrong kind answers 422 with `details.waitingFor` |
| `GET /api/v1/health-requests/{id}` | the request's latest result |
| `GET /api/v1/health-requests?limit=20` | my requests from the last 30 days, newest first |
| `GET /api/v1/health/specialties` | the kinds of doctor it knows |

The result (`status`): `doctors_found` (`doctors` shown with reasons, `otherDoctors`, `answer` as plain text, `attribution` to show with a looked-up place, `doctorSource`: `live` from Practo just now, or `saved` with the reason), `no_doctors_nearby`, `emergency` (`emergency.numbers`, `message`), `needs_emergency_confirmation` / `needs_clarification` / `needs_location` (`question`, `options`), `location_not_found`, `not_available`, `not_understood`, `search_unavailable`, `failed`, `expired`. Person-facing notes are in `notes`.

With `Accept: text/event-stream` the answer is server-sent events: `step` events (`{"step": "safety_check"}`, ...), then one `result` event (the same envelope as the JSON answer) or one `error` event. The search runs in a worker thread (4 at a time), so it finishes and is saved even if the caller disconnects.

**From a lab report** (`labReportId`): one of the person's lab reports that has been checked and saved. Someone else's or none: 404; not a lab report: 422; not checked yet, or refused: 409, before anything is counted or stored. Its saved rows go to the graph; no model reads them.
- A result counts only when it is outside the normal range printed on the report, or, printed as a word, when it says something was found (positive, reactive, present). The app has no normal ranges of its own; a number with no readable range is not compared (`unjudged`).
- A fixed table (`tools/lab_specialty.py`) says which specialist looks after each test. One kind → that specialist; several, an unknown test, or none outside its range → a general physician.
- Very abnormal values (typical lab "critical values", chosen for this project and not reviewed by a doctor, checked only in the units they are written for) make the search urgent and add "Please see a doctor today".
- The result's `labReport` says why this kind of doctor and lists each result outside its range (name, high or low, kind of doctor), never the values.

**Kept:** the request text, name and phone location only in the encrypted checkpoint while a question waits; a question not answered in 24 hours expires and that checkpoint is deleted. What the person was shown (no request text, no coordinates of the person, no lab values) is kept 30 days.

### Places (`tools/geocode.py`)

Geoapify turns "Andheri West, Mumbai" into coordinates (OpenStreetMap data). Answers far apart from each other count as different places, and the person is asked which one, unless one is near the phone. Geoapify gets only the place text (identifiers removed), never the request. Coordinates are kept to about 100 m, and the phone's location leaves the machine only rounded to about 1 km. Geoapify takes its key in the URL, so the key is hidden in log lines and errors.

### The doctor list (`tools/provider_import.py`, `tools/doctor_refresh.py`)

Doctors come from Practo through the Apify actor `logiover/practo-scraper`, saved in `var/providers/doctors.json` (git-ignored; doctors' names and registrations are personal data).

- **Live, on every search** (`doctor_refresh.py`): one Apify search per gender, 10 doctors each (at most $0.05), for the specialty and the area name. Apify never learns coordinates: for "near me", Geoapify names the area first. Only the doctors this fetch brought are searched; the saved list is the backup (no key, no area name, Practo failed, the day's budget used, or nobody near), and the answer says so. A repeat within a minute reuses the fetch; a failed one is not tried again for 30 minutes.
- **Spending:** at most `DOCTOR_FETCH_DAILY_USD` a day (default 2.00, about 40 searches). The worst case is written to `var/providers/fetch_spend.json` before each fetch and corrected after.
- **By hand**, for an area ahead of time:
  ```powershell
  backend\.venv\Scripts\python.exe -m backend.tools.provider_import --city Mumbai --locality "Andheri West" --dry-run
  backend\.venv\Scripts\python.exe -m backend.tools.provider_import --city Mumbai --locality "Andheri West"
  ```
  Options: `--specialties`, `--per-search` (default 3), `--max-spend` (default $0.30), `--out`.
- **How old:** up to 30 days a record is used as it is; up to 90 days it is shown with a note that the details may have changed; older, it is deleted.
- **Which doctors:** only ones with a registration number and council on Practo. A clinic placed far from the rest of its city is dropped (wrong coordinates). The search widens 5, 10, then 20 km; the person's wishes (doctor's gender, highest fee) are kept while widening and dropped only if nobody is found, and then the answer says so.
- **Ranking** (`doctor_rank.py`): specialty, distance, reviews (pulled towards the middle when there are few), experience and degree, language (if asked for), fee. Only doctors whose registration Practo verified, and not rated below 70%, can be in the top 3.
- **Explaining** (`doctor_explain.py`): fixed sentences from the ranking's parts; the score and registration numbers are never shown.

## Benefit schemes

`api/benefits.py`, `storage/benefits_service.py`, `graphs/benefits_graph.py`. Needs `DATABASE_URL`; tables from `alembic upgrade head`, no new migration. The four schemes in `tools/schemes.py` are **made up for the demonstration**: shaped like Indian welfare schemes, but their names, ages, amounts and rules are not any real programme's. No office is contacted and nothing is submitted.

| Scheme | Rules | Papers |
|---|---|---|
| `senior_health_cover` | aged 70 or more | ID card |
| `old_age_pension` | aged 60 or more; poor household on the ration card (AAY, BPL or PHH) | ID card, ration card, bank passbook |
| `widow_pension` | a woman aged 40 to 79; her husband's death certificate names her as his wife; poor household | ID card, death certificate, ration card, bank passbook |
| `disability_pension` | aged 18 to 79; disability 80% or more; poor household | ID card, disability certificate, ration card, bank passbook |

The three pensions are one `exclusive_group` (only one can be had). What no paper shows is a declaration the person makes ("I have not married again", "I do not get another government pension"); a package is drafted only once they are given.

| Call | What it does |
|---|---|
| `GET /api/v1/benefits/schemes` | the schemes, their rules, papers and declarations |
| `POST /api/v1/benefits/checks` | `{}`: screens every scheme against my confirmed papers. Each scheme: `likely`, `add_documents`, `not_eligible` or `please_check`, each rule's outcome (`met`, `unmet`, `unknown`, `conflict`) with the fact compared, and `gaps` (what to add or check: `missing`, `unconfirmed`, `expired`, `detail_missing`, `check`). `{"schemeId": "widow_pension", "declarations": {"not_remarried": true, "no_other_pension": true}}`: one scheme; when it passes, `status: "awaiting_review"` with a `package` (papers to take, checklist, task, `actionId`) |
| `POST /api/v1/benefits/checks/{id}/approve` | `{"actionId", "taskTitle"?}`: approves that package (`ready_for_manual_handoff`). The graph runs again on the vault as it is now; if a paper, an answer or the date changed, the `actionId` differs and the answer is 409 |
| `GET /api/v1/benefits/checks/{id}`, `GET /api/v1/benefits/checks?limit=20` | my checks from the last 30 days |

How the papers are linked: the owner's name comes from the ID card (the confirmed `name` fields). A ration card counts for the household when the owner is its head or one of its `family_members`; a death certificate makes "widowed" true when its `spouse_name` is the owner's name. Names are never corrected: a near match ("Kamala" for "Kamla", or one name inside the other) is `please_check`. A check keeps only what the person is shown (scheme names, outcomes, the facts compared such as an age or a card category, what to add): never a name or an ID number.

## How a document is read

### File checks (`tools/file_safety.py`)

Before anything reads an uploaded file, the `check_file` node checks it:
- **Real type:** the first bytes must match the claimed type.
- **Risky PDFs:** JavaScript, launch actions, attached files, media, script forms and password protection are refused. Hidden names and compressed streams are opened before searching.
- **Size bombs:** images over 60 MP and PDF pages too large to render are refused before decoding.
- **Virus scan:** `SENIORLIFE_VIRUS_SCANNER` = `none` (default, with a warning), `defender` (Windows Defender's `MpCmdRun`, which never removes the file) or `clamav` (a ClamAV daemon at `SENIORLIFE_CLAMD=host:port`). With `SENIORLIFE_SCAN_REQUIRED=true`, an upload is refused when no scan could be made; use this in production.
- **Results:** a dangerous file → `rejected`; a damaged file, an empty PDF or one over 20 pages → `needs_reupload`. The file's SHA-256 and scan result are kept in `document.sha256` and `document.virus_scan`.
- **Not sure:** depending on the machine's settings, Windows Defender may send file details to Microsoft's cloud protection. ClamAV keeps everything on the server.

### Opening a file (`tools/ocr.py`)

`read_document(path, mime_type)` turns a PNG, JPEG or PDF into pages in the same shape as the `pages[]` fixtures above.
- **A PDF page that stores its text** (20 characters or more) is read on this machine with pypdfium2, exactly: `engine: "pdf_text"`, one line per text line.
- **A photo, or a scanned PDF page** (rendered at 300 DPI), is not read on this machine at all. It becomes a picture page with no text (`engine: "image"`), only measured for blur: a blurred page gets quality 0.85, so it goes to review. Its words are read by the vision model (below).
- At most 20 pages. A broken or blank file gives `needs_reupload`.

```python
from backend.tools.ocr import read_document
pages = read_document("path/to/certificate.pdf", "application/pdf")
print(pages[0]["engine"], pages[0]["text"])
```

To run the whole graph on a real file, set `document.file_path` and leave out `pages`:

```python
state = {
    "actor_id": "senior-meera", "document_id": "doc-upload-001", "claimed_type": "health_insurance",
    "cloud_ocr_consent": True,
    "document": {"owner_id": "senior-meera", "owner_name": "Meera Rao", "filename": "card.jpg",
                 "mime_type": "image/jpeg", "file_path": "path/to/card.jpg", "as_of": "2026-09-22"},
}
result = build_document_graph().invoke(state)
```

### The vision model (`tools/vision_extract.py`)

Photos and scanned pages, of every document type, are read by a vision model on Groq straight into fields.
- **When:** only with `cloud_ocr_consent` (a medical paper also needs `medical_cloud_consent`), only with `GROQ_API_KEY`, and only once per document. A PDF made only of stored text is never sent.
- **Without it** (no consent, no key): the run goes to review with every required field "missing", and the warning says why the photo was not read; the owner types the details in. If the model was allowed but failed, a clear photo also goes to review and a blurred one is asked for again.
- **Before sending:** faces (OpenCV's Haar detector, with a margin; tested only on drawn pages) and QR codes (an ID card's QR holds personal data) are painted black. At most 3 pages, in one request, each at most 2000 px on its longest side.
- **ID numbers are sent** (the owner's choice, vision-only session): the model is asked for `aadhaar_number` / `pan_number` on an ID card, `policy_number` on an insurance card, `account_number` on a passbook, and the registration and ration card numbers. Each is checked (format, check digit), reviewed, then masked and hashed before saving, like a typed one. Any ID number or health ID (ABHA) that comes back in another field is masked.
- **The answer** is one JSON object (Groq's JSON mode) in the shape the prompt gives for that type. A model chosen with `SENIORLIFE_VISION_MODEL` (default `qwen/qwen3.8-27b`, a preview model) must support JSON mode.
- **Every value goes to review** (confidence 0.0): the model gives no confidence and can make up a plausible value, such as a wrong dose.
- **A PDF with stored text and scanned pages:** the model's values are compared with the stored text. A field read differently gets "the local reading differs"; a value found nowhere in the stored text gets "not found in the text read from the file, please check carefully". An ID number in the stored text is kept over the model's.
- **What type a photo is:** the file name first, then the vision model (one extra request, only with both consents), then the owner is asked.
- Each request waits its turn (`SENIORLIFE_CLOUD_MAX_PER_MINUTE`, default 20), gives up after 120 s, and a busy answer (429, 503) is retried at most twice, waiting at most 20 s.

### Reading values from text (`tools/demo_tools.py`, `tools/layout.py`)

These rules read a PDF's stored text and the page fixtures. Before fields are read, the text is tidied by `tools/ocr_postprocess.py`: odd dashes and quotes, full-width characters, and `Rs.`/`INR` before an amount become `₹`. Labels match even with dropped spaces or dotted leaders (`PolicyNo:`, `IFSC Code ......:`).
- **Formats understood:**
  - dates such as `23/12/2026`, `23.12.2026` and `28-Aug-2029` (always day first; `2026/06/01` and two-digit years are refused);
  - amounts such as `Rs. 2,56,000/-` (`2.56.000` is refused);
  - state names such as `Kerala` → `KL`;
  - names with titles removed (`Smt. Anita Rao` → `Anita Rao`).
- **Layouts found:**
  - several `Label: value` pairs on one line;
  - a label with no colon (`Name Meera Rao`);
  - labels above their values on a two-column card (paired by position).
- **Repairs:** if a value fails its check (read here or by the vision model), look-alike characters are swapped where the field's shape requires it (`DEM00206791` → `DEMO0206791`), and text after a date, amount or ID is cut off. Names are never changed.
- **Review:** anything found by a layout rule or repaired is **always sent to the owner for review**.
- **Organization names** (issuing authority, insurer, bank, lab, provider) are flagged for review (`tools/free_text.py`) if:
  - they look cut off (`Medical Board, Demo D`);
  - a word is a near-misspelling of a common organization word (`Distriet`) or of a listed Indian district, town, bank or insurer (`Thame`, `Bajej`, `Heatlh`). The lists are in `tools/data/` (from Wikipedia, sources in each file);
  - the name is one or two letters away from the same field on one of the owner's earlier documents (passed in as `vault_organization_names`).
- **Model fallback:** with `use_llm=True`, required fields the rules missed in the text (values inside sentences, values with no label) are requested from the text model through the `llm_extract` node.
  - The text is redacted first.
  - An answer is kept only if it appears word for word in the document.
  - Every answer is sent to review.
  - If the model fails, the fields stay missing for the owner; nothing is guessed.
- **A clear page with no known labels** goes to review for the owner to type the values in, not back for a new photo.
- **ID numbers on the page:** after review, ID numbers are masked everywhere in the stored page text, including numbers printed with no label (any checksum-valid Aadhaar number or valid PAN).
- **Runs that stop early:** only a review pause (`needs_review`) keeps full ID numbers, so the owner can check them against the card. Every other stop (`rejected`, `needs_reupload`, `needs_classification`, `failed_*`) masks ID fields, edits and page text in the result (`mask_on_stop`). Start a new run from the original upload, not from a masked result.

### Medical documents (`tools/medical.py`)

| Type | What is read |
|---|---|
| `lab_report` | patient name, lab name, report date, `tests` rows (name, value, unit, reference range, high/low flag) |
| `prescription` | patient name, doctor, date, `medicines` rows (name, form, strength, frequency, duration) |
| `medical_bill` | patient name, provider, bill date, total, `items` rows (description, amount) |

- **Review:** every row of a list is always sent to the owner for review. Bill items must add up to the total.
- **Flags:** high and low come only from the range printed on that row.
- **Consent:** medical pages are never sent to a cloud model, not even to work out their type, unless the state sets `medical_cloud_consent: True`. Without it, they are classified on this machine.
- **From text:** lab rows are split into name, value, unit and range; a table whose pieces carry boxes is read column by column with the tilt corrected. Medicines from lines such as `Tab. Metformin 500 mg 1-0-1 x 30 days`; bill items between the table header and the total.
- **Samples:** `lab_report_state()`, `prescription_state()` and `medical_bill_state()` in `demo/demo_cases.py`.

### ID numbers in the vault

Aadhaar, PAN, account, insurance policy, death registration and ration card numbers are stored masked (`XXXX XXXX 9012`, `XXXXXXXX6789`) plus a keyed hash (HMAC-SHA256) for duplicate detection; the full number is never stored. This needs `SENIORLIFE_HASH_KEY` (at least 32 characters) in the environment or `.env`. Without it, a document that contains an ID number stops with `failed_tool` instead of being published. Documents without ID numbers don't need the key. Never change the key after data is stored, or old hashes stop matching.

## AI models

The text model is used for doctor search (reading the request), and optionally for classifying a document (`use_llm=True`, no `claimed_type`), finding missing fields (`llm_extract`) and choosing a scheme from free text (`need_text`, no `scheme_id`). The provider is chosen by `SENIORLIFE_LLM_PROVIDER` (see `agents/models.py`):

| Provider | Needs | Model |
|---|---|---|
| `groq` (default) | `GROQ_API_KEY` | `SENIORLIFE_LLM_MODEL`, or `openai/gpt-oss-20b` if unset |
| `openai` | `OPENAI_API_KEY` | `SENIORLIFE_LLM_MODEL` (required) |

These variables are read from the environment, or from `backend/.env` / the repository root `.env` (shell variables win). Groq uses `langchain-groq` (`ChatGroq`); OpenAI uses `langchain-openai` (`ChatOpenAI`). Every prompt is redacted first (`utils/privacy.py`): identifiers become placeholders such as `[AADHAAR_1]`, and if redaction fails the model is not called. Every answer is a structured object checked against local allowed values (the document types, `SPECIALTIES`, the scheme catalogue). The default sample states never call an external model.

**Rate limits and retries (paid services).** Every OpenAI, Groq and Geoapify request waits its turn under a per-service limit, shared by the whole process (`utils/rate_limit.py`); requests are spaced evenly and the first goes at once. A busy answer is retried at most twice for the chat models (429 and server errors, by their own libraries) and the vision model (429 or 503), and once for Geoapify. Each try of a chat model gives up after 60 s (`REQUEST_TIMEOUT_SECONDS` in `agents/models.py`); without it, LangChain would let a server that never answers hang the call forever. The vision model gives up after 120 s, Geoapify after 15 s, an Apify fetch after 60 s.

| Setting | Default | Covers |
|---|---|---|
| `SENIORLIFE_LLM_MAX_PER_MINUTE` | 30 | each chat model provider (OpenAI, Groq) |
| `SENIORLIFE_CLOUD_MAX_PER_MINUTE` | 20 | the Groq vision model and Geoapify, retries included |

This slows spending down; it does not cap the total, and each server process has its own limit. Set a spending limit on the provider's dashboard too. Apify spending has its own daily budget (`DOCTOR_FETCH_DAILY_USD`).

## LangSmith tracing

`LANGSMITH_TRACING=true` plus `LANGSMITH_API_KEY` (in the shell or `.env`) turns on tracing. `run_demo.py` prints whether it is on. Everything is filtered before it leaves the machine (`utils/tracing.py`):
- **What is sent:** node path, status, routes, review flags, confidence, line numbers and timings.
- **What is hidden:** every other value, including names, ID numbers, dates of birth, page text and LLM prompts, which show as `[hidden]`.

The filter is installed when a graph is built and whenever `.env` loads a tracing key, so it also covers tracing switched on by environment variables alone.

## Tests and datasets

```powershell
backend\.venv\Scripts\python.exe -m unittest discover -s backend\tests -v
```

The database tests need `TEST_DATABASE_URL` naming a database whose name ends in `_test` (they empty it); without it they are skipped. Test data (images, PDFs, JSON) lives in `backend/tests/datasets/`, which is **not in Git**; `test_ocr.py` recreates its own small fixtures there.

**Sample papers for the website** (fictional, every page says SAMPLE):
- `backend/tests/make_benefits_samples.py`: four made-up people whose papers give every kind of scheme answer (checked in `test_benefits_samples.py`).
- `backend/tests/make_lab_samples.py`: six lab reports, one per kind of doctor-search answer, including "see a doctor today" (checked in `test_lab_samples.py`).

**Harder fake documents:** `backend/tests/make_hard_dataset.py` makes fake documents in `backend/tests/datasets/ocr_hard/`, with realistic layouts, Hindi and English text, stamps and signatures, and photo, photocopy and worn-paper damage. Its `--score` and `--rescore` options score **PaddleOCR**, which the app no longer uses; they are kept for the earlier benchmark.

### Complete-project suite

`backend/tests/run_complete_suite.py` tests every part of the backend on a new fake dataset and gives each part a score from 0 to 100: page reading, the document graph before and after review, classification, privacy and prompt redaction, file checks, manual entry, benefit rules, page-to-eligibility runs, the vault database and API, the main app, and the existing unit tests. `backend/tests/make_complete_dataset.py` makes the dataset in `backend/tests/datasets/complete/`, and the suite makes it on first use if it is missing. Results go to `backend/tests/datasets/results/` as `complete_<time>.json` / `.md`, plus `latest.json` / `latest.md`. Each score says what it counts, and every failure is listed.

```powershell
backend\.venv\Scripts\python.exe backend\tests\run_complete_suite.py            # full run
backend\.venv\Scripts\python.exe backend\tests\run_complete_suite.py --quick    # fewer pages
```

Other options:
- `--fresh-ocr` reads every page again.
- `--no-db` skips the vault part. That part needs `TEST_DATABASE_URL` naming a database whose name ends in `_test`, and it empties that database.
- `--no-unit` skips the unit tests.
- `--live` also scores the Groq vision model and LLM. It sends the fake pages to Groq and uses the API quota.

**Out of date:** the `ocr_reading` and `documents` parts still score the old local reading, from PaddleOCR output saved in `datasets/complete/ocr_cache`; with `--fresh-ocr` a photo now reads as empty text. The `cloud_blackout` part is reported "not run" (ID numbers are sent on purpose now). Redesigning these parts to measure the vision model has not been done.

A value that differs from the expected one only in letter case counts as right (a paper printed in capitals is stored as printed; the app compares names ignoring case too). Scores from before 2026-11-19 counted it as wrong, so they are a little lower.

The suite never reads `.env`, except for `TEST_DATABASE_URL` and, with `--live`, the Groq key. It uses its own test hash key and turns tracing off.

## Connection and local-demo boundaries

Document Intake returns `vault_record` only after the owner confirms extracted fields. Put this record in the Benefits state's `documents` list. Benefits checks owner, confirmation, required fields, expiry, and provenance. A later confirmed upload can be passed to a *new* Benefits run for reassessment; the two graphs do not share one checkpoint. Through the API, the benefits service rebuilds these records from the vault itself (`storage/service.vault_record`).

Shared document rules live in `tools/document_rules.py`: `REQUIRED_FIELDS` for each of the 11 document types, `match_requirements()` checks a fixed document type (the Benefits graph uses it for every scheme's papers), and `match_proofs()` checks a need such as `proof_of_age` against every document type that can prove it (`PROOFS`, including `proof_of_bpl` and `proof_of_widowhood`).

`Demo Senior Support Pension`, the four schemes in `tools/schemes.py` and their `demo://` sources are **fictional test data**, not real government eligibility advice. No government website is queried or application submitted. The graphs themselves never touch a database: the services in `storage/` save what they return. Benefits packages and tasks exist only in the returned state and the check's stored result, and no external action is taken. `InMemorySaver` and `make_checkpointer()` lose state after process exit; the API uses the PostgreSQL checkpointer. The sample states use handwritten page text and need no API key. The agentic structure is visible in evidence-dependent routing, retries, a document-match subgraph, provenance, emergency rules that a model can add to but never clear, and approval boundaries, rather than one generated answer.

See the [workflow technical blueprint](../docs/SeniorLife-OS-Workflow-Technical-Blueprint.md) for the intended real integrations.
