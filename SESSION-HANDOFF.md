# IADE counter: session handoff (2026-10-15)

Full transcript: /Users/berloga/.claude/projects/-Users-berloga-Documents-GitHub-IADE-counter/0673fd4b-ff9e-43f3-b264-5f683dcdc2cf.jsonl

## Standing rules
- Repo `/Users/berloga/Documents/GitHub/IADE-counter` (Flutter web, Pages: https://berlogabob.github.io/IADE-counter/). Push to main is routine.
- Commits end with `Co-Authored-By: Claude Sonnet 5.5 <noreply@anthropic.com>` and `Claude-Session: <current session url>`.
- Run `flutter analyze` and `flutter test` (58 tests) before every push. Do not hide failing tests.
- Worker redeploy: `cd worker && npx wrangler deploy` (~15 s). Pages caches 10 min.
- Never paste the Nextcloud app password (Worker secrets `NC_USER` / `NC_PASS`). Scripts need a browser-style User-Agent.
- Style: answer first, no recap, no emoji, prose over bullets, `uv` for Python, smallest working change, they/them for unknown pronouns. Do not delete files without need. Leave the untracked `2026-10-01-...-pr.txt` alone. `lib/phase.dart`: do not touch.

## Architecture
- Backend: Nextcloud https://nextcloud.soundingdoubts.pt (sessions in `sessions/s-xxxxxx/`, synced to `~/Nextcloud/sessions/`), Cloudflare Worker https://iade-sync.counter-iade.workers.dev (`worker/worker.js`): public-share WebDAV proxy, `POST /new`, `POST /join`, `GET /report?t=<profs>`, `PUT /report-pdf?t=<profs>`. Nextcloud limits share creation to ~20 per 10 min (each /new = 5).
- Routes: `#/host/<edit>/<notes>/<read>/<profs>/<jury>`, `#/jury/<jury>/<read>`, `#/view/<read>`, `#/report/<profs>`, `#/admin` (creates a session and opens the host), else WelcomePage.
- Flutter: `lib/main.dart`, `session.dart`, `sync.dart`, `admin.dart`, `join.dart`, `welcome.dart`, `quick.dart`, `report.dart`, `cycle.dart`, `loop.dart`, `theme.dart`, `wheel.dart`.
- Notes data: per professor `{ "_professor": name, "<team>": text, "_score:<team>": "0".."9" }`.
- Log line: `<team> · <student> #n talk mm:ss [(+over)] Q&A mm:ss [times] start ... {draw, setup, pack; skipped}`; the `{...}` part is hidden on screen.

## Report tooling (`report/`)
- `uv run python build.py [source] [phases.csv] [out.pdf]`; source = host URL, `/report/<token>`, token, report.json, or session folder. Uploads `report.pdf` to the session when source is URL/token. `--all <sessions dir>` rebuilds every `s-*` folder offline.
- Typst at `/opt/homebrew/bin/typst`; template `report/report.typ` + `theme.typ` + `sections/*.typ` (two A4 pages).
- Current state: `s-zq2qv1` has the new two-page report; the other 15 sessions with data were rebuilt with the earlier full template (commit ee07073, title "Session report"). 12 empty sessions have no PDF. Title word "Defence" removed from report and email subject (app name "Defence Timer" and "Start defences" button unchanged).

## Test flights
- `audit/flight/fly2.py <seed>` (gitignored data) runs an 8-team session on a phone via adb; A24 serial `000251565001005`. Maestro hangs on this app; use adb.

## Known limits / open items
- Per-professor score/note times, criteria, pauses/breaks not logged. Professor who reloads retypes name. Close-session lock is app-only; `/new` checks Origin only.
- Time fields can show long decimals (e.g. 0.0833333333).
- Deferred: split `main.dart`, notes keyed by index, in-app email invites (needs mail key in Worker), revoking shares on close, Quick timer button contrast, tied ranks, report supports ~6-8 professors.
- Rebuilt PDFs were not visually checked after the last rebuild.
