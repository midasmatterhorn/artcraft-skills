# 2026-12-10 — v0.16.0 -> v0.17.0

Re-pinned: v0.16.0 (`acc15a98e03ce38340814a9072c7c5dbc269e906`) → **v0.17.0**
(`f9c9743b404ebac056d6f3ee79d1efcdcffe3d32`, "Merge pull request #2581 from
UCSLabs/release/v0.17.0", committed 2026-12-09, published 2026-12-09T16:46:23Z). The upstream slug
is **UCSLabs/mailcraft** (the old `UCS-Care-Group` name survives only in some README links).
1614 commits, **927 files changed, +203 541 / −8 802**, read from the tree diff (both tags are in
the checkout). MailCraft is still not installed here — no bundle — but the **release CLI was
downloaded, checksum-verified and run** (`mailcraft-cli 0.17.0`), so the counts below are
source-derived and cross-checked live.

## Counts that moved

- **Engine commands: 399 → 432** (+33, none removed): `account.setDefault`,
  `account.setEncryption`, `account.setSigning`, `compose.deliveryReceipt`, `compose.editQuote`,
  `compose.encrypt`, `compose.picture.replace`, `compose.removeForwardHeaders`, `compose.removeQuote`,
  `compose.removeRecipients`, `compose.sign`, `file.print`, `file.saveAsPdf`, `mail.decryptAgain`,
  `mail.details`, `mail.savePicture`, `rules.edit`, `search.favorite`, `search.unfavorite`,
  `sync.{ewsDirectoryRequest,applyEwsDirectory,imapFetchRequest,applyImapFetch,zimbraRequest,applyZimbra,zimbraFetchRequest}`,
  `view.{collapseAllGroups,collapseGroup,columns,expandAllGroups,expandGroup,olderByMonth,todoList}`
  (`crates/engine/src/cmd/`). Live `mailcraft-cli commands --json` answers the same 432.
- **Window commands: 110 → 115** (+5, none removed): `ui.showFormattingMarks` (Format Text ›
  Paragraph), `ui.showBcc`, `ui.showCc` (Message), `ui.keepPictures`, `ui.startView` (File › Options)
  (`UI_COMMANDS`, `crates/ui-egui/src/lib.rs`).
- **Feature catalogue: 258/319 → 267/323 in scope (80.9% → 82.7%)**; rows 336 → 340, 17 out of scope
  (`crates/engine/src/catalog.rs`). The generated `docs/parity-checklist.md` now agrees with the
  code (it said 396 commands when the code held 399 last round).
- **MCP tools: 20 → 20** — same names; `list_events` gained `calendars`, and an event now reports
  its calendar, `uid` (framed as untrusted), private/cancelled marks and the owner's answer;
  `read_message`/`mail.get` answer `encrypted`/`encryptedFormat` for an Encrypted message and
  nothing of what it opens to (`crates/mcp/src/tools.rs`, `docs/mcp.md`). Protocol `2025-06-18`,
  1 MiB line cap unchanged.
- **Control-channel method names: 21 → 21** — unchanged: 18 dispatch arms (one is
  `"engine.execute" | "command"`) plus `auth` and `auth.challenge`. `crates/control-key/` and
  `apps/mailcraft/src/control_server.rs` have **no diff**. New behaviour: `engine.execute` and the
  shorthand arm refuse any command that would turn Encrypt off (`refused_from_outside`), and every
  request marks the window as driven for a few frames (`touch_control`).
- **CLI: 14 subcommands / 18 long flags → unchanged.** Behaviour: `sync`/`import`/`import-pst`/`run
  --save` take the mailbox lock; `mcp --file` takes it too (one client per mailbox file); a sample
  round trip still works (`run --save` → `info` → `export` → `convert`).
- **Crates/apps: 31/4 → 33/4** — `crates/print` (PDF layout and writing) and `crates/zimbra`
  (Zimbra's SOAP/JSON web service, switched off behind `MAILCRAFT_ZIMBRA=1`). `docs/architecture.md`
  still says "30 crates".
- **Mailbox form: 4 → 5** — `VERSION = 5`, `OLDEST = 3`; a form 3/4 file is rewritten as form 5 on
  the first changed save with `<file>.before-<version>` beside it; **v0.16.0 and earlier refuse a
  file saved by this version** (`crates/engine/src/{store_index,store_before}.rs`).
- **Languages: 18 → 19 `Lang` values / 16 → 17 catalogues** — Turkish joined as a preview
  (`crates/i18n/src/lib.rs`, `crates/i18n/po/tr.po`).
- **Commands carrying a shortcut: 56 → 59** — `file.print` (Mod+P), `view.collapseGroup`
  (ArrowLeft), `view.expandGroup` (ArrowRight). (Previous rounds counted `.key(...)` call sites,
  which over-counts; the live `commands --json` `shortcut` field is the authority.)
- **Agent classes (live): 269/82/48 → 291/83/58** safe/owner/never over the 432 ids.
  **Fuzz targets: 33 → 40** (`attext`, `autoconfig`, `jmap_event_stream`, `openpgp_decrypt`,
  `smime_decrypt`, `svg`, `zimbra`). **Tests: 11 917 → 14 299** `#[test]`.

## Automation-surface changes

- **Encryption is one-way for agents.** `compose.encrypt` is `safe` only with `"value": true`;
  every other value (including a bare toggle) classifies as `never`, and the control channel refuses
  it with "Encrypt is turned off only by you". `account.setEncryption` that would turn the account
  setting off is refused the same way. `compose.sign` that turns signing off asks the owner every
  time (`Asked(Class::Send)`; headless: refused). `account.setSigning` and
  `account.setEncryption` are `never`.
- **Encrypted content never reaches an agent**: `mail.get`/`read_message` give `encrypted`,
  `encryptedFormat`, the encrypted file's own `body`/`attachments` and a null `digitalSignature`;
  `mail.decryptAgain` is `never`; `screenshot` is refused while an opened Encrypted message is on
  screen; nothing of it enters search, rules, previews, notifications or printing.
- **New engine commands** all reachable through `execute`/`batch`/`engine.execute`: signing and
  encryption (`compose.sign`, `compose.encrypt`, `compose.removeRecipients`,
  `account.setSigning`, `account.setEncryption`), printing (`file.print`, `file.saveAsPdf`),
  Encrypted-mail retry (`mail.decryptAgain`), reading (`mail.details`, `mail.savePicture`),
  composing (`compose.deliveryReceipt`, `compose.editQuote`, `compose.removeQuote`,
  `compose.removeForwardHeaders`, `compose.picture.replace`), view/search (`view.columns`,
  `view.todoList`, `view.olderByMonth`, group collapse/expand, `search.favorite`,
  `search.unfavorite`, `account.setDefault`), rules (`rules.edit`, class `settings`) and host-only
  sync (`sync.ewsDirectory*`, `sync.imapFetch*`, `sync.zimbra*`, all `never`).
- **New file params** in `FILE_PARAMS`: `file.print`/`file.saveAsPdf` write `pdf`, `mail.savePicture`
  writes a picture; an agent may name those paths only inside `--files DIR`.
- **New window commands**: `ui.showFormattingMarks`, `ui.showBcc`, `ui.showCc`, `ui.keepPictures`,
  `ui.startView`.
- **New switched-off surface**: `AccountKind::Zimbra` needs `MAILCRAFT_ZIMBRA=1`; off, a Zimbra
  account opens and shows its mail but syncs nothing. CalDAV/CardDAV remain behind `MAILCRAFT_DAV=1`.
- **Auth hardening, not a new mechanism**: OAuth identity tokens are validated against the provider,
  client id and expiry; a token not meant for MailCraft is refused (`crates/net/src/oauth.rs`).

## Doc corrections and drift

- `ROADMAP.md` is stale again: "344 commands · 29 crates", "251 / 316 (79.4%)", "8,413 tests".
  `docs/architecture.md` says 30 crates. `docs/gaps.md` gap 17 says "57 of 322"; the code says 56 of
  323. Gap 18 calls v0.16.0 the newest release. Gap 8 still says "format 3".
- `docs/parity-checklist.md` (generated) is accurate at this tag: 267/323, 432 commands.
- The release body's asset table and `SHA256SUMS.txt` agree with the digests measured here.

## Not verified

- No GUI, no control-channel session, no real server: signing/encryption, Exchange calendars and
  contacts, JMAP accounts and Zimbra mail are verified as code paths with tests.
- Printing was not sent to a printer; the PDF writer was read and its command surface checked.
- Windows-only behaviour (drag a message out as `.eml`, PDF opens in the viewer) is from code and
  release notes. The Android build is documented from the tree and the release notes; the Play
  listing was not observable.

## Method

- `git -C <clone> rev-parse HEAD` → `f9c9743b404ebac056d6f3ee79d1efcdcffe3d32`;
  `git describe --tags` → `v0.17.0`; `git fetch --depth 1 origin tag v0.16.0` brought the old tag in,
  so all deltas are tree diffs.
- Counts by `git grep`/`python3` extraction (see `evidence.md` §3 and §7), then cross-checked with
  `mailcraft-cli 0.17.0` (`--version`, `commands --json`, `parity`) and, for the old column, with the
  0.16.0 CLI asset.
- A sample mailbox was created in a scratch folder outside the checkout (`run --sample --save`),
  read (`info`, `list`), exported (`export` → `.mbox`) and converted back; the checkout stayed clean
  (`git status --porcelain` empty).

# 2026-12-03 — v0.15.0 -> v0.16.0

Re-pinned: v0.15.0 (`448ad7a7026d97b9dd8538bce55ff6232f9ae94c`) → **v0.16.0**
(`acc15a98e03ce38340814a9072c7c5dbc269e906`, "Merge pull request #2134 from
UCSLabs/release/0.16.0", 2026-11-29). 948 files changed, +291 038 / −7 060, read from the tree diff
(both tags are in the checkout). No installed bundle exists on the authoring machine, so every
number is static from source; nothing was built, launched or written into the checkout.

## Counts that moved

- **Engine commands: 390 → 399** (+9, none removed): `view.allAccounts`, `view.peopleFolder`
  (`crates/engine/src/cmd/view.rs`), `people.moveToFolder` (`cmd/contacts_move.rs`),
  `sync.contactChanges`, `sync.applyContactChanges` (`cmd/contacts_remote.rs`), `review.spelling`
  (`cmd/writing_tools.rs`), `compose.replaceSubject` (`cmd/compose.rs`), `account.archive.show`,
  `account.archive.hide` (`cmd/ews_mail.rs`).
- **Window commands: 99 → 110** (+11, none removed): `ui.signatureFile`, `ui.chooseSignatureFile`,
  `ui.spelling`, `ui.dictionary.add`, `ui.dictionary.remove`, `ui.dictionary.list`,
  `ui.dictionary.ignore`, `ui.downloadPicturesFromContacts`, `ui.openDraftAttachment`,
  `ui.replaceStoredMailbox`, `ui.downloadStoredMailbox` (`UI_COMMANDS`,
  `crates/ui-egui/src/lib.rs`).
- **Feature catalogue: 256/318 → 258/319 in scope (80.5% → 80.9%)**; rows 335 → 336 (the new row
  is `People|Actions|Move|people.moveToFolder`), and `review.spelling` newly covers the existing
  Spelling row; 17 rows stay out of scope (`crates/engine/src/catalog.rs`).
- **MCP tools: 20 → 20** — same names and arguments; `list_messages`/`mail.list` now answer
  `unsearched` (messages a search had no time to read) and rows may carry `snippetUnread`;
  `read_message`/`mail.get` add `bodyWithheld` beside the existing `hiddenText`
  (`crates/mcp/src/tools.rs`, `docs/mcp.md`). Protocol `2025-06-18`, 1 MiB line cap unchanged.
- **Control-channel method names: 21 → 21** — unchanged: 18 dispatch arms (one is
  `"engine.execute" | "command"`) plus `auth` and `auth.challenge`. This also corrects the previous
  skill, whose table printed 20 while its own delta said 21: it counted 17 arms where the code has
  18, and missed that the `engine.execute` arm holds the `command` alias. The key file, 0600 mode,
  per-start key, HMAC challenge, 1 MiB line and 30 s timeout are unchanged (no diff in
  `crates/control-key/` or `apps/mailcraft/src/control_server.rs`).
- **CLI: 14 subcommands / 18 long flags → unchanged** (`apps/mailcraft-cli/src/main.rs`). Behaviour
  changes only: `list --query` reads under a five-minute budget and warns about `unsearched`
  messages; `sync` on a Microsoft account now pushes and pulls contacts (`sync_contacts`,
  `sync.contactChanges`/`applyContactChanges`).
- **Crates/apps: 29/4 → 31/4** — `crates/spell` (Hunspell `.aff`/`.dic` reader + bundled SCOWL
  `en_US`, wasm-friendly) and `crates/oab` (Exchange Offline Address Book, [MS-OXOAB]/[MS-PATCH],
  no I/O) are new. `docs/architecture.md` still says "30 crates" while its own table lists 31.
- **Mailbox form: 4 → 4** — `VERSION = 4`, `OLDEST = 3`, `<file>.before-<version>` on the first
  rewrite, all unchanged (`crates/engine/src/store_index.rs`, `store_before.rs`).
- **Languages: 12 named + pseudo / 11 catalogues → 17 named + pseudo / 16 catalogues** — Japanese,
  Hebrew, Slovenian, Brazilian Portuguese and European Portuguese joined (`crates/i18n/src/lib.rs`
  `Lang::ALL: [Lang; 18]`, `crates/i18n/po/`).
- **Shortcut specs: 58 → 59** (+`F7` on `review.spelling`). **Fuzz targets: 30 → 33** (`dav_apply`,
  `oab`, `spell`). **Tests: 10 738 → 11 917** `#[test]`.

## Automation-surface changes

- **No control-method, auth or key-path change.** New capabilities arrived as commands, not as
  channel methods.
- **New engine commands** (all reachable through `execute`/`batch`/`engine.execute` under the agent
  gate): `view.allAccounts {"kind"?: "inbox"|"drafts"|"sent"|"deleted"|"archive"}` (needs two or
  more accounts; a view, not a copy); `view.peopleFolder {"value": folderId}`;
  `people.moveToFolder {"ids"?: [...], "folder": id|0}` (class `delete`; copy made on the target
  server first); `sync.contactChanges {"account"}` and `sync.applyContactChanges {"result"}`
  (class `never`, host-only); `review.spelling` (F7, class `safe`, `en-US` only, at most 256
  issues); `compose.replaceSubject {"from","to","expected","text"}` (class `safe`);
  `account.archive.show`/`hide {"account"}` (class `accounts`).
- **New window commands**: signature files (`ui.signatureFile`, `ui.chooseSignatureFile`) and the
  custom dictionary (`ui.dictionary.add/remove/list` need `--allow settings`, `ui.dictionary.ignore`
  is `safe`); spelling options `ui.spelling`; `ui.downloadPicturesFromContacts` (needs `settings`);
  `ui.openDraftAttachment` (never for agents); `ui.replaceStoredMailbox` and
  `ui.downloadStoredMailbox` (browser build, never for agents).
- **Switched-off surface:** `account.davSet`/`davOff`, `sync.davRequest`/`applyDav`/`davChanges`/
  `applyDavUploaded` now actually read calendars (and contacts) down from a CalDAV/CardDAV server,
  but only with `MAILCRAFT_DAV=1`, read-only, host-only, with no window surface
  (`crates/engine/src/cmd/dav_sync.rs`, `crates/net/src/dav.rs`, `docs/gaps.md` gap 5). Not counted
  as a user-facing capability.

## Features, verified in code

- **All Accounts** (#625): `view.allAccounts`, one list per folder kind across accounts; actions
  act in each message's account (`crates/engine/src/cmd/view.rs`, `crates/engine/src/unified_tests.rs`).
- **Contacts folders and two-way contacts** (#1917, #1144, #1068): a contact lives in one folder;
  `people.moveToFolder` makes the target copy before deleting the source; Graph and JMAP contacts
  merge field by field both ways (`crates/model/src/contact_sync.rs`,
  `crates/engine/src/cmd/{contacts_move,contacts_remote}.rs`,
  `crates/net/src/graph/contacts.rs`, `crates/jmap/src/mail/contacts.rs`).
- **Offline spelling** (#1797): `crates/spell` is a clean-room Hunspell reader plus the bundled
  SCOWL `en_US` list; `review.spelling` is F7 and class `safe`; the window uses the OS dictionary
  where present and the built-in list everywhere, browser included
  (`crates/ui-egui/src/spelling.rs`, `docs/mcp.md` "Spelling").
- **Exchange Online Archive and OAB** (#1818, #1393): `account.archive.show`/`hide`; an archive is
  read from the server while connected and never saved (`store.rs` `for_disk`); `crates/oab` reads
  the organisation's Offline Address Book through `crates/ews/src/oab.rs`.
- **Classic Light, clock choice, Undo Send** (#1203, #1800, #1799): `ui.theme` takes
  `classicLight`; `file.options {"clock": "auto"|"12"|"24"}`; `sync.waitBeforeSending` offers up to
  120 s and `compose.undoSend` takes the message back to Drafts (`crates/engine/src/cmd/send_later.rs`).
- **Signature files** (#1878): `.txt`/`.text`, `.html`/`.htm`, PNG/JPEG/GIF, 10 000 chars / 64 KB /
  256 KB caps, desktop-only, owner-only, fallback to saved contents (`docs/signature-files.md`).
- **Draft attachment** (#2002): `ui.openDraftAttachment` opens the attached copy before sending;
  the browser downloads it instead; never for agents.
- **Security, GHSA-xh67-66vf-wmp6**: one decision about what a message shows
  (`html::shows_html`/`shown_text`, `model::Message::shown_text`) is now used by the pane, search,
  rules, the message list and agents; `bodyWithheld` and `unsearched` say what was left out
  (`crates/html/src/shown.rs`, `crates/model/src/shown.rs`, `crates/mcp/src/shown_text_tests.rs`).
- **Browser stored mailbox, GHSA-v5j8-p5jq-pjgv**: replace/download only by
  the owner's click, refused while the stored mailbox can't be read or another tab holds it, with a
  Web Locks check before saving (`ui.replaceStoredMailbox`, `ui.downloadStoredMailbox`,
  `apps/mailcraft-web/src/keep.rs`).
- **Pasted and draft tables, GHSA-f55q-xcgx-8vpx**: a table pasted into a message, or kept in a
  draft, carries only the text the pane draws — bounded tables keep cell alignment, colours and
  merged cells, and text the pane hides is not carried (`crates/mime-model/src/rich.rs`
  `from_html_for_compose`, `crates/engine/src/cmd/format.rs` `paste`,
  `crates/ui-egui/src/compose/table.rs`).
- **Header-word rules** (#566): `Condition::HeaderContains`; a mailbox holding one is refused by
  v0.15.0 and earlier (`crates/model/src/rule.rs`, `docs/file-format-parity.md`).
- **Android** (in-tree only): full-screen reading view, swipe between messages, notification
  buttons, Light/Dark choice, attachment row, improved tables/RTL — still a Gradle project excluded
  from the Cargo workspace, with no published artifact (`apps/mailcraft-android/`, `docs/gaps.md`
  gap 19).

## Formats and shared libraries

- **No import/export format changed.** Read `.eml`, `.mbox`, `.ics`, `.vcal`, `.vcf`, `.pst`, a
  folder tree of mboxes; write `.mailcraft` (or `.json`), `.mbox`/`.mbx`, `.eml`, `.ics`/`.ical`,
  `.vcf`/`.vcard`; still no `.ost`, `.msg`, `.olm` or `.pst` write (`crates/engine/src/io.rs`).
- **New on-disk cache:** `<mailbox file>.dav/` holds CalDAV documents as they came, keyed by a hash
  of the resource address; it is a cache, never the record, and exists only with the switched-off
  DAV feature (`crates/engine/src/dav_raw.rs`, `store.rs` `dav_dir`).
- **No craft-libs pin exists in this repo**; the workspace is self-contained except one forked GUI
  dependency: `winit = { git = "https://github.com/UCSLabs/winit", rev = "1477b126a8c3d3d2add446c93492454ba833074d" }`
  — the fork moved org from `UCS-Care-Group` to `UCSLabs` at the same rev (`Cargo.toml`).

## Carried forward

- Every v0.15.0 capability whose code path is unchanged: the import/export matrix and `.pst` import,
  the agent gate and classes, HTML mail without a script engine, the picture fetcher's rules,
  signature *checking* only, Gmail categories/labels, rules, the calendar and meeting workflow,
  notes and journal without windows, the browser build's JMAP-only reach, IMAP IDLE, account
  discovery and Exchange 2010 step-down.
- The standing cautions: no printing, no `.ost`/`.msg`/`.olm`, no POP, no CalDAV/CardDAV accounts,
  one window with one Undo stack shared by the owner and an agent.
- The control key scheme, the MCP tool set, the CLI subcommand/flag surface and the mailbox form.

## Corrected in this round

- The previous skill's v0.15.0 column repeated several v0.13.0 figures and under-counted crates.
  Re-measured at v0.15.0:
  **29** crates (not 28), **12 named languages + pseudo / 11 catalogues** (not 8 / 7), **58**
  shortcut specs (not 57), **30** fuzz targets (not 27), **10 738** tests (not 8 296), and **21**
  control method names (not 20).
- The tree diff quoted in the previous skill (1 266 files) described v0.13.0→v0.15.0, not this
  round; this round is 948 files.
- `docs/file-format-parity.md` still calls Graph contacts read-only; the code now pushes them.

# MailCraft — changes: 2026-11-28 round and earlier rounds

## 2026-11-28b — description trim (issue #3)

The frontmatter `description` of every skill was tightened so a parser that caps
`description` at 1,024 characters (ZCode, and some other agents) loads all 19 skills instead of
dropping the over-limit ones. Measured with folded-YAML semantics, every description now sits
between 891 and 950 characters; the trigger content (file formats, CLI/MCP/control-channel terms,
job phrases) was kept and the enumerations were compressed — the cut detail lives in the `SKILL.md`
bodies, which did not change. `pdfcraft`'s description was already under the cap and is untouched.
## 2026-11-28 — v0.15.0 refresh (two releases; repo moved to UCSLabs)

Re-pinned: v0.13.0 (`240d1d4`) → **v0.15.0** (`448ad7a`, "Merge pull request #1840 from UCS-Care-Group/release/0.15.0", 2026-11-22), covering v0.14.0 (2026-11-19) and v0.15.0. 1 266 files (+319 377 / −19 721). **The repository moved to github.com/UCSLabs/mailcraft** (v0.15.0 finds updates under either name; old links redirect); every repo-home reference in this skill now points at UCSLabs.

Registry: **390** engine commands (343; +47), **99** window commands (89; +10), MCP stays **20** tools, control methods **20 → 21** (+`ui.fonts`), CLI stays **14** subcommands / 18 flags.

New surfaces written in: Send later / Undo Send / follow-up reminders (`compose.delay`, `compose.sendLater`, `compose.undoSend`, `compose.followUp`, `mail.cancelSend`, the `mail.reminder*` set); rules with Outlook-grade conditions, exceptions and actions incl. desktop alerts and the server-vs-this-computer split; calendar multi-select clipboard ops; subscribed calendars (CalDAV/`sync.dav*`); `mail.react`; bulk unsubscribe; `account.senderAddresses`/`setSenderAddresses`, device storage limits; `folder.reorder`/`reorderFavorite`; `format.align`; `view.shadeRows`; `people.addressBook`; `category.addToOutlook`.

Security, from three advisories: agent-visible text is framed as untrusted in every MCP answer and error (hidden text in its own field, GHSA-78v3-fvm2-qhjx); a reply quotes only what the reading pane shows (GHSA-fj8q-crrw-7mxc); on Linux/BSD an attachment opens only when the desktop confirms its kind (gio/kmimetypefinder, GHSA-2669-rh8f-mcw8). Also: look-alike-recipient warnings, byte-exact Save Message As, `winmail.dat` listing, system-dictionary spelling, all installed fonts in the Font menu, picture resize, custom accent colour (`customAccent`), Polish/Czech/Georgian/Hungarian preview languages.

## Earlier rounds

## 2026-11-15b — CLI availability and install

Round v2.1.0: every ArtCraft skill must teach an agent to find the headless CLI and install it when
the launcher's app install did not include one. MailCraft is not installed on the authoring machine
and the Launcher does not install its unsigned macOS builds, so there is no bundle to inspect: the
skill now says the launcher's bundle holds only `MailCraft` and that this could not be verified
here, instead of claiming a bundle path. The CLI is a separate release asset,
`mailcraft-cli-0.13.0-macos-universal.zip` (20.1 MB, SHA-256 `8b78129c…`, from the release's
22-line `SHA256SUMS.txt`), so `## How to operate` gained the canonical *Getting the CLI* block
(PATH check → bundle check documented as unverifiable → download → checksum → unzip →
`install -m 0755` into `~/.local/bin` → `--version`), and the `cargo run --release -p mailcraft-cli`
route is now labelled a developer path instead of the first instruction. Nothing was downloaded or
run for MailCraft; only the release's `SHA256SUMS.txt` was fetched. The
`<settings>/control-key.local-<port>` agent model is unchanged. No pin, count, section heading or
audit-basis line changed.

## 2026-11-15 — re-pin to v0.13.0

Re-pinned: **v0.12.0 → v0.13.0**. The checkout is tag **`v0.13.0`**, commit
**`240d1d42fe394cf3274402b180663ba9b43ca180`** ("Merge pull request #1419 from
UCS-Care-Group/release/0.13.0"), inspected **2026-11-15**. The release this round supersedes is
**v0.12.0**, commit `92eb10c080d2da131bde71dd448bf37413a74d03`, which the previous skill was pinned
to. **MailCraft is still not installed on the authoring machine**: the ArtCraft Launcher opens an
existing MailCraft install but does not install its unsigned macOS builds, so there is still no
installed-bundle `--version` line and no live CLI run — every number below is derived from the
source at this tag, and the skill says so in its audit basis.

The delta was computed as a real tree diff against a shallow clone of the previous tag, not read
off the release notes: 405 files changed, 137 added, 8 removed between the two trees.

## Re-measured — what moved

- **Engine commands: 338 → 343.** Five ids added, none removed:
  `mail.snooze`, `mail.unsnooze`, `mail.returnDue` (`crates/engine/src/cmd/snooze.rs`),
  `mail.removeImportedDuplicates` (`crates/engine/src/cmd/imported_dupes.rs`) and
  `view.navigationBar` (`crates/engine/src/cmd/view.rs`). Method unchanged: literal
  `CommandSpec::new("…")` ids across `crates/` and `apps/`, minus the `test.*` fixtures (7 sites,
  6 ids, in `crates/engine/src/{tests,session_tests,focus_stays_tests,store_session_tests,store_undo_body_tests,store_history_memory_tests}.rs`).
- **Window commands: 85 → 89.** Four `ui.*` ids added, none removed: `ui.closeToTray`,
  `ui.darkStyle`, `ui.animations`, `ui.dismissSoftwareNotice` (`UI_COMMANDS`,
  `crates/ui-egui/src/lib.rs`).
- **Control-channel methods: 19 → 20.** `ui.minimize` is new (`crates/ui-egui/src/control.rs`);
  the other 19 names are the same, so the method is now 17 dispatched names, the `command` alias
  and `auth` / `auth.challenge`.
- **Feature-catalog coverage: 246/331 → 247/332 rows.** 17 of the 332 rows are out of scope
  (`OUT_OF_SCOPE`), so the shipped figure is **247 of 315 in scope (78.4%)**
  (`docs/parity-checklist.md`, `crates/engine/src/catalog.rs`).
- **Crates / apps: 23/3 → 28/4.** Five crates are new — `ber` (its bounded BER reader moved out of `crates/model`), `host`, `jmap-types`, `mime-model` (split out of `crates/mime`) and
  `mobile` — and one app is new: `apps/mailcraft-android`.
- **Mailbox file form: 3 → 4.** `crates/engine/src/store_index.rs` now writes `VERSION: u32 = 4`
  (`OLDEST = 3`), so a message's header lines nothing reads by name travel as content of their own
  and are packed into `headers-<n>.pack` files inside `<file>.blobs/`
  (`crates/engine/src/store_pack.rs`, `crates/model/src/headers.rs`). A v0.12.0 build refuses a
  form-4 mailbox, which is why the first open of this version keeps the old file beside it as
  `<file>.before-<version>` (`crates/engine/src/store_before.rs`).
- **Interface languages: 6 → 8** (English plus seven previews: French, German, Spanish, Italian,
  Dutch, **Romanian**, **Simplified Chinese**) and still a pseudo language — 9 `Lang` values, 7
  `.po` catalogues (`crates/i18n/src/lib.rs`, `crates/i18n/po/{ro,zh_CN}.po` new).
- **Search keywords: 20 → 22.** `label` and `labels` joined `KEYWORDS`
  (`crates/model/src/search.rs`), for Gmail labels (`crates/engine/src/gmail.rs`,
  `crates/model/src/gmail.rs`).
- **Fuzz targets: 26 → 27** (`fuzz/fuzz_targets/`). **Tests: 7,306 → 8,296** `#[test]`
  attributes across `crates/`, `apps/`, `xtask/`.
- **Control-key file naming changed.** It is now always `<settings>/control-key.local-<port>`
  (`crates/control-key/src/lib.rs` `key_path`), where it used to be `control-key.<instance>` with
  `local-<port>` only outside Flatpak. Inside Flatpak the name held the instance id, which differs
  for every `flatpak run`, so a bridge running as its own instance never found the app's key
  (#1199). The skill now states the path, the port scheme, the 0600 mode, the HMAC challenge and
  the settings folders exactly as that crate implements them.

## Unchanged at v0.13.0

- **MCP tools: 20** — the same 20 names and one argument change: `list_messages` gained an
  `account` filter and its `folder` now takes a kind (`crates/mcp/src/tools.rs`),
  protocol revision **`2025-06-18`** and 1 MiB line cap (`crates/mcp/src/server.rs`). The one
  behaviour change behind an unchanged signature: `folder` arguments (MCP `list_messages`, CLI
  `--folder`) now accept a folder *kind* — `inbox`, `sent`, `drafts`, `deleted`, `junk`, `archive`,
  `outbox` — in any mailbox language, not only an id or a path.
- **CLI: 14 subcommands and 18 long flags** (`apps/mailcraft-cli/src/main.rs`) — the same names and
  the same flags.
- **Shortcut specs: 57** `.key(...)` calls in `crates/engine/src/cmd/`. **Composing limit: 13**
  messages (`crates/engine/src/composing.rs`). **Windows: 12**
  (`crates/ui-egui/src/windows.rs`).
- Formats were re-verified and did not move: read `.eml`, `.mbox`, `.ics`, `.vcf`, a folder tree of
  mboxes and Outlook `.pst`; write `.mailcraft`, `.mbox`, `.eml`, `.ics`, `.vcf`; still no `.ost`,
  `.msg`, `.olm` and no `.pst` write (`crates/engine/src/io.rs`, `docs/gaps.md` gap 12).

## Corrected

- The previous skill said **the mailbox is form 3** with forms 1–2 read. At this tag the working
  mailbox is **form 4**; formats 1, 2 and 3 are still read and are rewritten as 4 on the first
  changed save. `docs/gaps.md` gap 8 still calls it "format 3", so the code wins.
- The previous skill described the control key as `control-key.<instance>`. That was true at
  v0.12.0 outside Flatpak and is wrong at v0.13.0: see above.
- The repository's own prose drifted further behind its code this round: `ROADMAP.md` prints
  "338 commands · 19 crates, 3 apps", "246 / 314 in scope (78.3%)" and "5,401 `#[test]`s", and the
  generated `docs/parity-checklist.md` prints "The registry holds 341 commands" — the code answers
  **343** engine commands, **28** crates, **4** apps, **247/315** and **8,296** tests.

## Carried forward

- Every capability the v0.12.0 skill verified whose code path is unchanged: the import/export
  matrix, `.pst` import, the agent gate and its classes, HTML mail without a script engine, the
  picture fetcher's rules, S/MIME and OpenPGP *checking* only (still nothing signs, encrypts or
  decrypts — `docs/gaps.md` gap 16), Gmail categories, rules, the calendar and meeting workflow,
  notes and journal without windows, and the browser build's JMAP-only reach.
- The three standing cautions: no printing (`docs/gaps.md` gap 15), no `.ost`/`.msg`/`.olm`, and
  one window with one Undo stack shared by the owner and an agent.

## Known gap in this round

- **No installed bundle, so no live evidence.** No `--version`, no `mailcraft-cli commands --json`,
  no `parity` run and no conversion was executed. `apps/mailcraft/src/main.rs` prints
  `mailcraft 0.13.0 (<build sha>)` and `apps/mailcraft-cli/src/main.rs` prints
  `mailcraft-cli 0.13.0`; both were read, neither was run.
- **The phone apps are code, not a release.** `apps/mailcraft-android` (a Gradle project) and
  `crates/mobile` (a UniFFI `Core` for Kotlin and Swift) exist at this tag, but the release
  artifact table lists only Windows, macOS, Linux, FreeBSD and the web, so the skill documents
  them as unreleased in-tree work, never as an installable app.
- **No GUI observation.** Tray behaviour, the navigation bar's foot placement, both dark themes,
  the new animations switch and the Romanian/Chinese catalogues are documented from code and
  `docs/`, not from a running window.

## Method

- `git -C <checkout> rev-parse HEAD` → `240d1d42fe394cf3274402b180663ba9b43ca180`;
  `git describe --tags` → `v0.13.0`. The pinned checkout is still a single-commit shallow clone.
- The previous tag is not in that clone, so **v0.12.0 was cloned read-only into a scratch folder
  inside this skill's own output directory** (`git clone --depth 1 --branch v0.12.0`), and the two
  trees were compared with `diff -rq` and per-file `diff`. The scratch clone was deleted after the
  counts and the delta paragraph were taken; nothing was written into the pinned checkout, which
  `git status --porcelain` showed clean at the end. Nothing was built, launched or committed.
- Every count was re-derived with the same `grep`/`awk`/`python3` extraction recorded in
  `evidence.md` §5, on both trees where a delta was claimed, so "added"/"removed" are set
  differences, not impressions.

## v0.12.0 → first audit (2026-11-12), previous round

- First audit: no MailCraft skill existed before it, so nothing was re-pinned and no installed
  binary line existed to compare. Pinned to tag `v0.12.0`, commit
  `92eb10c080d2da131bde71dd448bf37413a74d03`, inspected 2026-11-12.
- Numbers quoted then, all source-derived: 338 engine commands, 85 window commands, 246/331 catalog
  coverage, 20 MCP tools, 19 control methods, 14 CLI subcommands and 18 flags, 23 crates + 3 apps,
  mailbox form 3, 6 interface languages, 57 shortcut specs, 26 fuzz targets, 7,306 tests.
- Drift recorded then: `ROADMAP.md` printed 295 commands / 19 crates / 227–328 catalog / 5,401
  tests; `docs/parity-checklist.md` printed a 327-command registry; `docs/architecture.md` printed
  21 crates and a twelve-subcommand CLI.
