<div align="center">

<img src="docs/showcase/jimi-banner.png" alt="Jimi Aurora · 基米大合成 · 极光狂潮" width="100%">

# 基米大合成 · 极光狂潮
### JIMI AURORA — COMMUNITY EDITION

**Drop cats. Build unexpected combinations. Survive the aurora.**

An offline cat-merging roguelite arcade game, backed by a reusable deterministic simulation and balance-analysis toolkit.

[**DOWNLOAD & PLAY**](./Jimi-Aurora-playable.zip?raw=true)　·　[**SOURCE CODE**](./Jimi-Aurora-community-source.zip?raw=true)　·　[**VALIDATION**](./VALIDATION.md)

`Offline browser game`　`90 Hz simulation`　`MIT source`　`Original generated assets`

</div>

## ✦ Original gameplay preview / 原版实机展示

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/showcase/original-title.jpg" width="225" alt="Original title screen"><br><b>Original title</b></td>
    <td align="center"><img src="docs/showcase/original-combo.jpg" width="225" alt="Original skill burst"><br><b>Skill burst</b></td>
    <td align="center"><img src="docs/showcase/original-frost.jpg" width="225" alt="Original frost effect"><br><b>Frost effect</b></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/showcase/original-peak.jpg" width="225" alt="Original late-game chain burst"><br><b>Chain burst</b></td>
    <td align="center"><img src="docs/showcase/original-wave26.jpg" width="225" alt="Original wave 26"><br><b>Wave 26</b></td>
    <td align="center">Original desktop build<br>and deterministic replay.<br>原版开发实机与实战回放。</td>
  </tr>
</table>
<sub>Actual original-build frames (cropped to the play area). These are promotional screenshots, not assets included in the downloadable Community Edition or the MIT source archive.</sub>
</div>

## 🎮 Gameplay / 玩法

| Merge & survive | Build your run | Collect & explore |
| :--- | :--- | :--- |
| Aim, drop cats and merge matching types to make bigger combinations. Manage increasing pressure. | Combine upgrades, active abilities, relics and events; experiment with distinct play styles. | Discover cats and effects in the night-market collection, try special modes and daily challenges. |

<div align="center">
<table>
  <tr>
    <td align="center"><img src="docs/showcase/title.jpg" width="260" alt="Actual title screen"><br><b>Night market</b><br>主菜单</td>
    <td align="center"><img src="docs/showcase/gameplay.jpg" width="260" alt="Actual game in progress"><br><b>Merge & survive</b><br>实机合成</td>
    <td align="center"><img src="docs/showcase/collection.jpg" width="260" alt="Actual collection interface"><br><b>Collection</b><br>夜市图鉴</td>
  </tr>
</table><br><a href="docs/showcase/ability-panel.jpg">See the live ability and upgrade panel / 实时战斗面板</a>
<sub>Actual screenshots from the public Community Edition.</sub>
</div>

## 🚀 Play in your browser

1. [Download the playable release](./Jimi-Aurora-playable.zip?raw=true).
2. Extract the ZIP.
3. Open **index.html** in a modern Chromium browser. No installation or server is required.

Drag and release to drop cats; long press unlocks different abilities while the run advances. Progress is stored locally. This is a browser development release, not a mobile-store release.

## ✦ What's inside

| 36 | 30 | 12 | 41 | 32 | 60 |
|:--:|:--:|:--:|:--:|:--:|:--:|
| Cores | Links | Bosses | Augments | Items | Relics |

Three playable pilots and a modular system for expansion. Counts reflect the validated Community Edition content, not every private prototype.

## 🧰 Open-source engineering

The community game and balance toolkit share a **90 Hz deterministic simulation**. Seeded branches reproduce input, checkpoint state and verification hashes; a causal ledger reconciles score, currency, XP and entity balance.

- Modular rules and content records enable independent balancing and iteration.
- The full player runs offline: no external HTTP requests were observed in the isolated browser check.
- Our development workflow achieves approximately **99% input-token cache hit rates**, reducing repeated input processing.

### Build locally

Requires Node.js 22+ (24 recommended), no package installation. Download and extract the [72-file audited source archive](./Jimi-Aurora-community-source.zip?raw=true).

    node tools/build.cjs
    node tools/validate.cjs
    node --test tests/*.test.cjs

Open dist/player/index.html.

### Analyze a deterministic run

    node lab/balance/cli.cjs branch --game lantern --seed 331 --pilot loom --mode aim --limit 1200 --out .scratch/branch.json
    node lab/balance/cli.cjs verify .scratch/branch.json
    node lab/balance/cli.cjs trace .scratch/branch.json --out .scratch/ledger.json

[Read the validation report](VALIDATION.md) for the tested content, seven synthetic tests, offline input and replay checks. These do not establish complete campaign balance or physical-device compatibility.

<details>
<summary>Source structure and integrity</summary>

- src/sim/: physics, entities, checkpoints and command interface.
- src/rules/: progression, abilities, characters, economy and world events.
- src/content/: declarative content and balance settings.
- src/render/, src/ui/, src/app/: visuals and interaction.
- tools/: build, validation and original generated media.
- lab/balance/: seeded branches and causal ledgers.
- tests/: synthetic regressions.

Source archive SHA-256: 277a143eb227cf904589a95275f05a9e40517683a0935efa2d35bf094c13e3c6.

</details>

## 🛰️ Another project by the maintainer: Lighthouse / 灯塔

[<img src="portfolio/lighthouse/images/2027-01-02-orbital-station.jpg" alt="Lighthouse orbital station, January 2027 in-engine whitebox" width="100%">](portfolio/lighthouse/README.md)

**Lighthouse** is an original 3D science-fiction space exploration and life-simulation project built on a custom C# / OpenGL engine. The January 2027 station whitebox introduces a new parametric solid-modeling approach for detailed, reusable architecture. Explore the [project showcase and development history](portfolio/lighthouse/README.md).

| Atmospheric combat | Airframe details | Cockpit |
|---|---|---|
| ![](portfolio/lighthouse/images/atmosphere-exterior.jpg) | ![](portfolio/lighthouse/images/airframe-blue.jpg) | ![](portfolio/lighthouse/images/cockpit-detail.jpg) |

[**Interactive development chronicle · 在线历史图鉴**](https://lighthouse-development-chronicle.wigglysheep256.chatgpt.site/) — Browse real in-engine screenshots, historical milestones, and before/after comparisons.

Lighthouse is a separate proprietary development project, not part of Jimi Aurora's MIT release. Screenshots include prototypes and ongoing work.

## License · 项目许可

Jimi Aurora Community Edition source: [MIT](LICENSE). All of its public game art and sound effects are original generated assets; no third-party meme images, recorded voices, private saves, signing material or historical Git objects are included in the distributable Community Edition. See [asset provenance](ASSET-PROVENANCE.md) and [third-party notices](THIRD-PARTY-NOTICES.md).

Made with iterative Codex-assisted development and author-led game design.
