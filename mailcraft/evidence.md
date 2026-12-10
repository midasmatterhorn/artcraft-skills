# MailCraft — evidence ledger (tag v0.17.0)

**AGENTS-IMPACT: the control/auth surface changed in five ways. (1) An agent can no longer turn
encryption off anywhere: `compose.encrypt` with any value other than `"value": true` is class
`never`, and the control channel refuses a `compose.encrypt` or `account.setEncryption` request that
would turn encryption off, before dispatch, with
"Encrypt is turned off only by you" (`crates/ui-egui/src/encryption.rs` `refused_from_outside`,
`crates/engine/src/agent.rs` `classify`); `compose.sign` turning signing off now asks the owner
(headless: refused). (2) What an Encrypted message opens to is never returned to an agent:
`mail.get`/`read_message` answer `encrypted`/`encryptedFormat` with the encrypted file's body and a
null `digitalSignature`, and `mail.decryptAgain` is `never`. (3) An agent's `screenshot` is refused
while an opened Encrypted message is on screen. (4) `mailcraft-cli mcp --file` now takes the
mailbox lock (`<mailbox>.lock`), so one mailbox file serves one client — several agents must share
one window through `--control` + `mcp --connect`. (5) The mailbox file format went 4 → 5: a mailbox
a v0.17.0 window has saved is refused by v0.16.0 and earlier (keep `<file>.before-<version>`).
Separately: OAuth identity tokens are now validated (`aud`/`iss`/`exp`) and a token not meant for
MailCraft is refused; `list_events` gained `calendars` and event `uid`s are framed as untrusted;
and Zimbra accounts exist but ship switched off (`MAILCRAFT_ZIMBRA=1`). The control-key file name,
0600 mode, per-start key, HMAC-SHA256 challenge, 1 MiB line cap and 30 s timeout are UNCHANGED
(`crates/control-key/` and `apps/mailcraft/src/control_server.rs` have no diff v0.16.0..v0.17.0).**

