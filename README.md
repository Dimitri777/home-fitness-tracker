# Home Fitness Tracker

*[Читать на русском](README.ru.md)*

A single-file, offline-first home workout app — a lightweight substitute for a personal trainer. Built as an interactive HTML/CSS/JS prototype styled like a native mobile app.

**[Live demo](#deployment)** · No build step, no dependencies, no backend.

## Features

- **No-equipment home programs (A/B split)** — 5 bodyweight exercises per session, alternating automatically after each workout.
- **Automatic progressive overload** — when every set of an exercise is completed at or above target, the app raises the goal (more reps / longer hold) next time. When an exercise hits its difficulty ceiling, the app *suggests* a harder variation instead of looping the counter forever — the user decides when to switch.
- **Editable sets & exercises** — toggle any exercise on/off and adjust the number of sets, both before a workout (in the "Today" list) and live, mid-session.
- **Body metrics tracking** — height, weight, auto-calculated BMI, a weigh-in log, and a trend chart on the Progress tab.
- **Rest & hold timers** — an animated ring timer for rest between sets and for timed holds (planks etc.), with a skip option.
- **Bilingual UI (RU/EN)** — a language switch in the Profile tab translates the entire interface, all exercise data, and coaching tips instantly, no reload needed.
- **Installable** — works fully offline; can be added to a phone's home screen as a standalone app icon (Chrome "Add to Home screen" / Safari "Add to Home Screen").

## Project status

This is a **prototype for review**, not a production app:
- All data (weight log, progression, streaks) lives only in the browser session's memory — it resets on reload. Persistent storage (e.g. `localStorage` or a backend) is a planned next step.
- No real APK packaging is included; see the note in the profile screen about installing as a home-screen web app instead.

## Tech stack

Vanilla HTML, CSS, and JavaScript — a single self-contained file (`index.html`), no build tools, no npm dependencies, no external font/CDN calls (works fully offline).

## Running locally

Just open `index.html` in any browser — or serve it locally:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Deployment

This repo includes a GitHub Actions workflow (`.github/workflows/deploy-pages.yml`) that deploys `index.html` to **GitHub Pages** automatically on every push to `main`. Enable it once under **Settings → Pages → Source: GitHub Actions**, and the live URL will appear there after the first successful run.

## CI

`.github/workflows/ci.yml` runs on every push/PR: it validates the HTML/JS structure and does a smoke test by serving the file and requesting it over HTTP, to catch obvious breakage before merge.

## Android APK releases

The Android app isn't a separate codebase — it's the same `index.html`/`manifest.json` wrapped as an installable package via [PWABuilder](https://www.pwabuilder.com/) (point it at the live GitHub Pages URL). Generated APKs are attached to **GitHub Releases** in this repo, not stored as a separate project, so the app and its packaged builds never drift apart.

To publish a new APK build:

```bash
git tag v1.0.0
git push origin v1.0.0
```

Pushing a `v*` tag triggers `.github/workflows/release.yml`, which opens a **draft** release with auto-generated notes. Then:

1. Build the APK on [pwabuilder.com](https://www.pwabuilder.com/) using the live site URL.
2. Open the draft release under **Releases**, drag the `.apk` in as an asset.
3. Publish the release.

(Or via `gh` CLI: `gh release upload v1.0.0 ./app.apk`.)

## License

No license specified yet — add one (e.g. MIT) if you plan to share or accept contributions.
