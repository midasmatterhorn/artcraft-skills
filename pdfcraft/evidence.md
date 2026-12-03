# PdfCraft — evidence ledger (tag v0.23.2)

Audit basis: this checkout is tag **`v0.23.2`**, commit **`1955e5635f37405e001a086eb00f06762d3296a7`** ("Merge pull request #8927 from storytold/hotfix/pdfcraft-0.23.2-candidate", released 2026-12-02); inspection **2026-12-03**. `git rev-parse HEAD` and `git describe --tags` in the pinned checkout match. The installed bundle reports 0.23.2 and its binary prints `pdfcraft 0.23.2`; the GUI was never launched.

## Round 2026-12-03 (refresh)

- Re-pinned v0.22.0 (`ac140f80…`) -> **v0.23.2** (`1955e563…`, release 2026-12-02); installed
  `pdfcraft 0.23.2`.
- Code diff `v0.22.0..HEAD`: **751 files, +95,648 / −105,409**.
- Counts re-measured at the new tag: tools **216 -> 217** (+`bookmark_suggest`, none removed);
  registry commands **221 -> 235** (+14, none removed: `optimize.audit`, `view.first_page`,
  `view.last_page`, `view.next_page`, `view.previous_page`, `view.rotate.cw`, `view.rotate.ccw`,
  `view.rulers`, `view.full_screen_with_menu_bar`, `view.zoom.in`, `view.zoom.out`,
  `view.zoom.page_level`, `view.zoom.actual_size`, `view.zoom.fit_width`); CLI flags **34 -> 36**
  (`--control-token`, `--control-token-file`); launch keys **62** (60 at v0.22.0 by the same
  recipe — the previous edition's 58 was a narrower count); catalogue planned entries **21 -> 20**
  ("Audit space usage" is Ready); everything else unchanged (152 entries / 23 groups / 29 sections,
  control 25 names/families, CLI 14 + `check-one`, CONVERTIBLE 13, OFFICE 28, papers 23,
  redaction 6, form data 8 -> 6, page images 3).
- Control channel re-plumbed: `--control PORT` + `--control-token`/`--control-token-file` instead of
  `--control FILE`; input/dialog/pick/window/screenshot methods moved into craft-libs; `ui.drag`
  removed.
- `references/automation-tools.md` regenerated from `tools()` at v0.23.2 (217 rows).
- CLI asset re-measured: `pdfcraft-cli-0.23.2-macos-universal.zip`, 103,536,584 bytes (98.7 MB),
  SHA-256 `f071830bfe1db6511787296131abba08a6ba450a1871da2c10fe7b6377141bf4`.

## 1. Capability claims → evidence → tier

| # | Claim | Evidence (repo-relative) | Tier |
|---|---|---|---|
| 1 | 217 automation tools (+1 at v0.23.2, none removed) | `crates/automation/src/tools.rs` — 217 top-level `t(` declarations, all names unique (216 at v0.22.0); addition `bookmark_suggest` | implemented |
| 2 | 235 registry command ids (+14, none removed) | `crates/engine/src/commands.rs` — 235 `c("id")` (221 at v0.22.0); additions listed in the round section | implemented |
| 3 | Bookmark suggestion from structure or layout, bounded, changes nothing | `bookmark_suggest` in `crates/automation/src/tools.rs` (`.ro()`, reads 5000 pages / 10000 headings); dispatch in `crates/automation/src/dispatch.rs`; test `crates/automation/tests/it/suggest_outline.rs` | implemented |
| 4 | UI control channel is 25 method names/families, 12 app + 13 framework; `ui.drag` gone | `crates/ui-egui/src/control.rs` (module doc + `answer`); `crates/ui-egui/src/control/requests.rs` (method match and the error string listing the full set); `crates/ui-egui/src/panels/side_panels.rs` `dock_method` | implemented; transport internals now in craft-libs |
| 5 | Control channel is `--control PORT` + `--control-token(-file)` / `PDFCRAFT_CONTROL_*`, loopback only, refuses a port without a token | `apps/pdfcraft/src/main.rs` `USAGE` and `control_options`; `apps/pdfcraft-cli/src/ui.rs` (`client_token`, 127.0.0.1, `--out` decodes the PNG) | implemented |
| 6 | CLI 14 documented subcommands + internal `check-one`; 36 `--flag` names | `apps/pdfcraft-cli/src/main.rs` match arms + `USAGE`; flags over `apps/pdfcraft-cli/src/*.rs` (`--control-token`, `--control-token-file` new) | implemented |
| 7 | 62 launch view/preference keys | tuple arms `("key", …)` of `PdfCraftApp::set_option`, `crates/ui-egui/src/app/control.rs` (60 at v0.22.0 by the same regex) | implemented |
| 8 | 104 tools carry a command id, 77 distinct ids, 75 in the registry; 160 of 235 commands have no tool | `.cmd("…")` in `crates/automation/src/tools.rs` intersected with `COMMANDS`; `edit.undo`/`edit.redo` are tool-only names | measured |
| 9 | 57 read-only and 32 destructive tools (v0.22.0: 56 / 32) | `.ro()` / `.destructive()` inside each top-level tool block; no overlap. The previous edition's 54 / 30 was an undercount with a different pattern | implemented; prior count corrected |
| 10 | Catalogue: 152 entries (149 `item(` + 3 `menu_item(`) in 23 groups / 29 sections; 20 planned entries + 5 planned groups | `crates/engine/src/catalog.rs` `TOOL_GROUPS`; "Audit space usage" moved `Planned("M11")` -> `Ready` | implemented |
| 11 | 13 convertible input extensions, 28 Office import extensions, 5/7 Office export extensions, 8 -> 6 form-data extensions | `CONVERTIBLE` `crates/create/src/lib.rs`; `OFFICE_EXTENSIONS` `crates/create/src/office.rs`; `OfficeFormat::from_extension` `crates/engine/src/compare.rs`; `Format::from_extension` `crates/xfdf/src/lib.rs` | implemented / partial (Office import and export) |
| 12 | Print: 23 paper presets; `doc_print` `marks`/`marks_weight`; caller `media` replaced by the laid-out paper | `PAPERS` `crates/print/src/settings.rs`; `printer_marks()` and `spool_job` in `crates/automation/src/printing.rs`; schema in `crates/automation/src/tools.rs` | implemented |
| 13 | Space Audit measures bytes per content kind; headless `doc_audit_space`, UI `optimize.audit`, catalogue Ready | `crates/optimize/src/audit.rs`; `doc_audit_space` `crates/automation/src/tools.rs`; `c("optimize.audit", …)` `crates/engine/src/commands.rs`; catalogue entry Ready | implemented |
| 14 | Rulers and page/zoom/full-screen view commands with shortcuts; F11 full screen with menu bar is not bound on macOS | `crates/engine/src/commands.rs` (`view.rulers` ⌘R, `view.zoom.*`, `view.first_page` etc., `CommandSpec { shortcut_on_mac: false, .. }` for `view.full_screen_with_menu_bar`); `rulers` key in `crates/ui-egui/src/app/control.rs` | implemented |
| 15 | Interface size presets are 14 values 75–300 %, including 110 and 115 | `PRESETS`, `crates/ui-egui/src/platform/ui_scale.rs`; `ui-scale` in `crates/ui-egui/src/app/control.rs` | implemented |
| 16 | Accessibility auto-tag marks repeating top/bottom text as running header/footer artefacts (reply lists up to 200) | `accessibility_autotag_apply`, `crates/automation/src/a11y.rs` (`MAX_RUNNING_LISTED`, `running_text`, `running_count`) | implemented |
| 17 | Form editing: in-place text session with IME, date calendar, choice drop-down; date years 00–49 read as 20xx | `crates/ui-egui/src/tools/forms_ui/{editor,calendar,choice_list}.rs`; `parse_date_split` `crates/forms/src/af/format.rs` | implemented |
| 18 | `insert_file_pages` merges catalog attachments with duplicate keys renamed | `crates/organize/src/import.rs`; `crates/organize/src/import/carry.rs` | implemented |
| 19 | `doc_open` reports form-script errors on open in `warnings`; saves that cannot replace the file in place keep the edit and point at Save As | `crates/automation/src/documents.rs` (`take_js_errors`, the `write` wrapper) | implemented |
| 20 | Add Text places Greek/Cyrillic through the bundled Inter faces | `crates/fonts/src/craft.rs` (LATN face, Inter Regular/SemiBold), `assets/fonts/Inter-Regular.ttf`; `crates/create/src/text_font.rs` | implemented |
| 21 | MCP: same 217 tools; `--compact` = 15 core + `tool_search` + `tool_call`; 4 resource templates + 2 list resources; 16 MiB line cap | `crates/automation/src/mcp.rs` (`COMPACT_CORE_TOOLS`, `resource_templates`, `resource_list`, `MAX_LINE_BYTES`) | implemented |
| 22 | 6 redaction patterns plus custom regex with luhn/mod97/iban validation | `PATTERNS` `crates/redact/src/patterns.rs`; `crates/redact/src/user_regex.rs`; `redact_mark` schema `crates/automation/src/tools.rs` | implemented |
| 23 | 32 accessibility rules in 7 categories | `crates/a11y/src/lib.rs` (`Rule::ALL: [Rule; 32]`) | implemented |
| 24 | Headless OCR is English-only | `LANGUAGES = [("en", "English")]` `crates/ocr/src/ocrs.rs`; the tool's `language` enum is built from it; `crates/ocr/src/tesseract.rs` codes are not exposed | implemented with limit |
| 25 | Prepress exists but is not Preflight: hairlines, device-space colour conversion, printer marks; no ICC/output intent/separations | `crates/edit/src/{hairlines,convert_colours,printer_marks}.rs`; `docs/gaps.md` gap 9 | implemented / **partial** |
| 26 | Web build: `window.pdfcraft` over the control channel with `?control`; OCR in Web Workers; no `ui.open`, no dock methods | `apps/pdfcraft-web/src/api.rs`; `apps/pdfcraft-ocr-worker/src/main.rs`; `open`/`dock_method` wasm stubs in `crates/ui-egui/src/control/host.rs` and `crates/ui-egui/src/panels/side_panels.rs` | implemented / **partial web build** |
| 27 | Craft-libs consolidated to one rev behind the `craft` facade; craft-nightly on its own rev | `Cargo.toml` workspace dependencies (`craft`, all `craft-*` at `9888a585…`; `craft-nightly` at `8945bdb0…`) | implemented (build metadata) |

## 2. Headline counts: recipes (all read-only)

```sh
# tools: 217 at HEAD, 216 at v0.22.0 (unique names)
python3 -c 'import re,subprocess; s=subprocess.run(["git","show","HEAD:crates/automation/src/tools.rs"],capture_output=True,text=True).stdout; print(len(re.findall(r"\bt\(\s*\"([a-z][a-z0-9_.]*)\"",s)))'

# registry commands: 235 at HEAD, 221 at v0.22.0
python3 -c 'import re,subprocess; s=subprocess.run(["git","show","HEAD:crates/engine/src/commands.rs"],capture_output=True,text=True).stdout; print(len(re.findall(r"\bc\(\s*\"([a-z][a-z0-9_.]*)\"",s)))'

# tools with a command id / distinct ids / ids in the registry
python3 - <<'PY'
import re,subprocess
t=subprocess.run(["git","show","HEAD:crates/automation/src/tools.rs"],capture_output=True,text=True).stdout
c=subprocess.run(["git","show","HEAD:crates/engine/src/commands.rs"],capture_output=True,text=True).stdout
m=re.findall(r'\.cmd\(\s*"([a-z][a-z0-9_.]*)"',t); reg=set(re.findall(r'\bc\(\s*"([a-z][a-z0-9_.]*)"',c))
print(len(m), len(set(m)), len(set(m)&reg))   # 104 77 75
PY

# read-only / destructive per tool block (57 / 32 at HEAD; 56 / 32 at v0.22.0)
python3 - <<'PY'
import re,subprocess
t=subprocess.run(["git","show","HEAD:crates/automation/src/tools.rs"],capture_output=True,text=True).stdout
st=[m.start() for m in re.finditer(r'\n\s{8}t\(\s*\n?\s*"',t)]+[len(t)]
print(sum('.ro()' in t[a:b] for a,b in zip(st,st[1:])), sum('.destructive()' in t[a:b] for a,b in zip(st,st[1:])))
PY

# control methods: the app/framework set is named in the error string and the module doc
grep -n 'unknown method' crates/ui-egui/src/control/requests.rs
sed -n 1,40p crates/ui-egui/src/control.rs

# launch keys: 62 at HEAD, 60 at v0.22.0
python3 -c 'import re,subprocess; s=subprocess.run(["git","show","HEAD:crates/ui-egui/src/app/control.rs"],capture_output=True,text=True).stdout; print(len(set(re.findall(r"^\s*\(\"([a-z][a-z0-9_-]*)\",",s,re.M))))'

# CLI flags: 36
git grep -hoE '"--[a-z][a-z0-9-]*"' HEAD -- apps/pdfcraft-cli/src | sort -u | wc -l

# catalogue: 152 entries / 23 groups / 29 sections / 20 planned items / 5 planned groups
python3 - <<'PY'
import re,subprocess
c=subprocess.run(["git","show","HEAD:crates/engine/src/catalog.rs"],capture_output=True,text=True).stdout
i=c.index("pub static TOOL_GROUPS"); b=c[i:c.index("];",i)]
print(len(re.findall(r'(?<!menu_)\bitem\(',b)), len(re.findall(r'\bmenu_item\(',b)),
      len(re.findall(r'ToolGroup\s*\{',b)), len(re.findall(r'ToolSection\s*\{',b)),
      len(re.findall(r'item\([^\n]*Planned\(',b)), len(re.findall(r'availability:\s*Planned\(',b)))
PY

# static sets unchanged: CONVERTIBLE 13, PAPERS 23, OFFICE_EXTENSIONS 28, PATTERNS 6
grep -n 'pub const CONVERTIBLE' crates/create/src/lib.rs
grep -n 'pub const PAPERS' crates/print/src/settings.rs
grep -n 'pub const PATTERNS' crates/redact/src/patterns.rs
```

## 3. Uncertain / not verified

- GUI behaviour not launched; registry, tool schemas, engine code and the read-only `--version`/`--help` runs are the evidence.
- The new features were read, not exercised end to end: bookmark suggestion, printer's marks in `doc_print`, space audit, running-text auto-tag, the form editor/calendar/choice list, the Certificate Viewer, rulers and the view commands. Tier is "implemented" because the code path and schema exist, not because a print house or an Acrobat comparison signed off.
- The control channel's transport (token compare, connection limits, timeouts, input injection) is now in the craft-libs `craft::automation` crate at rev `9888a585…`, which is not cloned; only the app's method table, token flags and CLI client are verifiable here. No connection was opened.
- Office import was not run; no LibreOffice installation or conversion was assumed. The 28 extensions and the worker/frame-thread split are from `crates/create/src/office.rs`, `crates/engine/src/session/files.rs` and the UI call sites.
- U3D rendering was not tested; `model_render` documents that only PRC streams draw.
- The Tesseract OCR engine was not exercised (no `tesseract` binary was assumed or run); its allow-list is code-only and unreachable because the tool's `language` enum is built from `ocrs::LANGUAGES` (`["en"]`).
- Object-layer decode and form-entry budgets moved into `craft-pdf`; the old in-repo 256 MiB / 50 000 constants are no longer citable here, so the skill quotes only bounds the repo still enforces.

## 4. Doc-vs-code drift found at this tag (code wins)

| Doc statement | Code reality |
|---|---|
| `docs/target-app-parity.md`, `docs/ui-parity.md` still say "141 automation tools / 184 registered commands" | 217 / 235 |
| `README.md` says "no office-document-to-PDF" | Office import exists since v0.21.1 (`crates/create/src/office.rs`, 28 extensions) |
| `docs/gaps.md` gap 18 lists colour conversion and fix hairlines as missing (and repeats text) | Both are tools (`doc_convert_colours`, `doc_fix_hairlines`) and commands (`prepress.convert_colors`, `prepress.hairlines`); printer marks are in both `doc_printer_marks` and `doc_print marks` |
| `crates/automation/README.md` used to say MCP `--compact` returns "about ten core tools" | 15 core + `tool_search` + `tool_call` = 17 |
| Previous skill said the control channel is `--control FILE` with 17 flat methods including `ui.drag` | `--control PORT` + token; 25 names/families; drag is click-hold/move/release |
| Previous skill said 54 read-only / 30 destructive tools, 58 launch keys, 34 CLI flags | 57 / 32, 62, 36 at this tag (56 / 32, 60, 34 at v0.22.0 by the same recipes) |

## 5. Verification commands (read-only)

```sh
git -C <clone> rev-parse HEAD                                   # 1955e5635f37405e001a086eb00f06762d3296a7
git -C <clone> describe --tags                                  # v0.23.2
git -C <clone> diff --shortstat v0.22.0..HEAD                   # 751 files, 95648 insertions, 105409 deletions
```

Every repo-relative path cited by `SKILL.md` was re-resolved with `git cat-file -e HEAD:<path>` (brace shorthands expanded).
