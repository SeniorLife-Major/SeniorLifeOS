# SeniorLife OS

An agentic assistant for older people in India. It helps them keep their papers safe, find the right doctor nearby,
and see which benefit schemes they may get. Every step that matters is checked by the person, never decided for them.

The project has a web app (React) and a server (FastAPI) that runs three LangGraph workflows. Fixed rules handle
safety, eligibility and ranking. AI models are used only where reading free text or a photo needs them, and
their answers are always checked against fixed lists or by the person.

> The four benefit schemes are **made up for the demonstration**. They are shaped like Indian welfare schemes but
> are not any real programme's rules and are not advice. No government office is contacted and nothing is submitted.

## What it does today

| Screen | What the person does | What happens behind it |
|---|---|---|
| **Sign in** | Signs in with a 10-digit mobile number or an e-mail address, and a password | Password stored as a scrypt hash; a signed token lasts 12 hours; signing out ends every token |
| **Settings** | Picks a text size and stronger contrast, saves a home location, and says what AI may read | Saved in the profile; home rounded to about 100 m |
| **My documents** | Adds a photo or PDF (or types the details in), checks what was read, then saves it | File checked, read, checked by the owner, ID numbers masked, saved encrypted |
| | Adds a new copy when a paper is renewed, or deletes a document | The old copy stays in use until the new one is checked; delete removes everything stored |
| | "Do I have what I need?": ticks what an office asked for (proof of age, income, ...) | Each need is matched against the saved papers: ready, waiting for a check, expired or missing |
| **Find a doctor** | Says what is wrong in their own words (English, Hindi, or Hindi in English letters), or picks a saved lab report | Emergency check first, then the kind of doctor, where to look, live doctors from Practo, the top 3 with reasons |
| **Schemes for me** | Sees which demo schemes their papers may get them, and what to add | Rules checked against confirmed papers only; a package of papers and a checklist to approve |

Not built: Family Mode (it needs sharing in the backend first), a Hindi interface (paused), speaking instead of typing
(left out on purpose), real government schemes, booking appointments, and medicine reminders.

## How it fits together

```mermaid
flowchart LR
    subgraph Browser
        APP["React web app<br/>(frontend/)"]
    end
    subgraph Server["FastAPI server (backend/)"]
        API["API routes /api/v1<br/>auth · profile · documents<br/>health-requests · benefits"]
        SVC["Services<br/>Account · Document · Health · Benefits"]
        G1["Document graph"]
        G2["Doctor search graph"]
        G3["Benefits graph"]
        TOOLS["Tools<br/>file checks · field rules · privacy<br/>doctor search · schemes"]
    end
    DB[("PostgreSQL<br/>documents · runs · accounts<br/>encrypted checkpoints · limits")]
    FILES[("Encrypted file folder<br/>AES-256-GCM")]
    GROQ["Groq<br/>text model + vision model"]
    GEO["Geoapify<br/>place search"]
    APIFY["Apify → Practo<br/>doctors, live"]

    APP -- "one address: the app at /, the API at /api/v1" --> API
    API --> SVC
    SVC --> G1 & G2 & G3
    G1 & G2 & G3 --> TOOLS
    SVC --> DB
    SVC --> FILES
    TOOLS -.-> GROQ & GEO & APIFY
```

- **The browser sees one site.** In production the server also serves the built web app (`backend/api/web_app.py`),
  so nginx or the Kubernetes ingress just pass everything to it. In development Vite (port 5173) passes `/api` on to
  the server (port 8000).
- **The graphs never touch the database.** A service (`backend/storage/`) stores the upload, runs the graph, and saves
  the outcome in one transaction. When a graph asks the person something, the service pauses it in an **encrypted**
  PostgreSQL checkpoint and resumes it with the answer.
- **Where AI is used, and where it is not:**
  - The Groq text model reads a doctor-search request (what is wrong, where, any wishes). The prompt is redacted first.
  - The Groq vision model reads photos of documents, only with the person's consent. Everything it reads goes to the
    person to check.
  - Fixed rules do the emergency check, the lab report → specialist table, the doctor ranking, the reasons shown, and
    every scheme rule.

## The three workflows

### 1. Adding a document: `backend/graphs/document_graph.py`

```
validate_upload → check_file → read_file → classify_document → extract_content
    → vision_extract (a photo) or llm_extract (missing fields in a PDF's text)
    → validate_candidates → confidence_gate → human_field_review → protect_identifiers → publish_confirmed_version
typed in:   validate_upload → take_manual_entry → validate_candidates → … → publish_confirmed_version
any early stop (rejected, needs re-upload, unknown type, failure) → mask_on_stop
```

