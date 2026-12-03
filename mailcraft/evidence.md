# MailCraft — evidence ledger (tag v0.16.0)

Audit basis: this checkout is tag **`v0.16.0`**, commit **`acc15a98e03ce38340814a9072c7c5dbc269e906`**
("Merge pull request #2134 from UCSLabs/release/0.16.0", 2026-11-29); inspection **2026-12-03**. The
previous pin **`v0.15.0`** (`448ad7a7026d97b9dd8538bce55ff6232f9ae94c`) is in the same checkout, so
every delta below is a real tree diff. MailCraft is still not installed on this machine — every
count is static, from source; nothing was built, launched or written into the checkout.

## Round 2026-12-03 (refresh)

- Re-pinned v0.15.0 -> **v0.16.0**: 948 files changed, +291 038 / −7 060 (`git diff --stat`).
- Re-measured with the established methods: engine ids **390 -> 399** (`CommandSpec::new` literal
  ids in `crates/engine/src/cmd/**`; +9, none removed), window commands **99 -> 110**
  (`UI_COMMANDS` rows in `crates/ui-egui/src/lib.rs`; +11), MCP tools **20** (same 20 names),
  control method names **21** (unchanged; 18 dispatch arms incl. the `engine.execute`/`command`
  alias, + `auth`/`auth.challenge`), CLI **14 subcommands / 18 long flags** (unchanged), catalogue
  **256/318 -> 258/319 in scope** of 336 rows, crates **29 -> 31** (+`spell`, +`oab`), mailbox form
  **4** (unchanged), languages **12 named + pseudo -> 17 named + pseudo** (18 `Lang` values; 16
  `.po` catalogues + template), search keywords **22** (unchanged), shortcut specs **58 -> 59**
  (F7), fuzz targets **30 -> 33**, tests **10 738 -> 11 917**.
- New engine ids: `view.allAccounts`, `view.peopleFolder`, `people.moveToFolder`,
  `sync.contactChanges`, `sync.applyContactChanges`, `review.spelling`, `compose.replaceSubject`,
  `account.archive.show`, `account.archive.hide` (`comm -13` over the two id sets).
- New window ids: `ui.signatureFile`, `ui.chooseSignatureFile`, `ui.spelling`, `ui.dictionary.add`,
  `ui.dictionary.remove`, `ui.dictionary.list`, `ui.dictionary.ignore`, `ui.downloadPicturesFromContacts`,
  `ui.openDraftAttachment`, `ui.replaceStoredMailbox`, `ui.downloadStoredMailbox` (`comm -13`).
