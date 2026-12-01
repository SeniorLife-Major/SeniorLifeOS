# Frontend

The SeniorLife web app (Senior Mode): large text, high contrast, one main action per screen and a
"Call 112" strip on every screen. React in JavaScript, built with Vite.

## Run it

```bash
cd frontend
npm install
npm run dev          # http://localhost:5173
```

Start the backend as usual first (it listens on port 8000). In development Vite passes every
`/api` request on to `http://localhost:8000`, so the app and the API look like one site and the
browser needs no CORS. Without the backend, `/api` calls answer 502.

In production the backend serves the built app itself (`backend/api/web_app.py`): the Docker image
runs `npm run build` and copies `dist/` next to the server, so the site and its API share one
address.

## Scripts

| Command | What it does |
|---|---|
| `npm run dev` | Development server with live reload |
| `npm test` | Runs the tests once (Vitest, jsdom, Testing Library) |
| `npm run build` | The production files in `dist/` |
| `npm run preview` | Serves `dist/` on port 4173, with the same `/api` forwarding |

## Screens

| Address | Screen |
|---|---|
| `/sign-in`, `/register` | sign in, or make an account (only when signed out) |
| `/` | home: My documents, Find a doctor, Schemes for me |
| `/settings`, `/settings/home` | text size, contrast, what AI may read; the home location |
| `/documents` | My documents, the ones that need you first |
| `/documents/add`, `/documents/type-in` | add a photo or PDF, or type the details in |
| `/documents/checklist` | "Do I have what I need?" |
| `/documents/:documentId` | one saved document |
| `/documents/:documentId/review` | check what was read |
| `/documents/:documentId/new-copy`, `.../new-copy/type-in` | a renewed copy, as a photo or typed in |
| `/doctor` | Find a doctor: say what is wrong, or use a lab report; recent searches |
| `/doctor/lab` | pick a saved lab report to search from |
| `/doctor/:requestId` | a search's question or result |
| `/benefits`, `/benefits/:schemeId` | Schemes for me, and one scheme |

Every screen except sign-in and register needs a sign-in (`RequireAuth`).

## Layout

```
src/
  main.jsx            starts the app: fonts, styles, the router
  App.jsx             every screen and its address
  api/                talking to the backend: client.js (every request), session.js (the token), auth.js,
                      profile.js, documents.js, doctors.js, benefits.js
  benefits/           scheme checks in words: the groups, each rule's outcome, where each thing to
                      do leads (schemes.js)
  auth/               who is signed in (AuthProvider) and the guard for signed-in screens (RequireAuth)
  components/         shared pieces: Screen, BackLink, EmergencyStrip, Button, ButtonLink, Icon, Brand,
                      TextField, PasswordField, Switch, FocusedTitle
  doctor/             doctor search: the stages and words (search.js), following a search
                      (useSearchRun), the doctor card, the question, the emergency screen and call
                      buttons, the progress list, and what a lab report search found (LabReportPanel)
  documents/          document types and status words, getting a photo ready to send, loading (and
                      checking again) while a document is being read, the details and their checks,
                      typing a document in (typeIn.js), and what an office may ask for (proofs.js)
  hooks/              useWait (the wait after too many tries)
  pages/              one file per screen
  profile/            the profile for every screen (ProfileProvider), text size and contrast (display.js)
  styles/app.css      colours and sizes (CSS variables) and the shared styles
  test/               test setup; fakeBackend.js, a pretend backend for tests, checked against real
                      backend answers (realDoctorStreams.json, realSchemeChecks.json)
```

Files with JSX (screens and components) end in `.jsx`; plain JavaScript ends in `.js`.

Every request goes through `api()` in `api/client.js`. It adds the sign-in token, reads the
backend's envelope (`{"status", "data", "meta"}` or `{"status": "ERROR", "error"}`), and shows the
backend's own message. It turns network failures into plain sentences and signs the person out
when a token has ended. Doctor searches are read as server-sent events, so the screen ticks off the
backend's real steps.

The sign-in token is kept in `sessionStorage`, so it is gone when the tab closes.

The Mukta font (English and Hindi letters) is bundled from `@fontsource/mukta`, so users' phones
never ask Google for it.

## What works now

Signing in, creating an account, signing out, the home screen, and Settings (three text sizes,
stronger contrast, home location, and what may go to AI services). The AI choices in Settings are
for documents; doctor search always uses the AI model (Decision 73).

My documents: the list (the ones that need you first), adding one photo or PDF, and following it
while the backend reads it. A photo over 5 MB, or one the backend can't take (WebP, or HEIC where
the browser can open it), is redrawn as a smaller JPEG on the phone before it is sent. Whether the
AI vision model may read the photo (and, for a health paper, a second yes) is asked for each
document, starting from the Settings choices. Without it, the details are typed in at the check.

Checking a document's details: one at a time next to the photo (or a link to the PDF), changing
or adding any of them, the rows of a lab report, prescription or bill, then saving it or saying not
to keep it.

Typing a document in with no photo ("No photo? Type the details in"): one form with every detail
of that kind of document, checked on the phone and then by the backend, and saved straight away.

A saved document shows its details (ID numbers hidden). It can get a new copy when the paper is
renewed, as a photo or typed in; the old copy stays in use until the new one is checked. It can be
deleted, after a question.

"Do I have what I need?": tick what an office asked for (proof of identity, age, income, BPL,
widowhood, disability and so on) and see which of your documents are ready, waiting for a check,
ended or missing, with what to do next.

Find a doctor: say what is wrong in your own words (or tap an example). The screen ticks off the
backend's real steps as it works, answers its one question if it asks (where to look: near me,
near my home, a place it offers or a typed one; what kind of help; or whether to call emergency
services), and shows the doctors with why each was picked, directions and their page. It also says
whether the doctors came live from Practo or from the saved list. An emergency shows big call
buttons. Your recent searches (30 days) open again.

Find a doctor from a lab report: "Have a lab report? Use my lab report" on the Find a doctor screen,
or "Find a doctor for this report" on a saved lab report. Only reports that have been checked and
saved can be used; one still waiting for its check links to the check screen. The result shows
"From your lab report": why this kind of doctor, each result that is high or low and the kind of
doctor it points to, how many results could not be compared, "Please see a doctor today" when a
value is very abnormal, and that it is not a diagnosis.

Schemes for me: the four made-up demo schemes (a health cover at 70, old-age, widow and disability
pensions) checked against the saved papers, grouped as "You may get these", "Please check",
"Add papers to know" and "Not for you now". A scheme's page shows each rule with what the papers
say, what to add (with a link to add it), the answers no paper shows ("I have not married again"),
and, once everything is there, the papers to take and a checklist to approve. Death certificates,
ration cards and disability certificates can be added for these. Residence proofs can no longer be
added (Decision 74).

Not built: Family Mode (it needs sharing in the backend first). Hindi words for the app are paused.
Speaking instead of typing was left out on purpose (`ideas/frontend/Decision.md` #68): browser
speech recognition would send health words to the browser maker.

The text size and contrast are also kept in `localStorage` (only those two values), so the app
opens at the right size straight away.
