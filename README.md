# LifeTracker

A lightweight personal life-management app for tasks, goals, money, workouts, studies, and channel growth. It is a static web app with an installable PWA experience and an optional mini widget.

## Project files

The app is served directly from the repository root. There is no package manager or build command.

- `index.html` — main app
- `config.js` — Supabase client configuration and optional YouTube Data API key
- `supabase.js` — Supabase client library bundle
- `sw.js` — offline app-shell cache
- `manifest.webmanifest` — PWA metadata
- `widget.html` / `widget.webmanifest` — mini widget
- PNG files — app and widget icons

## Publish with GitHub Pages

1. Open this repository on GitHub.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. After GitHub Pages finishes publishing, the site URL should be:
   `https://tirthpatel3118-del.github.io/LifeTracker-App/`

The app uses relative paths, so it can run from the GitHub Pages project subpath.

## Configuration and security

### Supabase

The checked-in `config.js` contains the project's Supabase URL and a **publishable** client key. Publishable keys are designed for browser clients; they are not a substitute for database security. Make sure Row Level Security (RLS) is enabled and policies restrict every table, view, and storage bucket to the correct authenticated user. Never put a Supabase `service_role` or secret key in this repository or in browser code.

### YouTube Data API

The YouTube API key is intentionally blank in the public repository so an unrestricted key is not exposed. To enable the YouTube channel-statistics feature:

1. Create an API key in Google Cloud and enable **YouTube Data API v3** for the project.
2. Restrict the key to **YouTube Data API v3**.
3. Add an HTTP referrer restriction for `https://tirthpatel3118-del.github.io/*` (and any custom domain you later use).
4. Put the restricted key in `config.js` as the value of `YOUTUBE_API_KEY`.

A browser API key is visible to visitors even after it is added to the app. Referrer and API restrictions are therefore important.

## Local testing

Serve the repository root over HTTP (for example, with VS Code Live Server). Service workers and PWA installation require HTTPS or localhost. Opening `index.html` directly as a file may prevent those features from working.

## Notes

The app reads and writes application data through the configured Supabase project. This repository does not include a database schema export or migrations; verify that the database tables and RLS policies expected by the app already exist before using it with real personal data.
