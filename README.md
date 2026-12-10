# BuildThis

People post the problems they want an app for, everyone upvotes the ones they share,
and builders ship solutions and compete on the same problem.

Live at [buildthis.stanimeros.com](https://buildthis.stanimeros.com).

## Stack

Astro (static) + React islands · Tailwind + shadcn/ui · Motion · Phosphor icons ·
react-i18next (EN/GR) · Firebase (Hosting, Auth, Firestore, Analytics)

- Every route is a pre-rendered Astro page (`src/pages`). The landing page is rendered to HTML at
  build time; app pages mount a client-only React island (`src/islands` → `src/views`).
- Navigation uses Astro's `<ClientRouter />` (view transitions). Header and footer persist across pages.
- Auth state is a module-level store (`src/lib/auth.tsx`) shared by all islands.
- The home page is the vote board. `/p/:id`, `/p/:id/edit` and `/p/:id/submit` are served by
  `problem*.html` through Firebase Hosting rewrites (mirrored in `astro.config.mjs` for dev).
  Old `/issues…` URLs redirect. Internally (Firestore, code) a problem is still called an `issue`.

## Setup

```sh
npm install
cp .env.example .env.local   # fill in your Firebase web app config
npm run dev
```

`.env.local` is gitignored. Firebase web config values are not secret (they ship in the client bundle),
but keeping them out of the repo lets forks use their own project.

### Local, against emulators (no production data)

```sh
npm run emulators     # Auth + Firestore emulators (demo project)
npm run dev:local     # Astro dev server wired to the emulators
```

Google sign-in works in the emulator: the popup lets you create a fake account.

## Security

Access is enforced by Firestore security rules and App Check. The rules and their tests are kept out of this
public repo.

## Seed data

`node scripts/seed.mjs` adds a dozen example problems (posted by BuildThis, 0 votes) to the emulator;
`--prod` writes them to production with your `gcloud` login.

`node scripts/stats.mjs [--prod]` recounts the public member / builder counters (`stats/global`) from
the user docs. The app keeps them in step after that; rerun it only to fix drift.

## Tests

```sh
npm run test:rules    # Firestore security rules (emulator; needs the private rules files)
```

## Translations

English is the source. After editing `src/i18n/locales/en/*.json`:

```sh
npx github:stanimeros/i18n-sync   # needs GEMINI_API_KEY in .env.local
```

Commit `i18n.lock.json` with the locale files.

## Deploy

```sh
npm run build
firebase deploy --only hosting,firestore
```

Admins: create an (empty) document `admins/{uid}` in the Firebase console. Admins can delete problems and solutions.