- Corrections to the previous skill's v0.15.0 column, re-measured at that tag: crates 29 (not 28),
  languages 12 named + pseudo / 11 catalogues (not 8 / 7), shortcut specs 58 (not 57), fuzz targets
  30 (not 27), tests 10 738 (not 8 296), control method names 21 (the table printed 20 while the
  same skill's delta said 21 — it counted 17 dispatch arms where the code has 18).

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 399 engine command ids (+9 at this tag, none removed) | `grep -rhoE 'CommandSpec::new\(\s*"[^"]+"' crates/ apps/` minus `test.*`; set diff against `v0.15.0`; specs registered in `crates/engine/src/cmd/mod.rs` `registry()` | implemented |
| 2 | 110 window command ids (`ui.*`), dispatchable by id like engine commands | `crates/ui-egui/src/lib.rs` `UI_COMMANDS`; dispatch in `crates/ui-egui/src/control.rs` | implemented |
| 3 | Feature catalogue 336 rows, 17 out of scope, 258 of 319 in scope (80.9%) | `crates/engine/src/catalog.rs` `CATALOG` (pipe rows) + `OUT_OF_SCOPE`; ids compared with the engine id set; matches `docs/parity-checklist.md` ratios (but not its "396 commands") | implemented metric |
| 4 | 20 MCP tools, same names; `list_messages` now answers `unsearched`, rows may carry `snippetUnread`; protocol `2025-06-18`, 1 MiB cap | `crates/mcp/src/tools.rs` `tool(...)`; `crates/mcp/src/server.rs` `PROTOCOL_VERSION`, `MAX_LINE`; `docs/mcp.md` | implemented |
| 5 | 21 control method names: 18 dispatch arms (one the `engine.execute`/`command` alias) + `auth`/`auth.challenge` | `crates/ui-egui/src/control.rs` `dispatch`; `apps/mailcraft/src/control_server.rs` (`auth`, `auth.challenge`); `docs/control-protocol.md` | implemented |
| 6 | Control channel auth unchanged: `<settings>/control-key.local-<port>`, mode 0600, per-start key, HMAC-SHA256 challenge `mailcraft-control-v1 ` + nonce, 1 MiB line, 30 s unauthorised timeout | `crates/control-key/src/{lib,proof}.rs` (no diff v0.15.0..v0.16.0); `apps/mailcraft/src/control_server.rs` (no diff); `docs/control-protocol.md` | implemented |
| 7 | 14 CLI subcommands, 18 long flags — unchanged; `--folder` accepts folder kinds; `list --query` gained a search budget and an `unsearched` warning; `sync` pushes/pulls Microsoft contacts | `apps/mailcraft-cli/src/main.rs` `USAGE`, `run()`, `value/flag`, `CLI_SEARCH_TIME`, `sync_contacts`; `apps/mailcraft-cli/src/folder_kinds_tests.rs` | implemented |
| 8 | All Accounts: `view.allAccounts` lists every account's folder of a kind (inbox/drafts/sent/deleted/archive); needs 2+ accounts; shared mailboxes included; actions act in each message's account | `crates/engine/src/cmd/view.rs` `view.allAccounts` spec + `two_mailboxes`; `crates/engine/src/unified_tests.rs`; `docs/mcp.md` "All Accounts" | implemented |
| 9 | Contacts folders + two-way contacts (Graph and JMAP): `people.moveToFolder`, `view.peopleFolder`, `sync.contactChanges`, `sync.applyContactChanges`, `sync.applyContacts`; field-by-field merge | `crates/model/src/contact_sync.rs`; `crates/engine/src/cmd/{contacts_move,contacts_remote}.rs`; `crates/net/src/graph/contacts.rs` (`read_contacts`, `push_contacts`); `crates/jmap/src/mail/contacts.rs` | implemented (not exercised against a real server) |
| 10 | Offline spelling: clean-room Hunspell reader + bundled SCOWL `en_US`; `review.spelling` (F7, class `safe`), `ui.spelling`, `ui.dictionary.*` (settings/never); OS dictionary used where present, built-in everywhere incl. wasm | `crates/spell/src/lib.rs`; `crates/engine/src/cmd/writing_tools.rs`; `crates/ui-egui/src/{spelling,spelling_dialog}.rs`; `docs/mcp.md` "Spelling"; `ATTRIBUTION.md` | implemented |
| 11 | Exchange Online Archive and Offline Address Book: `account.archive.show`/`hide`, archive read from the server and never saved; OAB reader [MS-OXOAB]/[MS-PATCH] used by `ews` | `crates/engine/src/cmd/ews_mail.rs`; `crates/engine/src/store.rs` `for_disk`; `crates/oab/src/lib.rs`; `crates/ews/src/oab.rs`; `docs/file-format-parity.md` | implemented (not exercised) |
| 12 | Classic Light theme, 12/24-hour clock, Undo Send up to 120 s | `ui.theme` `classicLight` (`crates/ui-egui/src/lib.rs`, `crates/ui-egui/src/mail_view/`); `file.options` `clock` (`crates/engine/src/cmd/file.rs`); `sync.waitBeforeSending` 0/5/10/15/20/30/60/120 and `compose.undoSend` (`crates/engine/src/cmd/send_later.rs`) | implemented |
| 13 | Shown-text rule: search, rules, the message list and agents read what the reading pane shows; `bodyWithheld`/`hiddenText` say what was left out | `crates/html/src/shown.rs`; `crates/model/src/shown.rs` `Message::shown_text`; `crates/engine/src/cmd/mail.rs` `unsearched`; `crates/mcp/src/shown_text_tests.rs`; `crates/ui-egui/src/mail_view/server_rows.rs` | implemented |
| 14 | Browser stored-mailbox guards: replace/download only by the owner's click, refused while unreadable or another tab holds it, Web Locks check before saving | `ui.replaceStoredMailbox`, `ui.downloadStoredMailbox` (`crates/ui-egui/src/lib.rs`); `apps/mailcraft-web/src/keep.rs`; `docs/control-protocol.md` | implemented (not exercised in a browser here) |
| 15 | Rules can test words in the message header (`Condition::HeaderContains`); a mailbox holding such a rule is refused by v0.15.0 and earlier | `crates/model/src/rule.rs`; `crates/engine/src/cmd/rules.rs` (`headerContains`); `docs/file-format-parity.md`; `crates/engine/src/store_headers_tests.rs` | implemented |
| 16 | Signature files: `.txt`/`.text`, `.html`/`.htm`, PNG/JPEG/GIF; limits 10 000 chars / 64 KB / 256 KB; desktop-only, owner-only, fallback to saved contents | `docs/signature-files.md`; `ui.signatureFile`, `ui.chooseSignatureFile` (`crates/ui-egui/src/lib.rs`); agent class `never` (`crates/engine/src/agent.rs`) | implemented (desktop) |
| 17 | Mailbox still form 4 (`VERSION = 4`, `OLDEST = 3`); forms 1–3 read, rewritten with `<file>.before-<version>`; `<file>.dav/` is a CalDAV cache only | `crates/engine/src/store_index.rs`; `crates/engine/src/store_before.rs`; `crates/engine/src/dav_raw.rs`; `crates/engine/src/store.rs` `dav_dir` | implemented |
| 18 | Import `.eml`, `.mbox`, `.ics`, `.vcf`, folder trees and `.pst`; export `.mailcraft`, `.mbox`, `.eml`, `.ics`, `.vcf`; no `.ost`/`.msg`/`.olm`/`.pst` write | `crates/engine/src/io.rs` `Format::from_extension`; `crates/engine/src/cmd/file.rs`; `apps/mailcraft-cli/src/main.rs`; `docs/gaps.md` gap 12 | implemented |
| 19 | S/MIME and OpenPGP signatures are checked, not made; nothing signs/encrypts/decrypts; no trust anchors read on macOS | `crates/{smime,openpgp}/src/`; `crates/net/src/anchors_nss.rs`; `crates/engine/src/digital_signature.rs`; `crates/engine/src/cmd/keys.rs`; `docs/gaps.md` gap 16 | implemented (verification only) |
| 20 | Agent gate: `safe`/`owner`/`never` classes; new ids classified — `review.spelling` safe, `view.allAccounts` safe, `people.moveToFolder` delete, `account.archive.*` accounts, `sync.contact*` never, `ui.signatureFile`/`ui.chooseSignatureFile`/`ui.openDraftAttachment`/`ui.replaceStoredMailbox`/`ui.downloadStoredMailbox` never, `ui.dictionary.add/remove/list` settings, `ui.dictionary.ignore` safe | `crates/engine/src/agent.rs` (`SAFE`, `SEND`, `DELETE`, `ACCOUNTS`, `SETTINGS`, `NEVER`); `crates/engine/src/agent/bind.rs`; `docs/mcp.md` | implemented |
| 21 | CalDAV/CardDAV code ships switched off (`MAILCRAFT_DAV=1`), calendars/contacts read down only, host-only commands, no window surface | `crates/engine/src/cmd/{dav_sync,dav_account}.rs`; `crates/net/src/dav.rs`; `crates/model/src/dav_server.rs`; `PRIVACY.md`; `docs/gaps.md` gap 5 | partial (switched off, unproven) |
| 22 | Android app and UniFFI core exist in-tree (full-screen reading, swipes, notification buttons, theme) but are not a release | `apps/mailcraft-android/`; `crates/mobile/src/lib.rs`; `Cargo.toml` `exclude`; `README.md` "Installing"; `docs/gaps.md` gap 19 | partial (in-tree, unreleased) |
| 23 | No printing anywhere | `docs/gaps.md` gap 15; `file.print` has no command id in the 399 | not implemented (verified absent) |
| 24 | No `.ost`, `.msg` or `.olm`; no POP; JMAP browser-only; no CalDAV/CardDAV accounts | `docs/gaps.md` gaps 12, 5; `crates/model/src/mailbox.rs` `AccountKind`; `docs/file-format-parity.md` | not implemented (verified absent) |

## 2. Count methods and values (v0.15.0 → v0.16.0)

Set differences were computed by writing both id sets to files and running `comm -13` / `comm -23`,
so "added"/"removed" are set differences, not impressions.

| Surface | Method | v0.15.0 | v0.16.0 |
|---|---|---|---|
| Engine commands | `CommandSpec::new("…")` literal ids in `crates/` + `apps/`, minus `test.*` fixtures, deduplicated | **390** | **399** (+ the 9 ids listed above; none removed) |
| Raw command sites | same grep, unfiltered | 396 unique / 397 sites | 405 unique / 406 sites (7 `test.*` sites, 6 ids) |
| Window commands | `"ui.…"` ids inside `UI_COMMANDS`, `crates/ui-egui/src/lib.rs` (allow dots in the id) | **99** | **110** (+11, listed above; none removed) |
| Catalogue rows / covered | pipe-separated `CATALOG` rows; covered = id in the engine id set | **335 rows / 256 covered**, 318 in scope (80.5%) | **336 / 258**, 319 in scope (80.9%) |
| MCP tools | `tool("…")` entries in `crates/mcp/src/tools.rs` | **20** | **20** — same names |
| Control method names | `match req.method` arms in `crates/ui-egui/src/control.rs` + `auth`/`auth.challenge` | **21** (18 arms, 19 dispatch names incl. alias + 2) | **21** — unchanged |
| CLI subcommands | top-level `match cmd` arms in `apps/mailcraft-cli/src/main.rs` | **14** | **14** — unchanged |
| CLI long flags | distinct `value("--…")`/`flag("--…")`, minus `--help`/`--version` | **18** | **18** — unchanged |
| Crates / apps | directories under `crates/` with a `Cargo.toml`, and under `apps/` | **29 / 4** | **31 / 4** (+`spell`, +`oab`; docs' "30 crates" line is stale — its own table lists 31) |
| Mailbox file form | `VERSION`, `OLDEST` in `crates/engine/src/store_index.rs` | 4 / 3 | **4 / 3** — unchanged |
| Interface languages | `Lang::ALL` length / `.po` catalogues (excluding `messages.pot`) | **13 values (12 named + pseudo) / 11** | **18 (17 named + pseudo) / 16** (+ja, he, sl, pt_BR, pt_PT) |
| Search keywords | entries in `model::search::KEYWORDS` | 22 | **22** — unchanged |
| Shortcut specs | `.key("…")` in `crates/engine/src/cmd/` | 58 | **59** (+`F7` on `review.spelling`) |
| Fuzz targets | files in `fuzz/fuzz_targets/` | 30 | **33** (+`dav_apply`, +`oab`, +`spell`) |
| Tests | `#[test]` attributes in `crates/`, `apps/`, `xtask/` | 10 738 | **11 917** |
| MCP protocol / line cap | `PROTOCOL_VERSION`, `MAX_LINE` in `crates/mcp/src/server.rs` | `2025-06-18` / 1 MiB | unchanged |

## 3. Uncertain / not verified

- **No installed build.** No `--version`, no `mailcraft-cli commands --json`, no `parity` run, no
  conversion, no GUI launch. `apps/mailcraft/src/main.rs` prints
  `mailcraft {CARGO_PKG_VERSION} ({build sha})` and `apps/mailcraft-cli/src/main.rs` prints
  `mailcraft-cli {CARGO_PKG_VERSION}`, with `Cargo.toml` at `0.16.0`; neither was executed.
- **No live CLI counts** were supplied for this round (the context lists no bundled CLI probe), so
  every number in §2 is a static measurement of the tagged source.
- **Contacts sync, Online Archive, OAB, spelling UI, Classic Light and the browser-storage guards**
  are verified as code paths with tests, not by exercising a real server, a window or a browser.
- **CalDAV/CardDAV** is read-only and behind `MAILCRAFT_DAV=1`; no server was contacted.
- **The Android app** is in-tree Gradle/UniFFI code; no Android toolchain here, no artifact
  published, so its new reading features are documented from code and release notes only.
- **Registry count divergence**: the code's literal-id extraction answers 399, while the generated
  `docs/parity-checklist.md` prints 396. The catalogue ratios on the same line (258/319) match the
  code, so the registry number is treated as stale; the 399 measurement uses the same method that
  matched the doc at v0.15.0 (390).
- **Readiness percentages** (~25% real work, ~55% local viewer) are the repository's own estimates.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `ROADMAP.md`: "344 commands · 29 crates, 4 apps" | **399** engine commands (+110 window commands) · **31** crates · 4 apps |
| `ROADMAP.md`: "251 / 316 in scope (79.4%)" | **258 / 319 in scope (80.9%)** of 336 rows, 17 out of scope |
| `ROADMAP.md`: "8,413 `#[test]`s" | **11 917** `#[test]` attributes |
| `docs/parity-checklist.md`: "The registry holds 396 commands" | **399** literal engine ids |
| `docs/gaps.md` gap 17: "68 of 315 in-scope catalog features lack a command" | **61 of 319** lack one (258 have one) |
| `docs/gaps.md` gap 8: "format 3" | mailbox **form 4** (`store_index.rs` `VERSION = 4`) |
| `docs/gaps.md` gap 17: Snooze listed among missing features | `mail.snooze`/`mail.unsnooze`/`mail.returnDue` exist; only the window's button is deferred |
| `docs/architecture.md`: "30 crates" | its own layer table lists **31**, and `crates/` holds 31 crates |
| `docs/file-format-parity.md`, Microsoft Graph row: "contacts down, read-only" | contacts are now **two-way** (`sync.contactChanges`, `crates/net/src/graph/contacts.rs` `push_contacts`) |
| `docs/gaps.md` gap 5: "no CalDAV or CardDAV" | true for users: the DAV code is switched off and read-only (`MAILCRAFT_DAV=1`) |
| `README.md` "Installing" (desktop + web only) | agrees: the Android project is not a shipped platform |

## 5. Verification commands (read-only)

Run from the pinned checkout.

```sh
git rev-parse HEAD                                                     # acc15a98e03ce38340814a9072c7c5dbc269e906
git describe --tags                                                    # v0.16.0
git diff --stat v0.15.0..HEAD | tail -1                                # 948 files, +291038/−7060
git status --porcelain                                                 # empty: the checkout was never written

# engine command ids, and the set difference against the old tag
git grep -h -o -E 'CommandSpec::new\([[:space:]]*"[^"]+"' HEAD -- crates apps \
  | sed -E 's/.*"([^"]+)"/\1/' | sort -u | grep -v '^test\.' > ids_new.txt   # 399
git grep -h -o -E 'CommandSpec::new\([[:space:]]*"[^"]+"' v0.15.0 -- crates apps \
  | sed -E 's/.*"([^"]+)"/\1/' | sort -u > ids_old.txt                       # 396 raw incl. 6 test ids
comm -13 ids_old.txt ids_new.txt                                        # the 9 added ids
comm -23 ids_old.txt ids_new.txt                                        # none

# window commands (allow dots in the id; count rows of UI_COMMANDS)
python3 -c 'extract the "ui.…" ids between "pub const UI_COMMANDS" and "\n];" in crates/ui-egui/src/lib.rs'  # 110

# MCP tools, control methods, CLI surface
python3 -c 'count tool("…") entries in crates/mcp/src/tools.rs'         # 20
grep -nE '^\s+"[a-z][a-z.]*"(\s*\|\s*"[a-z.]+")?\s*=>' crates/ui-egui/src/control.rs   # 18 arms
grep -nE 'method == "auth' apps/mailcraft/src/control_server.rs         # auth, auth.challenge
grep -nE '^\s+"[a-z][a-z-]*" =>' apps/mailcraft-cli/src/main.rs         # 14 subcommands
grep -oE '(value|flag)\("--[a-z-]+"\)' apps/mailcraft-cli/src/main.rs   # 18 flags

# catalogue, formats, sizes
python3 -c 'CATALOG rows split on "|" == 4 fields; ids vs the engine id set'  # 336 rows, 258 covered, 319 in scope
grep -n 'VERSION: u32\|OLDEST: u32' crates/engine/src/store_index.rs     # 4 / 3
ls -d crates/*/Cargo.toml | wc -l ; ls -d apps/*                         # 31 / 4
grep -n 'pub const ALL' crates/i18n/src/lib.rs ; ls crates/i18n/po       # [Lang; 18] / 16 .po + messages.pot
grep -cE '^\s+"[a-z]+",' crates/model/src/search.rs                      # 22 keywords
grep -rhoE '\.key\(' crates/engine/src/cmd/ | wc -l                      # 59
ls fuzz/fuzz_targets | wc -l                                             # 33
grep -rhoE '#\[test\]' crates apps xtask | wc -l                         # 11917
grep -n 'control-key' crates/control-key/src/lib.rs                      # control-key.local-<port>
grep -n 'PROTOCOL_VERSION\|MAX_LINE' crates/mcp/src/server.rs            # 2025-06-18, 1 MiB
```

## 6. What was re-measured vs carried forward

- **Re-measured at this tag, from code:** engine commands (399, with the exact nine added), window
  commands (110, with the exact eleven added), catalogue rows and coverage (336 / 258 / 319), MCP
  tools (20, same names, new `unsearched`/`snippetUnread` outputs), control methods (21, unchanged,
  correcting the old table's 20), CLI subcommands and flags (14 / 18, unchanged, plus the search
  budget and contacts sync), crates and apps (31 / 4), mailbox form (4) and the `.dav` cache,
  languages (18 values / 16 catalogues), search keywords (22), shortcut specs (59), composing and
  window limits (13 / 12), fuzz targets (33), tests (11 917), MCP protocol and line cap, and the
  format extension set.
- **Re-verified as unchanged:** the control-key scheme, challenge and limits; the import/export
  matrix; `.pst` read-only import; the agent gate and its classes; HTML mail without a script
  engine; the picture fetcher's rules; signature *checking* only; notes and journal without
  windows; the browser build's reach; no printing; no `.ost`/`.msg`/`.olm`; no POP.
- **Changed this round:** All Accounts, contacts folders and two-way contacts, offline spelling,
  Online Archive and OAB, Classic Light/clock/Undo Send, signature files, draft-attachment opening,
  browser stored-mailbox guards, header-word rules and the shown-text decision.
- **Not carried forward:** the old v0.15.0 column of crates, languages, shortcuts, fuzz targets,
  tests and control methods (see §Round); the claim that the tree diff was 1 266 files (that was
  v0.13.0→v0.15.0); the old CLI asset (0.13.0) in *Getting the CLI*.

## 7. references/ preserved

`references/automation-surface.md` was kept and updated to this tag: 20 MCP tools with their exact
arguments, 14 CLI subcommands / 18 flags and the new `list`/`sync` behaviour, 21 control method
names with the exact key path and challenge, the 110 `ui.*` commands grouped by their declared
location, the nine engine commands added at this tag, and the switched-off DAV surface. No
reference file was dropped, and no new one was added: no whole new automation surface appeared.

## CLI availability (measured 2026-12-03)

- Release asset: `mailcraft-cli-0.16.0-macos-universal.zip`, **28 579 733 bytes (27.3 MB)**, at
  `https://github.com/UCSLabs/mailcraft/releases/download/v0.16.0/`.
- `SHA256SUMS.txt` (2 283 bytes):
  `a9f3f906b3696cd0d17b60b049e9cdf6df56a37c619ebdf00b8d59b9598fb6cd  mailcraft-cli-0.16.0-macos-universal.zip`
  (the `.dmg` line in the same file is `2aefe8440d8b3400969a9b58fbf5156dab99dd69d0e301e804c08d4312d4650c`).
- The zip unpacks to one top-level directory holding `mailcraft-cli`: the release workflow's macOS
  smoke job runs `ls "$dir"/*/mailcraft-cli` (`.github/workflows/package.yml`), which is why the
  install recipe uses `mailcraft-cli-*/mailcraft-cli`.
- Bundle: there is no `/Applications/MailCraft.app` on the authoring machine — MailCraft is not
  installed at all — so no bundle path or binary is claimed here.
- Ran: nothing for MailCraft. Only the release metadata and `SHA256SUMS.txt` were read; no CLI was
  downloaded, installed or executed.
