# LifeTracker

LifeTracker is a static personal life-management app for tasks, goals, money, workouts, studies, and channel growth. It includes a PWA app shell and an optional mini widget.

## Source and deployment

The complete uploaded project is preserved in `LifeTracker_App_v4.zip` at the repository root. The GitHub Actions workflow in `.github/workflows/deploy-pages.yml` extracts the app to the Pages artifact and publishes it through **GitHub Pages** on pushes to `main`.

There is no npm/package build step.

## Enable GitHub Pages once

1. Open this repository → **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. The workflow runs on the next push to `main`; it can also be started manually from the **Actions** tab.
4. The expected site URL is `https://tirthpatel3118-del.github.io/LifeTracker-App/`.

## Configuration and security

### Supabase

The app's `config.js` contains the configured Supabase project URL and a **publishable** browser key. Publishable keys are intended for browser clients, but database access must be protected by Row Level Security (RLS) and properly scoped policies. Never place a Supabase `service_role` or secret key in browser code or this repository.

The supplied ZIP does not include a database schema export or migrations. Confirm that the required tables and RLS policies exist before using the app with real personal data.

### YouTube Data API

The YouTube API key has been cleared from the public source bundle. The YouTube channel-statistics feature remains disabled until a key is configured.

To enable it:
1. Create an API key in Google Cloud and enable **YouTube Data API v3**.
2. Restrict the key to **YouTube Data API v3**.
3. Add an HTTP referrer restriction for `https://tirthpatel3118-del.github.io/*` (and any custom domain you later use).
4. Add the restricted key as `YOUTUBE_API_KEY` in `LifeTracker_App_v4/config.js`, then rebuild/re-upload the source ZIP and push it.

A browser API key is visible to visitors; API and referrer restrictions are important.

## Local testing

Extract `LifeTracker_App_v4.zip` and serve the `LifeTracker_App_v4` directory over HTTP (for example, with VS Code Live Server). Service workers and PWA installation require HTTPS or localhost. Opening `index.html` directly as a file may prevent those features from working.