Audit basis: this checkout is tag **`v0.17.0`**, commit
**`f9c9743b404ebac056d6f3ee79d1efcdcffe3d32`** ("Merge pull request #2581 from
UCSLabs/release/v0.17.0", committed 2026-12-09, published 2026-12-09T16:46:23Z); inspection
**2026-12-10**. The previous pin **`v0.16.0`**
(`acc15a98e03ce38340814a9072c7c5dbc269e906`) was fetched into the same shallow checkout, so every
delta below is a real tree diff. MailCraft is **not installed** on this machine; the release CLI was
downloaded, checksum-verified and run to cross-check the counts (below). Nothing was built, launched
or written into the checkout.

## Round 2026-12-10 (refresh)

- Re-pinned v0.16.0 → **v0.17.0**: **927 files changed, +203 541 / −8 802** (`git diff --shortstat`),
  **1 614 commits** (`gh api …/compare/v0.16.0...v0.17.0`; the compare API caps its file list at
  300, so the file count comes from git).
- Re-measured: engine ids **399 → 432** (+33, none removed), window commands **110 → 115**,
  catalogue **258/319 → 267/323 in scope (82.7%)** of 340 rows, MCP tools **20 → 20** (same names),
  control method names **21 → 21**, CLI **14 / 18 → 14 / 18**, crates **31 → 33** (`print`,
  `zimbra`), mailbox form **4 → 5** (oldest read still 3), languages **18 → 19 `Lang` values /
  16 → 17 catalogues** (Turkish), search keywords **22**, shortcut-bearing commands **56 → 59**,
  fuzz targets **33 → 40**, tests **11 917 → 14 299**.
- Live cross-check with `mailcraft-cli 0.17.0` (release asset): `commands --json` = **432** ids with
  **291 safe / 83 owner / 58 never** and **59** shortcuts; `parity` = **267/323 (82.7%), 432
  commands**; a sample-mailbox round trip (`run --save` → `info` → `export` → `convert`) succeeded.
  The same probe on the v0.16.0 CLI asset gives **399** ids, **269/82/48**, **56** shortcuts.
- New engine ids: `account.setDefault`, `account.setEncryption`, `account.setSigning`,
  `compose.deliveryReceipt`, `compose.editQuote`, `compose.encrypt`, `compose.picture.replace`,
  `compose.removeForwardHeaders`, `compose.removeQuote`, `compose.removeRecipients`, `compose.sign`,
  `file.print`, `file.saveAsPdf`, `mail.decryptAgain`, `mail.details`, `mail.savePicture`,
  `rules.edit`, `search.favorite`, `search.unfavorite`, `sync.applyEwsDirectory`,
  `sync.applyImapFetch`, `sync.applyZimbra`, `sync.ewsDirectoryRequest`, `sync.imapFetchRequest`,
  `sync.zimbraFetchRequest`, `sync.zimbraRequest`, `view.collapseAllGroups`, `view.collapseGroup`,
  `view.columns`, `view.expandAllGroups`, `view.expandGroup`, `view.olderByMonth`, `view.todoList`
  (`comm -13` over the two id sets).
- New window ids: `ui.showFormattingMarks`, `ui.showBcc`, `ui.showCc`, `ui.keepPictures`,
  `ui.startView` (`comm -13`).
- Metric correction carried: the previous "59 shortcut specs" counted `.key(...)` call sites. The
  defensible figures are **56 commands with a shortcut at v0.16.0** and **59 at v0.17.0** (live
  `commands --json`); the three additions are `file.print` (Mod+P), `view.collapseGroup`
  (ArrowLeft) and `view.expandGroup` (ArrowRight).

## 1. Live probe readings

| When | Probe | Reading |
|---|---|---|
| START (2026-12-10, before the audit) | `/Applications/MailCraft.app` | absent |
| START | `command -v mailcraft-cli` | nothing (no CLI on `PATH`, none in `~/.local/bin`) |
| START | release asset `mailcraft-cli-0.17.0-macos-universal.zip` downloaded, SHA-256 checked | 34 102 732 bytes; `2fdfb3b9…58d0ab` matches the release digest; `mailcraft-cli --version` → **`mailcraft-cli 0.17.0`** |
| START | `mailcraft-cli commands --json` / `parity` | 432 ids (291 safe / 83 owner / 58 never, 59 shortcuts) / 267 of 323, 432 commands |
| END (2026-12-10T15:42Z, after writing the skill) | `mailcraft-cli --version` (same downloaded asset) | **`mailcraft-cli 0.17.0`** |
| END | `/Applications/MailCraft.app`, `command -v mailcraft-cli` | still absent — the Launcher did not install a macOS build mid-round |

Because no MailCraft bundle exists here, no `mailcraft --version` reading exists; the CLI is the
only executable evidence, and it is the release asset, not an install. The counts in the skill are
based on the tag and confirmed by that binary.

## 2. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 432 engine command ids (+33 at this tag, none removed) | `CommandSpec::new("…")` literal ids in `crates/`, `apps/` minus `test.*`, set diff against `v0.16.0`; live `commands --json` = 432; specs registered in `crates/engine/src/cmd/mod.rs` | implemented |
| 2 | 115 window command ids (`ui.*`), dispatchable by id like engine commands | `crates/ui-egui/src/lib.rs` `UI_COMMANDS` (115 entries); dispatch in `crates/ui-egui/src/control.rs`; `engine.commands` lists them too | implemented |
| 3 | Catalogue 340 rows, 17 out of scope, 267 of 323 in scope (82.7%) | `crates/engine/src/catalog.rs` `CATALOG` + `OUT_OF_SCOPE`; live `parity` agrees; `docs/parity-checklist.md` agrees | implemented metric |
| 4 | 20 MCP tools, same names; `list_events` gained `calendars`; encrypted messages answer `encrypted`/`encryptedFormat` and nothing inside | `crates/mcp/src/tools.rs` `tool(…)`; `crates/mcp/src/server.rs` `PROTOCOL_VERSION`, `MAX_LINE`; `crates/engine/src/cmd/mail.rs` `get`; `docs/mcp.md` | implemented |
| 5 | 21 control method names: 18 dispatch arms (one the `engine.execute`/`command` alias) + `auth`/`auth.challenge` | `crates/ui-egui/src/control.rs` `dispatch`; `apps/mailcraft/src/control_server.rs` (`auth`, `auth.challenge`); `docs/control-protocol.md` | implemented |
| 6 | Control auth unchanged: `<settings>/control-key.local-<port>`, mode 0600, per-start key, HMAC-SHA256 challenge `mailcraft-control-v1 ` + nonce, 1 MiB line, 30 s timeout | `crates/control-key/src/{lib,proof}.rs` and `apps/mailcraft/src/control_server.rs` (no diff v0.16.0..v0.17.0); `docs/control-protocol.md` | implemented |
| 7 | The channel refuses commands that would turn Encrypt off, and marks the window as driven for a few frames after every request | `crates/ui-egui/src/encryption.rs` `refused_from_outside`; `crates/ui-egui/src/control.rs` both `engine.execute`/`command` and the shorthand arm; `crates/ui-egui/src/decrypting.rs` `touch_control`/`control_recent` | implemented |
| 8 | 14 CLI subcommands, 18 long flags — unchanged; `sync`/`import`/`import-pst`/`run --save` take the mailbox lock | `apps/mailcraft-cli/src/main.rs` `USAGE`, `run()`; `crates/engine/src/mailbox_lock.rs`; live `--help` | implemented |
| 9 | S/MIME + OpenPGP signing and encryption at Send, keys from the system store/keychain/smartcard/gpg-agent, no RSA private-key op in-process, Bcc copies separate, encrypted drafts stay local | `crates/mime/src/{signing,encrypting}.rs`; `crates/{smime,openpgp}/src/{sign,encrypt}.rs`; `crates/assuan/`; `crates/engine/src/cmd/{signing,encrypting}.rs`; `docs/gaps.md` gap 16 | implemented (not exercised against a real server or smartcard) |
| 10 | Encrypted mail is opened in memory only and never given to an agent or to search/rules/print/notifications | `crates/engine/src/decrypt.rs`; `crates/ui-egui/src/{decrypting,reading/encrypted}.rs`; `crates/engine/src/cmd/mail.rs` `get`; `docs/gaps.md` gap 16; `docs/mcp.md` | implemented |
| 11 | Printing / Save as PDF for messages, calendar, contacts and tasks, PDF written in-process | `crates/print/src/{lib,pdf,layout}.rs`; `crates/engine/src/{print,print_views}.rs`; `file.print`, `file.saveAsPdf` (`crates/engine/src/cmd/file.rs`) | implemented (not exercised on a printer here; PDF path exercised in code/tests) |
| 12 | Mailbox form 5, oldest read 3, `<file>.before-<version>` kept on first rewrite; v0.16.0 refuses a file saved by v0.17.0 | `crates/engine/src/store_index.rs` (`VERSION = 5`, `OLDEST = 3`); `crates/engine/src/store_before.rs`; `docs/gaps.md` gap 8; release notes #2424 | implemented |
| 13 | Exchange server calendars (preview) and two-way contacts; mail push on Exchange 2010 SP1+; Automatic Replies on the server | `crates/ews/src/{events,directory,oof}.rs`; `crates/engine/src/cmd/{ews_mail,ews_directory}.rs`; `apps/mailcraft/src/ews_watch.rs`; `docs/exchange-servers.md` | implemented (tried on Grommunio only) |
| 14 | JMAP accounts in the desktop app, secret in memory only; JMAP calendars read-only | `apps/mailcraft/src/jmap_runner.rs`; `crates/jmap/src/mail/{calendars,event}.rs`; `docs/jmap.md` | implemented (not exercised against a live JMAP server here) |
| 15 | Zimbra account kind exists but ships switched off (`MAILCRAFT_ZIMBRA=1`) | `crates/zimbra/`; `crates/model/src/{mailbox,zimbra_server}.rs` (`needs_switch`); `crates/ui-egui/src/backstage.rs` | partial (switched off) |
| 16 | CalDAV/CardDAV code ships switched off (`MAILCRAFT_DAV=1`), read-only, host-only | `crates/engine/src/cmd/{dav_sync,dav_account}.rs`; `crates/net/src/dav.rs`; `docs/gaps.md` gap 5 | partial (switched off, unproven) |
| 17 | Message-list columns, To-Do List, saved searches, group collapse, Older by month | `crates/engine/src/columns.rs`; `crates/engine/src/cmd/{view,todo}.rs`; `docs/control-protocol.md` | implemented |
| 18 | Message Details: header lines, origin summary (return path, origin vs claimed origin, SPF/DKIM/DMARC, SCL) and route | `crates/engine/src/cmd/mail_source.rs`; `mail.details` (`crates/engine/src/cmd/mail.rs`) | implemented |
| 19 | Delivery-receipt request per account kind; MailCraft never answers a receipt | `crates/engine/src/cmd/compose.rs` `compose.deliveryReceipt`; docs release note #1415 | implemented |
| 20 | Edit original / Remove original in replies (one undo step, pictures within caps) | `crates/engine/src/cmd/quote_edit.rs` (`compose.editQuote`, `compose.removeQuote`); `docs/mcp.md` | implemented |
| 21 | Save Picture As writes a shown picture (PNG/JPEG/GIF/WebP ≤24 MB) | `crates/engine/src/cmd/save_picture.rs` (`mail.savePicture`); `docs/mcp.md` | implemented |
| 22 | Flat SVG drawings are shown, nothing loaded or run; complex SVG is a broken picture | `crates/ui-egui/src/reading/svg.rs`; `docs/gaps.md` gap 6 | implemented |
| 23 | IMAP "Mail to keep offline" window; headers + preview fetched whole when opened | `crates/net/src/imap_fetch.rs`; `sync.imapFetchRequest`/`applyImapFetch`; `docs/gaps.md` | implemented |
| 24 | OAuth identity tokens validated (`aud`, issuer, `exp`); Google account removal asks Google to revoke | `crates/net/src/oauth.rs` (`vouched`, `claims`); `crates/ui-egui/src/google_revoke.rs` | implemented |
| 25 | Agent gate: 6 classes; new ids classified; Encrypt-off is never; Sign-off asks `send`; print/PDF/savePicture paths only inside `--files` | `crates/engine/src/agent.rs` (`SAFE`, `SEND`, `DELETE`, `ACCOUNTS`, `MAILBOX`, `SETTINGS`, `NEVER`, `FILE_PARAMS`, `NEEDS_IDS`); live `agent` field | implemented |
| 26 | Android: `work.mailcraft.android`, first release published to Google Play and awaiting review; APK not attached | `apps/mailcraft-android/app/build.gradle.kts`; `README.md`; `docs/gaps.md` gap 19; release notes | partial (unreviewed store listing) |
| 27 | Turkish as a preview language (18 named languages + pseudo, 17 catalogues) | `crates/i18n/src/lib.rs` `Lang::ALL`; `crates/i18n/po/tr.po`; `ui.language` accepts `tr` | implemented |
| 28 | No printing through a printer on the engine path; macOS builds unsigned; no `.ost`/`.msg`/`.olm`; no POP; no CalDAV/CardDAV accounts | `docs/gaps.md` gaps 15, 18, 12, 5; `crates/model/src/mailbox.rs` `AccountKind` | not implemented (verified absent) |

## 3. Count methods and values (v0.16.0 → v0.17.0)

Set differences were computed by writing both id sets to files and running `comm -13` / `comm -23`,
so "added"/"removed" are set differences, not impressions. Live values come from the two release
CLI assets (`0.16.0` and `0.17.0`), each run against a scratch mailbox only for `--version`,
`commands --json` and `parity`.

| Surface | Method | v0.16.0 | v0.17.0 |
|---|---|---|---|
| Engine commands | `CommandSpec::new("…")` literal ids in `crates/` + `apps/`, minus `test.*`, deduplicated | **399** | **432** (+33, none removed; live CLI agrees) |
| Raw command sites | same grep, unfiltered | 405 unique / 406 sites (6 test ids) | 438 unique / 439 sites (6 test ids) |
| Window commands | `"ui.…"` ids inside `UI_COMMANDS`, `crates/ui-egui/src/lib.rs` | **110** | **115** (+5, none removed) |
| Catalogue rows / covered | `CATALOG` lines split on `|`; covered = id in the engine id set; `OUT_OF_SCOPE` | **336 rows / 258 covered**, 319 in scope (80.9%) | **340 / 267**, 323 in scope (82.7%) |
| MCP tools | `tool("…")` entries in `crates/mcp/src/tools.rs` | **20** | **20** — same names |
| Control method names | `match req.method` arms in `crates/ui-egui/src/control.rs` + `auth`/`auth.challenge` | **21** (18 arms, 19 dispatch names incl. alias + 2) | **21** — unchanged |
| CLI subcommands | top-level `match cmd` arms in `apps/mailcraft-cli/src/main.rs` | **14** | **14** — unchanged |
| CLI long flags | distinct `value("--…")`/`flag("--…")`, minus `--help`/`--version` | **18** | **18** — unchanged |
| Crates / apps | directories under `crates/` with a `Cargo.toml`, and under `apps/` | **31 / 4** | **33 / 4** (+`print`, +`zimbra`) |
| Mailbox file form | `VERSION`, `OLDEST` in `crates/engine/src/store_index.rs` | 4 / 3 | **5 / 3** |
| Interface languages | `Lang::ALL` length / `.po` catalogues (excluding `messages.pot`) | **18 values (17 named + pseudo) / 16** | **19 (18 named + pseudo) / 17** (+tr) |
| Search keywords | entries in `model::search::KEYWORDS` | 22 | **22** — unchanged |
| Commands with a shortcut | live `commands --json`, non-empty `shortcut` | **56** | **59** (+Mod+P print, ArrowLeft/Right group collapse) |
| Agent classes | live `commands --json`, `agent` field | 269 safe / 82 owner / 48 never | **291 / 83 / 58** |
| Fuzz targets | files in `fuzz/fuzz_targets/` | 33 | **40** (+`attext`, `autoconfig`, `jmap_event_stream`, `openpgp_decrypt`, `smime_decrypt`, `svg`, `zimbra`; +7) |
| Tests | `#[test]` attributes in `crates/`, `apps/`, `xtask/` | 11 917 | **14 299** |
| MCP protocol / line cap | `PROTOCOL_VERSION`, `MAX_LINE` in `crates/mcp/src/server.rs` | `2025-06-18` / 1 MiB | unchanged |

## 4. Release notes v0.16.0 → v0.17.0 (user-facing summary)

Read from the published release body for v0.17.0 (`gh api`, 171 lines); used for intent, not for
counts.

- **Signing and encryption**: sign (S/MIME or OpenPGP) and Encrypt outgoing mail at Send, with
  per-message Options › Sign / Encrypt and per-account "Always" / "Encrypt when every recipient has
  a key"; Encrypted mail received is opened in the reading pane; mail that cannot be signed or
  encrypted is held in the Outbox, never sent unsigned or in the clear; encrypted drafts stay on this
  computer and cannot be edited.
- **Printing**: print messages (Ctrl+P, up to 100), the calendar (month or day by day), contacts
  (cards) and tasks (a table), or Save as PDF; on Windows the PDF opens in the viewer.
- **Exchange server accounts**: calendars (preview, tried on Grommunio), contacts two-way, Automatic
  Replies read/changed on the server, new mail pushed where the server can say, faster downloads
  (100 at a time), batched deletes/moves.
- **JMAP in the desktop app**: mail, marks, moves, deletes, sending, two-way contacts where offered,
  read-only calendars; the secret is in memory only and asked at each start.
- **Message list and organisation**: configurable columns and sortable headings, a To-Do List of
  flagged mail, saved searches in Favorites, group collapse and Older by month and year, a default
  account for new mail, "When MailCraft starts, show" (Mail or last module).
- **Mail details**: SPF/DKIM/DMARC, sender IP, what the sender's software claimed vs what the server
  saw, and the route.
- **Composing**: Cc/Bcc lines on request, Edit original / Remove original, delivery-receipt request,
  formatting marks, Align Left/Center/Right, copy formatted text from a message, save a picture,
  SVG pictures shown flat, Ctrl+L/E/R alignment.
- **Rules**: Create Rule… from a message, Edit a rule (on this computer or its server).
- **Accounts and safety**: IMAP "Mail to keep offline", Microsoft 365 group calendars (read-only),
  a sign-in token not meant for MailCraft refused, sent mail no longer carries this mailbox's marks,
  downloaded pictures can stay in memory only, removing a Google account revokes its grant,
  mailbox files in an encrypted folder save reliably, mailbox format 5.
- **Android**: first build of `work.mailcraft.android`, published to Google Play and awaiting review.
- **Sturdiness**: IMAP servers that stall on many folders retry one folder at a time, Exchange mail
  downloads in batches, JSON depth hardening (RUSTSEC-2026-0650/-0649), faster `.pst` import,
  Cryptomator/encrypted-folder saves fixed, translation updates (Turkish preview).

## 5. Uncertain / not verified

- **No installed bundle.** No `mailcraft --version`, no GUI launch, no control-channel session. The
  only executable evidence is the release CLI (version, `commands --json`, `parity`, and a sample
  round trip through `run --save`, `info`, `export`, `convert`).
- **Signing/encryption, Exchange calendars/contacts, JMAP accounts and Zimbra mail** are verified as
  code paths with tests, not by exercising a real server, smartcard or GnuPG key here.
- **Printing** was not sent to a printer; the PDF writer was read (`crates/print`) and the command
  params checked, not exercised end to end.
- **Android** is documented from `apps/mailcraft-android` and the release notes; no Android toolchain
  or store listing was available here.
- **Windows-only behaviour** (drag a message out as `.eml`, PDF opens in the viewer) is documented
  from the release notes and code, not observed.
- **Readiness percentages** (~25% real work, ~55% local viewer) are the repository's own estimates.
- **Zimbra**: `sync.zimbraRequest`/`sync.applyZimbra`/`sync.zimbraFetchRequest` and the switch
  (`MAILCRAFT_ZIMBRA=1`) were read from `agent.rs`/`mailbox.rs`; the Zimbra code is not driven by the
  window while the switch is off, so its sync was not exercised.

## 6. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `ROADMAP.md`: "344 commands · 29 crates, 4 apps" | **432** engine commands (+115 window commands) · **33** crates · 4 apps |
| `ROADMAP.md`: "251 / 316 in scope (79.4%)" | **267 / 323 in scope (82.7%)** of 340 rows, 17 out of scope |
| `ROADMAP.md`: "8,413 `#[test]`s" | **14 299** `#[test]` attributes |
| `docs/architecture.md`: "30 crates" | **33** crates (`crates/` holds 33 with a `Cargo.toml`) |
| `docs/gaps.md` gap 17: "57 of 322 in-scope catalog features lack a command" | **56 of 323** lack one (267 have one) |
| `docs/gaps.md` gap 18: "Twenty-five releases … v0.16.0 the newest" | v0.17.0 is published (the 26th), 2026-12-09 |
| `docs/gaps.md` gap 14: "Eighteen languages, seventeen of them previews" | agrees with the code: 19 `Lang` values = 18 named + pseudo, 17 `.po` catalogues |
| `docs/parity-checklist.md`: 267/323, 432 commands | agrees with the code at this tag (unlike earlier rounds) |
| `docs/gaps.md` gap 8: "format 3, R6" | the working mailbox is **form 5** (`store_index.rs` `VERSION = 5`) |
| `README.md` platform badge (desktop + web) | the README's app table lists `mailcraft-android` as "first release in 0.17.0"; the badge still omits Android |

## 7. Verification commands (read-only)

Run from the pinned checkout; the CLI probes used the release assets in a scratch folder.

```sh
git rev-parse HEAD                                                     # f9c9743b404ebac056d6f3ee79d1efcdcffe3d32
git describe --tags                                                    # v0.17.0
git diff --shortstat v0.16.0..HEAD                                     # 927 files, +203541/−8802

# engine command ids, and the set difference against the old tag
git grep -h -o -E 'CommandSpec::new\([[:space:]]*"[^"]+"' HEAD -- crates apps \
  | sed -E 's/.*"([^"]+)"/\1/' | sort -u | grep -v '^test\.' > ids_new.txt   # 432
git grep -h -o -E 'CommandSpec::new\([[:space:]]*"[^"]+"' v0.16.0 -- crates apps \
  | sed -E 's/.*"([^"]+)"/\1/' | sort -u > ids_old.txt                       # 405 raw incl. 6 test ids
comm -13 ids_old.txt ids_new.txt                                        # the 33 added ids
comm -23 ids_old.txt ids_new.txt                                        # none

# live cross-check (release CLI, not an install)
mailcraft-cli --version                                                # mailcraft-cli 0.17.0
mailcraft-cli commands --json | python3 -c 'import json,sys; d=json.load(sys.stdin); print(len(d))'  # 432
mailcraft-cli parity --markdown | sed -n 5p                            # 267 of 323 … 432 commands

# window commands (allow dots in the id; count UI_COMMANDS entries)
python3 -c 'extract ("ui.…", …) entries between "pub const UI_COMMANDS" and "\n];" in crates/ui-egui/src/lib.rs'  # 115

# MCP tools, control methods, CLI surface
python3 -c 'count tool("…") entries in crates/mcp/src/tools.rs'         # 20
grep -nE '^\s+"[a-z][a-z.]*"(\s*\|\s*"[a-z.]+")?\s*=>' crates/ui-egui/src/control.rs   # 18 channel arms (plus key-name arms)
grep -nE 'method == "auth' apps/mailcraft/src/control_server.rs         # auth, auth.challenge
grep -nE '^\s{8}"[a-z][a-z-]*" =>' apps/mailcraft-cli/src/main.rs       # 14 subcommands
grep -oE '(value|flag)\("--[a-z-]+"\)' apps/mailcraft-cli/src/main.rs   # 18 flags

# catalogue, formats, sizes
python3 -c 'CATALOG lines split on "|" == 4 fields; ids vs the engine id set'  # 340 rows, 267 covered, 323 in scope
grep -n 'VERSION: u32\|OLDEST: u32' crates/engine/src/store_index.rs     # 5 / 3
ls -d crates/*/Cargo.toml | wc -l ; ls -d apps/*                         # 33 / 4
grep -n 'pub const ALL' crates/i18n/src/lib.rs ; ls crates/i18n/po | wc -l  # [Lang; 19] / 17 .po + messages.pot
grep -cE '^\s+"[a-z]+",' crates/model/src/search.rs                      # 22 keywords
ls fuzz/fuzz_targets | wc -l                                             # 40
grep -rhoE '#\[test\]' crates apps xtask | wc -l                         # 14299
git diff --stat v0.16.0..HEAD -- crates/control-key apps/mailcraft/src/control_server.rs   # empty: auth unchanged
grep -n 'PROTOCOL_VERSION\|MAX_LINE' crates/mcp/src/server.rs            # 2025-06-18, 1 MiB
grep -n 'refused_from_outside\|touch_control' crates/ui-egui/src/{control,encryption,decrypting}.rs
grep -n 'lock_path\|fn lock' crates/engine/src/mailbox_lock.rs           # <mailbox>.lock
```

## 8. What was re-measured vs carried forward

- **Re-measured at this tag, from code and the shipped CLI:** engine commands (432, with the exact
  thirty-three added), window commands (115, with the five added), catalogue rows and coverage
  (340 / 267 / 323), MCP tools (20, same names, `list_events` change), control methods (21,
  unchanged), CLI subcommands and flags (14 / 18, unchanged), crates and apps (33 / 4), mailbox form
  (5, oldest 3), languages (19 values / 17 catalogues), search keywords (22), shortcut-bearing
  commands (59, live), agent classes (live counts), fuzz targets (40), tests (14 299), MCP protocol
  and line cap, the format extension set, the new commands' params and classes, and the key/auth
  diffs (control-key and control_server unchanged; encryption refusal added in the UI layer).
- **Re-verified as unchanged:** the control-key scheme, challenge, limits and 0600 mode; the
  import/export matrix; `.pst` read-only import; the agent gate's classes and class names; HTML mail
  without a script engine; the picture fetcher's rules; signature *checking* (and the absence of
  macOS trust anchors); notes and journal without windows; no POP; no `.ost`/`.msg`/`.olm`.
