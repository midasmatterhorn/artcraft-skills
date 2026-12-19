# NoteCraft engine commands — 74 ids in 22 namespaces

Companion to `SKILL.md`. Generated from `docs/commands.md`, which a test keeps in step with
`crates/engine/src/commands.rs`; `notecraft-cli commands` prints the same 74 ids.

Every front end — the window, `notecraft-cli run`, the control channel's `engine.execute`
and the MCP `execute` tool — dispatches these ids. Parameters are `key=value` on the CLI and
a JSON object elsewhere. Required parameters are listed; optional ones are in `docs/commands.md`
and in the live `commands` output. A description ending "changes the tree" means the command
adds, moves, renames, colours or recycles nodes and therefore changes the notebook tree.

## `tree`

| Command | Required params | What it does |
|---|---|---|
| `tree.read` | — | List the notebooks, sections and pages. |
| `tree.refresh` | — | Reload the tree from disk. |

## `notebook`

| Command | Required params | What it does |
|---|---|---|
| `notebook.create` | name | New notebook (changes the tree). |
| `notebook.open` | path | Open a notebook or initialize an empty folder (changes the tree). |
| `notebook.close` | path | Put away a notebook without deleting it (changes the tree). |
| `notebook.check` | path | Check a notebook against the folder rules. |

## `node`

| Command | Required params | What it does |
|---|---|---|
| `node.create` | parent, kind | New section group, section or page (changes the tree). |
| `node.demote` | path | Make a page a subpage of its preceding sibling (changes the tree). |
| `node.promote` | path | Promote a subpage to its parent's level (changes the tree). |
| `node.move` | path, to | Move a page, section or section group into another notebook, section group, section or page (changes the tree). |
| `node.place` | path | Put a page, section, section group or notebook just before another, or last, where a drag drops it (changes the tree). |
| `node.copy` | path, to | Copy a page, section or section group into another notebook, section group, section or page (changes the tree). |
| `node.move_up` | path | Move a page up among its siblings (changes the tree). |
| `node.renumber` | path | Renumber the pages of a section or page ten apart, keeping their order (changes the tree). |
| `node.move_down` | path | Move a page down among its siblings (changes the tree). |
| `node.color` | path, color | Colour a notebook, section group or section (changes the tree). |
| `node.delete` | path | Recycle a page, section or group into its notebook's recycle bin, or permanently delete inside a protected section; optional `disposition=recycle|permanent` refuses a different outcome (changes the tree). |
| `node.title` | path, title | Rename the title of a node (changes the tree). |

## `section`

| Command | Required params | What it does |
|---|---|---|
| `section.set_template` | path | Set the template new pages in a section start from. |
| `section.merge` | path, into | Merge a section into another: its pages go after the other's, and the emptied section goes, a copy of it in the recycle bin (changes the tree). |

## `page`

| Command | Required params | What it does |
|---|---|---|
| `page.templates` | — | List the page templates, built in and saved: one line each, with the id, the category and the name, separated by tabs. |
| `page.from_template` | parent, template | A new page started from a template (changes the tree). |
| `page.save_template` | path, name | Keep a page as a template. |
| `page.remove_template` | template | Take away a page saved as a template. |
| `page.load` | path | Open a page. |
| `page.save` | path, body | Save a page. |
| `page.versions` | path | List saved page versions. |
| `page.version.restore` | path, id | Restore a saved page version. |
| `page.direction` | path | Which way a page reads. |
| `page.containers` | path | How a page's blocks are arranged in boxes. |
| `page.paper` | path | The paper a page is drawn on, the colour behind it and the colour of its lines. |
| `page.paper_size` | path | The sheet a page is written for: its size, which way it is turned and its margins. |
| `page.columns` | path | How wide the columns of a page's tables are, which tables have their borders hidden, how their cells are aligned and shaded, and which are merged. |
| `page.read_only` | path | Lock a page read only, or unlock it. |
| `page.justify` | path | Which paragraphs of a page are stretched to fill the column. |
| `page.transcript` | path, source, text | Prepare a reviewed transcript and preserve its source audio. |
| `page.attach` | path, source | Attach a file to a page. |
| `page.detach` | path, name | Take a file out of a page's folder. |

## `export`

