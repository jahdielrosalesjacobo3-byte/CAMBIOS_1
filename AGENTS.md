# AGENTS.md

## Cursor Cloud specific instructions

WALLof is a single Expo / React Native (TypeScript) app named `wallof` (npm, no monorepo). All
backend/blockchain/identity calls are mocked on-device (`src/services/**` return hard-coded demo
data via `setTimeout`), so there is **no backend, database, `.env`, or API keys required**.

Standard commands live in `package.json` (`start`, `web`, `android`, `ios`, `lint`); README covers
basic setup. Notes that are non-obvious in a headless cloud VM:

- **Run for development in this VM: use the web target**, since no iOS/Android emulator is available.
  Run `npx expo start --web --port 8081` (Metro serves the app at `http://localhost:8081`). `npm run
  start` alone is interactive and expects a device/emulator, so it is not useful headless.
- **Lint:** `npm run lint` (`expo lint`) passes with warnings only (unused vars, etc.).
- **Type-check:** there is no type-check npm script and `npx tsc --noEmit` reports pre-existing
  errors (e.g. `@0xpolygonid/js-sdk` type mismatches, CommonJS/ESM import warnings). These do NOT
  block running because Metro/Babel transpiles without type checking. Do not treat `tsc` errors as a
  regression from setup.
- **No test suite exists** (no Jest/Vitest, no test files). `npm run lint` is the only quality gate.
- The app UI and the "Comenzar" onboarding flow are in Spanish: welcome → generate DID → backup →
  identity verification → wallet creation → dashboard. DID generation and wallet creation are the
  core actions and work end-to-end.
- **Known pre-existing app bugs (not environment issues):** clicking "Ir al Dashboard" navigates to
  the `app/(main)/` route group, which has a `_layout.tsx` but no `index.tsx`, so it renders blank.
  The working tab screens live under `app/(tabs)/` — reach them directly, e.g.
  `http://localhost:8081/(tabs)` (Inicio) or `http://localhost:8081/(tabs)/wallet` (Cartera).
- `App.tsx` / `index.ts` are a legacy `@react-navigation` entry and are unused; the active entry is
  `expo-router/entry` (see `package.json` `main`).
