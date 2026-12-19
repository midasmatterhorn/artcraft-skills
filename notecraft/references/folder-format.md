# NoteCraft folder and page format — what an agent may write

Companion to `SKILL.md`. The authoritative document is `docs/folder-format.md`; this page condenses
what matters when an agent edits notebooks as files.

## Tree

```text
Notes/                          the notebooks folder (not a node)
  my-notebook/                  notebook            _node.toml
    work/                       section group       _node.toml
      projects/                 section             _node.toml
        project-x/              page                index.html + assets/
          index.html
          assets/diagram.png
          meeting-notes/        sub-page            index.md + assets/
            index.md
    ideas/                      section             _node.toml (format = "cmgfm")
      format-ideas/
        index.md
```

* A folder with `index.html` or `index.md` is a **page**; otherwise `_node.toml` names the kind
  (`notebook`, `section-group`, `section`).
* `assets` folders and folders starting with `.` are never nodes.
* Sub-pages nest to any depth; a page may hold content and children.
* A notebook is created with section "New Section 1" and page "Untitled page"; `empty=true`
  skips both.
* `notecraft-cli check NOTEBOOK` verifies the rules and exits 1 on problems.

## Page files

| Format id | File | Body |
|---|---|---|
| `html` (default) | `index.html` | everything inside `<body>`; the head is kept and `notecraft:updated` is refreshed |
| `cmgfm` | `index.md` | CommonMark + GFM after the front matter |

If a folder has both files, HTML wins and `check` reports it. Never rename the content file to
change the format: that converts the page implicitly and loses markup. Choose the format with
`node.create … format=…`, `settings.default_format.set`, or the `format` key of a parent
`_node.toml`.

HTML head metadata:

```html
<meta name="notecraft:id" content="18df6ffd89c4bdc00001">
<meta name="notecraft:order" content="10">
<meta name="notecraft:created" content="2026-10-17T21:58:31Z">
<meta name="notecraft:updated" content="2026-10-17T21:58:41Z">
```

Markdown front matter:

```markdown
---
id: 18df74d7835ef6240000
title: "Format ideas"
order: 10
created: 2026-10-17T23:27:25Z
updated: 2026-10-17T23:27:25Z
tags: []
---
```

Metadata keys: `id` (required, 20 hex chars, stable identity), `title` (fallback "Untitled page"),
`order` (siblings sort by it, new nodes get 10, 20, …), `created`/`updated` (UTC
`YYYY-MM-DDTHH:MM:SSZ`), reserved `tags`, the optional `anchors`, `sources`, `linked` keys for
paragraph links and Linked Notes, and `read-only`. Unknown keys are preserved.

`read-only: true` is the page lock (`<meta name="notecraft:read-only">` in HTML). Only the value
`true` locks. The store refuses its writes while it is locked — a body save, a title change, a
version restore — and locking fails on a page whose head cannot hold the line; unlock with
`page.read_only locked=false` (`crates/store/src/page.rs`).

## Text-style keys

A notebook may carry its own text-style configuration in its `_node.toml`: `style_preset` (a
preset id) and `style_overrides` (the encoded style set). The global equivalents live in the
settings file (`style_preset`, `style_overrides`, and the saved list under `style_presets`).
Write neither by hand; the Edit Styles dialog owns them (`crates/model/src/styles.rs`,
`crates/store/src/settings.rs`, `crates/store/src/ops.rs`).

## Embedded content in the body

* Equations: `<span class="math">$ E = mc^2 $</span>`; Markdown uses `$…$` and `$$…$$`.
* Diagrams: `<pre class="diagram">graph TD; A--&gt;B;</pre>`; `<pre class="mermaid">` and
  `<div class="mermaid">` are also read, and NoteCraft writes `class="diagram"`.
* To-do lines: a paragraph starting with `&#9744;` (open) or `&#9745;` (done).
* Attachments: relative links such as `<img src="assets/diagram.png">`. Every file in `assets/`
  is an attachment, linked or not.
* Tables use `<br>` for a cell line break; `<br data-nc-break="crlf">` and `…="cr"` preserve
  the original break bytes.
* Markdown subset: headings, paragraphs, bullet/numbered/task lists, block quotes, fenced code,
  tables, rules, images, bold, italic, strikethrough, inline code, links. Font size uses
  `<span style="font-size: Npt">` with N from 8 to 72.

## Boxes (free-form layout)

HTML:

```html
<div class="nc-box" data-x="40" data-y="20" data-width="320"
     style="position:absolute;left:40px;top:20px;width:320px">
<h1>Meeting</h1>
<p>Agenda</p>
</div>
```

Markdown: the same element after the front matter, with a blank line after the opening tag and
before the closing tag so the inside stays ordinary Markdown.

Rules: boxes are not nested; blocks stay in reading order; words outside every box belong to the
previous box or get a box at the top left; a page with no boxes is one column, and opening or
writing such a page adds none; `data-width` is at least 120; optional `data-background="1"` pins a
picture/printout box. HTML `style` is for browsers and ignored by NoteCraft.

## Hidden state — do not hand-edit

* `.notecraft/versions/` — page snapshots (≤50, 128 MB) plus `blobs/` and `files.txt`.
* `.notecraft/recycle-bin/` — recycled pages, sections and groups.
* `.notecraft/templates/<name>/` — pages saved as templates.
* `.notecraft/pens.txt` — the saved pen rack.
* `_protected.ncsafe` — a locked section's sealed content (`NCSAFE1\0`, Argon2id key,
  XChaCha20-Poly1305). `_protected.open` marks an in-progress unlock/seal.

Deleting or rewriting these by hand loses versions, recovery or a protected section. Use
`page.versions`, `page.version.restore`, `recycle.*`, `page.save_template`, `backup.*`.

## Limits and safe writes

* Page file over **50 MiB** refused; attachment over **512 MiB** refused.
* Pages are written to a temp file and renamed over the original, so a crash cannot leave half a
  page.
* Export refuses more than **4096 files**, **256 MiB**, depth **64**, symlinks, or references
  outside the exported scope (`crates/store/src/export.rs`).
* A page with the same `id` as another in the notebook is a `check` problem; never invent ids by
  hand — create pages through commands.

## Names and sync rules

* Forbidden characters: `" * : < > ? / \ |` and control characters; no leading/trailing space,
  no trailing dot.
* No Windows reserved names (`CON`, `PRN`, `AUX`, `NUL`, `COM0`–`COM9`, `LPT0`–`LPT9`), no
  `desktop.ini`, `.lock`, `_vti_` or names starting with `~`.
* At most 255 characters per name; generated folder names are cut to 40.
* Two names in one folder may not differ only by case; generated names are made unique ignoring
  case.
* Keep the whole path from the sync root under ~400 characters.
* Names are the slug at creation; later renames change the title in metadata, not the folder.

## Protected sections

A protected section is `_node.toml` (with `protected = true`) plus `_protected.ncsafe` while
locked; the pages, ink, attachments and versions are inside the sealed file. A backup copies only
`_node.toml` and `_protected.ncsafe` from it. An agent without the password cannot read or edit the
content; do not attempt to parse or rewrite the sealed file.
