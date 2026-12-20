# Coach

**A private, local-first training and nutrition tracker, with Claude as the weekly coach.**

![React](https://img.shields.io/badge/React_18-20232a?logo=react&logoColor=61dafb)
![TypeScript](https://img.shields.io/badge/TypeScript-3178c6?logo=typescript&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-646cff?logo=vite&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind-0f172a?logo=tailwindcss&logoColor=38bdf8)
![IndexedDB](https://img.shields.io/badge/IndexedDB_(Dexie)-555)
![PWA](https://img.shields.io/badge/PWA-5a0fc8?logo=pwa&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare_Pages-f38020?logo=cloudflare&logoColor=white)

> 🇮🇱 אפליקציית אימונים ותזונה אישית שכל הנתונים בה נשמרים על המכשיר בלבד, ו-Claude נותן משוב שבועי.

![Coach screens: Today, Train, Results and Weekly Review](assets/screens.png)

<sub>The screenshots use the fictional demo athlete in `demo/`. No real data.</sub>

## Why I built it

I trained with a personal trainer for almost a year. When that ended, I missed having someone follow my workouts and nutrition
and tell me what to change. So I built the coach I was missing: an app for logging training, weight and food,
that turns each week into a clear summary and sends it to Claude for feedback and an updated plan.
I built it with Claude Code and use it every day from my phone.

## Highlights

- **Local-first, no backend.** Every set, weigh-in and progress photo lives in IndexedDB on the device.
  No accounts, no analytics. The only outbound request is the optional "Ask Claude" call, made only when the user taps it.
- **Session player.** Set-by-set logging, an automatic rest timer (sound, vibration and notification can each be switched off),
  comparison with last time, supersets, mid-workout exercise swaps, and a minimised session bar that follows you across screens.
- **Programs.** Days, exercises, sets, reps and rest, with a rotation that always knows which workout is next.
- **1,324-exercise library** with filters, instructions and hand-written Hebrew form cues for 812 of them.
- **Progress.** Bodyweight trend, weekly training volume per muscle, a training calendar, measurements and progress photos.
- **Weekly Review.** Builds one structured summary of the week: training, volume, PRs, weight, nutrition and how it felt,
  plus the athlete profile (goals, limits, injuries). You can copy it into any Claude chat or send it straight to the Anthropic API.
- **You own the data.** Full JSON backup and restore with validation, plus CSV exports for spreadsheets.
- **Installable PWA** that runs full-screen from the iPhone home screen.

## Engineering notes

| Decision | Why |
|---|---|
| Dexie over raw IndexedDB | Typed schema, migrations and live queries (`useLiveQuery`) that keep every screen reactive without a state library. |
| Datasets built at build time | `scripts/build-data.mjs` pulls the exercise and nutrition datasets from their sources and bundles them, so the running app never calls a third party. Nothing is invented: a value missing in the source stays empty. |
| Strict security headers | CSP limits `connect-src` to the app itself and `api.anthropic.com`. Headers also set `X-Frame-Options: DENY` and no referrer. See `public/_headers`. |
| Hardened import | Backups are size-capped and validated before anything is written. Restore can merge into or replace the existing data. |
| Cache strategy | Hashed assets are immutable, `index.html` and the service worker are never cached, so a phone can't get stuck on an old build. |
| Estimated 1RM | Epley formula (`weight × (1 + reps/30)`), hidden above 15 reps where it stops being reliable. |

## Tech stack

React 18 · TypeScript · Vite · Tailwind CSS · Dexie (IndexedDB) · React Router · Recharts · Service worker / PWA · Cloudflare Pages

## Run it locally

```bash
npm install
npm run data:build        # fetch and build the exercise and nutrition datasets (one-off)
npm run data:media        # exercise images, ~11 MB (or data:media:gifs for animations, ~137 MB)
npm run dev               # http://localhost:5180
```

To explore with sample data, open **More → Data & Backup → Restore** and load `demo/demo-backup.json`,
a fictional athlete with about eight weeks of history. Use a clean browser profile, because "replace" overwrites existing data.

`node scripts/make-demo.mjs` regenerates the demo so that its dates end yesterday.

## Project structure

```
scripts/        dataset build, media fetch, demo generator
src/db/         Dexie schema and first-run seed
src/lib/        training maths, weekly review, backup/restore, dates, notifications
src/features/   one folder per area: today, train, progress, exercises, nutrition, review, more
public/         PWA manifest, service worker, Cloudflare headers
```

## Data sources and licences

- **Exercises:** [hasaneyldrm/exercises-dataset](https://github.com/hasaneyldrm/exercises-dataset). The data structure is MIT-licensed.
  The images and GIFs are © [Gym visual](https://gymvisual.com/), redistributed there with permission for personal use.
  For that reason the media is not committed here, and the hosted build sits behind authentication.
- **Nutrition:** [Israeli National Nutrition Database](https://data.gov.il/dataset/nutrition-database) (Ministry of Health, via data.gov.il, open licence). 4,624 foods with Hebrew and English names.
