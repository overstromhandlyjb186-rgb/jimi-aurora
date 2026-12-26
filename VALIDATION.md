# Community edition validation

Local candidate checks, 2026-12-26 (Windows, Node.js 24, Chromium-based Edge):

- Content validation succeeded: 36 cores, 30 links, 12 bosses, 41 augments, 32 items, 60 relics and three pilots.
- Seven synthetic Node tests passed (0 failures).
- Player build: three files, 938,781 bytes combined. SHA-256 of game.js: `06108aa0adb1fa7eef852ab33a6a8a67f81e21ff4b91237c28dfdf64010edd6b`.
- Lantern challenge, seed 331, pilot loom, 1,200 ticks: independent replay reproduced all three saved checks. Score 4,903; causal ledger 795 movements; 14 reconciliation audits; maximum residual 1.64e-13. This bounded check is not a full campaign.
- Isolated offline Edge (1280×720): 13 portraits and 64 stickers loaded, 27 audio effect buffers decoded, actual mouse drop accepted, checkpoint written to the edition-specific storage key, zero page errors and zero external HTTP requests.
- No real-device or long-duration user acceptance is claimed for this community edition.

The source-only publication excludes the test output folder, generated distribution directory and temporary files.
