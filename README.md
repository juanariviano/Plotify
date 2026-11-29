<div align="center">

<img src="PlotifyExtension/public/icons/128.png" alt="Plotify logo" width="96" height="96">

# Plotify

**Pick up where you left off.** A personal media journal for the shows you watch and the books you read.

![React 19](https://img.shields.io/badge/React_19-web-61DAFB?logo=react&logoColor=black)
![Express 5](https://img.shields.io/badge/Express_5-API-000000?logo=express)
![Supabase](https://img.shields.io/badge/Supabase-database-3FCF8E?logo=supabase&logoColor=white)
![Gemini](https://img.shields.io/badge/Gemini-shelf_assistant-8E75B2?logo=googlegemini&logoColor=white)
![Chrome Manifest V3](https://img.shields.io/badge/Chrome-Manifest_V3-4285F4?logo=googlechrome&logoColor=white)

[How it works](#-how-it-works) · [Features](#-features) · [Quick start](#-quick-start) · [Try it](#-try-it) · [API](#-api) · [Project layout](#-project-layout)

</div>

## 🔖 How it works

Streaming sites, reading apps, and browser tabs are where I watch and read. Plotify gives me one place to save the last episode, page, or chapter so I can find it again.

```mermaid
flowchart LR
    A["Add or import a title"] --> B{"Choose a shelf"}
    B --> C["Screen · episodes"]
    B --> D["Read · pages or chapters"]
    C --> E["Log progress"]
    D --> E
    E --> F["Finish and rate"]
    F --> G["See it in your yearly recap"]
```

<details>
<summary><b>How seasons and volumes work</b></summary>

- Each season or volume keeps its own progress, status, and 1–5 rating. You can switch between seasons, add one by hand, or delete it.
- **Next season** can continue the count (30 → 31) or reset progress to 0. Earlier seasons stay in your journal, and several seasons can be in progress at once.
- A title moves to the finished shelf when no season is still running. Its rating is the average of the season ratings.
- You can rewatch or reread from season 1 or a season you pick. After confirmation, Plotify resets progress to 0, counts the new round, and keeps the ratings.

</details>

## ✨ Features

| Feature | What you can do |
|---|---|
| **Screen and Read shelves** | Track movies, series, anime, books, and manga. Search each shelf and log +1 or −1 from grid view, list view, or a title's detail card. |
| **Title lookup and covers** | Get covers, descriptions, and categories from TMDB, AniList, or Open Library. Edit any field, pick another cover, or upload and crop your own to 3:4. |
| **Bulk add and imports** | Paste one title per line and review up to 50 at a time, or bring over a Letterboxd, MyAnimeList, or Goodreads export. |
| **Ask your shelf** | Ask Gemini about your progress, what you've rated, or what to watch or read next. It can search your own entries. |
| **Profile and yearly recap** | See your stats, favourites, rating spread, and top categories. The recap shows what you finished, your busiest month, and your top genres, with a shareable 1080 × 1920 image. |
| **Chrome extension** | Log progress, finish a season, start the next one, or add a title from the current tab. [Extension guide](PlotifyExtension/README.md) |
| **Account and feedback** | Sign in with email or Google via Clerk, manage your profile and password, and leave a 1–5 app rating from the footer or the prompt on your second visit day. |

<details>
<summary><b>Supported imports</b></summary>

Open `/add/import` and choose an export. Plotify reads the file in the browser, preserves ratings, progress, and finish dates when available, and skips titles already on your shelf.

| Source | File | Metadata matching |
|---|---|---|
| Letterboxd | `.zip` | TMDB |
| MyAnimeList | `.xml` or `.xml.gz` | AniList by MyAnimeList ID |
| Goodreads | `.csv` | Open Library by ISBN |

</details>

## 🚀 Quick start

Use **Node.js 22.12+**, npm, a [Supabase](https://supabase.com) project, and a [Clerk](https://clerk.com) application. Get a [Gemini API key](https://aistudio.google.com) for the assistant and embeddings, and a [TMDB API read access token](https://www.themoviedb.org/settings/api) for movie and series lookup. AniList and Open Library work without API keys.

**1. Set up Supabase**

> [!IMPORTANT]
> The SQL files are migrations for an existing Plotify database. A fresh Supabase project needs the base `users` and `media` tables before these files can run. The base schema is currently outside this repository.

Create a public Storage bucket named `plotify` for covers and profile photos. Run these files in order in the Supabase SQL Editor.

| Migration | What it adds |
|---|---|
| [`indexes.sql`](PlotifyBackend/sql/indexes.sql) | Indexes for shelves, favourites, and user lookups |
| [`rag.sql`](PlotifyBackend/sql/rag.sql) | pgvector, the `embedding` column, and `match_media` search |
| [`security.sql`](PlotifyBackend/sql/security.sql) | Row-level security and service-role access to `match_media` |
| [`features.sql`](PlotifyBackend/sql/features.sql) | Season and rewatch fields and the app feedback table |
| [`seasons.sql`](PlotifyBackend/sql/seasons.sql) | Per-season progress and ratings, plus a trigger that syncs the active season |
| [`recap.sql`](PlotifyBackend/sql/recap.sql) | Completion dates for the recap and the visit-day counter for the app rating prompt |

**2. Configure and run the backend**

Create `PlotifyBackend/.env` and fill in the credentials and Gemini chat model ID.

```dotenv
SUPABASE_URL=
SUPABASE_SERVICE_ROLE_KEY=
CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
CLERK_WEBHOOK_SECRET=
GEMINI_API_KEY=
GEMINI_CHAT_MODEL=
TMDB_ACCESS_TOKEN=
PORT=8080

# Optional
GEMINI_EMBED_MODEL=gemini-embedding-001
EXTENSION_ORIGINS=
UPSTASH_REDIS_REST_URL=
UPSTASH_REDIS_REST_TOKEN=
```

From the repository root, run the API at `http://localhost:8080`.

```bash
cd PlotifyBackend
npm ci
npm run dev
```

<details>
<summary><b>Connect Clerk webhooks locally</b></summary>

Clerk uses a public URL to notify the API when it needs to create or remove a user in Supabase. With the backend running, [install and configure ngrok](https://ngrok.com) and open a tunnel in a second terminal.

```bash
ngrok http 8080
```

1. In the [Clerk Dashboard](https://dashboard.clerk.com), go to **Webhooks → Add endpoint**. Use the tunnel's HTTPS URL followed by `/webhooks/clerk`.
2. Subscribe to `user.created` and `user.deleted`.
3. Copy the endpoint's **Signing secret** into `CLERK_WEBHOOK_SECRET` in `PlotifyBackend/.env` and restart the backend.
4. If the tunnel gets a new URL, update the webhook endpoint in Clerk.

</details>

<details>
<summary><b>Backfill embeddings for existing entries</b></summary>

After applying `rag.sql`, run this from `PlotifyBackend/` to index entries that were saved before embeddings were enabled.

```bash
node --env-file=.env scripts/backfill-embeddings.js
```

</details>

**3. Configure and run the web app**

Create `PlotifyFrontend/.env` and fill in the Clerk publishable key.

```dotenv
VITE_CLERK_PUBLISHABLE_KEY=
VITE_BACKEND_URL=http://localhost:8080

# Optional
VITE_EXTENSION_URL=
VITE_SAWERIA_URL=
VITE_KOFI_URL=
VITE_RECAP_PREVIEW=
```

From the repository root in another terminal, start Vite and open [`http://localhost:5173`](http://localhost:5173). Restart Vite after editing the environment variables.

```bash
cd PlotifyFrontend
npm ci
npm run dev
```

To build the Chrome popup and load it unpacked, follow the [extension guide](PlotifyExtension/README.md#setup).

## 🎬 Try it

1. [Open Plotify](https://yourplotify.site) and create an account or sign in with Google.
2. Add something you're watching to **Screen** or something you're reading to **Read**.
3. Use **+1** on the shelf, then open the title card to edit progress, manage seasons or volumes, or finish and rate it.
4. Open your profile to see stats and past recaps. The current year's recap opens on December 1, and the navigation links to it through January.

The [support page](https://yourplotify.site/donate) uses Saweria and Ko-fi links configured in the web app. Each unconfigured link shows **coming soon**.

## 🔌 API

The API is deployed at [`https://plotify-backend-drab.vercel.app`](https://plotify-backend-drab.vercel.app). Check the local API with `curl http://localhost:8080/`.

```json
{ "ok": true, "service": "plotify-backend" }
```

| Endpoint | Purpose |
|---|---|
| `GET /` | Public health check |
| `/auth` | Read the signed-in user and complete their profile |
| `/media` | List, add, update, finish, or delete titles. Also serves title lookup, bulk add, import matching, cover uploads, shelf stats, and yearly recaps. |
| `/media/:id/seasons` | Add, edit, delete, or switch seasons and start a rewatch |
| `/profile` | Profile edits, photo uploads, and account deletion |
| `POST /chat` | Ask the Gemini shelf assistant |
| `/feedback` | Read or save an app rating and record visit days |
| `POST /webhooks/clerk` | Handle signed Clerk account events |

User-facing endpoints require a Clerk session. The Express API uses the Supabase service role to access PostgreSQL and Storage. Deleting an account also removes its uploaded covers and profile photo. Rate limits apply by IP and user, with stricter limits on chat, lookups, and imports.

## 🧱 Project layout

```text
Plotify/
├── PlotifyFrontend/   # React 19 + TypeScript web app
├── PlotifyBackend/    # Express 5 API
│   └── sql/           # Supabase migrations
├── PlotifyExtension/  # Chrome Manifest V3 popup
└── .github/workflows/ # CI
```

| Layer | Technology |
|---|---|
| Web | React, TypeScript, Vite, Tailwind CSS 4, React Router, TanStack Query, Motion, react-easy-crop, Axios |
| API | Node.js, Express, Vercel |
| Data and storage | Supabase PostgreSQL, pgvector, Supabase Storage |
| Authentication | Clerk, including its Chrome Extension SDK |
| Assistant and title data | Google Gemini, TMDB, AniList, Open Library |

The web app persists a TanStack Query cache per user and updates it as you make changes to the shelf.

## ✅ Checks

After installing each package's dependencies, run these from the repository root.

```bash
npm --prefix PlotifyBackend test
npm --prefix PlotifyFrontend run lint
npm --prefix PlotifyFrontend run build
(cd PlotifyExtension && npx tsc -b)
```

## ☁️ Deployment

<details>
<summary><b>Web app on Vercel</b></summary>

1. Set the project root to `PlotifyFrontend` and configure the frontend environment variables from Quick start. Point `VITE_BACKEND_URL` to the deployed API.
2. Optionally set the donation URLs and `VITE_EXTENSION_URL` for the Chrome Web Store listing. Set `VITE_RECAP_PREVIEW=true` to preview the current year's recap before December.
3. If the Clerk frontend or API host changes, update the Content Security Policy in [`PlotifyFrontend/vercel.json`](PlotifyFrontend/vercel.json).
4. Deploy and connect the custom domain `yourplotify.site`.

</details>

<details>
<summary><b>API on Vercel</b></summary>

1. Set a separate project's root to `PlotifyBackend` and configure the backend environment variables from Quick start.
2. Set the Redis URL and token so rate limits are shared across Vercel instances. The backend accepts `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN`, or `KV_REST_API_URL` and `KV_REST_API_TOKEN`. Local development can use in-memory rate limits.
3. For the Chrome extension, add `chrome-extension://<id>` to `EXTENSION_ORIGINS` and Clerk's allowed origins. Use comma-separated values for multiple extension origins.
4. Apply any new SQL migrations before deploying the API. Keep Vercel Authentication off for the production API so the web app can reach it.
5. Set the production Clerk webhook URL to `https://plotify-backend-drab.vercel.app/webhooks/clerk` and subscribe to `user.created` and `user.deleted`.

</details>

## License

Personal project. All rights reserved.