- **Changed this round:** signing and encryption, reading encrypted mail in memory only, printing and
  PDF, Exchange calendars/contacts/push/Automatic Replies, JMAP desktop accounts and read-only JMAP
  calendars, MS365 group calendars, Zimbra (switched off), message-list columns, To-Do List, saved
  searches, group collapse/Older by month, Message Details, delivery receipts, Edit/Remove original,
  Save Picture As, SVG pictures, IMAP offline window, default account, start view, Cc/Bcc lines,
  formatting marks, keep-pictures-in-memory switch, OAuth token validation and Google revocation,
  and mailbox form 5.
- **Not carried forward:** the old CLI asset size (27.3 MB → 34 102 732 bytes) and the old "shortcut
  specs 59" metric (now 56 → 59 commands carrying a shortcut). The old doc-drift lines for
  `docs/parity-checklist.md` (396 vs 399) no longer apply: the generated checklist is correct here.

## 9. references/ preserved

`references/automation-surface.md` was kept and updated to this tag: 20 MCP tools with their exact
arguments (including `list_events.calendars`, the Encrypt refusal on `execute`, and the `--file`
lock), 14 CLI subcommands / 18 flags and the lock behaviour, 21 control method names with the exact
key path and challenge plus the encryption refusal and `touch_control`, the 115 `ui.*` commands
grouped by declared location, the 33 engine commands and 5 window commands added, the agent classes
and runtime rules, and the switched-off DAV and Zimbra surfaces. No reference file was dropped, and
no new one was added: no whole new automation surface appeared (signing, printing and JMAP arrived as
commands and tools, not as a new protocol).