| Command | Required params | What it does |
|---|---|---|
| `export.prepare` | path | Review portable export. |
| `export.write` | folder | Write reviewed export. |
| `export.cancel` | — | Cancel export. |

## `backup`

| Command | Required params | What it does |
|---|---|---|
| `backup.now` | — | Back up notebooks now into the backup folder, keeping the newest few of each. |
| `backup.list` | — | List notebook backups, newest first. |
| `backup.restore` | backup | Copy a page, section or group out of a backup into its notebook, or a whole backup in as a new notebook, never overwriting (changes the tree). |

## `recycle`

| Command | Required params | What it does |
|---|---|---|
| `recycle.list` | notebook | List recycled items in a notebook. |
| `recycle.restore` | notebook, id | Restore an item from a notebook's recycle bin (changes the tree). |
| `recycle.purge` | notebook, id | Permanently delete an item from a notebook's recycle bin (changes the tree). |

## `search`

| Command | Required params | What it does |
|---|---|---|
| `search.query` | q | Search all pages. |
| `search.spoken` | q | Search spoken words in recordings. |

## `tags`

| Command | Required params | What it does |
|---|---|---|
| `tags.find` | — | Find tagged notes. |

## `authors`

| Command | Required params | What it does |
|---|---|---|
| `authors.list` | — | Who changed the pages of the open notebooks. |
| `authors.find` | — | The pages one person changed. |

## `task`

| Command | Required params | What it does |
|---|---|---|
| `task.create` | path, title, folder | Make a follow-up task from a page: a calendar task file (.ics) with a due day and a link back to the page. |

## `calendar`

| Command | Required params | What it does |
|---|---|---|
| `calendar.events` | file | The meetings in a calendar file on one day. |

## `settings`

| Command | Required params | What it does |
|---|---|---|
| `settings.default_format.get` | — | Show the global default format. |
| `settings.default_format.set` | format | Set the global default format. |
| `settings.date_time_formats.set` | — | Set how NoteCraft displays and inserts dates and times. |

## `ribbon`

| Command | Required params | What it does |
|---|---|---|
| `ribbon.layout` | layout | Set the ribbon layout. |

## `ink`

| Command | Required params | What it does |
|---|---|---|
| `ink.draw_with_touch` | on | Choose whether a finger draws. |
| `ink.pencil_case` | — | Keep the pencil case: what is in it, whether it is out, where it stands. All params optional: `items` (contents in order, `pen=<kind:#rrggbb:tenths>\|eraser=<id>\|command=<id>` joined by `\|`; empty for none), `shown` (true/false), `place` (`x,y,vertical\|horizontal,left\|right\|top\|bottom\|none,open\|folded`; empty to place it afresh), `auto_fold` (true to fold after a tool is chosen). |

## `ocr`

| Command | Required params | What it does |
|---|---|---|
| `ocr.refresh` | path | Read the text and boxes of the pictures and handwriting in a page. A picture or drawing that cannot be read does not stop the others: the rest are read and kept, and the error names each one that failed. |
| `ocr.text` | path, picture | Give the printed text of a picture in a page. |

## `alt`

| Command | Required params | What it does |
|---|---|---|
| `alt.set` | path, picture | Write the alt text of a picture in a page. |

## `cloud`

| Command | Required params | What it does |
|---|---|---|
| `cloud.folders` | — | List the cloud storage folders on this machine (OneDrive, Google Drive, Dropbox, kDrive, Nextcloud, ownCloud, iCloud Drive). |

## `window`

| Command | Required params | What it does |
|---|---|---|
| `window.new` | — | Open another note window. |
| `window.quick-note` | — | Create a persistent Quick Note (changes the tree). |

## `open`

| Command | Required params | What it does |
|---|---|---|
| `open.page` | path | Find the page to show for a notebook, section group, section or page (changes the tree). |

## `voice`

| Command | Required params | What it does |
|---|---|---|
| `voice.start` | target | Start local reviewed dictation. |
| `voice.stop` | session | Stop capture and finalize dictation. |
| `voice.cancel` | session | Discard the voice session. |
| `voice.status` | — | Read voice lifecycle status without transcript content. |
| `voice.draft.set` | session, revision, text | Review and edit the local transcript. |
| `voice.retarget` | session, target | Choose a new insertion position. |
| `voice.commit` | session, revision | Insert the reviewed local transcript. |