1. **File checks** before anything opens the file:
   - the first bytes must match the claimed type;
   - risky PDF content is refused (JavaScript, attachments, launch actions, passwords);
   - images and pages too large to open safely are refused;
   - an optional virus scan runs (ClamAV or Windows Defender).
2. **Reading:**
   - A PDF that stores its text is read on the server, exactly.
   - A photo or a scanned page is read only by the Groq vision model. It needs the person's "document photos" consent,
     and medical papers need a second yes. Faces and QR codes are painted black before the picture leaves the server.
   - With no consent or no key, the person types the details in at the check step.
3. **What kind of paper:** found from the file name, then the words on the page, then the vision model (with both
   consents). If it is still unclear, the person is asked.
4. **Every value is checked:**
   - dates are read day first;
   - amounts such as `Rs. 2,56,000/-` are understood;
   - Aadhaar check digits, PAN shape and IFSC codes are checked;
   - a value that fails is repaired for look-alike characters only if the repair then passes;
   - organisation names are checked against lists of Indian districts, banks and insurers.
5. **The owner checks it.** Anything the vision model or a layout guess found is always shown for review. The owner
   can correct a value or fill in one that is missing.
6. **Saving:** ID numbers are kept masked (`XXXX XXXX 9012`) plus a keyed HMAC-SHA256 hash, so a card added twice is
   spotted without storing the number. Page text is masked too.

Eleven kinds of paper are known: ID card, income certificate, residence proof, health insurance, bank passbook,
disability certificate, lab report, prescription, medical bill, death certificate and ration card.

### 2. Finding a doctor: `backend/graphs/health_graph.py`

```
validate_request → safety_check → understand_request → map_specialty → locate → search_doctors → verify → rank → explain
                                   ├→ emergency                          └→ ask_location (one question)
                                   ├→ confirm_emergency (the person decides)
                                   └→ ask_clarification (one question, then checked again from safety_check)
from a lab report:  validate_request → read_lab_report → map_specialty → locate → …
```

1. **Emergency check first, with fixed rules and no network.** It looks for chest pain, stroke signs, severe
   breathlessness, heavy bleeding, fainting, seizures, self-harm, a severe allergic reaction, and fever with
   confusion, written in English, Hindi or Hindi in English letters. An emergency shows 112 and 108, and self-harm
   also shows the Tele-MANAS helpline 14416.
