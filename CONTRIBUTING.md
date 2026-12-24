# Contributing to ARA 4015 · Planner

Thanks for helping the Planner make family Christmas calmer.

## Principles

- **Local-first:** no accounts, no servers, no tracking. Plans stay on the device.
- **Crystal is primary:** `src/ara4015.cr` is the source of truth for planning logic; the page mirrors it.
- **Trilingual:** user-facing text ships in English, Portuguese (pt-BR) and Spanish together.

## Development

```sh
crystal run src/demo.cr   # runnable demo
crystal spec              # Crystal specs
node tests/run.mjs        # Node smoke checks
```

Open `index.html` directly in a browser to try the page.

## Making changes

1. Keep the Crystal core and the page in sync when planning rules change.
2. Update `README.md`, `README.pt-BR.md` and `README.es.md` together.
3. Add or update specs in `spec/ara4015_spec.cr` for logic changes.
4. Keep pull requests focused, describe the scenario they improve, and make sure CI is green.
5. Do not commit build artifacts (`bin/`, `lib/`, `.crystal/`, `node_modules/`).
