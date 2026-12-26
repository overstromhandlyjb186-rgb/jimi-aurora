# Jimi Aurora · 基米大合成 · 极光狂潮 — Community Edition

An offline, deterministic cat-merging arcade game with roguelite builds and a reusable simulation and balance-analysis toolkit.

This community edition is derived from the author's original game project. **It is intentionally a source-only, original-asset edition:** all cat sprites and effects are generated from geometric vector art and mathematical one-shot sound envelopes. No third-party meme images, video, recorded voices, private saves, Android signing materials, proprietary archives or historical Git objects are included. The original private edition remains untouched.

## Run locally

Requires Node.js 22+ (Node 24 recommended), no package installation.

    node tools/build.cjs

Open `dist/player/index.html` in a modern Chromium browser. Drag and release to drop cats, merge matching tiers, earn upgrades and experiment with different character builds. Long press unlocks different abilities as the run advances. Progress remains local to this edition's browser profile. No server, analytics or network requests.

## Test and analyze

    node tools/validate.cjs
    node --test tests/*.test.cjs
    node lab/balance/cli.cjs branch --game lantern --seed 331 --pilot loom --mode aim --limit 1200 --out .scratch/branch.json
    node lab/balance/cli.cjs verify .scratch/branch.json
    node lab/balance/cli.cjs trace .scratch/branch.json --out .scratch/ledger.json

The same 90 Hz simulation code powers both the browser player and command-line experiments. A branch stores its starting state, deterministic input sequence and verification hashes; the causal ledger reconciles score, currency, XP and entity balance. Historical private recordings, replay viewer and Android packages were deliberately omitted. Use saved local checkpoints for independent experiments.

## Project structure

- `src/sim/`: deterministic physics, entities, checkpoints and command interface.
- `src/rules/`: progression, abilities, characters, economy and world events.
- `src/content/`: declarative records and balance settings.
- `src/render/`, `src/ui/`, `src/app/`: browser visuals and interaction.
- `tools/`: shared source composition, validation, generated media and player build.
- `lab/balance/`: seeded branch analysis and causal ledgers.
- `tests/`: independent synthetic test cases and regression checks.

## Limitations

This is a local community source release candidate, not a mobile-store release. Playability and deterministic smoke tests do not establish platform-wide compatibility or perfect game balance. No external adoption claims are made.

## License and validation

MIT; see LICENSE, THIRD-PARTY-NOTICES.md and ASSET-PROVENANCE.md. Local candidate test evidence is recorded in VALIDATION.md.


## Download source

Download [Jimi-Aurora-community-source.zip](./Jimi-Aurora-community-source.zip), extract it, and run the build commands above from the extracted folder. The archive contains all 72 audited source and documentation files. SHA-256: `277a143eb227cf904589a95275f05a9e40517683a0935efa2d35bf094c13e3c6`.


## Cache-efficient development workflow

Our maintainer observed input-token prompt-cache hit rates of approximately 99% during Jimi Aurora development. Stable context, incremental changes, reuse of existing game systems and focused verification are central to our workflow. High input-cache reuse can substantially reduce repeated input-processing cost and improve iteration efficiency; it is not a claim of a 99% reduction in total costs. The observed figure is a maintainer-reported development metric, not an independently audited benchmark.
