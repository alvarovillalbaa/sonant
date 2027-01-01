# Contributing

Last updated: 2026-10-15

Read [AGENTS.md](AGENTS.md) and the [architecture](docs/references/architecture.md). Open an issue for taxonomy or policy changes before expanding the API. Keep patches focused and provide evidence of the behavior changed.

Run `npm ci`, `npm run check`, `npm test`, `npm run build:site`, and `npm run test:e2e`. Install Playwright browsers with `npx playwright install --with-deps`. CI repeats these gates before deploying the site.

For sound changes, run the recipe checks for every character and follow the [listening protocol](docs/runbooks/listening.md). Automated checks do not replace listening. Include provenance for every new recipe or asset. Do not introduce audio-only status or autoplay.

## Reviewing Sonant examples

Separate recipe tests from user perception. Check muted, speech, cooldown and background cases and keep a visible alternative for each cue. Avoid recording user audio.

1. Reproduce the smallest case. Record the platform and runtime version, the expected result and the observed result. Use synthetic data and leave out secrets and identifying information.
2. For a change under `docs`, add a focused regression check or reproducible example. Keep the existing behavior for unrelated cases.
3. For an edit to the [portable exercise](docs/launch/index.html), disconnect from the network and try all five examples. Change **Environment** with the keyboard. Check the saved JSON against the selected values, then reset. Update the [recipes](docs/launch/use-cases.md), image and captioned film if the interaction changes.
4. Open a pull request with the rationale, a before/after example, the checks you ran and anything still untested. Keep generated data, local configuration and unrelated changes out of the diff. Respect the [project license](LICENSE) and separate third-party terms.
