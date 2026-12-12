# 208 Fence and Gate — Website Builder

Web app for **208 Fence and Gate LLC**, a residential fence contractor. The code in this repository provides an estimate calculator, PDF proposal export, a Google Maps service-area view, a Gemini-powered assistant, Firebase/Firestore storage, and Google Workspace helpers.

This repository lives at `Autonomous-Agentic-Workflows/Website-Builder`.

## Quick start

Prerequisites: Node.js 20+ (CI builds with Node 20) or Bun, plus Firebase and Google Cloud projects if you want live backend and maps/AI features.

```bash
git clone https://github.com/Autonomous-Agentic-Workflows/Website-Builder.git
cd Website-Builder
npm install --legacy-peer-deps
cp .env.example .env
npm run dev
```

This repo keeps `bun.lock` but not `package-lock.json`; plain `npm install` can fail on current dependencies, so use `--legacy-peer-deps` with npm. If you use [Bun](https://bun.sh), `bun install` works too.

`npm run dev` starts the Vite dev server on port 3000. It listens on **all network interfaces** (`host: '0.0.0.0'` in `vite.config.ts`), so other machines on your network can reach it. Run it only on a trusted network. `package.json` also defines `build`, `preview`, and `test`.

## Configuration

Copy `.env.example` and set the variable **names** below. Never commit the values.

| Name | Purpose |
| --- | --- |
| `GEMINI_API_KEY` | Google Gemini API key for the in-app assistant. Vite exposes it to the app as `process.env.API_KEY` (`services/geminiService.ts`, `vite.config.ts`). |

**`GEMINI_API_KEY` and `GOOGLE_MAPS_PLATFORM_KEY` end up in the browser bundle.** `vite.config.ts` inlines both values into the client JavaScript at build time, so anyone who loads the site can read them. Use keys restricted to your HTTP referrers and the specific APIs, never an unrestricted or server-side key, and set budget alerts.
| `GOOGLE_MAPS_PLATFORM_KEY` | Google Maps Platform key for the service-area map. |

Firebase web credentials are read from `firebase-applet-config.json` (including the OAuth client id used by Google Workspace). Replace that file with your own Firebase project config for non-demo deployments; do not paste live keys into this README. Firestore rules live in `firestore.rules` and should be applied in the Firebase console or with the Firebase CLI.

For Google Workspace features (`services/googleWorkspace.ts`), enable the Drive, Sheets, Gmail, Calendar, and Tasks APIs in Google Cloud and configure an OAuth consent screen. Restrict Maps and Gemini keys to your dev and production origins, and set budget alerts on the Google Cloud project.

## Usage

- Estimate calculator and bill of materials: `services/estimateCalculator.ts`
- PDF proposal export: `services/pdfExportService.ts`
- Gemini assistant: `services/geminiService.ts`
- Firebase helpers: `services/firebase.ts`
- Google Workspace helpers: `services/googleWorkspace.ts`
- UI entry: `index.tsx` / `App.tsx`, with presentational pieces under `components/`

Production build:

```bash
npm run build
```

Deploy the `dist/` folder to Firebase Hosting or another static host.

## Project layout

```
App.tsx, index.tsx, index.html, index.css
components/                 UI components
services/                   Estimate, PDF, Firebase, Gemini, Workspace
data/                       Static site data
types.ts                    Shared TypeScript types
firebase-applet-config.json Firebase web app config (do not put secrets in docs)
firebase-blueprint.json     Firebase blueprint
firestore.rules             Firestore security rules
vite.config.ts              Vite + React
package.json                Scripts: dev, build, preview, test (Vitest)
```

The npm package name in `package.json` is still `lumina-festival`; that does not change how you run the app.

## Contributing and testing

```bash
npm install --legacy-peer-deps
npm test
npm run build
```

Calculator coverage lives in `services/estimateCalculator.test.ts` and runs through Vitest (`vitest run`).

CI (`.github/workflows/ci.yml`) installs with `npm install --legacy-peer-deps` on Node 20 and runs `npm run build`. The old App Pipeline caller to the private `central-actions` repo was removed in PR #4.

Open a pull request against `main`. Do not commit `.env` or live API keys.

## License

MIT — see [LICENSE](LICENSE).