2. **The AI model reads the request** (Groq, redacted, the person's name hidden). It gives:
   - what is wanted;
   - the kind of doctor, from a fixed list only;
   - how urgent it is;
   - any wishes: the doctor's gender, the highest fee, a language, an area;
   - where to look.

   The model can add an emergency the rules missed but can never clear one. If it doubts the rules, the person is
   asked whether to call emergency services.
3. **Where to look:** the phone's location ("near me"), the saved home ("ghar ke paas"), or a place looked up on
   Geoapify. A name that fits far-apart places is asked about.
4. **Doctors:**
   - They come live from Practo through Apify on every search. Apify learns only the kind of doctor and the area
     name, never coordinates, and spending has a daily budget.
   - The saved list is the backup, and the answer says when it was used.
   - The search widens 5 → 10 → 20 km. If no specialist is near, a general physician is shown.
5. **Verify, rank, explain, all with no model:**
   - each doctor's registration is taken as Practo lists it;
   - a fixed weighted formula orders them;
   - only doctors Practo verified, and recommended by at least 70% of patients, can be in the top 3;
   - the reasons are fixed sentences filled from the data.
6. **From a lab report:**
   - Results outside the normal range printed on the report point to a specialist through a fixed table.
   - Several kinds of result point to a general physician.
   - Very abnormal values add "Please see a doctor today".
   - No model reads the report, and its values are never kept with the search.

The steps stream to the app as server-sent events. A question waits at most 24 hours in an encrypted checkpoint.
What the person was shown is kept for 30 days, but never the request text or the phone's coordinates.

### 3. Checking benefit schemes: `backend/graphs/benefits_graph.py`

```
load_case_context → resolve_scheme → retrieve_scheme_evidence → validate_rule_set → collect_confirmed_facts
    → link_documents → evaluate_criteria → match_documents (subgraph) → reconcile_assessment
        → screen: end (every scheme assessed)
        → apply:  draft_handoff → quality_gate → human_review → revalidate_review → commit_handoff → finalize_case
```

| Demo scheme | Rules | Papers to take |
|---|---|---|
| Senior Health Cover 70+ | aged 70 or more | ID card |
| Old Age Pension | aged 60 or more; poor household on the ration card (AAY, BPL or PHH) | ID card, ration card, bank passbook |
| Widow Pension | a woman aged 40 to 79; her husband's death certificate names her; poor household | ID card, death certificate, ration card, bank passbook |
| Disability Pension | aged 18 to 79; disability 80% or more; poor household | ID card, disability certificate, ration card, bank passbook |

- **Facts come only from confirmed papers**, and each one cites the field it came from.
- **Two papers are linked where one fact needs both.** A death certificate naming the owner as the spouse makes
  "widowed" true. A ration card listing the owner gives the household's card category.
- **Names are never corrected.** A near match ("Kamala" for "Kamla") becomes "please check".
- **Declarations:** what no paper shows ("I have not married again") is stated by the person.
- **Results:** each scheme comes out as `likely`, `add_documents`, `not_eligible` or `please_check`, with what to add.
- **Approval:** the graph runs again on the papers as they are now. If anything changed, the approval is refused.

## Privacy and safety, everywhere

- **Encrypted at rest:**
  - uploaded files use AES-256-GCM, under random names;
  - paused workflows are encrypted checkpoints, and an unencrypted one is refused;
  - a file is decrypted only to a private temporary folder while it is read.
- **No full ID number is stored:**
  - numbers are kept masked, with a keyed hash;
  - the full number exists only in the encrypted checkpoint while the owner checks it against the card;
  - any run that stops early masks everything.
- **Consent:**
  - document photos go to the vision model only with consent, and medical papers need a second yes;
  - doctor search always uses the AI model (the owner's choice), with the person's name hidden;
  - text prompts are redacted first, with identifiers swapped for placeholders.
- **Location:** a saved home is rounded to about 100 m. The phone's location leaves the server only rounded to about
  1 km, and never reaches Apify.
- **Tracing:** optional LangSmith tracing sends only an allowlist (node path, statuses, flags). Everything else shows as
  `[hidden]`.
- **Limits:** these counts are kept in the database, so every server shares them:
  - 5 sign-in tries in 15 minutes;
  - 30 doctor searches an hour, though an emergency is never held back;
  - 20 uploads an hour.
- **Production hardening:**
  - no `X-Actor-Id` shortcut, no `/actuator`, no raw workflow routes;
  - a placeholder `JWT_SECRET` is refused;
  - personal answers are `Cache-Control: no-store`;
  - every answer carries an `X-Request-ID` that the log lines repeat.

## Tech stack

| Part | Built with |
|---|---|
| Server | Python 3.11 (3.12 in Docker), FastAPI, Uvicorn, Pydantic 2, LangGraph, LangChain (Groq, OpenAI) |
| Storage | PostgreSQL 16, SQLAlchemy 2 with psycopg 3, Alembic, langgraph-checkpoint-postgres, PyCryptodome |
| Sign-in | scrypt (standard library), PyJWT (HS256) |
| Reading files | pypdfium2 (PDF text and pages), OpenCV (faces, QR codes, blur), Pillow |
| Web app | React 19, React Router 7, Vite 8, Vitest with Testing Library, the Mukta font (bundled) |
| Outside services | Groq (text model `openai/gpt-oss-20b`, vision model `qwen/qwen3.8-27b` by default), Geoapify, Apify (Practo); optional OpenAI, LangSmith, ClamAV |
| Delivery | Docker, Docker Compose with nginx, Kubernetes (Kustomize, ArgoCD, cert-manager, Traefik), GitHub Actions to GHCR |

## Repository layout

```
backend/       the server
  api/           HTTP routes: auth, profile, documents, health-requests, benefits, demo, the web app
  graphs/        document_graph.py, health_graph.py, benefits_graph.py
  tools/         file checks, PDF and photo pages, field rules, medical lists, vision model,
                 emergency rules, places, doctor search and ranking, lab report table, schemes
  agents/        LLM calls with structured answers (Groq, OpenAI, a mock)
  storage/       tables, migrations, encrypted file store, and the services that run the graphs
  utils/         privacy (redact, mask, hash), encrypted checkpoints, tracing filter, rate limits, .env
  core/ config/ errors/ common/   settings, passwords and tokens, error answers, request IDs
  demo/          sample states for the graphs (run_demo.py runs them)
  tests/         unit tests and the scripts that make test datasets
frontend/      the React web app
deployment/    Docker Compose with nginx, for one server
k8s/           Kubernetes manifests, applied by ArgoCD
ci/            build, test, tag, publish and deploy scripts used by GitHub Actions
docs/          blueprints and design notes
ideas/         working notes from each session (decisions, architecture, workflow)
Dockerfile     one image: builds the web app, then the server that serves it
```

## Run it on your machine

You need Python 3.11, Node 22 and PostgreSQL. Commands are for Windows PowerShell, run from the repository root.

1. **Install the server:**
   ```powershell
   py -3.11 -m venv backend\.venv
   backend\.venv\Scripts\python.exe -m pip install -r backend\requirements.txt
   ```
2. **Make two databases**, for example `seniorlife_os` and `seniorlife_os_test`. The test one's name must end in
   `_test`, because its tests empty it.
3. **Write a `.env`** at the repository root (or in `backend/`). Shell variables win over it. `.env.example` lists
   every setting. Make each 64-hex key with `python -c "import secrets; print(secrets.token_hex(32))"`.

   | Setting | Needed for |
   |---|---|
   | `DATABASE_URL` | everything except `run_demo.py`: `postgresql+asyncpg://USER:PASSWORD@localhost:5432/seniorlife_os` |
   | `JWT_SECRET` | sign-in: 32 characters or more |
   | `SENIORLIFE_STORAGE_KEY` | storing uploaded files: 64 hex characters |
   | `SENIORLIFE_CHECKPOINT_KEY` | paused document checks and doctor-search questions: 64 hex characters |
   | `SENIORLIFE_HASH_KEY` | saving any paper with an ID number: 32 characters or more |
   | `GROQ_API_KEY` | doctor search, and reading photos with the vision model |
   | `GEOAPIFY_API_KEY` | places typed for a doctor search, and the home location |
   | `APIFY_API` | live doctors from Practo (about $0.05 a search; `DOCTOR_FETCH_DAILY_USD` caps a day, default 2.00) |
   | `TEST_DATABASE_URL` | the database tests; without it they are skipped |

   Never change the storage, checkpoint or hash key once data is stored. Old files, paused runs and hashes can't be
   read with a new key.
4. **Start the server.** It applies the database migrations first when `DATABASE_URL` is set:
   ```powershell
   backend\.venv\Scripts\python.exe backend\run_server.py
   ```
   The API docs are then at <http://localhost:8000/docs>. To migrate by hand, run
   `backend\.venv\Scripts\alembic.exe -c backend\alembic.ini upgrade head`.
5. **Start the web app:**
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```
   Open <http://localhost:5173>.

**Without a database or any key**, `backend\.venv\Scripts\python.exe backend\run_demo.py` runs sample states through
the document and benefits graphs and prints each node path.

## Tests

```powershell
backend\.venv\Scripts\python.exe -m unittest discover -s backend\tests -v      # the server
cd frontend; npm test                                                          # the web app (Vitest)
backend\.venv\Scripts\python.exe backend\tests\run_complete_suite.py --quick   # a scored run over a fake dataset
```

To try the app in a browser with made-up papers, `backend\tests\make_benefits_samples.py` and
`backend\tests\make_lab_samples.py` draw sample pages into `backend/tests/datasets/` (git-ignored).

## Deploying

- **One image.** The `Dockerfile` builds the web app (Node 22), then the Python 3.12 server that serves it next to
  the API.
- **One server:** [deployment/](deployment/README.md) uses Docker Compose with nginx (HTTPS), the server,
  PostgreSQL 16 and an optional ClamAV.
- **Kubernetes:** [k8s/](k8s/README.md) is applied by ArgoCD from `main`, behind Traefik with Let's Encrypt
  certificates from cert-manager.
- **CI** (`.github/workflows/ci.yml`, on a push to `main`) runs these steps in order:
  1. build the image;
  2. run the web app tests, and the server tests inside the image;
  3. work out the next version tag;
  4. publish a multi-arch image to GHCR;
  5. make a GitHub release;
  6. write the new tag into `k8s/` and commit it as `deployed:vX.Y.Z [skip ci]`. ArgoCD then rolls it out.

  A pull request to `main` runs `pr-check.yml` instead. It builds, tests and checks that the image serves both the app
  and the API, and publishes nothing.

## Known limits

- The four schemes are made up. A result is "likely" at most, and nothing is ever submitted.
- Doctors' registrations are as Practo lists them. They are not checked on the NMC register.
- The lab report "see a doctor today" cut-offs were chosen for this project and have not been reviewed by a doctor.
  The kind of doctor suggested is not a diagnosis.
- ID numbers printed on a photo are sent to the vision model (the owner's choice); faces and QR codes are blacked out.
  Face blackout has been tested only on drawn pages.
- Kubernetes runs one copy of the server, because the vault volume is ReadWriteOnce and the saved doctor list is a
  file inside the container.
- `backend/requirements.txt` still installs PaddleOCR, though the app no longer uses it. It brings in OpenCV and
  Pillow, which the app does use. The OCR parts of `run_complete_suite.py` and `make_hard_dataset.py --score` still
  score the old PaddleOCR readings.

## More documentation

- [backend/README.md](backend/README.md): every API call, the graphs in detail, settings, tests
- [frontend/README.md](frontend/README.md): the web app's screens, layout and scripts
- [deployment/README.md](deployment/README.md): running on one server with Docker Compose and nginx
- [k8s/README.md](k8s/README.md): Kubernetes, secrets and ArgoCD
- [docs/](docs/): project blueprints and design notes
- [ideas/](ideas/): the decisions behind each part, session by session
