# PdfCraft automation tool table (names, titles, hints)

Generated from `crates/automation/src/tools.rs` (`tools()`) at tag `v0.23.2`,
commit `1955e5635f37405e001a086eb00f06762d3296a7`, date 2026-12-03. **217 tools** (v0.22.0 had
216; v0.23.2 adds `bookmark_suggest` and removes none). The order below is the order `tools()`
returns; hints and command mappings are parsed from the same source file.

The repo's own docs are stale on this number: `docs/ui-parity.md` and `docs/target-app-parity.md`
still say "141 automation tools" and "184 registered commands"; `docs/roadmap.md` (M13) says 123
tools and describes a "UI control channel with drag", which no longer exists (drag is
click-hold/move/release). Trust the table below, `pdfcraft-cli tools` or MCP `tools/list` for the
version in front of you.

## How the table is used

- `pdfcraft-cli tools` prints every tool with its full JSON Schema (names only here).
- `pdfcraft-cli run <tool> key=value …` calls one; `--script steps.json` chains several in one
  session; `--root DIR` confines every path.
- MCP: `tools/list` / `tools/call` over stdio (`pdfcraft-cli mcp`). `--compact` returns only the
  15 core tools (`COMPACT_CORE_TOOLS`, `crates/automation/src/mcp.rs:46`) plus `tool_search` and
  `tool_call`; every tool still works by name.
- 104 tools carry a registry command id (`ToolDef::command`, `.cmd(…)`), covering 77 distinct
  command ids of the 235 in the registry (75 of the ids are registry entries; `edit.undo` and
  `edit.redo` are tool-only names). `command_list` reports the mapping and `command_run id=… params=…`
  runs a command through it. 160 of the 235 registry commands have no headless tool; `view.page_gaps`
  is one of them (`command_run` fails with "has no headless tool",
  `crates/automation/src/conventions.rs`).
- 57 tools are read-only (`.ro()`), 32 are destructive (`.destructive()`): destructive ones may
  remove content or overwrite a file on disk. (The previous edition said 54 / 30; the per-block
  parse gives 56 / 32 at v0.22.0 and 57 / 32 here.)
- This table is **not** the All tools catalogue. The catalogue (`crates/engine/src/catalog.rs:75`)
  is a UI list of 152 entries in 23 groups (29 sections); its availability variants are `Ready`,
  `Planned` and `Provider`. 20 entries and 5 whole groups carry a planned-milestone badge that
  does not by itself mean the command is absent (for example the "Protect a PDF" group is badged
  M8 while "Protect with password" in it is ready); one group is provider-only. "Audit space
  usage" moved from Planned to Ready this release, so the planned count fell from 21 to 20.
