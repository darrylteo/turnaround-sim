# Notes for coding agents

- Evals first: add or change the check in `evals/` before the feature, and keep `npm test` green (it runs in CI on every push).
- Sources: encode only facts from the planning manuals (minutes, rates, metres), never reproduce their figures, and record how each value was read in `SOURCES.md`.
- Leak check: `scripts/leak-check.mjs` compares the repository against hashed private terms (`scripts/leak-hashes.json`). The plain list, `leak-terms.local.txt`, is git-ignored and stays on the author's computer; never add it or print its terms.
- Models keep their own licences (README, Credits). A new model needs its author, licence and link there.
- `node scripts/hero.mjs` rebuilds `docs/hero.gif` (needs Chrome and ffmpeg). Serve locally with `node scripts/serve.mjs` (port 8772).