The baseline `agents/openai.yaml` was updated in one line to name signing/encryption and printing;
its two fields keep the same shape. The baseline's `.mimosa/hook-state/` directory is a Mimosa
pre-commit artifact keyed to an old session id, not skill content, and was not carried into `out/`.

## CLI availability (measured 2026-12-10)

- Release asset: `mailcraft-cli-0.17.0-macos-universal.zip`, **34 102 732 bytes (32.5 MB)**, at
  `https://github.com/UCSLabs/mailcraft/releases/download/v0.17.0/`.
- SHA-256 (release digest and local `shasum -a 256` agree):
  `2fdfb3b9eb096032207a61a8a544185a6724b689fe79a5953069741a4958d0ab`.
- `SHA256SUMS.txt` is 2 283 bytes; the `.dmg` digest is
  `acef5a9cb83c8fe2da7f5444a8e94994a1626dc9d1b5f9773add375caf767bcd`.
- The zip unpacks to one top-level directory holding `mailcraft-cli` (the release workflow's macOS
  smoke job runs `ls "$dir"/*/mailcraft-cli`, `.github/workflows/package.yml`), which is why the
  install recipe uses `mailcraft-cli-*/mailcraft-cli`.
- Bundle: there is no `/Applications/MailCraft.app` on the authoring machine.
- Ran: `--version`, `commands --json`, `parity --markdown`, and a sample-mailbox round trip
  (`run --save`, `info`, `export`, `convert`) in a scratch folder outside the checkout. Nothing was
  installed onto `PATH` and nothing was written into the checkout.