- `doc_open` opens PDFs only. Word, Excel, PowerPoint, OpenDocument and RTF files convert through
  an installed LibreOffice in `doc_combine` and `doc_create_multiple` (and in the GUI's File ▸ Open),
  not through `doc_open`.
- The running app's UI is driven separately through the `ui.*` control channel: the app takes
  `--control <PORT>` plus `--control-token`/`--control-token-file`, and `pdfcraft-cli ui --control
  PORT …` sends one request. That channel has 25 method names/families (state, inspect, click,
  move, release, wheel, key, type, ime, drop, capsLock, dialog.*, pick, window, dock.apply,
  dock.reset, panel, resize, quit, command, commands, set, open, screenshot, focus); a drag is
  `ui.click {hold:true}` → `ui.move` → `ui.release`.

## Tools

| # | Tool | Title | Hints | Command |
|---|---|---|---|---|
| 1 | `doc_bates_multi` | Add Bates numbering across files | destructive | — |
| 2 | `doc_batch` | Process files and folders | — | — |
| 3 | `doc_fix_hairlines` | Fix hairlines | — | prepress.hairlines |
| 4 | `attachment_add` | Attach a file | — | edit.attach |
| 5 | `attachment_delete` | Delete an attachment | destructive | — |
| 6 | `doc_convert_colours` | Convert colours | — | prepress.convert_colors |
| 7 | `attachment_edit` | Edit an attachment description | — | — |
| 8 | `doc_open` | Open a PDF | — | file.open |
| 9 | `doc_list` | List open documents | read-only | — |
| 10 | `doc_info` | Inspect a document | read-only | file.properties |
| 11 | `doc_close` | Close a document | — | file.close |
| 12 | `doc_save` | Save a document | destructive | file.save |
| 13 | `doc_rename` | Rename a document's file | destructive | — |
| 14 | `doc_set_info` | Set document metadata | — | — |
| 15 | `page_render` | Render a page | read-only | — |
| 16 | `model_render` | Render a 3D model | read-only | — |
| 17 | `object_list` | List editable objects | read-only | — |
| 18 | `object_move` | Move objects together | — | — |
| 19 | `object_copy` | Copy or cut objects together | — | — |
| 20 | `object_paste` | Paste copied objects | — | — |
| 21 | `text_word_count` | Word count | read-only | file.word_count |
| 22 | `text_extract` | Extract text | read-only | edit.column_select |
| 23 | `text_find` | Find text | read-only | edit.find |
| 24 | `text_replace` | Replace text | — | edit.replace |
| 25 | `page_rotate` | Rotate pages | — | page.rotate |
| 26 | `page_enhance_camera` | Enhance camera image | — | ocr.enhance_camera |
| 27 | `page_enhance_scan` | Enhance scanned file | — | ocr.enhance |
| 28 | `page_delete` | Delete pages | destructive | page.delete |
| 29 | `page_move` | Move pages | — | — |
| 30 | `page_reverse` | Reverse pages | — | page.reverse |
| 31 | `page_insert_blank` | Insert a blank page | — | page.insert_blank |
| 32 | `page_insert_file` | Insert pages from a file | — | page.insert |
| 33 | `page_extract` | Extract pages | — | page.extract |
| 34 | `doc_combine` | Combine files | — | page.combine |
| 35 | `doc_create_multiple` | Create PDF from multiple files | — | create.multiple |
| 36 | `doc_split` | Split a document | — | page.split |
| 37 | `bookmark_list` | List bookmarks | read-only | — |
| 38 | `bookmark_add` | Add a bookmark | — | — |
| 39 | `bookmark_export` | Export bookmarks | destructive | — |
| 40 | `bookmark_import` | Import bookmarks | destructive | — |
| 41 | `bookmark_copy` | Copy bookmarks from another document | destructive | — |
| 42 | `bookmark_rename` | Rename a bookmark | — | — |
| 43 | `bookmark_delete` | Delete a bookmark | destructive | — |
| 44 | `bookmark_move` | Move a bookmark | — | — |
| 45 | `bookmark_set_page` | Set a bookmark's page | — | — |
| 46 | `bookmark_set_style` | Set a bookmark's style and colour | — | — |
| 47 | `bookmark_from_structure` | New bookmarks from structure | — | — |
| 48 | `bookmark_suggest` | Suggest bookmarks | read-only | — |
| 49 | `text_styles` | List text styles | read-only | — |
| 50 | `bookmark_from_text_styles` | New bookmarks from text styles | — | — |
| 51 | `page_number` | Number pages | — | — |
| 52 | `form_fields` | List form fields | read-only | — |
| 53 | `form_fill` | Fill in form fields | — | — |
| 54 | `form_focus` | Move the focus into or out of a field | — | — |
| 55 | `form_reset` | Clear form | destructive | — |
| 56 | `form_add_field` | Prepare form: add a field | — | — |
| 57 | `form_add_field_table` | Prepare form: add a table of text fields | — | form.add.text_table |
| 58 | `stamp_custom` | Add a custom stamp | — | comment.stamp |
| 59 | `model_add` | Add a 3D model | — | — |
| 60 | `form_set_image` | Set an image field's picture | — | — |
| 61 | `form_set_props` | Field properties | — | — |
| 62 | `form_tab_order` | Set the tab order | — | — |
| 63 | `form_calculation_order` | Read or set the calculation order | — | form.calculation_order |
| 64 | `doc_export_data` | Export comments or form data | destructive | — |
| 65 | `doc_import_data` | Import comments or form data | — | — |
| 66 | `form_delete_field` | Delete a field | destructive | — |
| 67 | `redact_mark` | Mark for redaction | — | — |
| 68 | `redact_apply` | Apply redactions | destructive | — |
| 69 | `redact_clear` | Remove redaction marks | destructive | — |
| 70 | `doc_hidden_info` | Find hidden information | read-only | — |
| 71 | `doc_remove_hidden` | Remove hidden information / Sanitize | destructive | — |
| 72 | `doc_audit_redactions` | Audit faux redactions | read-only | — |
| 73 | `printers` | List printers | read-only | — |
| 74 | `print_color_profiles` | List printer colour profiles | read-only | — |
| 75 | `printer_options` | List printer options | read-only | — |
| 76 | `printer_papers` | List printer paper sizes | read-only | — |
| 77 | `doc_print` | Print | — | — |
| 78 | `content_list` | List added content | read-only | — |
| 79 | `page_add_text` | Add text to a page | — | edit.text |
| 80 | `page_add_image` | Add an image to a page | — | edit.image |
| 81 | `content_update` | Edit added content | — | — |
| 82 | `content_copy` | Copy and paste added content | — | — |
| 83 | `content_delete` | Delete added content | destructive | — |
| 84 | `link_list` | List links | read-only | — |
| 85 | `link_open` | Open a linked PDF | — | — |
| 86 | `link_add` | Add a link | — | edit.link |
| 87 | `link_edit` | Edit a link | — | — |
| 88 | `link_run_javascript` | Run a link's JavaScript | destructive | — |
| 89 | `link_delete` | Delete a link | destructive | — |
| 90 | `links_from_urls` | Create links from URLs | — | edit.links_from_urls |
| 91 | `links_remove` | Remove all links | destructive | edit.remove_links |
| 92 | `measure_distance` | Measure distance | — | measure.distance |
| 93 | `measure_perimeter` | Measure perimeter | — | measure.perimeter |
| 94 | `measure_area` | Measure area | — | measure.area |
| 95 | `measure_info` | Read a measurement | read-only | measure.info |
| 96 | `measure_list` | List measurements | read-only | — |
| 97 | `measure_scale` | Set or read a measurement scale | — | measure.scale |
| 98 | `measure_snap` | Snap a measurement vertex | read-only | measure.snap |
| 99 | `measure_export` | Export measurements as CSV | — | measure.export |
| 100 | `comment_list` | List comments | read-only | — |
| 101 | `comment_add` | Add a comment | — | — |
| 102 | `comment_reply` | Reply to a comment | — | — |
| 103 | `comment_set_status` | Set a comment's status | — | — |
| 104 | `sign_list` | List and validate signatures | read-only | — |
| 105 | `sign_id_create` | Create a digital ID | — | — |
| 106 | `sign_windows_ids` | List Windows store digital IDs | read-only | sign.digital |
| 107 | `sign_keychain_ids` | List Keychain digital IDs | read-only | sign.digital |
| 108 | `sign_document` | Sign a document | — | sign.digital |
| 109 | `sign_trust` | Trust certificates | — | — |
| 110 | `comment_mark` | Mark a comment with a checkmark | — | — |
| 111 | `comment_lock` | Lock a comment | — | — |
| 112 | `layer_set` | Show or hide a layer | — | — |
| 113 | `comments_hide` | Hide all comments | — | comment.hide_all |
| 114 | `view_reading_colors` | Set reading colours | — | a11y.reading_options |
| 115 | `comments_summarize` | Summarize comments | — | comment.summarize |
| 116 | `comment_edit` | Edit a comment | — | — |
| 117 | `comment_image_preview` | Preview image signature layers | read-only | — |
| 118 | `comment_delete` | Delete a comment | destructive | — |
| 119 | `comment_popup` | Open, close or move a comment's pop-up | — | — |
| 120 | `comments_copy` | Copy comments | read-only | — |
| 121 | `comments_paste` | Paste comments | — | — |
| 122 | `doc_protect` | Protect with passwords | — | protect.password |
| 123 | `doc_unprotect` | Remove security | destructive | protect.remove |
| 124 | `page_replace` | Replace pages | — | page.replace |
| 125 | `page_duplicate` | Duplicate pages | — | page.duplicate |
| 126 | `page_templates` | List page templates | read-only | — |
| 127 | `page_template_spawn` | Add a page from a template | — | — |
| 128 | `page_template_set_hidden` | Show or hide a page template | — | — |
| 129 | `page_transition_set` | Set page transitions | — | — |
| 130 | `page_set_box` | Set page boxes / crop | — | page.boxes |
| 131 | `doc_header_footer` | Add header and footer | — | edit.header_footer |
| 132 | `doc_watermark` | Add watermark | — | edit.watermark |
| 133 | `doc_background` | Add background | — | edit.background |
| 134 | `doc_printer_marks` | Add printer marks | — | prepress.marks |
| 135 | `doc_backdrops` | List page backdrops | read-only | edit.background |
| 136 | `doc_remove_marks` | Remove header & footer, watermark, background or printer marks | destructive | — |
| 137 | `doc_export_images` | Export pages as images | — | export.image |
| 138 | `accessibility_autotag_preview` | Preview automatic tags | read-only | — |
| 139 | `accessibility_autotag_apply` | Automatically tag text-only PDF | — | — |
| 140 | `accessibility_autotag_form_fields` | Tag form fields | — | a11y.autotag_fields |
| 141 | `accessibility_check` | Check for accessibility | read-only | a11y.check |
| 142 | `accessibility_find_untagged` | Find untagged content | read-only | a11y.find_untagged |
| 143 | `accessibility_report` | Accessibility report | destructive | a11y.report |
| 144 | `accessibility_review_record` | Accessibility review record | destructive | — |
| 145 | `accessibility_review_save` | Save accessibility review decisions | destructive | — |
| 146 | `accessibility_review_load` | Open accessibility review decisions | read-only | — |
| 147 | `accessibility_review_html` | Accessibility review summary | destructive | — |
| 148 | `accessibility_fix` | Fix an accessibility problem | — | — |
| 149 | `accessibility_figures` | List figures | read-only | a11y.alt_text |
| 150 | `accessibility_set_alt` | Set alternate text | — | a11y.alt_text |
| 151 | `accessibility_tags` | List structure tags | read-only | a11y.tags |
| 152 | `accessibility_tag_content` | List tag content | read-only | a11y.tags |
| 153 | `accessibility_set_tag_property` | Edit tag property | — | — |
| 154 | `accessibility_mark_tag_artifact` | Mark tag content as artifact | — | — |
| 155 | `accessibility_layout_table_to_blocks` | Change layout table to blocks | — | — |
| 156 | `accessibility_move_tag` | Move structure tag | — | — |
| 157 | `form_merge_data` | Merge data files into spreadsheet | — | form.merge_data |
| 158 | `js_run` | Run JavaScript | — | tools.js_console |
| 159 | `js_event` | Run a field's pointer or focus script | — | — |
| 160 | `js_page` | Run page actions | — | — |
| 161 | `js_advance` | Advance the script clock | — | — |
| 162 | `js_document_scripts` | Document JavaScripts | read-only | tools.document_js |
| 163 | `js_set_document_script` | Edit a document JavaScript | — | tools.document_js |
| 164 | `form_set_script` | Set a field's JavaScript | — | form.prepare |
| 165 | `doc_export_office` | Export to Word, PowerPoint, HTML, RTF or Markdown | — | export.docx |
| 166 | `pdfa_verify` | Verify PDF/A | read-only | standards.pdfa |
| 167 | `print_readiness` | Print readiness | read-only | — |
| 168 | `pdfa_convert` | Save as PDF/A | — | standards.pdfa |
| 169 | `standards_remove_id` | Remove PDF/A or PDF/X identification | — | — |
| 170 | `action_list` | List actions | read-only | actions.wizard |
| 171 | `action_run` | Run an action | — | actions.wizard |
| 172 | `doc_compare` | Compare files | read-only | doc.compare |
| 173 | `doc_compare_report` | Compare report | — | doc.compare |
| 174 | `doc_compare_mark` | Mark differences as comments | — | doc.compare |
| 175 | `form_detect_fields` | Detect form fields | — | form.detect |
| 176 | `form_actions` | Field actions | read-only | form.prepare |
| 177 | `form_set_actions` | Set field actions | — | form.prepare |
| 178 | `js_enabled` | JavaScript on or off | — | — |
| 179 | `ocr_recognize` | Recognize text (OCR) | — | ocr.recognize |
| 180 | `ocr_words` | Words of a recognition (for review) | read-only | — |
| 181 | `ocr_review_apply` | Apply or discard reviewed OCR words | — | ocr.correct |
| 182 | `ocr_dictionary` | Read or update an OCR review dictionary | destructive | ocr.correct |
| 183 | `ocr_recognize_files` | Recognize text in multiple files | — | ocr.recognize_batch |
| 184 | `ocr_status` | OCR status | read-only | ocr.recognize |
| 185 | `doc_export_all_images` | Export all images | — | export.all_images |
| 186 | `doc_export_text` | Export text | — | export.text |
| 187 | `fill_sign_add` | Fill & Sign: type text or place a mark | — | sign.fill.text |
| 188 | `fill_sign_date_format` | Date format for Fill & Sign | — | — |
| 189 | `doc_create` | Create a PDF | — | — |
| 190 | `doc_reduce` | Reduce file size | — | optimize.reduce |
| 191 | `doc_initial_view` | Initial view | — | — |
| 192 | `doc_audit_space` | Audit space usage | read-only | optimize.advanced |
| 193 | `text_lines` | List text lines | read-only | edit.edit_text |
| 194 | `image_hit` | Hit test page artwork | read-only | edit.edit_text |
| 195 | `page_images` | List page images | read-only | edit.edit_text |
| 196 | `image_edit` | Edit an image | — | edit.edit_text |
| 197 | `image_save` | Save image as | destructive | edit.edit_text |
| 198 | `text_font_files` | List installed document fonts | read-only | edit.edit_text |
| 199 | `text_font_import` | Load document font | — | edit.edit_text |
| 200 | `text_fonts` | List document fonts | read-only | edit.edit_text |
| 201 | `text_prepare` | Prepare grouped text | — | edit.edit_text |
| 202 | `text_paragraphs` | List paragraphs | read-only | edit.edit_text |
| 203 | `text_edit_layout` | Measure text draft | read-only | edit.edit_text |
| 204 | `text_edit` | Edit text | — | edit.edit_text |
| 205 | `text_script` | Superscript or subscript | — | edit.edit_text |
| 206 | `doc_revisions` | List revisions | — | — |
| 207 | `doc_open_revision` | Open a revision | — | — |
| 208 | `doc_optimize` | Optimize PDF | — | optimize.advanced |
| 209 | `doc_flatten` | Flatten | destructive | — |
| 210 | `xfa_to_static` | Convert an XFA form to a static form | destructive | — |
| 211 | `edit_undo` | Undo | — | edit.undo |
| 212 | `edit_redo` | Redo | — | edit.redo |
| 213 | `command_list` | List commands | read-only | — |
| 214 | `command_run` | Run a command | destructive | — |
| 215 | `command_batch` | Run several commands | destructive | — |
| 216 | `doc_inspect` | Inspect open documents | read-only | — |
| 217 | `render_preview` | Render a preview | read-only | — |

## Not in this table

- Commands with no tool are UI/menu actions: save and print workflows, dialogs, page copy/cut/paste,
  view toggles such as `view.page_gaps`, and since v0.23.2 the page/zoom/rotate commands and
  `optimize.audit`. Check `command_list` (MCP) or `pdfcraft-cli run command_list …` before assuming
  a command has a headless entry.
- GUI-only surfaces: the Pages tool menu, Pin a tool, the Certificate Viewer, date calendars and
  choice lists inside forms, and Space Audit's dialog (its data is available headlessly as
  `doc_audit_space`).
