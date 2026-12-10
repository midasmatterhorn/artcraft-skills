# NoteCraft — changes

## 2026-12-10 — first skill (v2.2.0 round)

NoteCraft joins the ArtCraft skills suite as a **new community app**; there was no previous
skill, so this is a clean-room first audit at tag **v0.0.32**
(`18a88f4c1ab75c9b0d49872dbacb4b92e2902d56`, 2026-12-09).

* Upstream resolved from the launcher catalog (`repo = "AlienTechSoftware/notecraft"`,
  `kind = "community"`); GitHub's newest non-prerelease release at fetch time is v0.0.32.
  The catalog entry was metadata-only on 2026-12-10 (no `[apps.releases.stable]` block), and
  NoteCraft is not installed on this Mac — so the skill is **source-derived**, with live counts
  taken from the shipped release CLI, not from an installed bundle or GUI.
* Measured: **73 engine commands / 22 namespaces** (`notecraft-cli commands`), **10 headless MCP
  tools** of 12 defined (tools/list), **9 top-level CLI verbs**, **27 control-channel methods** (25
  documented plus code-only `ui.block` and `ui.caret`), 16 translated interface locales plus
  English and two pseudo-locales, 14 themes, 12 built-in tags.
* Reference set: `references/automation-surface.md` (CLI, MCP, control channel),
  `references/commands.md` (all 73 ids with required parameters), and
  `references/folder-format.md` (the on-disk page/notebook contract).
* Release notes summary in `evidence.md`: v0.0.27 → v0.0.32 added custom ribbon groups and
  spoken-word search, OneNote handwriting/ink import, cloud-folder notebooks, the Joplin `.jex`
  importer, macOS traffic-light placement, and filled-in interface translations.
* Drift recorded, not copied: the README status block still says 0.0.9/Windows-only/292 tests and
  `docs/gaps.md` still says macOS and Linux are unbuilt, while v0.0.32 ships macOS DMG and CLI
  assets and `docs/feature-parity.md` says macOS builds are verified in CI.
