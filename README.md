# Rajendra Nagar Coaching Depot, Patna

Danapur Division, East Central Railway. Three tools in one static site with a few serverless functions (Vercel):

| Tool | Path | What it is |
|---|---|---|
| **Coach 3D** | `coach.html`, `coach/` | Interactive 3D model of the Vande Bharat trainset (DTC, MC, TC, NDTC): explode, pick parts, bogie and neutral-section labs, AI tutor with voice. Desktop browsers; phones use the Android app. |
| **Depot Portal** | `depot/` | Depot maintenance portal on Supabase: sign-in, coach readings, photo reading (OCR) of gauges and job cards, trends. |
| **ECR-OPT** | `ecr/`, `api/ecr/`, `contracts/` | Live rail conditions and timetable from public data. **Unofficial student research prototype. Not an Indian Railways / ECR / CRIS system. Not for operational or safety use.** |

`downloads/rncc-coach.apk` is the Android app (3D coach + depot portal). Its SHA-256 is in `downloads/rncc-coach.apk.sha256`.

## Deploy (Vercel)
Import the repository as a static project (no framework). The site root opens Coach 3D directly (`/` is rewritten to `coach.html`). `vercel.json` sets the function time limits and the APK download headers. Set these in *Settings > Environment Variables*:

| Variable | Used by |
|---|---|
| `SUPABASE_URL`, `SUPABASE_ANON_KEY` | Depot Portal (written to `depot/config.js` at build; the anon key is meant to be public, never use a service key here) |
| `SUPABASE_SERVICE_KEY` | server only: AI answer cache (`api/assist.js`) |
| `GEMINI_API_KEY` (optional `GROQ_API_KEY`) | AI tutor, translation, speech (`api/assist.js`) |
| `ECR_INGEST_SECRET`, `ECR_AI_API_KEY` | ECR-OPT API (`api/ecr/`) |

Without keys the pages still load; the AI and ECR features show their offline messages.

## Local preview
`npx serve .` (or any static server) and open `http://localhost:3000/coach.html`. The `/api/*` functions need `vercel dev`.

## Notes
- Only the files for these three tools are here. Coach 3D and the depot portal are shared with the Android app build.
- The depot portal keeps no secrets in the browser; permissions are enforced by Supabase row-level security.
