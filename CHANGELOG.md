# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.7.88] — 2026-12-07 — HTML export: a frame in the live app is a frame in the export (#166)

### Fixed

- **HTML export: what is a frame in the live app is a frame in the export (#166).** `st_html(html,
  height=N)` draws its fragment in a frame of its own in the live app, but the export pasted it into the
  page. A size in `vw` then followed the window instead of the frame, the fragment's ids met those of the
  other fragments (three AI4SIA button groups all had `d0`: every button opened the first document), and
  its scripts and theme were no longer isolated. `st_html` now decides once — frame or page, height,
  base, light scheme, section spacing and zoom (`html_render`) — and the live app and the export both
  read that decision, so they cannot differ: a frame is exported as an `<iframe srcdoc>` of the same
  height and document, with the rights of Streamlit's own frame (scripts, clipboard, new tabs,
  downloads). No option to set. Checked in Chromium, Firefox and WebKit on an exported page with two
  button groups and a `16vw` size. TikZ diagrams without an explicit height, frames in the live app,
  are now frames in the export as well.

## [0.7.87] — 2026-12-06 — stx release deploys with POST /deploy (#165)

### Fixed

- **`stx release` deploys with `POST /deploy` (#165).** A newer Coolify answers `GET /deploy` with
  HTTP 405 ("This endpoint has changed to a POST request"): `setup --domains --deploy`, `rebuild` and
  `setup --migrate` stopped there. The other actions stx uses (start, restart, stop) were already POST.

## [0.7.86] — 2026-12-06 — Coolify domains past 2048 characters (#164)

### Fixed

- **`stx release setup --domains` past 2048 characters of domains (#164).** Coolify's API refuses a
  longer list (HTTP 422); with 44 sites, the static application needed 2213. Past the limit, the
  domains are now written in Coolify's database over ssh, as `stx release rebuild` does for the
  Dockerfile, with the API's checks (format, duplicates, a domain held by another application), the
  domains and labels in place kept under `<root>/domains/`, and the value read back. Coolify reuses the
  labels it keeps at each deployment: they are emptied, so the next deployment makes them again from
  the new domains (it needs Coolify to manage the labels: "Container Labels: Readonly" on).
  `--dry-run` tells each list's length past the limit; `setup --migrate` goes the same way. In
  Coolify's interface, the other settings stay editable, but a list past 2048 characters cannot be
  edited there.

## [0.7.85] — 2026-11-22 — line-height presets and space between list items (#158, #159)

### Added

- **Line-height presets: `s.text.leading`** (#158). Text styles had no
  line-height, so projects wrote `ns("line-height:…;")` by hand. Four
  unitless presets now scale with the font size and compose with any size:
  `tight` 1.1, `snug` 1.25, `normal` 1.4, `relaxed` 1.6, e.g.
  `s.Large + s.text.leading.snug`. New export `Leading` in
  `streamtex.styles`. Nothing changes for text that does not use them.
- **Space between list items: `st_list(item_gap=…)`** (#159). `st_list` had no
  way to spread its items apart; projects added a `padding-bottom` to
  `li_style` by hand. `item_gap` adds the same space above every item but
  the first: a number is read as `em` of the item's font size
  (`item_gap=0.6`), a string is any CSS length (`item_gap="12px"`). Nested
  lists keep their own spacing. Measured in Chromium with `s.Large` items
  and `item_gap=1`: +64 px between items live, +65 px in the HTML export.
  Default `None`: nothing changes.

## [0.7.84] — 2026-11-15 — the sidebar search box reads in every theme

### Fixed

- **The sidebar search box reads in every theme** (board rch, 2026-11-15).
  On published sites with a dark theme, the text typed in the search box
  took the theme's light text colour on a white fallback background: white
  on white (contrast 1.16), since 0.6.29, and Dark Reader left it so. In
  the live app the box set no colour at all and relied on the browser's.
  The box now takes the panel's own colours, live and in the export:
  transparent background, inherited text, border, hint and focus drawn
  from the text colour. Measured in Chromium, theme light, dark or none,
  system light or dark, with and without Dark Reader: contrast 8.9 to 15.9.
  Published sites change when they are published again.
- **`TOCConfig(search_placeholder=…)` is used** (board rch). The hint of
  the search box was always "Search...", live and in the export; it is
  now the configured text (default unchanged).

## [0.7.83] — 2026-11-11 — a page turn no longer waits for git (#157)

### Fixed

- **A page turn no longer waits for git** (#157, board t157s, 2026-11-08).
  With `[book.defaults.source] live = "on"`, every rerun of the live app
  named the release by running `git rev-parse` and `git status` (kept 10 s
  only); in a paginated profile each page turn is a rerun, and `git status`
  over a large repository synced by Dropbox (7364 tracked files, 2780 media)
  took seconds — the slide waited. The commit is now read from `.git`
  itself (HEAD, the branch's ref or `packed-refs`, worktrees followed), in a
  few milliseconds, without running anything; the `+` marking modified files
  is gone (`release 1a2b3c4d`). Published sites are unchanged: their name
  comes from `stx release`.

## [0.7.82] — 2026-11-08 — where each slide is written, copied in one gesture from the marker bar (#157)

### Added

- **Where each slide is written, copied in one gesture** (#157, board t157,
  2026-11-08). Every stop records its **source** when it is registered —
  `marker_entries()[i]["source"] = {"file", "line", "entry", "rank", "of",
  "key"}`: the file and the line of the `with st_slide(...)` /
  `st_marker(...)` / `st_slide_break()` call (the first frame outside the
  library and `contextlib`; a call on several lines gives its first line; a
  loop gives one line and several ranks), the book entry, the rank among
  the stops of that file in that entry and the key `<file without bck_>#<rank>`
  — the map and the keys of all-trainings' `slide_map.py` (measured on
  GAI4AS21H: the 407 slides give the same file, line and rank). Nested block
  lists (`st_sequence`) give the atom's file, not the list's.
- In the floating marker bar, with the setting on: **Option-click on the
  counter** `n / N`, a **click on the footer's** `Slide n / N` or
  **Ctrl+Option+Cmd+L** copies the line of the slide shown —
  `GAI4AS21H/slides · 5/407 · content/atoms/bck_trainer_ng_who.py:33 ·
  trainer_ng_who#1 · « Qui ? » · release da8a1dde` (the document is the
  book's folder; the release is the published release, or locally the short
  commit with `+` when tracked files are modified); **Cmd-click on the
  counter** or **Ctrl+Option+Cmd+O** opens the file at that line in the
  editor (**Cursor** by default, `cursor://file/{abs}:{line}`), in the live
  app run on this computer. A plain click on the counter keeps its role
  (jump to a slide; the marker list in the export). Proven in Chromium from
  the live app's sandboxed component frame (real clipboard, real
  navigation) and in the export.
- **Two independent settings, both off by default**:
  `st_book(source={"live": "on", "html": "on"})`, `SourceConfig`, or the
  table `[book.defaults.source]` of `stx.toml`; the keys, the clicks, the
  editor address, the document name and the project helpers to skip are
  settings too. `STX_SOURCE_LIVE`, `STX_SOURCE_HTML`, `STX_SOURCE_COPY_KEY`,
  … override the book for one run or one export, and
  `stx export html --source on|off` for one export. **Off, the pages are
  those of before**: the GAI4AS21H export is byte-identical to 0.7.81's
  (407 files).
- **Published sites carry nothing unless their target says so**: the
  snapshot of `stx release` gets `stx-published.json` (the release name and
  the target's `source` settings, `"off"` unless the target in
  `.stx-release.json` has `"source": {"live": "on"}` or `{"html": "on"}`);
  it wins over the book, so a book left `"on"` for local work publishes no
  file path. `STX_SOURCE_*` of the publishing shell no longer reaches the
  export (as `STX_PASSWORD`); `--html-env STX_SOURCE_HTML=on` still can.
- `stx.SourceConfig`, `stx.get_source_config()`.

### Fixed

- **A table in `[book.defaults]` broke every default of a published site**:
  the snapshot's `stx.toml` (0.7.81) wrote each value as JSON, and a table
  (`[book.defaults.source]`) became `source = {"live": "on"}` — not TOML,
  so the whole file was unreadable and every `[book.defaults]` key
  (`stage = false` included) was lost. A table now gets its own header.
- The docstring of `st_book(stage=)` still announced a link in the HTML
  export (removed in 0.7.81).

## [0.7.81] — 2026-10-29 — stage mode for the live app only, a way out, [book.defaults] on published sites (#105)

### Fixed

- **The stage is for the live app only** (#105, NG via all-trainings,
  2026-10-29): 0.7.80 also put a "Stage 1920×1080" link and the stage
  script in every HTML export (238 of the 243 HTML files of gai4as-slides).
  The HTML export now carries neither; the link stays under the zoom
  controls of the live app.
- **The stage can be left**: the stage tab had no way back and kept
  `?stage=` in its address, so a reload brought it back, and the page
  inside the stage showed its own Stage link, which opened more stage tabs.
  The stage's bar now has **Exit stage**, which brings the tab back to the
  page without the stage (a link of the page itself: from the sandboxed
  component frame, a script may not navigate the tab). The frame loads the
  page with `stage_frame=1` and shows no Stage link.
- **`[book.defaults]` reaches published sites**: `stx release` snapshots the
  site's paths, not the project's `stx.toml`, so `st_book` found no
  `[book.defaults]` in the export nor in the live process — `stage = false`
  (or any other key) never applied on a published site. The snapshot now
  gets a `stx.toml` holding only the `[book.defaults]` of the project's
  (at the published commit), never its packs, design system or release
  settings; a `stx.toml` listed in `[release] snapshot` is kept as is.

### Removed

- `enrich_export_html(stage=...)` and `streamtex.stage.export_stage_js()`
  (added in 0.7.80, used only by the export).

## [0.7.80] — 2026-10-29 — glossary, stage mode, two fixes from all-trainings (board vague4, wave 4b: #12, #105)

### Added

- **Glossary: `gloss("LLM")` and `st_glossary()`** (#12, board vague4
  t12=g1): a term is defined once and its definition shows wherever it
  is used. `st_book(..., glossary_sources=["glossary.yaml"])` loads YAML
  or JSON (`LLM: Large Language Model`, or `LLM: {title: ..., note:
  ..., abbreviation: ...}`) and the `@glossary{...}` entries of a `.bib`
  (those given in `bib_sources` too). `st_write(s.big, "How ",
  gloss("LLM"), " models learn")` underlines the term with dots; its
  definition (title in bold, then the note) shows under it on hover and
  on keyboard focus, in CSS only (`default.css`), so it works live and
  in the exported HTML. In print the definition is hidden and the
  underline stays; `st_glossary(title="Glossary", only_used=True,
  toc_lvl=...)` gives the alphabetical list (anchors `gloss-<key>`),
  and remembers the terms used on other pages in paginated mode.
  `gloss("LLM", text="large language models")` changes the words shown.
  An unknown key gives `[key?]` and a warning, or a `KeyError` with
  `GlossaryConfig(strict=True)` (`glossary_config=`).
  The terms live in their own `GlossaryRegistry`: they take no citation
  number and never appear in `st_bibliography()`. TOC labels and marker
  names leave the definition out ("How LLM models learn").
  New exports: `gloss`, `st_glossary`, `load_glossary`,
  `GlossaryConfig`, `GlossaryRegistry`, `get_glossary_registry`,
  `reset_glossary_registry`, `set_glossary_config`,
  `get_glossary_config`. PyYAML, already installed through
  `mermaid-py`, is now a declared dependency.
- **Stage mode** (#105, board vague4 t105=e1): a document lays itself
  out against the window (`vw`, `vh`, slide breaks), so an author on a
  16:10 laptop never saw the 1920×1080 projector's layout. The stage
  renders the document in an `<iframe>` of the chosen size — the one
  construct that gives a page a viewport of its own — scaled to the
  window, centred, with black bands, a scale readout and a Full screen
  button, like Chrome's device mode. A **Stage 1920×1080** link under
  the zoom controls (Settings) opens the current page on the stage in a
  new tab; the HTML export's sidebar has the same link, so it works on a
  published site with the same password cookie. The URL opens it too:
  `?stage=1920x1080` (`?stage=1` takes the document's size). The frame
  loads the same URL without `stage`, so `?marker=`, `?lang=` and
  `#anchor` deep links pass through, and it gets the keyboard focus, so
  the arrow keys turn the slides. `st_book(stage=(1920, 1080))` sets the
  size per document (`[w, h]` or `"WxH"` too, also in `[book.defaults]`);
  `stage=False` removes the link. Measured in Chromium, window 1000×600:
  inside the frame `innerWidth × innerHeight` = 1920 × 1080 and a
  50vw × 50vh box 960 × 540 px, frame scaled to 0.52; on a copy of
  all-trainings (gai4as slides, 446 slides) at 1728×1117: 1920 × 1080
  at 0.9, → goes to slide 2.

### Fixed

- **`stx styles dump --check` no longer judges the generic `s.project.*`
  examples** of the installed references against the project's own
  styles (all-trainings, 2026-10-29: 37 false drifts with
  `--styles shared.styles`); an `s.xxx` placeholder is left out too.
  Measured on a copy of all-trainings with today's profiles: no drift.
- **`stx release publish` and `limit` check that the target's containers
  run before the export**: a publish sent to the wrong target (`local`,
  no container) exported for 25 s and then failed at the first reload
  ("No such container: stx-static"). It now stops at once and names the
  containers, with `stx release local up` for a local target.

## [0.7.79] — 2026-10-29 — styles reference from the code, bibliography over slides, SSH retry (board vague4, wave 4a: #6, #23, #152, #154)

### Added

- **`stx styles dump`** (#6, board vague4 t6=d1): Claude writes blocks
  from references written by hand, which drift from the style code and
  never listed the project's styles. The command walks `StxStyles` and
  the project's `Styles` (`custom/styles.py`, or the module named by
  `[claude] styles = "shared.styles"` in `stx.toml`), resolves every
  `var(--stx-X, fallback)` against `default.css` on desktop, tablet and
  mobile, takes the indexed scale from `compute_scale()`, and writes
  `.claude/references/streamtex_styles_api.md` (read-only): shortcuts,
  named sizes, the pt scale, the indexed scale, the other styles, the
  project styles. `--format full` gives each style's CSS; `-o -` prints.
  `--check` reports the drifts and exits 1: a fallback or a shortcut
  docstring that differs from `default.css`, an indexed scale in
  `default.css` that differs from `compute_scale()`, an `s.xxx` cited in
  `.claude/references` or `.claude/commands` that does not exist (a name
  the same file defines with `Style(...)`, `s.text_*`, and a line saying
  the name "does not exist" are left out). The profile's citations of
  styles that do not exist were fixed in streamtex-claude.
- **`stx claude install`, `update` and project sync write that
  reference** (#6): after the read-only copies, and again only when the
  streamtex version or one of its inputs (default.css, the style
  modules, the project's styles file) changed. It is never pruned;
  removing a project-mode profile removes it. A project styles file
  that fails to import gives a warning and the library part.
- **`st_bibliography(chunk_size=N)`** (#23 part 2, board vague4 t23=b1):
  at most N entries per slide, a `st_slide_break()` between chunks
  (`slide_break_config=` sets it), the title repeated with its rank
  ("References (2/5)"), the numbering going on, and the table of
  contents getting the plain title once. Without `chunk_size`, nothing
  changes.

### Changed

- **`stx release`: an SSH connection cut while opening is tried again**
  (#152, board vague4 t152=r1). Measured on 2026-10-29: 30 plain
  connections opened in 7 s, the 20th and every next one cut for about a
  minute; the server's log shows them reset by the client's side while
  the client sees the server reset them — a network device on the way,
  not sshd (`MaxStartups` only counts simultaneous connections) nor the
  firewall. `Target.sh`, `rsync` and `write` now retry such a failure
  (`kex_exchange_identification`, `Connection reset/closed by … port N`)
  after 5, 15, 30 and 60 s with a message; a command that ran and failed
  is not run again. Replayed with the retry: 30 connections out of 30.

### Documentation

- **The live face's `/app/static/` media stay public** (#154, board
  vague4 t154=m3): served without the password, even on a protected
  site (no listing; whoever has a file's exact address can download
  it). Measured: a protected site's file downloads without a session,
  and the HTML face of 6 sites links 1,094 downloads there. Kept so on
  purpose and written in the deploy manual and cheatsheets; nothing
  changed on the server.

## [0.7.78] — 2026-10-28 — rebuild without a paste, skew resolved, links to other sites checked (board vague3, wave 3: #150, #149, #155)

### Added

- **`stx release rebuild` for an application built from a Dockerfile kept
  in Coolify** (#149, board vague3 t149=p1): Coolify's API refuses to
  replace that Dockerfile, so the rebuild of such a live (or static)
  application meant `stx release setup --show live`, a paste in
  Coolify's interface, Save, Redeploy. `rebuild` now writes today's
  Dockerfile where that interface does — the column
  `applications.dockerfile` of Coolify's database (`coolify-db`, or the
  target's `coolify_db`), over ssh — after showing the difference with
  the one in place, which is kept under `<root>/dockerfiles/`. The
  written Dockerfile is read back and must be the same, then the
  application is rebuilt and its streamtex checked against
  `stx-version`. `--dry-run` shows the difference and writes nothing;
  `--restore` puts back the last Dockerfile kept, then rebuilds. A
  database that refuses the request (Coolify changed) stops it with a
  message that names the paste as the way out. An application built from
  the repository is rebuilt as before.
- **Links to another site's files are checked** (#155, board vague3
  nouveaux=n1): with `media_per_site`, a file is kept by the site whose
  export links to it, but a link to `https://<other site>…/app/static/x`
  is served by that other site, and only while it keeps the file.
  `publish` now records, per site, the export's links to the files of
  another site of the project (`foreign_links` in `.stx-release.json`),
  and, after all its sites, checks in the live container that each
  file is served by the site its address names; the files that would
  answer 404 are named. `stx release media-report` lists those links.

### Changed

- **The skew mark is said resolved** (#150, board vague3 t150=s1): a site
  published with `--allow-skew` stays marked `(skew)` in
  `stx release status` until it is published again. When the gap was one
  of version only (not a working copy ahead of its tag), publish now
  records the exporting version (`skew_version`), and status shows
  `(skew, resolved: the live image runs X)` once the live image runs it.
  The mark is never erased; status only reads. Sites published before
  this version keep a plain `(skew)`.
- The skew message names `stx release rebuild` for every target.

## [0.7.77] — 2026-10-28 — media per site keeps the files the HTML export links to (#142)

### Fixed

- **Media per site forgot the files offered by a link** (#142, reported
  by all-trainings): a download link of the HTML export
  (`href='https://<site>…/app/static/downloads/x.zip' download`) stays a
  link, its file is not copied into `data/`, so `media_per_site` would
  have dropped it (gai4as-practice: 1076 such files, every download of its
  project sheets). Every file the export links to under `app/static/`
  (link, image, video, CSS `url()`; full address or not; any site) is now
  kept, and `stx release media-report` counts them apart ("linked by it").

## [0.7.76] — 2026-10-28 — media per site on the live face (board media1, wave 2: #142)

### Added

- **Media per site on the live face** (#142, board media1):
  `[release] media_per_site = true` makes each site's live face serve
  under `/app/static/` only the files its site uses, instead of its whole
  static folder (in all-trainings, every document's `static` is the
  shared `assets` folder: 2777 files, 1.1 GB, served to every site). Kept:
  the files its HTML export shows, found again in the static folder by
  their content, and the files named by `media_keep` globs (`[release]`
  for every site, a site's table for that site). Each release holds a
  folder `.stx-served` of links to them; the router's link follows the
  release, so a rollback to an earlier release serves its whole folder
  again. The code is unchanged: a block reading a file still finds it. A
  site without an HTML face keeps its whole folder. Off by default.
- **`stx release media-report SITE [--list kept|dropped]`** (#142):
  exports SITE's HTML from the commit, on this machine, and shows what
  its live face would serve: the files kept (by the export, by
  `media_keep`), those no longer served, and the files named in the
  site's own files that would not be kept. Nothing is sent.

## [0.7.75] — 2026-10-28 — stx release remove, slides of a page in presentation mode, one click on Generate (board ordre1, wave 2)

### Added

- **`stx release remove SITE [--yes] [--force]`** (#143): takes a site off
  the server — stops and removes its supervisord program, drops its line
  of `ports.map`, reloads the web servers, removes its folders on both
  faces and its entry in `.stx-release.json`. It shows what it will remove
  and asks first; it refuses a site still declared in `stx.toml` unless
  `--force`. No other site is touched and the project's media stay. The
  domains are left to `stx release setup --domains` (it redeploys both
  applications): `remove` prints the command.

### Fixed

- **Presentation mode: the slides of a page holding several slides were
  out of the window** (#153): with `enforce_ratio` (the default) the page
  was clipped at the screen's height and centred, so its first slide sat
  above the screen and the next below it (measured: titles at -205 px and
  796 px in an 800 px window; already so in 0.7.65). Such a page now grows
  and scrolls as without presentation mode, and the navigation shows each
  slide (titles at 429 px and 458 px). A page of one slide keeps the
  clipping.
- **The first "Generate" of a session needed a second click** (#151): in
  a paginated book with the scope "Full document", the panel rebuilt the
  full document, then reran the app, and a form counts as submitted on one
  run only, so nothing came out. The request is now carried over the rerun:
  one click gives the file (reproduced with AppTest: 2 clicks before, 1
  after; the file holds the whole document).

## [0.7.74] — 2026-10-28 — stx release safety points (board ordre1, wave 1)

### Added

- **`[release] verify = "module:function"`** (#144): the project's own
  check of each site's HTML export, called after the export and before
  anything is copied, in the project's environment, as
  `verify(site_name, html_dir)`. `None` accepts; a message, `False` or an
  exception refuses, and the publication stops while the site keeps
  serving what it served. Not called by `stx release limit` (a partial
  export) nor for a live-only site.
- **`stx release setup --domains --dry-run`** (#145, G9): shows, for each
  application, the domains it would get against those it has (added,
  removed), and writes nothing.
- **A guard in `auto-tag.yml`** (#3): no upload to PyPI for a version whose
  `CHANGELOG.md` has no `## [x.y.z]` entry, or an empty one; the same rule
  runs in the tests (`tests/test_changelog.py`).

### Changed

- **`stx release publish` with no site and no group now stops** (#145,
  G10): name the sites, a `--group`, or pass `--all` to publish every site
  not marked explicit. A forgotten argument republished every site.

### Fixed

- **The check after the switch logged in with an expired password**
  (#145, G12): it used the first password of the list, even past its end
  date, saw `HTTP 401` and put the previous release back. It now uses the
  first password still valid (by the login service's day); when every
  password of the HTML face has expired, it says so. `stx release status`
  reads with a valid password too.
- **An editable streamtex ahead of its tag passed for the released
  version** (#145, G15): with an editable library, the skew check also
  compares `HEAD` with the tag `v<version>` and reports the commits ahead
  in `streamtex/`, or a missing tag.

## [0.7.73] — 2026-10-28 — slide notes in downloaded files

### Added

- **`SlideNote(downloads=…)`** (board `note5`): whether a note goes into a
  file downloaded from the app ("Download as…", HTML and PDF) — `always`
  (default), `never`, or `choice`: a box "Slide notes (watermark…)" in the
  panel, ticked by default. The published HTML always carries the note.
- **A `pdf` mode** for a note's text: the PDF shows it, else the `html`
  text, else `default`.
- **A `\n` in a note's text starts a new line**, whatever the place (a
  watermark on several lines needs no CSS).

### Fixed

- **A downloaded or auto-exported PDF lacked the notes' rules** (0.7.72):
  it would have shown a note's texts for every mode one after the other.
  It now carries them and shows the `pdf` texts.

## [0.7.72] — 2026-10-28 — slide notes the designer places

### Added

- **`set_slide_notes(SlideNote(…), …)`** (board `note3`): one or several
  notes, each set by the document's designer.
  - **place**:
    - in the slide, drawn with every `st_slide` in the app and the HTML:
      `below` (the 0.7.70 line), `above`, `left` and `right` (vertical
      text, read from top to bottom), `across` (a watermark);
    - fixed on the screen, drawn once per page in the app and the HTML:
      `screen-top`, `screen-bottom` (above the presentation bar when there
      is one), `screen-left`, `screen-right`;
    - in the presentation bar, in the app only (the HTML has no bar):
      `bar-after-title`, `bar-title`, `bar-before-counter`.
  - **text per display mode**: a text, a leaf `{"en": …, "fr": …}`, or a
    dict of modes — `slides` (the app, paginated), `document` (the app,
    continuous), `html`, `phone` (under 600 px), `default` — whose values
    may be `None` (no note in that mode); a missing mode takes `default`.
  - **`opacity`** and **`style`**, with defaults by place (a line 0.7, a
    watermark 0.08).
  - **`layer`**: `under` (default) draws the note beneath the content, so
    that a text placed over it hides it (NG's decision); a link stays
    clickable through a transparent copy above it. `over` draws it above.
  - `link=` as in 0.7.70.
- `SlideNote`, `get_slide_notes()`.

### Changed

- **`set_slide_note(text, link=)`** (0.7.70) is now the note
  `SlideNote(text, place="below", opacity=1)`: same place and look, drawn
  under the content. `get_slide_note()` returns the first note.
- Every exported HTML file carries the notes' rules and the notes fixed on
  the screen (each page file of a paginated export too).

### Notes

- A slide place follows the box of `SLIDE_CONTAINER` (80vh high, 10vh
  margins): under a slide taller than the screen, it follows the box.
- `screen-left` sits at the window's edge: under an open sidebar (the
  app's or the HTML's) it is hidden, as any note under the content.

## [0.7.71] — 2026-10-28 — the note's link keeps the reader's language

### Fixed

- **The link of `set_slide_note(link=…)` and `marker_href()` lost `?lang=`
  and the app's other parameters** whenever the book exports
  (`st_book` fills its export buffer at every render), so a French reader
  landed on the legal notice in English (reported by all-trainings,
  2026-10-28). The link now always keeps the app's parameters; an exported
  file reads `?marker=` and ignores the rest. Outside a session (the `stx`
  CLIs) the link is the marker alone, as before.

## [0.7.70] — 2026-10-28 — a note at the foot of every slide

### Added

- **`set_slide_note(note, link=, style=)`** (board `note1`): a note closes
  every `st_slide`, declared once in `book.py`, in the app and in every
  HTML export. *note* is a text or a leaf `{"en": …, "fr": …}` (the
  module's language), drawn as one small grey line — a link to the marker
  *link* if given, opened in a new tab so that the reader keeps the slide —
  or a function that draws the note itself. A text note sits just under
  the slide box, in its bottom margin, and adds no height: no existing
  slide moves. With `box=False` the note follows the content. Stored per
  session, like `set_slide_container`: two modules served by one process
  keep their own note. `SLIDE_NOTE_STYLE` is the default look.
- **`st_slide_note()`** draws the same note on a page without `st_slide`.
- **`marker_href(key)`**: a link to a marker that works in the app
  (`?marker=key`, keeping the app's other parameters such as `?lang=`) and
  in the exports.

### Changed

- **A link `?marker=`, `?slide=` or `?page=` on a page of the paginated
  HTML export** points at the entry file (or the continuous file), which
  knows every page. The page file already forwarded such a link (measured
  on 2026-10-28); the entry file is the address the export guarantees.

## [0.7.69] — 2026-10-26 — after all-trainings' switchover

All-trainings switched to `stx release` on the evening of 2026-10-26; this
release fixes what the switchover found.

### Changed

- **`stx release passwd` restarts no site process.** The login service reads
  the records, so a participant of the live face stays connected; only a
  site whose program changed restarts (`supervisorctl update`). Changing a
  password during a course no longer cuts the live face of every site.

### Added

- **`STX_PASSWORDS_FILE`** names another passwords file (relative to the
  project root, or absolute) for every `stx release` command: a rehearsal
  with dummy passwords leaves the real `.stx-passwords.toml` in place.

### Fixed

- **A local target on macOS**: macOS's own rsync (openrsync) stops on an
  assertion with `-H` and `--link-dest` together when the export holds hard
  links. On a local target with openrsync, `-H` is dropped and
  `--link-dest` kept.

- **`stx release status` crashed** (`KeyError`) on a site whose session
  level had no known cut, for example right after `import` and
  `convert-passwords` (reported by all-trainings, 2026-10-26). It now
  reports the gap and names `stx release passwd SITE` to make the cut.
- **`import` takes the prototype's cuts over** (its `views` and `limits`)
  as `cuts`, and no longer takes its `last`, whose meaning differs.
- **A limit rollback without previous levels is refused**, and no rollback
  ever removes the levels in service: removing them would have shown every
  slide to every session.
- **A listing of the releases that fails** (an SSH connection cut, for
  example) stops the export of cuts instead of re-exporting what is served,
  and prunes nothing.

## [0.7.68] — 2026-10-26 — a rollback that cannot break a site

### Fixed

- **`stx release rollback` refuses a previous release that is no longer on
  the target.** It checks each face, and the HTML cuts of the previous
  levels, before switching; if one is missing, it says which and changes
  nothing. After `stx release import`, the prototype's pruning may already
  have removed the previous HTML export (seen by all-trainings on
  2026-10-26): switching to it would have broken the site.

## [0.7.67] — 2026-10-26 — a level per session

### Added

- **A level per session on the HTML face** (#148). This is the model of the
  all-trainings prototype (its boards acces1 to acces3), in `stx release`.
  - **One line per session** in `.stx-passwords.toml`:
    `html = [ { seance = "S1027", mot = "…", limite = 120, fin = "2026-12-31" }, … ]`.
    The English keys `label`, `password`, `limit` and `until` are accepted too.
  - **The levels:** `limite = N` gives slides 1 to N (the block of slide N
    whole), `"all"` gives everything, and a session with no `limite` sees a
    "not open yet" page (fr/en).
  - **The other forms** (a string, pairs, a table) give every label the
    site's level (`stx release limit SITE N`), else all the slides.
  - **`[admin]` and `full = [...]`** see all the slides.
- **Scheduled openings** (#148). For example,
  `limite = [["2026-11-10T09:00", 50], ["2026-11-10T14:00", "all"]]`, in
  the local time of the machine that publishes. The login service reads the
  schedule at each page, so a level changes by itself, with no program on the
  server; the cuts are exported beforehand.
- **`stx release limit SITE N|all|none --label L[,L…]`** (#148).
  - **It writes `limite`** on those sessions' lines, in the site's own
    section, and nothing else; the file is parsed again before it is
    written.
  - **Then it applies the level** from the published release: no password
    rewritten, the live face untouched. Open sessions see their new level on
    their next page.
  - **Without `--label`**, it sets the site's level, as in 0.7.65.
- **`stx release passwd`** applies the levels written in the file too.
  **`auth-status`** shows each session's level, `[not open yet]` included.
- **`convert-passwords`** reads the prototype's session lines as they are,
  checks that every session keeps its password, end date and level, and
  writes one session per line.

### Changed

- **One export per distinct level.** Each cut is kept as
  `releases/<release>-s<last slide>`, hard-linked to the whole release, and a
  cut already on the server is not exported again.
- **The login service's interface is now number 3.** It reads
  `sites/<site>/levels` (one line per label: `current`, `closed`,
  `releases/<name>`, or a schedule) and answers the folder in `X-Stx-View`;
  nginx serves it, or the "not open yet" page.
  - Without a `levels` file, everyone sees `current`.
  - A label missing from the file is closed.
  - The `limited` link and the `full` file of 0.7.66 are gone; `full = [...]`
    stays in the password file and means `limite = "all"`.
- **`rollback` after a limit** brings back the previous levels file, and says
  that `.stx-passwords.toml` still holds the new levels.
- **`status`** checks every level in force as a visitor and lists the
  levels.
- **One shared SSH connection** for every command and copy of a run
  (`ControlMaster`, socket `~/.ssh/stx-cm-%C`). The server resets new
  connections beyond about 18 in a burst (reported by all-trainings on
  2026-10-26); a `passwd` over 36 sites would have been cut off.

### Migration

- **Server configuration.** Run `stx release server-config`: it sends the new
  nginx configuration and the "not open yet" page (`closed.html`).
- **Coming from the prototype:**
  1. `stx release import`;
  2. `convert-passwords`;
  3. `stx release passwd`, which writes every `levels` file and exports the
     missing cuts — the cuts the prototype already made, under the same names,
     are kept;
  4. **then** `server-config`.

  Before `passwd`, a site without a `levels` file would show `current` to
  everyone.

## [0.7.66] — 2026-10-26 — one admin password, one login, full or limited

### Added

- **`[admin]` in `.stx-passwords.toml`: one administrator password for every
  site** (#147).
  - **Added everywhere.** Its entries are added to the passwords of every face
    of every site, never in place of them. An open face stays open. A face
    with no other password belongs to the administrator alone, for example a
    live face kept for the trainer.
  - **Changed in one place.** `stx release passwd` applies it to every
    published site without republishing. Changing it closes only the
    administrator's sessions.
  - **No rule on what a password contains.** Only what the login screen could
    never match is refused, as before: an empty password, whitespace, two
    labels sharing a password in one list (so a participant's password cannot
    be the administrator's), more than 32 entries.
- **One login opens every site that holds the same password** (#147). The
  session cookie is set for the domain the sites share. A site accepts it when
  its own records hold the same label with the same password:
  - the administrator logs in once per face for every site;
  - a password given to a group of sites opens them all;
  - a password of one site stays valid on that site only;
  - a stolen cookie gives no more than the password itself.

  The cookie name ends with a tag of the server key
  (`stx_session_<tag>`), so two projects sharing a domain never overwrite each
  other's session. The live face and the HTML face keep one session each.
- **Full or limited, per password, on the HTML face** (#147).
  - **Two releases.** A site with a slide limit keeps both: `current` (all the
    slides) and `limited` (`<release>-s<last slide>`).
  - **The login service chooses.** It answers `X-Stx-View`, and nginx serves
    the matching folder. The labels of `[admin]` and those listed in
    `full = [...]` (at any level of `.stx-passwords.toml`) see all the
    slides; every other password sees the limited release. A limited
    participant cannot reach the whole release by guessing a URL.
  - **What follows both releases:** `publish` (both exports, hard-linked),
    `limit` (`limit SITE all` only removes the `limited` link, without
    exporting), `rollback`, `prune` and `status`, which checks each view as a
    visitor.
  - **`auth-status`** marks the labels that see all the slides with
    `[all slides]`.

### Changed

- **Writing the passwords again closes no session.** A record already on the
  server is kept while its password is unchanged, and one password gets one
  record on every site and face. Only a changed password ends the sessions
  of its label.
- **The login service's interface is now number 2** (`AUTH_INTERFACE`). It
  adds the optional request header `X-Stx-Domain`, the response header
  `X-Stx-View`, `sites/<site>/full` and the `limited` folder. Without
  `X-Stx-Domain`, the sessions stay per site, as before (`stx deploy`).

### Migration

- **Server configuration.** Run `stx release server-config` once: it sends
  the new nginx configuration (`$stx_domain`, `$stx_dir`) and the new login
  service. Open sessions end once, because the cookie name changes.
- **Sites limited under 0.7.65.** A site limited under 0.7.65 holds only its
  limited HTML release: publish it again before the next `limit`. `limit`
  says so.

## [0.7.65] — 2026-10-25 — a slide limit per site

### Added

- **`stx release limit SITE N|all`: what participants can see, per site**
  (#146). Participants see slides 1 to N on the HTML face, or all of them.
  - **The number** is the slide counter's (`n / N`), as projected. The block
    holding slide N is kept whole, and later blocks are not exported at all.
  - **Only the HTML face changes.** It is exported again from the release
    already published (its code, so its numbering), and only it switches: it
    serves `<release>-s<last slide>`, and `version.txt` is checked.
  - **What stays as it is:** no password is rewritten, the live face does not
    restart and the live release is unchanged, so participants stay logged in
    and the projected version is not reloaded.
  - **Kept per site** (`up_to_slide` in `.stx-release.json`): every later
    `publish SITE` applies it, where `--html-env` lived for one command only.
  - **Rollback:** `rollback SITE` after a limit brings back only the previous
    HTML release and its limit. After a publication, it moves both faces as
    before, each with its HTML release. `status` shows `(slides 1 to L)`.
  - **Environment:** the export uses this machine's media and the project's
    current environment, as a publication does (`--allow-skew` and
    `--html-env` as for `publish`).

  Taken from the all-trainings prototype (`limit_one`, board bascule2, n1).
- **`stx export html --up-to-slide N`** (#146). The export stops after the
  block that holds slide N; later blocks never run, so nothing of them
  reaches the page, the navigation or the search index. It writes
  `stx-limit.json` (the last slide kept, the blocks kept), refuses a document
  without slide stops, and never saves the page cache of a cut document.

## [0.7.64] — 2026-10-24 — videos served and bounded

### Added

- **`st_video(max_vw=, max_vh=, natural_size=)`: two bounds, as in
  `st_image`** (#141). The player takes the largest size within `width`
  (the container by default), `max_vw` % of the window width and `max_vh` %
  of its height, without distortion: a 16:9 clip with `max_vw=100,
  max_vh=50` is 960 × 540 in a 1920 × 1080 window and fills a narrow
  window's width. The same box is drawn live and in the HTML export. The
  picture's shape is read from the MP4 header (`tkhd`, a quarter turn
  included) in the file's first MiB; an MP4 whose header comes last
  (encode with `ffmpeg -movflags +faststart`), a WebM or a URL needs
  `natural_size=(width, height)`. Without it, one warning is logged and
  only `max_vw` applies. Inside `st_zoom`, the bounds are multiplied by the
  zoom like any length (as `width=` and `st_image`'s bounds). Refused with
  `theater=`.
  *Migration*: a project helper that wraps the video in a container sized
  `min(<max_vw>vw, <ratio × max_vh>vh, 100%)` can call
  `st_video(path, max_vw=…, max_vh=…)` instead; it no longer needs to read
  the MP4 ratio itself.

### Changed

- **`st_video` / `st_audio`: a local file under the app's `static/` folder
  is served, not read into memory** (#140). Live, the player gets its
  `/app/static/…` URL: Streamlit streams it from its static route (with
  seeking), instead of reading the whole file at every run, which a
  paginated book does for every video when it builds its page cache. In the
  HTML export the file is copied into `data/` (or inlined with
  `--asset-mode embedded`), instead of a base64 `data:` URI in the page.
  It needs `server.enableStaticServing = true`, which `stx project` writes.
  A file elsewhere, a link leading out of `static/`, a file over Streamlit's
  200 MB limit, a URL or bytes behave as before.

### Fixed

- **`st_video(width=…, fullscreen=True)`** drew the full-width player: the
  width was dropped as soon as `fullscreen` was on. The box now applies
  (it still does not with `theater=`, which sizes the video itself).

## [0.7.63] — 2026-10-23 — export zoom and references, a waiting sidebar

### Added

- **`stx export html --zoom <percent>` and `--page-width <percent>`** (#139).
  The document opens as if the browser were at that zoom (`--zoom 80`):
  `ExportConfig.zoom` / `page_width` are now reachable from the CLI, for the
  continuous file and every paginated page. It multiplies with the document's
  own `st_zoom`. A zero or negative value (or a page width above 100) is an
  error, exit status 1. Without the options the output is unchanged.
- **`stx release`: `zoom = 80` per site** in `[[release.sites]]` — its HTML
  face is exported with `--zoom`. The live face is unchanged.
- **`st_bibliography(label_style=…)`** (#23, first part).

### Changed

- **`st_bibliography()`: the label before each entry follows
  `BibConfig.citation_style`** (#23). In AUTHOR_YEAR (the default), the list
  shows `(Dart et al., 2013)`, as `cite()` does inline, instead of `[3]`.
  NUMERIC and SUPERSCRIPT keep `[N]`. `label_style=CitationStyle.NUMERIC`
  keeps the numbers beside author-year citations.
- **`stx deploy hetzner` points to `stx release`**: it prints a one-line note
  first, then runs as before. It is no longer developed (#103, #124 closed).

### Fixed

- **`stx export html` (and `stx cache`) load the book's bibliography.** The
  headless build returned before `bib_sources` were read, so every exported
  HTML showed its citations as `[key?]` and an empty `st_bibliography()` —
  the published advanced manual among them. The live app was not affected.
- **The release workflow publishes a version whose tag is missing.** It used
  to compare `pyproject.toml` with the previous commit only, so a bump pushed
  together with a later commit was never published (0.7.63 itself). It can
  also be started by hand (`gh workflow run auto-tag.yml`).
- **Continuous view: the Contents and Markers tabs say their table is coming**
  (#137). They were empty for as long as a long document rendered (the
  entries are only known after the last block), which looked like a bug.
  Each tab now shows « Building the table of contents… » / « Building the
  markers… » until its table replaces it. The paginated view is unchanged.
- **Docstrings of `st_video` and `st_zoom`**: an explicit video width (px,
  vw, vh) IS multiplied by an enclosing `st_zoom`; only a video without a
  width keeps filling its container (measured in #138).

## [0.7.62] — 2026-10-21 — the cyan in continuous view

### Fixed

- **Continuous view: the sidebar entry of the current slide in cyan** (#130
  extended). The floating bar already named the Markers row and the Contents
  heading of its slide, but only the paginated sidebar carried the
  `data-stx-nav` keys it targets: in continuous view no row was lit. The
  continuous tables now carry the same keys, and the bar receives the
  Contents table of a continuous book too. One row per tab is in cyan, as in
  a paginated book. The scroll-spy bar, clipped and therefore invisible on
  these rows, is hidden there, as in the paginated sidebar. The HTML export is
  unchanged.

### Tests

- `stx release` end to end (Docker): the shared media folder (`media`,
  `media_exclude`) is now checked — one copy in the HTML export of both
  languages, the excluded files left out, the live face reading it through
  the link in each snapshot.
- Continuous sidebar highlight: unit tests (the keys, with and without
  search, and the Contents table of a continuous book) and a browser test
  (24 real ArrowRight presses, one cyan row per tab, no scroll-spy bar).

## [0.7.61] — 2026-10-21 — the live image built from the repository

### Added

- **`stx release`: the live image built from a public repository** — no
  more Dockerfile to paste in Coolify at each streamtex version.
  - In the target, `"repo": "owner/name"` (and `repo_branch`, default
    `main`; `repo_faces`, default `["live"]`): `stx release lock` also writes
    `<dir>/Dockerfile.<face>`, to commit and push.
  - `stx release rebuild [--face live]` checks that the Dockerfile on the
    remote branch is today's, has Coolify build it, waits for the
    deployment and checks the streamtex version the live application runs.
  - `stx release setup --apply` creates a missing application from the
    repository. An application created from a pasted Dockerfile cannot be
    switched through the API: `stx release setup --migrate live` renames it
    `<name>-inline`, creates the new one; after the volume is mounted in
    Coolify, a second run builds it, checks the volume, moves the domains
    and stops the old one (kept for a rollback).
  - `publish`, on a version gap, names `stx release rebuild` when it applies.

## [0.7.60] — 2026-10-21 — stx release behind Cloudflare

### Fixed

- **`stx release` behind Cloudflare.** Every visitor check (`status`, and
  the check after a publication) now sends a `User-Agent`
  (`stx-release/<version>`). Cloudflare answers 403 to Python's default
  agent, which made `status` report gaps and would have made a publication
  roll itself back. Found when the StreamTeX manuals switched over.
- **`stx release` no longer modifies `uv.lock`.** `uv export --no-sources`
  rewrote it, and so did `uv run` when the lock was stale, which left the
  tree modified after a publication. The project's `uv.lock` is now put
  back after every `uv` call, and `UV_FROZEN` is no longer passed to the
  export without sources (it made uv ignore `--no-sources`).

## [0.7.59] — 2026-10-20 — stx release for the StreamTeX manuals

### Added

- **`stx release`: what the StreamTeX manuals need** (board docrel, 2026-10-20).
  - `[release] apt = [...]`: system packages added to the live image (TeX
    Live for TikZ, for instance).
  - `[release] langs = []`: one HTML export, with no `STX_LANG` and no
    language folder, so a single-language project keeps its
    `/html/<doc>/<doc>.html` addresses.
  - `[release] lock_no_sources = true`: the live image's requirements are
    resolved without the project's local `[tool.uv.sources]`, so packs come
    from their git tags.
  - A target's `site_suffix` (for instance `"-next"`) publishes a new
    installation under provisional addresses next to the one in service;
    nginx, the domains and the checks follow it. Remove it at the switch
    and run `server-config` again.
  - `stx release status` shows the streamtex version the live application
    actually runs. `publish` refuses when it is not `stx-version` (rebuild
    the live application), unless `--allow-skew`.

## [0.7.58] — 2026-10-20 — stx release: multi-document projects, passwords per site

### Added

- **`stx release`: publish the documents of a multi-document project** (#136,
  #111). This takes in the streamtex-all-trainings prototype
  (`_project/deploy/release/publish.py`, 37 sites online) and keeps its
  server layout exactly. A project runs two long-lived Coolify applications:
  a static one (nginx, the HTML exports) and a live one (one Streamlit
  process per site under supervisord, behind an nginx router).
  - **One publication**: a committed repository is required. The command
    takes a code snapshot, exports the HTML once per language on this
    machine and checks it (enough words, no keypad gate, an export that
    stops on a failing block is refused). It copies the delta over SSH
    (`rsync --link-dest`), writes the passwords, switches both faces of the
    site together, restarts only that site's process, and checks what is
    actually served. If a check fails, both faces go back to the previous
    release. Two releases are kept per site.
  - **Commands**: `publish`, `status` (what each site serves, as a
    visitor), `rollback`, `passwd`, `auth-status`, `sleep` / `wake`,
    `lock` (the live image's dependencies from uv.lock), `server-config`
    (`nginx -t` before any reload), `prune`, `setup` (the two Coolify
    applications and their domains, through the API only; the steps the API
    cannot do are printed), `import` and `convert-passwords` (taking a
    project over from the prototype without republishing), and
    `local up | down` (both applications in Docker on this machine).
  - **Settings**: the `[release]` table of `stx.toml` lists the sites, as
    `[[release.sites]]` (`site`, `book`, `group`, `faces`, `paths`,
    `exclude`, `explicit`) or through a project function (`sites_from`),
    together with languages, media and the project's checks. Site names are
    written by the project and checked: duplicates and invalid DNS labels
    are refused. A site may have one face only. State is kept in
    `.stx-release.json` (versioned, no secret); credentials come from the
    target's env file.
  - **Version**: publishing is refused when the streamtex that exports here
    is not the live image's, or comes from a working copy with uncommitted
    changes. `--allow-skew` publishes anyway for a trial, and `status` marks
    the site.
  - **Passwords per site** (#111): `.stx-passwords.toml` is read in three
    levels, `[default]` → `[<group>]` → `[<group>.sites.<site>]`.
    `open = true` (or a list of faces) opens a site explicitly; an empty
    string is refused, and a face with no password is an error.

### Changed

- **Password lists accept the writings of the all-trainings prototype**
  (`stx deploy lock / passwd` and `stx release`): a list of pairs
  `[["LABEL", "password"], ["LABEL2", "password2", "2027-01-31"]]`, and an
  end date following the password (`"LABEL:password:2027-01-31"`,
  `LABEL = "password:2027-01-31"`).

### Fixed

- **The login service starts on the first start of the release images.**
  Both images now ship the library's `stx_auth`. Before, the live one
  waited for `server-config` and supervisord gave up in between (the
  prototype had the same gap).

## [0.7.57] — 2026-10-20 — Countdown, stopwatch and clock racks

### Added

- **`st_countdown`: a grid of countdown, stopwatch and clock cards** (#52).
  `st_countdown(steps, mode)` draws a rack on a slide, the same way live and
  in the HTML export, with no server state. The userland version comes from
  the POSTAIR decks (`st_countdown_rack`); this version needs no iframe and
  no `key`.
  - **Steps**: `(label, minutes)`, with fractions allowed; a 3rd item can be
    a timbre or an options dict (`type`, `tz`, `city`, `alarm`, `volume`,
    `duration`, `label_scale`, `width`). Card types: `countdown`,
    `stopwatch` (counts up, optional target in minutes) and `clock` (an IANA
    `tz` shown with the browser's `Intl`, optional target `"HH:MM"`).
  - **Modes**: in `"chain"` one card with an end runs at a time and starts
    the next one when it ends; cards with no end run freely. A stopwatch
    keeps counting past its target, and a clock target already past hands
    over at once. In `"parallel"` the cards are independent.
  - **Buttons**: ▶ ⏸ ↺ on each card, ▶ Start / ↺ Reset above the grid.
    Nothing runs before a click, unless `autostart` (a break screen, which
    starts the first time it is on screen). While a card runs, its "ends at
    HH:MM" line shows. A finished card shows its initial duration in the
    finished colour.
  - **Alarms** (opt-in): bell, beep, chime or gong, synthesised with
    WebAudio, so no media file is needed. Volume, repeat duration and a
    per-card override are available. An alarmed rack starts muted: card and
    global bells arm it, and each card's choice is remembered in the browser.
  - **Editing**: double-click the digits to set a countdown's time left, a
    stopwatch's target or a clock's target; ↺ restores the original.
  - **Sizing**: `grid=(rows, cols)` or a compact default, `rack_vh`,
    `scale`, `label_scale`, `ends_scale`, `digits_width`. The digits are
    measured to fill their card, and no scrollbar appears.
  - **Survives reruns**: the state of a rack carries over when Streamlit
    redraws it.
  - **Configuration**: `CountdownConfig` holds colours, labels, `autostart`,
    global buttons and alarms. `CountdownConfig.resolve(local, json_path)`
    layers defaults, local values and a JSON file, and drops what does not
    fit instead of failing.
  - One script, `static/js/stx_countdown.js`, runs with the marker runtime
    live and inline, once, in an export page that holds a rack. A PDF shows
    the idle state.

## [0.7.56] — 2026-10-20 — Headless export runs ordinary widget code

### Fixed

- **`stx export html` runs ordinary widget code again** (headless Streamlit).
  Since 0.7.54 a block that raises stops the export (#134), and three
  stand-ins of the headless Streamlit made common widget code raise. The
  advanced manual's export stopped on two blocks.
  - `st.number_input("Age", 0, 120, 25)` takes its bounds by position.
  - `st.session_state.step = 1` works: the headless session state takes
    attributes as well as keys.
  - Widgets called on a column or the sidebar (`col.checkbox(...)`,
    `st.sidebar.selectbox(...)`) return their default value instead of a
    placeholder.

## [0.7.55] — 2026-10-20 — Usage notice and print rules per document, videos that dominate the screen

### Added

- **A usage notice and print rules per document** (#107).
  `st_book(notice=..., printable=...)` sets them for one module, in the live
  app and in every HTML export of it (`stx export html`, the "Download as..."
  panel, automatic exports).
  - `notice="…"` or `{"en": …, "fr": …}`: one grey line under the version in
    the sidebar of the app and of the HTML export.
  - `printable=False`: printing the app or the HTML export (File › Print,
    "Save as PDF") gives a sheet with the notice and nothing else, and the
    panel no longer offers the PDF. The HTML download stays.
  - `printable=PrintConfig(app_print=, app_pdf=, html_print=, app_html=)`
    sets each one; the panel disappears when it has neither HTML nor PDF to
    offer.
  The rule is a `@media print` style: no script, nothing changes on screen,
  and the PDF the panel makes is not affected by `html_print`. It states a
  rule; it cannot stop a screenshot. Automatic exports (`exports=[...]`) are
  the author's and keep writing their PDF. `PrintConfig` is exported.
- **A video that dominates the screen** (#56): `st_video(theater=, fit=,
  fullscreen=)`, live and in the HTML export.
  - `theater="slide"` (or `True`) fills the screen height in the flow of
    the document, on black, and scrolls with its slide.
  - `theater="window"` covers the whole window while its slide is on
    screen, above the sidebars; the × button or Esc closes it, leaving the
    slide closes it and pauses the video, coming back opens it again (an
    autoplay video starts again). Printing shows it in the page.
  - `fit="contain"` (default) shows the whole picture with black bars;
    `fit="cover"` fills and crops the edges.
  - `fullscreen=True` enters fullscreen on the first Play (browsers allow
    it only after a click, never at page load) and leaves it when the video
    ends, unless it loops. The player's own fullscreen button stays.
  The view zoom does not shrink the stage. A YouTube video takes `theater`
  but not `fullscreen` (a frame of another site keeps its own button).

### Fixed

- **Browser tests: each module exports its own deck.** Every fixture deck
  names its package `blocks`; the in-process exports of one test module
  reused the package imported by an earlier one, so the media export test
  failed when run after the list zoom test (also on 0.7.54). The e2e
  `conftest.py` forgets `blocks` around each module.

## [0.7.54] — 2026-10-19 — Export stops on a failing block, APA web pages, login service version, multi-module deploys

### Added

- **The login service states its version and interface** (#135).
  `streamtex/deploy/stx_auth.py` is also copied onto servers by projects
  that publish with their own tooling. It now carries `STX_VERSION` (the
  library release) and `AUTH_INTERFACE = 1` as plain constants, returns
  both in an `X-Stx-Auth` header on `GET /check` (nginx's auth sub-request,
  never shown to visitors), and documents its contract in the module
  docstring: request and response headers, environment variables, record
  files and their grammar, server key, cookie and token. A test pins that
  contract to its number; any change bumps `AUTH_INTERFACE` and is announced
  here.

### Removed

- **Leftovers of the old manuals deployment** (#102). The repository's root
  `Dockerfile` and `.dockerignore` built a manual from
  `documentation/manuals/`, which moved to `streamtex-docs` long ago (the
  manuals deploy with their own workflow; projects use the files written by
  `stx deploy`). `discover_manuals`, `derive_service_name` and
  `parse_env_vars` in `streamtex.cli.deploy_cmd` were used only by their
  tests.

### Fixed

- **APA formats an entry without author and year** (for example an `@online`
  web page cited by its title and address). `_format_apa` evaluated
  `parts[-1]` on an empty list and raised `IndexError: list index out of
  range`; the entry now renders as its title followed by its address or DOI.
  MLA, IEEE, Chicago and Harvard already rendered it (#132).
- **`stx deploy hetzner` for projects with several modules** (#101). `FOLDER`
  (the folder the container serves) was set only for `manuals/…`; it is now
  the deployed folder relative to the repository root whenever that is not
  the root (`modules/x`, `trainings/CHAT1D/slides`). The proposed subdomain
  was the folder name, so twelve `trainings/<ID>/slides` decks all proposed
  `slides`; it is now the folder without its first level
  (`trainings/CHAT1D/slides` → `chat1d-slides`, `modules/x` → `x`,
  `manuals/stx_manual_intro` → `stx-manual-intro`, unchanged), still
  editable at the prompt or with `--subdomain`. `stx deploy hetzner` and
  `stx deploy update` take `--timeout SECONDS` (default 300) for the health
  wait, and say that a first start runs the cache warm-up and the HTML
  export, which can take several minutes on a large module.

### Changed

- **`stx export html` stops when a block raises** (#134). It used to exit
  with status 0, log one "Warmup: block … raised — skipping" line and write
  a page that kept the part of the block drawn before the error, so a
  publishing chain uploaded an incomplete page without knowing it. Now each
  failing block is named with its error (the innermost included block),
  nothing is written and the exit status is 1. `--keep-going` writes the
  export anyway and ends with the list of blocks left incomplete.
  **A project that exported with a broken block will now see its export
  fail**: fix the block, or pass `--keep-going`.

## [0.7.53] — 2026-10-17 — Autoplay video with muted=False keeps its sound

### Fixed

- **`st_video(autoplay=True, muted=False)` keeps its sound** (#35). Since
  0.7.52 an autoplay video was muted whenever `muted` was not true, so an
  explicit `muted=False` was overridden and a project could no longer play
  a video with sound in a browser that allows it (a projection profile).
  Only an autoplay video that does not mention `muted` is muted now, with
  the same one warning; `muted=False` is passed as written, live and in the
  HTML export, and an ordinary browser waits for a click.

## [0.7.52] — 2026-10-17 — Video width and alignment, autoplay without muted, zoomed list items

### Added

- **`st_video(width=, align=)` and `st_audio(width=, align=)`** (#126). A
  player can be sized from the call: `width` is pixels (`int`) or a CSS
  length (`"50%"` of the parent, `"60vw"`, `"800px"`), `align` places a
  narrower player (`"center"` by default, `"left"`, `"right"`). The same box
  is drawn live (an `st_block` around the stretched native player) and in
  the HTML export (its wrapper; the video, the audio and the YouTube frame
  fill it, the frame at 16:9). Without `width`, nothing changes. The
  `st_zoom` docstring now says that zoom does not shrink fluid-width
  elements (video, full-width image, percentage grid column). Measured at
  1920 × 1080: 50% is half the content width and centred, 800 px is 800 px,
  `align="left"` starts at the left edge, live and in the export.

### Fixed

- **`st_video(autoplay=True)` without `muted` starts, muted** (#35).
  Browsers only play a muted video on their own: such a video stayed paused
  at 0:00, live and in the export, with no message. It is now muted, with
  one warning in the log; the reader can turn the sound on. A muted
  autoplay already started (measured in Chromium with Streamlit 1.60).
- **A centred list keeps its bullet on the line of a zoomed item** (#112,
  point 2). When an item's text was wrapped in `st_zoom` (a common way to
  enlarge a list title), the bullet of a centred or right-aligned list stood
  alone on a line above the text, live and in the HTML export (so in the
  PDF too). The inside-mode rules now reach through the zoom: live, the
  zoom's layout wrapper, its `.stx-zoom` block and its first visible element
  go inline (`stx_global.css`); in the export, the list script inlines the
  `.stx-zoom` containers around the item's first element. The text keeps its
  zoomed size, a nested list after the zoomed title stays below it, and
  left-aligned lists are unchanged.

## [0.7.51] — 2026-10-17 — Export images that load as the reader nears them, Contents links in long sections

### Changed

- **The images of an HTML export load as the reader nears them** (#115).
  An exported deck loaded every image when it opened: hundreds of MB per
  reader for decks with large GIFs, and a classroom Wi-Fi saturated. Every
  `<img>` after the first slide of each file now carries
  `loading="lazy" decoding="async"`; the images of the first slide (before
  the second stop marker) load at once, as do all the images of a
  one-slide file, and the first image of a document without markers. This
  applies to `stx export html` (continuous and paginated files, embedded or
  external assets), the HTML download button and automatic HTML exports;
  the live page and the PDF are unchanged, and an `<img>` with its own
  `loading=` is left as is (`export.lazy_load_images`). Measured on a
  98-slide page of a training deck: 2.7 MB at open instead of 15.9 MB;
  arrow navigation and Contents links land as before, on a slow network
  too and without the browser's scroll anchoring.

### Fixed

- **A Contents link to another page shows its heading in a long section**
  (#131). In a paginated book, the link landed on the start of the
  heading's slide (#127); where only chapters carry markers (the docs
  manuals), that slide is a whole chapter and the heading stayed below the
  screen for about one link in two (52/102 and 99/186 on two manuals). The
  rule of the HTML export (#128) now applies: the slide start while the
  heading stays on screen, else the heading itself. The counter and the
  sidebar highlight keep the heading's slide, and the bar's scroll tracker
  waits until the reader's first gesture (15 s at most). The sidebar link
  carries the heading (`data-stx-heading`); decks whose slides fit the
  screen land as before. Measured on the two manuals: every heading on
  screen after the click.

## [0.7.50] — 2026-10-17 — Sidebar highlight that follows the slide, export Contents links, pack templates

### Fixed

- **The sidebar highlight follows the slide in a paginated book** (#130).
  The cyan entry of the Markers and Contents tabs stayed on the first entry
  of the current page while the reader moved through it, then jumped at the
  page change: with pages made of list blocks (98 slides on one page), it
  looked frozen. The floating bar now names the entry of its slide at every
  move (arrow, click, deep link, page change): in Markers, the row its label
  names; in Contents, the first heading of the slide, else the last heading
  before it. Each sidebar entry carries `data-stx-nav` (`mk<index>`,
  `toc<position>`), the server computes the Contents entry of every slide
  (`_toc_nav_table`, passed to `inject_marker_navigation(nav_toc=…)`), and
  the bar writes one style rule in the host page. A rule applies to the
  nodes Streamlit renders later, so a rerun that rebuilds the sidebar keeps
  the highlight, the failure that had the 0.6.36–0.6.40 attempts reverted.
  The server no longer colours the first entry of the page, and the
  scroll-spy bar is hidden on these entries (one cue). A page without the
  bar clears the rule. Continuous mode and the HTML export are unchanged.
  The real-browser harness now reads the colour each link is painted in.
- **A Contents link of the HTML export lands on its heading's slide** (#128).
  A heading in the middle of its slide was scrolled to the top of the
  screen, and the counter then named the next slide; on a slow network,
  images loading above could push the landing down. A Contents link (from
  another page file, in the same file, or in a continuous export) now shows
  the start of the slide holding the heading, as the live app does since
  #127, unless the heading would then sit below the screen (a long section
  of a text page, where only chapters carry markers): then the heading
  itself. The counter shows the heading's slide in both cases, and the
  bar's scroll tracker waits while the landing holds. The landing is kept
  in place when content above it changes height, and against the browser's
  own scroll to the URL's `#heading` at load, until the reader scrolls,
  clicks or presses a key (15 s at most). Each heading of the export's
  deep-link table carries the marker of its slide (`_toc_target_marker`).
  A heading before every marker of its page, or from a cache without
  `_markers_before`, still lands on itself.
- **Projects made from the pack-design templates install again**
  (streamtex-packs#2). The default design pack installed by `stx install`
  moves to `pack-design-v0.3.2`, whose `new-manual`, `new-training` and
  `new-gse-module` templates name pack-manuals v0.2.1 and pack-gse v2.0.1.
  With v0.3.1, a project made from them could not be locked: those packs
  required pack-design v0.3.0 at an exact URL ("conflicting URLs for package
  streamtex-pack-design"). They now require it by name and range.

## [0.7.49] — 2026-10-16 — Passwords with spaces, videos and centred lists in the export

### Fixed

- **A password typed with spaces opens the site** (#129). The login screen
  (`stx_auth`) removes every whitespace character of the typed password
  (space, tab, newline, no-break and narrow no-break spaces) before checking
  it: phones add a space after a word, a copy-paste keeps one at the end.
  Case still matters. `stx deploy auth` refuses a password that holds
  whitespace, naming its label, since it could never match.
- **A remote video or audio file plays in the HTML export** (#114).
  `st_video(url)` and `st_audio(url)` wrote
  `type="application/octet-stream"`, which Chrome skips: the player stayed
  empty. The type now comes from the extension of the URL's path (query
  string and fragment ignored); an unknown extension writes the `<source>`
  without `type`. A `format=` given by the author still wins.
- **`st_video` plays in the export as in the live page.** The export wrote a
  bare `<video controls>`: it now carries the `autoplay` (with
  `playsinline`), `loop` and `muted` given to the call, and the video takes
  the full width of its container, as `st.video` does.
- **Centred lists in the HTML export: the marker shares the line of its
  text** (#112, point 1). The export only set `list-style-position: inside`,
  and the item's block put its text on the line below the marker. The
  export script now renders the item's first element inline, as the live
  inside-mode rules do; a nested list or a second paragraph stays a block.
- **The exported inside marker is drawn the live way** (#112). Each exported
  `<li>` of an inside-mode list carries the live marker (`data-stx-marker`,
  or `data-stx-marker-counter` for an ordered list), and the export draws it
  with the live size, symbol per level and gap, instead of the browser's
  wider native marker. Outside-mode (left-aligned) lists are untouched.
  Point 2 of #112 (item text wrapped in `st_zoom`) remains open.

### Changed

- Release workflow: when the GitHub release already exists, the step says so
  and succeeds. GitHub ran the 0.7.48 publish twice for one push; the
  second run failed on that step although everything was published.

## [0.7.48] — 2026-10-15 — Sidebar links land on their own slide

### Fixed

- **Sidebar links to another page land on their own slide** (#127). In a
  paginated book whose pages hold several slides (list blocks,
  `st_sequence`), a Markers or Contents entry of another page opened that
  page on its first slide. The link now carries its marker,
  `#stx-goto-<page>-<marker>`: a Markers entry lands on its marker, a
  Contents heading on its own marker or else on the slide that holds it.
  A heading above every stop of its page still opens the page on its first
  marker, as do the old `#stx-goto-<page>` links (banner, version link). A
  link clicked while another page is still opening keeps its slide. TOC
  entries record `_markers_before`, the number of markers registered before
  them. Continuous mode and the HTML export already linked each entry to its
  anchor; an e2e test now checks all three.

## [0.7.47] — 2026-10-15 — New projects get streamtex-pack-design 0.3.1

### Changed

- `stx install` / `stx project new` pin the default design pack to
  `pack-design-v0.3.1` (was `v0.3.0`). The pack's CLI templates now declare
  monorepo packs as `ref` + `subdirectory` (#125); no component changed.
- README: the `stx pack add` example uses `pack-design-v0.3.1`.

## [0.7.46] — 2026-10-14 — Marker roles, slide numbers, composing by atoms

Every marker has three independent roles — stop, listed, in TOC (#116) —
and one number, the slide number every surface shows (#117). Blocks are
composed from atoms: `st_include(markers=, break_before=)` (#113, #118),
`st_sequence`, include cycles reported (#119), hot reload of included blocks
and the project modules they import (#120), pages that follow the
composition tree (#121), `st_slide` break settings (#122) and a paginated
HTML export (#106). Arrow presses made while a page loads are queued and
replayed. The anchor of a heading written on two lines changes (its line
break is now a space). Also: `CellAlignments.left_*` align text left,
`stx install` writes the design pack in a form `stx pack sync` can use.

### Added

- `MarkerRoles` (#116): every marker has three independent roles — **stop**
  (the arrows, keys and the counter `n / N` stop here), **listed** (☰ popup,
  Markers tab, paginated page titles) and **in TOC** (linked to a TOC entry).
  All eight combinations are valid, e.g. a TOC entry that is a stop but not
  listed, a list entry inside a scrolling slide that costs no arrow press, or
  an anchor kept only for a deep link. Constants `MarkerRoles.NAMED`,
  `.HIDDEN`, `.ANCHOR`; exported from `streamtex`.
- `st_marker(..., stop=, listed=, toc_lvl=, roles=)`: `toc_lvl` registers a
  TOC entry and the marker takes its anchor (no heading rendered). `hidden=`
  stays as the shortcut for "stop, not listed". Contradictions raise
  `ValueError`; `roles=` mixed with the keywords raises `TypeError`.
- `st_write(..., marker=)` accepts a `MarkerRoles` (the heading's own marker
  with exactly those roles, e.g. `MarkerRoles.HIDDEN`) and `"attach"` (link
  the TOC entry to the marker that opens the slide, keeping its roles: one
  stop per slide in a deck). `marker=` without `toc_lvl` now warns.
- `st_slide_break(..., marker=)` and `SlideBreakConfig.marker` accept
  `True`, `False` or a `MarkerRoles`.
- `MarkerConfig.toc_marker_roles`: roles of the automatic heading markers,
  one for all levels or a dict per level.
- One number per marker, its **slide number** (#117): stops are numbered
  1…N in module order, any other marker takes the number of the slide it
  sits in. `annotate_marker_numbers` computes it once in Python (`number`,
  and `row_end` / `row_text` for listed markers); the live widget and the
  HTML export read it instead of recomputing ranges.
- `st_include(block, markers=…)` (#113): the roles of every marker the
  included `build()` places — its `st_marker` calls, its breaks' markers,
  its headings' markers, at any depth. `True` (default, unchanged), `False`
  (no stop, not listed; each marker keeps its anchor and deep link),
  `"hidden"` (stops kept, none listed), or a mapping of `"stop"` /
  `"listed"` / `"toc"` (`"toc": False` drops the TOC entries). Nested
  inclusions inherit it; the outer inclusion wins. The layout never changes.
  Invalid values raise `ValueError` before `build()` runs. `markers` is now
  a reserved keyword of `st_include` (not passed to `build()`; no block of
  the library, the manuals, the trainings or the lab takes it).
- `st_sequence(items, *args, separator="break", markers=True, **kwargs)`
  (#118): include blocks in order with the standard break between two — the
  module's break settings, no marker (each item brings its own) — never
  before the first, never after the last. `separator` can also be `None`, a
  `SlideBreakConfig` or a block. Arguments reach every item's `build()`.
- `st_include(..., break_before=)` (#118): `True` draws the standard break
  before the block, a `SlideBreakConfig` that break, in the host's context.
  `break_before` is a reserved keyword of `st_include`.
- `IncludeCycleError` (#119): a block that includes itself, directly or
  through other blocks, is refused at the first re-entry with
  `Include cycle: lists.a → lists.b → lists.a. …` (`err.chain`, `err.stack`),
  before anything of it is drawn — instead of a `RecursionError` after
  hundreds of markers. The include stack is keyed by file, so a reloaded
  block or one imported under two names is still recognised. Including the
  same block several times in a row stays allowed.
- Hot reload of included blocks (#120): every block reached through
  `st_include`, in any directory and at any depth (`_atomic/` blocks
  included), is watched by the page cache and, when its file changed,
  executed again in place — the same module object, so a list block's
  `ITEMS` and the entries given to `st_book` see the new code. The project
  modules those blocks import, at any depth (`shared/`, a pack outside
  `site-packages`; not the standard library, installed packages, StreamTeX
  or Streamlit), are watched too: a changed one is executed again in place,
  then every module and block that imports it. Reloading
  the page is enough, with no server restart, no `sys.modules` purge and no
  `rev` key in `block_kwargs` (measured on a real Streamlit 1.57 server:
  Streamlit alone keeps the old code of a block outside the script folder).
  A failing file is reported once and retried after the fix. Opt-out:
  `stx.set_include_reload(False)` or `STX_INCLUDE_RELOAD=0`.
- `st_book(paginate_by=…)` (#121): pages that follow the composition tree.
  `"entry"` (default, unchanged) one page per entry; `N` or `"depth:N"`
  down to depth N; `"leaf"` one page per leaf — an inclusion that includes
  no other block (an atom or a composite). The page-cache build computes the
  page map; a page renders its part of the entry only (the other leaves are
  not executed, the rest runs without being drawn or registered). Arrows,
  marker numbers, TOC, HTML export and PDF are identical for every value
  (measured: the atoms lab exports byte-identical HTML in `"entry"` and
  `"leaf"`). A break at the head of a page draws no rule nor spacer in the
  app. Continuation pages take the title of their entry and are never taken
  for a footer; the navigation widget also shows on pages without markers;
  the presenter stays on the same slide when the page map changes. Local
  override `st_include(..., page=True | False)`; `paginate_by` is a
  `[book.defaults]` key. Measured in a browser on the lab: a page change
  takes 278 ms (median) in `"leaf"` against 426 ms in `"entry"`.
- `st_slide(..., marker=, key=, roles=, box=, zoom=, spacing=, config=)` (#122),
  the single slide construction. `marker=` gives the slide its one marker
  (`None` as before, `False` none, `True` a stop not listed, `"Label"` a
  listed stop; `key=` and `roles=` as `st_marker`): with `cut=True` it takes
  the place of the break's marker, without it comes before the box, and it
  is placed whatever the break mode or the sidebar. `zoom=` / `spacing=` /
  `config=` reach the break (they need `cut=True`, else `ValueError`).
  `box=False` writes slides without a box (form D, a scrolling slide; form
  B inside a composite). Existing calls render as before.
  **Migration note for projects with their own `slide(cut, style)` helper:**
  call `stx.set_slide_container(<design system box>)` in `book.py`, then
  make the helper an alias, `from streamtex import st_slide as slide` — no
  block file changes, no visual change.
- Paginated HTML export (#106): `stx export html --html-mode continuous |
  paginated | both`, or the module setting `st_book(html_export_mode=…)`
  (also a `[book.defaults]` key of `stx.toml`). One file per page of the
  page map of #121 (`paginate_by`), in `<base>/pages/`: each file holds
  only its page (and requests only its images), the whole module's table of
  contents (links to other pages open that file at the heading; the
  entries of the page are marked) and the global search index; the arrows
  walk the stops across files, one press per slide; `?marker=`, `?slide=`,
  `?page=` and `#anchor` open the right file. File names carry no number:
  the page's block, a repeated block qualified by its section
  (`exercice-1-la-question-directe--bck_title_bravo.html`). `paginated`
  turns `<base>.html` into an entry file that sends every link to its page;
  `both` keeps the continuous file and adds a "Continuous view / Paginated
  view" button to the navigation bar of every file, which opens the same
  slide in the other mode. No rule at the head of a page file, as in the
  app. Measured on PROMPT4UL-slides (FR and EN): 63 files, the same 142
  slides in the same order as the continuous file, the same 70-entry table
  of contents in every file.
- `?slide=<n>` deep link (#117): opens the slide the counter calls n, in the
  paginated app and in the HTML export. `page_url(base, slide=n)` builds it;
  precedence `marker` > `slide` > `page`, in the link and in the reader.
- Registry entries carry `stop`, `listed`, `toc`, `toc_anchor`,
  `toc_level`, `stop_index` and `origin`; `hidden` is derived (`stop and not
  listed`) and kept for tools reading the page cache. Helpers in
  `streamtex.marker`: `is_stop`, `is_listed`, `stop_entries`, `stop_count`,
  `listed_entries`, `stop_of`.

- `CellAlignments` and `PdfLoadReport` are exported by `streamtex`
  (`stx.CellAlignments`, `stx.PdfLoadReport`), like `PdfConfig`.

### Changed

- The navigation bar names what the ☰ list names: every unlisted marker —
  hidden, or with no role left (`st_include(markers=False)`) — shows its
  section, the listed row it sits in. A hidden marker with a label of its
  own used to show that label.

- Every surface reads the roles instead of `hidden`: arrows, keys, ◀ ▶ and
  the counter walk the **stops**; the popup, the Markers tab and the page
  titles show the **listed** markers; the TOC "●" dot marks entries linked to
  a stop, with the same rule in continuous and paginated mode (they
  differed). The live widget and the HTML export bar share one copy of this
  code. Existing modules keep the same stops and the same marker list: all
  markers of 0.7.45 are stops, so the counter does not change (measured on
  10 projects, including the 142 slides of PROMPT4UL-slides: identical
  registries).
- An automatic heading stop (`auto_marker_on_toc`) added to a slide opened
  by `st_slide_break` or `st_slide` that already has its stop raises a
  warning saying what to write (`marker="attach"` or `marker=False`): the
  book mixes heading stops (documents) with slide stops (decks). Nothing is
  merged behind the author's back (measured: no warning on the 10 projects).
- Paginated page titles: a page whose stops all continue a marker-list row
  begun on an earlier page takes that row's label instead of staying
  "Section N".
- Page ↔ marker map of paginated books: first and last **stop** of each
  page; a page with markers but no stop syncs on the nearest marker instead
  of jumping to the first one.
- The paginated pre-seed and post-seed copy every field of the cached
  entries (`key` and `auto` were dropped). Older page caches are normalised
  on load.
- Deep links (`?marker=`, `#anchor`) also resolve the anchor of a TOC
  heading attached to a marker.
- Numbers on every surface (#117): the continuous Markers tab shows slide
  numbers and ranges (it renumbered 1…k), the paginated tab shows the same
  range as the popup (`4–8. Section B`, it showed `4.` alone), and the first
  popup row starts at its marker's own number, no longer at 1 (the #97
  rule is revised; stops before the first listed marker still highlight that
  row and show its label). The counter and the footer count stops; with no
  #116 feature in use every marker is a stop, so their values do not change.
- The paginated footer (`counter_mode="slide"`) paints the slide number from
  the start: the deep-linked marker's, else the page's first stop, else the
  last stop before the page (it showed the page number until the widget
  started, and kept it on pages without markers).

- In the HTML export, the break the library draws between two book entries
  uses the module's break settings (`set_slide_break_config`) like every
  other break; it used the library defaults (rule margins 5em). Measured on
  PROMPT4UL-slides: the 62 breaks between entries now match the 78 inside
  blocks (55 px instead of 183 px at 1920 × 1080); the rest of the export is
  byte-identical, the app and the PDF page breaks are unchanged (#118).

- One red message per block error, shown by the innermost `st_include`
  (an error at depth n showed n messages) (#119).
- `stx export html` and `stx cache warmup` fail with exit code 1 on an
  include cycle instead of silently skipping the entry; other block errors
  are still logged and skipped. The paginated app shows the cycle with
  `st.error` and saves no page cache. `stx validate --build` runs each entry
  through `st_include`, so a cycle is named from the entry (#119).

- The page cache belongs to the module's `book.py` (#120): it is written to
  `<book dir>/.stx_cache/` and its key includes that `book.py` and its
  `custom/**/*.py`. For the standard layout (blocks in `<book dir>/blocks/`)
  nothing changes. For other layouts (entries in a shared `content/` or
  `lists/` directory) each module gets its own cache — modules no longer
  overwrite each other's — and one cold rebuild happens after the upgrade;
  the old files under the entries' parent directory are orphans
  (`rm -r <entries parent>/.stx_cache`). `stx cache warmup` and
  `stx run --set --fresh` now act on the file the app reads.

- `set_slide_container` and `set_slide_break_config` are stored per session
  (#122): two modules or two sessions served by one process no longer
  overwrite each other. Outside a session (tests, `stx` CLIs) the
  process-wide value is used as before. The marker and TOC registries, the
  spacing state and the export buffer stay process-wide.

### Fixed

- HTML export navigation bar: an arrow press could repeat the previous
  slide — the scroll tracker read the position while the animated scroll
  was still running (it was paused for a fixed 400 ms); it now waits for the
  end of the scroll. At the bottom of a short document the last slides,
  which cannot reach the top, keep their position (#106).
- A changed `book.py` (e.g. `MarkerConfig`, `TOCConfig`) did not invalidate
  the page cache when the entries live outside `<book dir>/blocks/` (#120).
- The `watch.py` and `_compute_cache_hash` docstrings described the watched
  files as part of the cache key; they are a snapshot checked on reuse (#120).
- In `SlideBreakMode.HIDDEN` with `fullscreen=True`, the break marker
  ignored `marker_hidden` (it was always unlisted).
- Paginated app: a ◀ / ▶ click or an arrow key pressed while a page change
  was loading could be lost — the bar stayed on screen and still looked
  ready, but its handlers had died with the iframe Streamlit was replacing.
  Every press is now taken by guards that live in the page itself: they
  queue it and the current bar consumes it at once; a bar that is going
  away leaves it queued and the bar that lands replays it. One press = one
  slide, also when the second press must stay inside the new page.
  A page change whose hidden page button is missing no longer leaves the
  navigation blocked.
- The help of `stx deploy diff` names `.dockerignore`; the
  `stx validate` warning on a local streamtex source names
  `UV_NO_SOURCES_PACKAGE=streamtex`, which production uses. The 0.7.42 entry
  below said `stx project init`; the command is `stx project new`.
- `stx validate --build` now opens a new slide at each entry, as
  `st_book` does: a heading at the start of an entry was taken as a second
  stop of the previous entry's last slide (a false deck warning).
- The `.gitignore` written by `stx project new` ignores the secret files
  `stx deploy preflight` checks (`.env`, `.stx-deploy.env`,
  `.stx-passwords.toml`): a new project passes preflight.
- A heading written on two lines (`"Prompt Engineering\n& Persona"`) lost
  the space between its two lines in its TOC title, its marker label, the
  search index and its anchor (`…-pourla-conception`): a line break now
  counts as a space. **The anchor of such a heading changes**
  (`…-pour-la-conception`): an `#anchor` link to the old one opens the page
  without scrolling to the heading; `?marker=` links are not affected.
- `enrich_export_html(markers=…)` given entries that did not come from the
  page cache (no roles, no numbers) showed popup rows without numbers; it
  now gives them their roles and slide numbers itself (#116, #117).
- `CellAlignments.left_top`, `left_middle` and `left_bottom` now set
  `text-align:left`, like the `center_*` and `right_*` presets set theirs: in
  a centered page a "left" cell showed its text centered (#22).
- `stx install` (design pack added by default since 0.7.41) and
  `stx project new --kit streamtex-pack-…` wrote a monorepo pack as
  `ref = "github.com/nicolasguelfi/streamtex-packs#streamtex-pack-design"`;
  `stx pack sync` turned it into a git URL ending in `#streamtex-pack-design`
  and `uv lock` failed ("not valid: is this a git repository?"). Both now
  write `ref` + `subdirectory`, the form `stx pack add` writes. Every reader
  of `[[packs]]` (`stx pack sync`, discovery, `stx component`) reads the old
  form as `ref` + `subdirectory`, so the projects created since 0.7.41 work
  unchanged; `stx validate` lists it under Hygiene as deprecated.
- `stx pack sync` printed "apply  changes": `[tool.uv.sources]` was read as
  console markup.
- A library installed editable (development checkout, `stx dev link`) keeps
  its version number while its code changes, so the page cache could serve
  titles, markers and TOC built by older code. When the library is imported
  from outside `site-packages`, the cache key includes the newest mtime of
  its sources (read once per server process); a regular install keeps the
  same key.

## [0.7.45] — 2026-10-11 — Zoom for PDF and HTML exports, grid cell alignments, named sizes

Screen, HTML export and PDF export can each be zoomed by hand (#110): a
PDF "Zoom (%)" that shrinks everything, `vw`/`vh` included, and multiplies
with the view zoom; a "Zoom HTML (%)" for the exported file; the full
document now follows the current view. Measured on real PDFs. Also grid
cell alignment presets (#22), image-proportional badges (#55), the image
editor zoom fix (#18), LaTeX in the image for TikZ projects (#17) and named
sizes whose Python docs now match what the CSS shows (#6).

### Added

- `CellAlignments` (#22): nine content-alignment presets for `st_grid`
  cells, `<horizontal>_<vertical>` (`left|center|right` × `top|middle|bottom`),
  each a flex column so vertical positioning works inside a cell; `center`
  = `center_middle`. Reachable as `Container.cells.*` and `s.cell_center`.
- `MediaOverlay(proportional=True)` (#55): the badge is sized on the image,
  not the viewport. The media box becomes a size container and the default
  pill uses `clamp(9px, 7cqw, 22px)`; `cqw` also works in `css`. Measured in
  Chromium at 1920 px: a 6vw thumbnail gets a 9 px badge, a 40vw hero 22 px.
  Needs a definite width (`st_image`'s default `100%`); with `width="auto"`
  the box is left shrink-wrapping. Off by default, byte-identical output.
- `s.HUGE` gets its own responsive value in `default.css`: 104pt on desktop,
  69pt on tablet, 45pt on mobile, between `giant` and `Huge` (#6). It had
  none, so it stayed 96pt on every screen (equal to `s.Huge` on desktop).
- `PdfConfig.zoom` and a "Zoom (%)" field in the PDF panel (#110): shrinks
  or enlarges everything in the PDF, sizes in `vw`/`vh` included, as the view
  zoom does (a CSS `zoom` on `body`). It multiplies with the view zoom the
  export carries: view 80 % × PDF 70 % = 56 %. Measured on real PDFs: at 70 %
  a `min(4vw, 42pt)` title, a 20px text and a 60vw × 30vh frame all measure
  70 %, the page still fills the paper width, bookmarks and page breaks are
  unchanged, and all served media still load. Default 100 = no change.
  (`Scale` stays Chromium's print scale: it shrinks `pt`/`px` but keeps
  `vw`/`vh` proportional to the page, with or without the 0.5.10 viewport
  compensation; its docstring and its help text now say so, and the panel
  shows the resulting zoom next to the PDF download.)
- "Zoom HTML (%)" in the export panel, and `st_book(html_export_zoom=…)` /
  `[book.defaults] html_export_zoom` for its starting value (#110). `0`
  (default) = the HTML file follows the view zoom, as before; a value fixes
  the zoom of the HTML file whatever the screen shows (it replaces the view
  zoom; the PDF zoom multiplies it). Screen, HTML export and PDF export can
  now each be zoomed by hand.

### Fixed

- PDF "Document complet" / "Full document" follows the current view (#110):
  the full-book HTML is built once per session, with the view zoom and width
  of that moment; a later change of the view (sidebar, presentation profile)
  never reached it. The export now gives it the current zoom and width (a
  `.streamtex-page` rule; no rebuild, blocks never read them). The panel
  caption says what reaches the PDF: the view zoom, times the PDF zoom; the
  view width only reaches the HTML (the PDF uses Content width).
- PDF "Content width" pads left and right only (#110). The padding was on
  all four sides, and a percentage padding resolves against the width: at
  70 % the content also moved down by 15 % of the page width (a one-page test
  document became two pages).
- Named sizes: the docstrings and `var()` fallbacks of `s.GIANT` … `s.tiny`
  (`styles/base.py`, `styles/text.py`) were one notch below `default.css`,
  whose desktop values are what every page shows (#6). `s.Large` was
  documented as 32pt and renders 48pt. Docstrings and fallbacks now equal the
  desktop values, so nothing changes where `default.css` is loaded (app,
  HTML and PDF exports); a test keeps them equal.
- Image editor: the display zoom and size survive a new image version and a
  failed first load (#18). `save_version()` now carries the slot's
  `display_*` settings into the new metadata (a regeneration reset the
  zoom), and the editor retries a load that failed instead of marking it
  done. The `[DIAG:…]` warning lines left by 0.6.8 are gone (one fired on
  every save).
- HTML export reads the theme colours `st_book` keeps in session state
  (`_stx_theme_bg`, `_stx_theme_text`), as the PDF already did, before
  falling back to `.streamlit/config.toml` (#20, first part). Today both hold
  the same values, so exports do not change; a runtime light/dark toggle
  (the rest of #20) will only have to write the session.
- Generated Dockerfile: projects whose code calls `st_tikz` get LaTeX
  (`texlive-latex-base/-recommended/-extra`, `texlive-pictures`, `dvisvgm`,
  `ghostscript`) so TikZ renders in the container instead of "LaTeX not
  found" (#17, first part). Measured on Debian 13: without
  `texlive-latex-extra`, `standalone.cls` is missing; the set adds about
  540 MB, to those projects only. Checked by building an image and compiling
  a TikZ picture to SVG inside it.

## [0.7.44] — 2026-10-11 — Server-side login screen, access control, PDF load timeout

A deployed project can now be protected by a login screen run by its own
nginx (#104): one sign-in per browser for every tab, on both the app and
its static export, with labelled passwords hashed on the author's machine.
`stx deploy lock / unlock / passwd / auth-status` manage it, with the keypad
and Coolify's HTTP Basic Authentication as two other modes (#10). Checked in
a container built from the generated files. Rendering code is unchanged
apart from the keypad's skip rule and the PDF panel's messages.

### Added

- `streamtex.deploy.stx_auth`: the login service of the server-side login
  screen (#104), standard library only, meant to run next to nginx
  (`auth_request`) in the deployment container. One password field;
  the record file holds one scrypt record per line, either alone (label
  `default`) or as `label:record`, with an optional last valid day
  (`label:record:2027-01-31`). The session cookie is signed, expires, names
  its site and its label; changing or removing one entry ends only its
  sessions. `/check` answers the entry's label in `X-Stx-Label`. A site with
  no record file is closed; `open` alone opens it.
  The listen backlog (512 instead of the standard library's 5), HTTP/1.1
  keep-alive and a parsed-file cache keep a browser's burst of parallel
  requests fast (#108): 400 parallel checks, 200 at a time, now take 0.18 s,
  the slowest 0.12 s; with the reference implementation's settings 22 of
  them waited for connect retries (up to 7.8 s) and 2 failed.
- Generated deployment files (`stx deploy`) carry the login screen, inactive
  unless asked for. `nginx.conf` includes `/etc/nginx/stx-auth/{live,html,
  media}.conf` on `/`, `/html/` and `/app/static/`; the entrypoint leaves
  them empty, so routes behave as before, unless `STX_AUTH_LIVE` or
  `STX_AUTH_HTML` is set (`open`, or the base64 of the face's record file).
  It then writes the records, fills the snippets, starts `stx_auth` with the
  system Python (restarted if it stops) and waits for it before nginx.
  A face left without a value is closed; `/_stcore/health` stays open;
  Streamlit media are protected unless `STX_AUTH_PUBLIC_MEDIA=1`; nginx
  keeps its connections to the service alive (#108) and limits form
  submissions to 50 per minute per address. `STX_SERVE_MODE=streamlit-only`
  with a login screen refuses to start, since nothing would protect the app.
  Checked in a container built from the generated files (`nginx-light`
  1.26.3 on Debian 13 has `auth_request` and `realip`): both faces, form,
  cookie flags, WebSocket refused then accepted, one face's cookie refused
  on the other, tampered cookie, open redirect, rate limit (50 then 429),
  health open, 300 requests 100 at a time in 0.59 s, password change ending
  only that entry's sessions, the service killed (500, back within 2 s) or
  frozen (nothing served), and the same image without `STX_AUTH_*`
  behaving as before.
  Projects that already have their deployment files keep them
  (`stx deploy diff` shows the difference).

- `stx deploy lock / unlock / passwd / auth-status` (#10, #104): access
  control of a Coolify application, through a registry of modes that other
  modes can join (`register_auth_mode`):
  - `session` (default of `lock`): the login screen. Passwords are read from
    `.stx-passwords.toml` (git-ignored; a warning otherwise), per face
    (`live`, `html`) as `"password"`, `"LABEL:pw,LABEL:pw"` or a table with an
    optional `valid_until`; hashed on the author's machine, only the records
    reach Coolify (`STX_AUTH_LIVE`, `STX_AUTH_HTML`, stored as literal).
    Refused: a label twice, two labels sharing a password, more than 32
    passwords. `--faces live` leaves `/html/` open. `passwd` re-applies the
    file.
  - `stx-password`: the keypad (`STX_PASSWORD`), prompted, never on the
    command line unless given.
  - `basic`: Coolify's HTTP Basic Authentication. Coolify's OpenAPI lists
    these fields only at creation, but its PATCH accepts them: tried on
    Coolify 4.0.0-beta.468 (one application, without restart, then turned
    off). The command reads the result back and, if a Coolify ignores the
    change, says to use the dashboard. `unlock` only turns it off: Coolify
    refuses an empty user name or password, so the pair stays stored,
    inactive.
  Each change restarts the application (and its replicas) unless
  `--no-restart`. `auth-status` lists every mode, labels and end dates,
  never a secret. `unlock` turns off all modes, or those given.

### Changed

- When the login screen guards the app (`STX_AUTH_LIVE` or `STX_AUTH_HTML`
  set, the app face not `open`), the keypad is not shown even if
  `STX_PASSWORD` is set: one prompt only. The app log, the container log and
  `stx deploy lock` say so.

### Fixed

- PDF export of a large document no longer fails after 30 s (#109).
  `export_pdf` passed no timeout to `page.set_content(..., wait_until=
  "networkidle")`, so Playwright's implicit 30 s applied while Chromium
  loaded every medium from the Streamlit server (CHAT1D: 309 MB, over 30 s).
  New `PdfConfig.load_timeout_ms` (default 300 000, `0` = no limit). When it
  runs out, the PDF is printed anyway without the media still loading, and
  the "Download as…" panel says how many loaded, which are pending and which
  setting to raise; a failure shows the elapsed time. `export_pdf(...,
  report=PdfLoadReport())` exposes the same facts. Tested with real Chromium
  against a medium slower than the timeout.
- `stx deploy update` and the other Coolify commands find credentials kept
  in the project's `.env` (#11). Order: `.stx-deploy.env` (project, then
  parent), `.env`, environment variables, `.stx-deploy.json`. `update`,
  `lock`, `unlock`, `passwd` and `auth-status` print where each credential
  came from.
- `stx deploy preflight` checks three more things (#102): the secret files
  (`.env`, `.stx-deploy.env`, `.stx-passwords.toml`) are ignored by git (a
  failure for the last two, a warning for `.env`); `.stx-version`, which the
  generated Dockerfile copies, exists; `.dockerignore` exists and excludes
  the secret files present. `stx deploy docker` and `stx deploy huggingface`
  write a `.dockerignore` when there is none (with the other deployment
  files; `stx deploy hetzner` writes none), and `stx deploy diff` compares it.
- Documentation: `AI_GUIDE.md` explains `stx deploy lock`. The
  `stx cache warmup` help no longer says to run it during the Docker build:
  the entrypoint runs it at start-up, deliberately.
- Kit references accept either name of the pack (#31). A pack has an
  entry-point name (`streamtex-pack-design`) and a module (`streamtex_design`);
  `stx kit show/validate/install` accepted only the first, `stx project new
  --kit` only the second, with a misleading "Pack not installed" error.
  Both now accept both. `stx project new --kit` also declares the pack in
  `stx.toml` under its entry-point name, which discovery looks up, and points
  official packs at the `streamtex-packs` monorepo instead of a repository
  derived from the module name. Kit references recorded in `stx.toml` use the
  entry-point name.

## [0.7.43] — 2026-10-08 — Password gate, PDF check, nav widget sections

Measured before release, 0.7.42 (PyPI) against this release, ten projects
(744 blocks, each in its own environment): no block renders differently
apart from 5 unstable by nature (a Plotly chart's random id, three POSTAIR
blocks and one teaser block that also differ between two runs of the same
version). One ai4se6d book times out under both versions: its diagram
export calls kroki.io, whose rendering endpoint did not answer that day.

### Fixed
- Password gate (`STX_PASSWORD`): a password whose beginning repeats was
  missed — with `AAB`, typing `A A A B` failed, and so did `ABAC` typed as
  `ABABAC`. The matcher now falls back to the longest prefix that still ends
  the typed stream (KMP), so the sequence is found anywhere, as documented
  (#100). The `auth` docstring also says that the static HTML export
  (`/html/`) is not behind the gate.
- Export panel: deciding whether PDF export is available no longer starts the
  Playwright driver on every rerun (0.25–0.7 s each time a book with export
  ran, and a probable source of `TargetClosedError` at the end of `AppTest`
  runs). It reads Playwright's files on disk (`browsers.json` revision,
  `chromium-<rev>/INSTALLATION_COMPLETE`), once per process (#98). Installing
  Chromium while the app runs needs a restart to show the PDF option.
- Marker nav widget (live app and HTML export): a hidden marker without a
  label of its own — every `st_slide_break` stop — showed "Marker N". It now
  shows the current section, the last visible marker before it (#97). The
  intended fallback never ran, because the label is auto-filled, and it would
  have picked the next section. The popup list shows the range each entry
  covers (`4–8. Section B`), so every counter value falls inside a row, and
  the row of the current section is highlighted. The counter, the keys and
  the export walk are unchanged (global index, #45); the `st_marker(hidden=)`
  docstring now says what the widget does. Marker entries carry `auto: true`
  when the label was generated.

## [0.7.42] — 2026-10-03 — shortauthor, project init and validate fixes

Measured before release, 0.7.41 (PyPI) against this release, nine projects
(535 blocks, each project in its own environment): 0 block renders differently
apart from 2 unstable by nature (a Plotly chart's random id; a block that also
differs between two 0.7.41 runs). The only rendering change is opt-in: entries
with a `shortauthor` field.

### Added
- Bibliography: the biblatex field `shortauthor` shortens the citation and
  leaves the bibliography alone — `author = {{European Parliament and
  Council}}, shortauthor = {EU}` cites "(EU, 2024)". Since 0.7.41 an
  institutional author (`{{...}}`) is cited whole, which can be long on a
  slide; entries without the field render as before.

### Fixed
- `stx validate --build` renders the books with the project's own environment
  (`.venv`) when it has one. Run by a global `stx` (uv tool), it used the tool's
  interpreter, which has neither the project's packs nor its streamtex: every
  book of a project with a local pack failed (`ModuleNotFoundError`), found by the
  project-mode pilot on all-trainings (board `s2`). `uv run stx validate` is
  unchanged (it already ran in the project's environment). The interpreter used
  is printed on the "Build" line.
- `stx project new` writes a `.gitignore` that also ignores a `.venv` *link*
  (the old `.venv/` rule only matched a real directory, so the link to
  `~/.venvs/<project>` showed up as an untracked file in every such project),
  ignores `.stx_cache/` (render caches written by builds) and keeps
  `.claude/stx.lock` (project mode) under version control.
- `stx validate` prints stx.toml section names in its messages: `[patterns]`,
  `[book.defaults]`, `[source]`… were read as Rich markup and vanished
  ("deprecated  — … remove  (and the @pattern annotations)").

## [0.7.41] — 2026-10-03 — Coherence-audit fixes

Fixes found by the coherence audit of 0.7.40 (boards `audit1` and `audit2`,
2026-10-03). No rendering change. Measured before release, 0.7.40 (PyPI)
against this release, each project in its own environment:

- per-block snapshot (the corrected one, which also sees Markdown text) of the
  three largest projects: all-trainings 1,197 blocks, sumvadis 217, ai4se6d 191 —
  0 block renders differently; 4 blocks differ, and they also differ between two
  runs of 0.7.40 (unstable by nature: `bck_closing_dlh`,
  `bck_mistral_bk_demo_loop_en/fr`, `bck_llm_context_benchmark`); no build error;
- CLI non-regression (`stx claude check` + `stx update` on copies of the 10
  StreamTeX roots, default answers and "y" everywhere, plus two install trials):
  the only differences are the 20 shared files per profiled target now
  installed (100 and 300 additions), no removal, no modification, no git change.

### Fixed
- `streamtex.facts.stale_facts()` no longer raises `IndexError` when a source's
  version file is empty (it is skipped).
- `streamtex.i18n.with_lang()` replaces an existing `lang=` instead of adding a
  second one, and keeps the `#fragment` at the end of the address.
- `stx validate`: a `[[validate.rules]]` entry without `id` is shown as `rule-<n>`
  with its violations; it used to print `rule: OK` while counting an error.
- `help(st_book)` documents `[book.defaults]` and `doc_version="auto"` again,
  followed by the parameters (the 0.7.39 wrapper's docstring was overwritten).
- Generated deploy `entrypoint.sh` (`stx deploy`): the error log is written to
  `/app/STX_ERRORS.txt`, outside `/app/static-html/` that nginx serves with
  `autoindex on` — it was public at `/html/STX_ERRORS.txt`. Existing project
  files are not rewritten; `stx deploy diff` shows the difference.
- `stx claude install / update / sync` now install the `[shared] skills`,
  `agents` and `import-formats` that a profile's `manifest.toml` declares
  (`reuse-architecture`, `modular-design-philosophy`, `authoring-gate`,
  `import-conventions`, the deploy and import agents, the marp/html/latex import
  formats). The library installer used to skip them while streamtex-claude's
  `install.py` installed them: 20 files per profile were missing. The change only
  adds files — nothing installed today is removed. Measured on the `library` and
  `documentation` installations: 20 files to add, 0 to remove. A test now checks
  that the library installs at least every file of the standalone installer.

- `stx validate --build --snapshot / --against` (board `audit2`) now sees the
  text a block shows through Streamlit itself — `st_markdown()`,
  `show_explanation()`, a block's own `st.markdown` / `st.code` / `st.latex` /
  `st.caption`. It used to fingerprint only the HTML streamtex emitted, so a
  changed Markdown text went unseen. Numbers derived from a block's position
  (section anchors, navigation markers, code-wrap toggles) are ignored: inserting
  a block no longer makes the blocks after it "change"; a visible section number
  that moves is still reported. Snapshots taken before this release are not
  comparable: take a new one. Measured on the 11 books of streamtex-docs: 217
  blocks, identical fingerprints over two runs.

- Generated deployment files (`stx deploy`, `stx deploy ci`; board `audit2`) —
  measured on a project whose `uv.lock` records a local streamtex, as `stx dev
  link` leaves it:
  - the Dockerfile ran `uv sync --frozen --no-dev --no-sources`, which uv
    refuses ("'--frozen' cannot be used with '--no-sources'"): the image of a
    new project could not build. It now runs `uv sync --no-dev` with
    `ENV UV_NO_SOURCES_PACKAGE=streamtex`, which also holds for the later `uv run`
    steps and the entrypoint (only streamtex loses its local source, as with
    `stx validate --build --published`);
  - Chromium is installed only when the project has playwright (the `pdf`
    extra), and the stx CLI dependencies (click, rich, tomlkit) are installed;
  - the `stx deploy ci` workflow ran `uv sync --frozen --no-sources-package
    streamtex`, which fails on such a lock ("Distribution not found"): it now sets
    `UV_NO_SOURCES_PACKAGE: streamtex` for the whole job and runs `uv sync`.
  Existing project files are never rewritten; `stx deploy diff` shows the change.

### Changed
- `stx install` (presets standard / power / developer) adds the design pack
  from the `streamtex-packs` monorepo, `pack-design-v0.3.0` (board `audit2`). It
  used to add `github.com/nicolasguelfi/streamtex-design` v0.1.0, an archived
  repository. New projects only; existing `stx.toml` files are not touched.
- Code comments and test docstrings cite issue numbers (`#75`…`#95`) instead of
  the lesson labels `(L1)`…`(L23)`, which were defined nowhere in the
  repositories.
- The two FC-deck end-to-end tests read the deck's location from
  `$STX_E2E_FC_PROJECT` (default: unchanged); they are skipped when it is absent.
- `stx validate` warns about the stx.toml sections the library reads at run time
  (board `audit2`): `[book.defaults]` keys outside the closed list (a typo used
  to be a log line at render time) and `[[run.documents]]` entries `stx run --set`
  would refuse (missing id/book/port, duplicate id or port, book not found).
  Measured on the maintainer's 17 `stx.toml`: none uses these sections yet, so
  no new warning.
- `.claude/stx.lock` records `format = 1`. A lock without it (0.7.35-0.7.40) is
  read as format 1; a higher format (newer stx) is refused instead of rewritten.
  Note: `stx claude update` run with streamtex 0.7.34 or older does not know the
  lock and removes it as an orphan — upgrade streamtex in project-mode projects.

## [0.7.40] — 2026-10-03 — Kept widget values, versioned facts

> **First published release of lots A-F.** 0.7.35 to 0.7.39 below are internal
> milestones of the same night: they were never tagged nor published on PyPI.
> Upgrading from 0.7.34 to 0.7.40 brings every section from 0.7.35 to 0.7.40.

Lot F of the roadmap (boards `lecons1` / `lots1`). No rendering change.

### Added

- **`stx.kept_widget(name, default)` / `stx.kept_value(name)`** (#94) — the
  two-key pattern for a widget whose value must outlive its page in a
  paginated book (Streamlit purges a widget key as soon as a rerun ends
  without the widget). `st.radio("Language", ["en", "fr"],
  **stx.kept_widget("lang", default="en"))`, then `stx.kept_value("lang")`
  on any page.
- **`streamtex.facts`** (#95) — facts taken from an evolving source live in
  `facts/<source>.toml` with the source version they were read from
  (`[source] version`, optional `current` = a VERSION file or a
  pyproject.toml); `fact(source, "key.sub")` reads one and raises on an
  unknown source or key; `stx validate` warns when the source has moved on,
  with the number of facts to re-check. `fact` is not in the star import.

## [0.7.39] — 2026-10-03 — Projects with several documents

Lot E of the roadmap (boards `lecons1` / `lots1`). Book configuration only —
the content of a block keeps its explicit values. Measured before release:
the per-block HTML of the three largest projects (1,605 blocks) is
identical to 0.7.38; 63 browser end-to-end tests pass; CLI non-regression
identical.

### Added

- **`[book.defaults]` in `stx.toml`** (#90) — the settings a book does not
  pass (`paginate`, `page_width`, `zoom`, `export`, `export_title`,
  `loading`, `chrome_banner`, `banner_color`, `doc_version`, `lang`) come
  from the nearest `stx.toml` above the book (re-read live); anything the
  book passes, by keyword or position, wins. **`doc_version="auto"`** reads
  `[project].version` of `pyproject.toml`.
- **Shared block directories** (#90, closes #19) —
  `ProjectBlockRegistry(blocks_dir, shared_dirs=[…])`: a name not found
  locally is looked up in the shared directories (recursive), a local block
  always wins; iteration, `len()` and `list_blocks()` keep the module's own
  blocks, so `st_book(registry)` is unchanged. `list_shared_blocks()`.
- **`stx run --set`** (#91) — the documents declared in `[[run.documents]]`
  (id, book, port) start together in the background, each with
  `$STX_URL_<ID>` of every document; `--doc`, `--list`, `--kill`, `--fresh`
  (stop + clear the page cache), `--lang`, `--ports-offset`, `--open`
  (optionally `--chrome-profile DIR`: a projection profile allowed to
  autoplay media). State and logs in `.stx_run/`. Uses the project's
  `.venv` when present. `stx run` without these options is unchanged.
- **`next_project()` / `st_next_deck()`** (#92) — the next document of a
  collection, the language carried in the address.
- **`stx.is_editable()` / `stx.is_exportable()` / `stx.env_flag()`** (#93) —
  `STX_EDITABLE` / `STX_EXPORTABLE` (legacy `IS_*` accepted) from the
  environment, then an optional `.env` file; default `False`; nothing in
  the library reads them implicitly.

### Changed

- **`CollectionConfig.card_border` / `card_text_color`** (#92) — the
  collection cards' frame and text colours are settings (also in
  `collection.toml`); the defaults keep the previous look.

## [0.7.38] — 2026-10-03 — Production: references that read right, deployments that never fail in silence

Lot C of the roadmap (boards `lecons1` / `lots1`). Measured before release:
the per-block HTML of the three largest projects (1,605 blocks) differs from
0.7.37 only in the announced places — 34 blocks whose citation codes change
(sumvadis 14, ai4se6d 20) and 11 bibliography blocks that now wrap long
URLs; all-trainings is unchanged.

### Added

- **`BibConfig(strict=True)`** (#86) — an unknown key in `cite()` raises
  instead of printing `[key?]`.
- **`BibConfig.projection(**overrides)`** (#86) — hover cards readable on a
  projected deck (780 px, text ×2), the calibration copied into nine
  `refs.py`.
- **`stx validate --build --published`** (#87) — runs every block against
  the published wheel: the project is resolved with streamtex WITHOUT its
  local source (local packs keep theirs, as in the Docker image) in an
  isolated environment (`~/.cache/streamtex/published/`). A project that
  does not resolve that way is reported: production would fail the same way.
- **Version coherence in `stx validate`** (#87) — `.stx-version` above the
  locked streamtex (the Docker guard would fail) is an error; below the
  pyproject minimum, or streamtex locked to a local source, a warning.
- **`stx deploy diff`** (#88) — how a project's `Dockerfile`,
  `entrypoint.sh`, `nginx.conf` differ from the current templates.
- **`stx deploy ci`** (#88) — writes `.github/workflows/stx-validate.yml`
  (ruff + `stx validate --build`).
- **Hygiene in `stx validate`** (#89) — git conflict markers (error) and
  deprecated `stx.toml` sections such as `[patterns]` (warning).

### Changed

- **BibTeX values are TeX-decoded** (#86) — accents (`\'e`, `\=o`, `{\"O}`,
  `\v{Z}`…), symbols (`\oe`, `\ss`…), escaped characters (`\&`, `\%`, `\#`)
  and grouping braces (`{GPT}` → `GPT`). Measured on the projects' .bib
  files: 205 of 421 entries read differently, all of them showing TeX or
  braces before. `parse_bibtex_string` now returns decoded values.
- **Institutional authors shown whole** (#86) — `{{United Nations}}` is one
  name ("United Nations", not "Nations"); new `BibEntry.institutional`.
- **Ancient and original dates** (#86) — with `origdate` (biblatex), or a
  negative / pre-1500 `year`, the citation code shows "c. 380 BCE"
  ("~380 av. J.-C." in French); the edition year stays in the hover card and
  the reference list.
- **Deployment templates** (#88) — the generated entrypoint logs a failed
  cache warmup or static export to stderr and `/app/static-html/STX_ERRORS.txt`
  (the service still starts); the Dockerfile no longer exports at build time
  (it was done twice and failed silently at the root of multi-module
  repos). Only newly generated files change: `stx deploy` never overwrites
  existing ones (`stx deploy diff` shows the gap).
- **`stx project new`** (#89) — `.pre-commit-config.yaml` adds
  `check-merge-conflict` and `check-toml`.

### Fixed

- **Author fields with nested braces** (#34) — `{\v{Z}}{\'i}dek` defeated the
  two-level pattern and dropped the whole field ("Unknown" in citations);
  values are now read at any depth.
- **Long URLs in `st_bibliography`** (#54) — entries wrap
  (`overflow-wrap: anywhere`) instead of widening the whole exported
  document.

## [0.7.37] — 2026-10-03 — Writing slides: thin helpers, explicit values

Lot D of the roadmap (boards `lecons1` / `lots1`). Design rule from the
maintainer: helpers stay thin — they write the calls a block would write by
hand and take a per-call override — and values stay explicit in every block.
Measured before release: the per-block HTML of the three largest projects
(**1,605 blocks**, captured with `stx validate --build --snapshot`) is
identical to 0.7.36; 63 browser end-to-end tests pass; CLI non-regression
identical.

### Added

- **`st_slide(cut=False, style=None)`** (#81) — one slide of a block: the
  break before it (`cut=True`), then its container; nothing else (the title,
  marker, zoom and sizes stay in the block). Default container
  `SLIDE_CONTAINER` (≥ 80 vh, 10 vh margins, content centred vertically);
  `set_slide_container(style)` once per book, e.g. with the design system's
  own container. Promoted from all-trainings `slide()` (341 slides).
- **`st_image(max_vw=, max_vh=)`** (#82) — per-call bounds: the image takes
  `min(width, max_vw vw, max_vh vh × ratio)`, the ratio read from the local
  or served file, `natural_size=`, or the cropped zone (`crop=`); without a
  readable ratio (remote URI) the bounds become CSS `max-width` /
  `max-height`. `st_video` is not covered (native element, see #56).
- **`st_image(align="left" | "center" | "right")`** (#83) — place one image
  locally; by default an image keeps following its container's alignment.
  The `text-align` inside an image `style` is deliberately NOT reinterpreted:
  doing so changed the HTML of 102 sumvadis blocks and the box tree of two
  ai4se6d images in flex grid cells.
- **`ScaleConfig.amphi(**overrides)`** (#84) — the lecture-hall preset
  (base 30 pt, tablet ×0.70, mobile ×0.55) both projection projects set by
  hand; the document base only.
- **`streamtex.i18n`** (#85) — `current_lang()` (`$STX_LANG` > `?lang=` >
  default), `set_languages()`, `T()` (fallback to the default language, then
  the first value; an empty string is a value; `strict=True` refuses bare
  strings), `TF()`, `with_lang()`; **`st_book(lang="auto" | code)`** hands
  the language to every block. Not exported by `from streamtex import *`:
  projects that define their own `T` keep it.
- **`stx validate --build --snapshot FILE` / `--against FILE`** — the HTML
  fingerprint of every block (base64 media hashed), and the list of blocks
  that render differently from a snapshot: a "rendered identically" check
  for any refactoring pass.

## [0.7.36] — 2026-10-03 — Safety net: see the defects before the screen does

Lot B of the roadmap (boards `lecons1` / `lots1`). Measured before release:
the real build of every block of the maintainer's three largest projects —
**1,658 blocks in 49 books** (all-trainings 34 books / 1,198 blocks,
sumvadis 10 / 268, ai4se6d 5 / 192) — with no error; 63 browser end-to-end
tests and the CLI non-regression (10 StreamTeX roots, two scenarios) show no
difference from 0.7.35.

### Added

- **`stx validate --build`** (#75) — runs the real `build()` of every block
  of every `book.py` (Streamlit AppTest, no browser, one subprocess per
  book), with a checking `st_book` that sets up the bibliography, TOC and
  markers and forwards the book's `block_args` / `block_kwargs`. Reports per
  block: the exception if `build()` raises, every image that resolves to
  nothing (an empty frame), every image inlined above 512 KB (#80), and —
  statically — a styled `st_block` with an empty body (renders nothing in
  the app). `--book PATH` (repeatable), `--timeout`. Run it in the project's
  environment: `uv run stx validate --build`. (`streamtex/cli/build_check.py`)
- **Project rules** (#76) — `[[validate.rules]]` in `stx.toml`, run by
  `stx validate`: `glob` + `forbid` / `require` regexes (every match /
  every file without a match is a violation, reported `path:line`), or
  `run` (a command whose non-zero exit fails), `severity = "error" |
  "warning"`. (`streamtex/cli/project_rules.py`)
- **`stx.load_json` / `load_toml` / `load_text` / `watch_file`** (#77) —
  data files read at build time are re-read when they change (mtime and
  size) and registered; a cached page set (session or persisted) is
  discarded when one of them changed. Reloading the page is enough.
  (`streamtex/watch.py`)
- `stx validate` lists, as information only, the top-level `def st_*` of the
  project that streamtex also provides (#79) — e.g. a local
  `st_hover_tooltip` kept after its promotion in 0.7.8.

### Changed

- **Page-cache key** (#53, #77) — now includes every `custom/**/*.py` (not
  only `styles.py`) and the helper modules next to the blocks in each block
  directory (`shared-blocks/` folders included): editing a tuning module no
  longer leaves a stale TOC / marker cache, even after a restart. Existing
  caches rebuild once.

### Fixed

- **`from streamtex import *` no longer exports sub-modules** (#78) —
  without `__all__` it exported 50 of them, and `streamtex/list.py`
  shadowed the builtin `list` in every block. `__all__` lists exactly the
  names exported before, minus the modules (measured on 1,151
  star-importing files of the maintainer's projects: none used a sub-module
  through the star import). Sub-modules stay importable explicitly.

## [0.7.35] — 2026-10-03 — Claude profiles: project mode, and nothing of yours overwritten

Lot A of the roadmap drawn from the maintainer's three largest projects
(boards `claude1` / `lots1`). Measured before release on copies of the 10
StreamTeX roots of the maintainer's machine (13 already-profiled targets),
against a frozen 0.7.34, in two scenarios (default answers / yes-to-all):
every remaining difference is listed under "Changed" below.

### Added

- **Project mode** (#71, supersedes #5) — a project declares its Claude
  content in `stx.toml`:
  ```toml
  [claude]
  mode = "project"
  profile = "presentation"
  include = []        # extra profiles merged in
  exclude = []        # groups left out, e.g. ["stx-ce", "ce"]
  ```
  `stx claude sync [--dry-run] [--force] [--remove]` makes `.claude/` match
  it and records every installed file (sha256), the profile and the
  streamtex-claude revision in `.claude/stx.lock`. The lock gives a 3-way
  comparison: an upstream change is applied, a local edit is kept and
  reported (`--force` replaces it, with a backup), a file no longer declared
  is removed only if unchanged, a file stx never installed is never touched,
  `custom/` never. `--remove` uninstalls symmetrically. `stx update`,
  `stx claude update --all` and `stx claude check` handle project-mode
  targets through the same path, the workspace root included when it
  declares project mode. `stx validate` checks the `[claude]` section.
  Git keeps `stx.toml` and `stx.lock`; the copies are ignored.
  (`streamtex/cli/claude_project.py`)
- **`stx claude install --dry-run`** (#70) — every file the install would
  write, nothing written. An install over existing files that stx did not
  install now stops and lists them; `--yes` proceeds.
- **`stx claude global status | remove`** (#74) — classify the `stx-*`
  entries of `~/.claude/commands` (current / outdated / obsolete / modified
  by you) and remove only stx copies (dry run unless `--yes`). Copies are
  now recorded in `~/.config/streamtex/global-commands.json`.
  (`streamtex/cli/claude_global.py`)
- **Optional global commands** (#72) — `[claude] global_commands = false`
  in `~/.config/streamtex/config.toml`, `--no-global-commands` /
  `--global-commands` on `stx install` and `stx update`
  (`$STX_GLOBAL_COMMANDS` underneath). Default unchanged: copied.
- **Duplicate report** (#73) — `stx claude check` and `stx status` list the
  command groups present both in `~/.claude/commands` and in a project
  (both load), obsolete global groups (`stx-pattern`) and, when the global
  copy is off, a workspace with no local profile. Silent otherwise.
- `stx claude update --commit` — untrack managed `.claude/` files from git
  and commit that change, on request.

### Changed

- **One installer** (#65, #66) — `install_profile` installs exactly the set
  that `update`, `diff` and `check` compare against
  (`collect_source_files`). A child profile (`extends`, e.g.
  `presentation`) now installs its parent then its `overlay/`; it used to
  land in `.claude/overlay/`, where Claude Code reads nothing. File set and
  modes of the other profiles are unchanged. `streamtex-claude/install.py`
  delegates to this installer when streamtex is importable.
- **A user-authored `CLAUDE.md` is never overwritten** (#67) — stx writes
  the root `CLAUDE.md` only when it owns it (absent, or equal to the render
  of the template installed before the update); otherwise the profile text
  goes to `.claude/CLAUDE.md` (Claude Code loads both — measured) and the
  root file stays byte-identical. Profiled projects whose root file is the
  render behave as before. `stx claude update --force` takes the root file
  back explicitly, with a backup in `.claude/.backup/`.
  *Measured difference:* the workspace clones of streamtex-docs whose
  git-tracked `CLAUDE.md` differs from their installed template are no
  longer rewritten (their tree stays clean); `--force` restores 0.7.34.
- **`settings.json` merged** (#68) — an existing `.claude/settings.json` is
  completed (missing keys, union of permission lists), never replaced;
  `check` treats a file that contains everything the profile sets as
  up to date.
- **stx no longer commits in your projects** (#69) — `stx claude update`
  adds the `.gitignore` block but untracks and commits only with
  `--commit`, printing the git commands otherwise. Clones of official repos
  declared in the workspace `[repos]` (created and pulled by `stx update`)
  keep the 0.7.34 migration commit so their tree stays clean for `git pull`.

### Fixed

- **`uv.lock` put back byte for byte after the hooks step** — `uv run
  pre-commit install` without local sources rewrites `uv.lock`; 0.7.34
  restored it with `git checkout` only when it was the sole modified file,
  which (a) left it rewritten whenever anything else was modified and
  (b) discarded a pending change of the user's to `uv.lock` (measured on a
  workspace clone: 1,142 insertions / 1,169 deletions lost). The file now
  gets its exact previous bytes back.
- `tests/test_cli_validate.py` — the "empty project" tests no longer see
  packs installed in the venv (they failed with all extras installed).

## [0.7.34] — 2026-09-15

### Fixed

#### Lists — the marker now follows the EFFECTIVE alignment, and no longer changes any width (#63)

- 0.7.33 gave lists two things that did not meet: a list with no
  parameter finally INHERITED `text-align` from its container, and
  `st_list(text_align=…)` finally moved the marker INTO the line.  The
  second only ever happened on the explicit parameter, so a list that
  merely inherited a centring centred its text and left its bullet at
  the far left of the row — the plain CSS defect of `text-align: center`
  without `list-style-position: inside`, and one a project could not
  repair from the outside (the marker is a `::before` of the row, out of
  reach of any block style).  Measured on a centred 969 px cell: the
  marker-to-text distance ran from 32 px to 418 px.  It is now 8 px on
  every item, inherited or declared, and the two spellings render
  identically.
- The 0.7.33 "inside" procedure changed widths.  It shrank the item's
  text cell (`--stx-list-grow: 0`) so that `justify-content` could move
  the pair, but a nested list lives inside that cell and shrank with it,
  and an item carrying a nested list had its marker placed against the
  whole box instead of against its own first line.  Measured on the same
  cell with `text_align="center"` on every list: nested lists at 92% of
  their container and markers up to 394 px from their text.  Both are now
  100% and 8 px.
- The marker mode is now the standard `list-style-position: inside`
  semantics: an inline box at the start of the FIRST LINE of the item's
  content.  The content keeps the whole width of the row, so a nested
  list keeps 100% of its item and lengthening an item moves neither the
  list nor the grid that carries it.
- The exported HTML carried the same contradiction: `ol, ul {
  text-align: left; }` in the document head, the export twin of the
  inline floor 0.7.33 removed from the live root.  It is gone, so an
  exported list inherits its alignment like every other element, and the
  document resolves `list-style-position` the way the live page does.

### Changed

- `st_list(text_align="center"|"right")` and an INHERITED `center`/`right`
  are now exactly equivalent — from a container, a grid cell, or
  `PresentationConfig(text_align=…)`.  Declaring the alignment once on the
  page is enough; no per-list parameter is needed.
- Live, the mode is decided per ITEM by the marker observer, from
  `getComputedStyle(row).textAlign` — the only place an inherited value is
  known.  It is carried by a `.stx-list-item--inside` class, added and
  removed like every other thing the observer writes, and re-decided when
  a list's alignment changes.  No `!important`, no inline style on any
  text.  A nested list that re-declares its own alignment is handled with
  no extra scoping, since each item resolves its own value.
- The sentinel span no longer carries `data-stx-list-justify` /
  `data-stx-list-grow`; `st_list(text_align=)` declares the alignment and
  nothing else.  `block_align=` and the deprecated `align=` are unchanged.

### Notes

- Non-regression: a list with no alignment parameter, in a container that
  declares no alignment, renders exactly as in 0.7.33 — the marker stays
  in its own column and wrapped lines keep their hanging indent (guarded
  by the e2e control cases, nested ones included).

## [0.7.33] — 2026-09-15

### Fixed

#### Lists — `st_list(align=)` had been inert since 0.6.13, and lists refused to inherit `text-align` (#61)

- `align="center"` produced **no geometric change at all**, live and in
  the HTML export.  `list.py` put `data-stx-list-width="fit-content"` on
  the sentinel span and `stx_global.css` selected on that ATTRIBUTE, but
  the marker observer forwards every `data-stx-*` as a CSS custom
  property (`--stx-list-width`) and never copies the attribute onto the
  parent, so the rule never matched; the export emitted no width either.
  Silent regression of the 0.6.13 marker migration — the unit tests only
  asserted the marker HTML string.  Measured in a 681 px grid cell: root
  width 681 with and without the parameter.
- The list root also carried a hard-coded INLINE `text-align: left`,
  added to stop an inherited alignment from splitting bullet and text.
  It made alignment un-inheritable for every user and could not be
  undone from a project (inline beats any per-instance rule).  A list is
  now an ordinary inheriting element: a container that centres its text
  centres its lists.
- The docstring of `align=` was wrong (it announced `align-items:
  <align>`, the code did `width: fit-content`).
- `streamtex-docs` uses `align=` 17 times and demonstrates it in the
  official manual; those examples become functional again.  The
  `streamtex-docs` repository should be updated separately to show
  `text_align=` wherever centring the TEXT is the real intent.

### Added

#### Lists — `text_align=` and `block_align=`: the two CSS notions, finally distinct (#61)

- `st_list(text_align=)` — `"left" | "center" | "right" | "justify"`.
  Aligns the TEXT and, for `center`/`right`, moves the marker INTO the
  line so bullet and text travel together — the equivalent of the CSS
  pair `text-align` + `list-style-position: inside`, which the flex-box
  rendering had no way to express.  **It never changes any width**, so a
  list keeps filling its grid cell: the safe choice when the geometry
  must stay stable.  `None` (default) declares nothing and inherits.
- `st_list(block_align=)` — `"left" | "center" | "right"`.  Places the
  list BOX with `width: fit-content` + automatic margins.  Documented
  with its trade-off: the list becomes as wide as its content, so
  editing one item moves the layout.
- `st_list(align=)` is kept as an exact synonym of `block_align` (no
  runtime warning, no breakage for existing projects).  An unknown value
  on any of the three now raises `ValueError` instead of being ignored.
- Live, every knob is a `--stx-list-*` custom property read by
  `stx_global.css`; `text-align` is carried by a `.stx-list--aligned`
  modifier class that exists only when the caller asked for it, so a
  list that asks for nothing declares nothing and inherits.  The export
  emits the standard properties on the real `<ul>`/`<ol>`.

#### Presentation — `PresentationConfig(text_align=)` (#61)

- Declares the page default alignment once on `.stMain
  .block-container`, inherited by every text, block and list, instead of
  repeating it on each element.  Emitted **without** `!important`, so
  any element that declares its own alignment keeps it — a declared
  value always beats an inherited one.  `None` (default) emits nothing.
  An unknown value raises `ValueError` at construction.

### Deprecated

- `st_list(align=)` — use `block_align=` for the box placement, or
  `text_align=` when the intent is to align the text.  Still supported,
  still an exact synonym, no runtime warning.

### Notes

- Non-regression: a list with no alignment parameter **and no inherited
  alignment** renders exactly as in 0.7.32 (guarded by the e2e control
  case).  A list inside a container that declares an alignment now
  inherits it, which is the point of the fix.
- Tests: `TestListAlignmentParameters` (19 unit cases), `TestPageTextAlign`
  (8 unit cases) and the real-Chromium `tests/e2e/test_list_alignment.py`
  (6 geometric scenarios, fixture `list_alignment_app`) — the HTML-string
  tests are what let all three defects through, so the new net measures
  boxes.  Run with
  `uv run pytest -m e2e tests/e2e/test_list_alignment.py -v`.

## [0.7.32] — 2026-09-15

### Fixed

#### Presentation — `center_content=True` had no visible effect with `enforce_ratio=False` (#59)

- The page container got `display:flex; justify-content:center` but no
  height of its own (it wrapped its content), so nothing was centred:
  a single-title page measured 237 px tall with its content at 0 → 125 px
  on a 1080 px viewport.  `enforce_ratio=True` was no workaround for
  multi-screen documents (it caps the container at `100vh` and truncates).
- With `enforce_ratio=False` the container now gets
  `min-height: calc(100vh - <footer_height>)` (`100vh` without footer) as
  a **floor only**, plus `flex: 0 0 auto`, and its direct Streamlit child
  (`stVerticalBlock`) no longer stretches (`flex: 0 0 auto`): a page
  shorter than the screen is vertically centred, a taller page keeps
  growing and scrolling.  `enforce_ratio=True` is untouched.
- The container's own `flex: 0 0 auto` also closes a related defect: as
  a flex item of `.stMain` (column, `100vh`) with Streamlit's
  `flex: 0 1 auto`, a `display:flex` container could **shrink to the
  viewport** and centre a taller page in 100vh, pushing its top above
  the scroll origin (unreachable content) — measured on the in-repo
  fixture with 0.7.31.
- Measured after the fix (1920×1080, real 41-page deck): single-title
  page container 1032 px, content 398 → 523; a 24 849 px page keeps its
  height and scroll.
- Tests: `TestCenterContentWithoutRatio` (4 unit cases) and the
  real-Chromium `tests/e2e/test_presentation_center.py` (3 cases, new
  fixture `fixtures/presentation_center_app` driven by env flags): short
  page centred in the container's content box and container = 100vh −
  footer; tall page same `scrollHeight` with and without
  `center_content` and its last element reachable; `enforce_ratio=True`
  unchanged (`max-height: 100vh`, `overflow: hidden`, no `min-height`).
  The first two fail on 0.7.31.  Run with
  `uv run pytest -m e2e tests/e2e/test_presentation_center.py -v`.

## [0.7.31] — 2026-09-15

### Fixed

#### Marker navigation — a next/prev key pressed just after a page change was silently dropped (paginated books) (#57)

- In a paginated book the floating-widget script (`marker.py`) is
  re-injected on every rerun and only flipped `_initialized` after a
  fixed 500 ms delay; `keyHandler` and `navigateTo` returned early until
  then, so a `next_keys` / `prev_keys` press (or a ▶ / ◀ click on the
  bar) arriving in that window did nothing and was never replayed.
  Measured with Playwright: 20 presses lost out of 40 when each press
  followed the previous page change by 100 ms (in-repo 15-page deck and
  a real 41-page training deck alike).
- The request is now **queued and replayed**: `keyHandler` and the
  ▶ / ◀ buttons go through `step(delta)`, which before init records a
  net step count on `hostWin._stxPendingStep` (survives the
  re-injection, like `_stxPendingPage` in `book.py`; capped at ±2 so a
  rapid double press still advances by two — the 0.7.10 coalescing
  semantics; 3 s TTL so a stale request never fires on an unrelated
  rerun) and `init` replays it once.  When a page navigation is already
  in flight at init time (`hostWin._stxScrollReset` set by `book.py`),
  the replay is deferred to the instance that lands, otherwise
  `book.py` would coalesce it into the in-flight navigation and drop it.
- A second, previously undiagnosed gap is closed as well: Chromium
  neuters every listener registered by an iframe's script the moment
  that iframe navigates or is removed, and on real decks Streamlit
  replaces the widget iframe ~150 ms *before* the new script runs — no
  handler at all during that gap.  A persistent key guard is now created
  and registered through `hostWin.eval` (host-document realm, installed
  once per window, survives re-injection) and queues a next/prev key
  into the same `_stxPendingStep` whenever no initialised widget
  instance is live.
- The init keeps its 500 ms floor (it must run after `book.py`'s scroll
  resets at 0/50/100/200/400 ms, or `prev` landing on the last marker of
  the previous page and `?marker=` deep links would be undone) and now
  only waits *longer* — 50 ms retries up to 2 s — when the marker
  elements are not in the DOM yet (slow renders).  Nothing else changes:
  keys, `scroll_offset`, the bar, the popup, the sidebar tables and the
  `book.py` coalescing are untouched; the HTML export has its own
  navigation script and is not affected.
- After the fix: 0 lost out of 40 on the in-repo deck (300 / 700 /
  1 200 / 2 000 ms delays: 0 lost), 0 out of 40 on the 41-page training
  deck (marker-count instrument, two runs).  Partially addresses navigation-refactor
  task 6.14 / 6.6 (readiness signal) — the "shorten the init" half is
  deliberately left for a later phase.
- Tests: `TestPendingStepQueue` (2 unit cases) and the real-Chromium
  `tests/e2e/test_marker_key_queue.py` (7 cases, new 12-page fixture
  `fixtures/marker_key_queue_app`): a press 50 ms after a page change is
  honoured, a double press advances by two, a ▶ click in the window is
  honoured, dead time per page stays under 2 s, a press during an
  intermediate page's init survives an in-flight navigation, a key
  pressed while the widget iframe is dead is caught by the host-realm
  guard, and the guard that `prev` still lands on the last marker of
  the previous page by scrolling.  The bug cases fail on 0.7.30 and
  pass on 0.7.31.
  Run with `uv run pytest -m e2e tests/e2e/test_marker_key_queue.py -v`.

## [0.7.30] — 2026-09-01

### Fixed

#### Packaging — PyPI wheel shipped Git LFS pointers instead of the logo PNGs (#50)

- The published wheel (verified on 0.7.29, present since at least
  0.7.26) contained 129/132-byte ASCII **Git LFS pointer files** in
  place of `streamtex/static/logo-stx-tiny.png` and
  `streamtex/static/logo-stx.png` — the "Powered with StreamTeX" logo
  of export sidebars and the marker bar rendered broken, and since
  0.7.29 the export materialised the pointer as an ASCII `data/` asset.
  Not fixable user-side (`git lfs pull` does not apply to a venv).
- Root cause: `.gitattributes` tracks images via LFS; `ci.yml` checks
  out with `lfs: true` but `auto-tag.yml` (the build+publish pipeline)
  did not — `uv build` packaged the pointers as-is.
- `auto-tag.yml` now checks out with `lfs: true`, and a packaging
  guard right after `uv build` opens the produced wheel AND sdist and
  fails the release if any file starts with the LFS pointer signature
  — covering every current and future LFS-tracked binary, not just the
  two known logos.  CI/packaging fix only, no library code change.

## [0.7.29] — 2026-09-01

### Fixed

#### HTML export — served media materialised into the export (#48)

- A project following the "served, never inlined" pattern
  (`configure_image_path("app/static/media")`) exported HTML whose
  `src="app/static/…"` references only a running server can resolve:
  opened over `file://` (Desktop download, shared archive), **all such
  media were broken** while `data/` held only collector-tracked assets.
  HTML twin of the PDF bug fixed in 0.7.28 (#44).
- New post-pass `materialize_served_media` on the EXPORT copy only (the
  live render is untouched): `src=`/`poster=` attributes starting with
  `app/static/` are resolved on disk (`configure_image_path` `fs_root`,
  Streamlit's `app/static` convention, or `<project>/static` for the
  headless CLI) and either registered into the `AssetCollector`
  (`AssetMode.EXTERNAL` → real files under `data/`, SHA-256 dedup) or
  inlined as data URIs (`EMBEDDED`).  Unresolvable references are left
  unchanged with a warning — deployments that serve `/app/static/`
  next to their exports keep working.
- Applied to the "Download as…" panel, `mode=ALWAYS` auto-exports and
  `stx export html`.  Documented limitation: CSS `url()` references are
  not rewritten.
- Tests: `TestMaterializeServedMedia` (8 unit cases) + real-Chromium
  e2e over `file://` (`tests/e2e/test_export_served_media.py`): the
  pre-fix breakage is pinned, then the image paints from `data/…`
  (EXTERNAL) and from a data URI (EMBEDDED) with no server running.

## [0.7.28] — 2026-08-31

### Fixed

#### PDF export — relative media resolved against the running server (#44)

- `export_pdf()` loads the document on `about:blank`; every relative
  `src`/`poster`/CSS `url()` was dead at print time — projects following
  the recommended "served, never inlined" pattern
  (`configure_image_path("app/static/media")`) printed PDFs with **all
  images missing** (only the `alt` text) and empty frames instead of
  video posters.
- New `PdfConfig.base_url: str = ""` (additive): when non-empty, a
  `<base href>` tag is injected right after `<head>` before rendering,
  so Chromium resolves the document's relative URLs against it (and
  `networkidle` waits for those loads).  Normalised to a trailing `/`,
  attribute-escaped, skipped if the document already declares a
  `<base>`.  Empty default = byte-identical pipeline to 0.7.27.
- The "Download as..." panel and `mode=ALWAYS` auto-exports fill
  `base_url` automatically with the running server's own address
  (`http://localhost:{server.port}{server.baseUrlPath}` from
  `st.get_option`, with `st.context.url` as fallback) — the PDF now
  shows the same media as the screen with zero configuration.  An
  explicit `PdfConfig.base_url` always wins; bare mode degrades to the
  historical behaviour.
- Tests: `TestInjectBaseHref` + `TestExportPdfBaseUrl` (fake Playwright
  — HTML handed to Chromium is byte-identical without `base_url`), and
  a real-Chromium e2e (`tests/e2e/test_pdf_media_base_url.py`) proving
  the image XObject is embedded when the base is set, poster included.

#### HTML export — keyboard navigation honours hidden markers (#45)

- Documented contract of `st_marker(hidden=True)` (and of
  `st_slide_break`, `marker_hidden=True` by default): hidden = absent
  from the popup, ALWAYS a keyboard stop.  The live app honours it; the
  static export's floating bar filtered hidden markers out of
  PageUp/PageDown/arrow **and ◀ ▶ button** traversal — one press skipped
  a whole block's sub-slides.  The export bar now walks the FULL marker
  list, exactly like the app (`marker.py` is the reference semantics).
- App-parity display changes: the counter shows the GLOBAL index and
  total (`n / all markers`, hidden included); the popup still lists
  visible markers only but numbers them by global index; between two
  visible markers the label falls back to the next visible one; the bar
  now appears even when ALL markers are hidden (pure
  `st_slide_break` decks gain keyboard navigation in exports).
- Deep links unchanged: `?marker=`/`#anchor` of a hidden marker still
  lands on it; the `__stxMarkerNavigateTo` hook now takes the global
  index directly (the global→visible mapping is gone).
- Popup first-click fix: the counter's popup never opened on the FIRST
  click (inline-style toggle compared `''` to `'none'`); it now opens
  on the first click.
- Perimeter: `_MARKER_NAV_JS` only — `stx_scroll_spy.js` (shared
  live/export), the live app JS and the deep-link script are untouched;
  the 10-scenario live navigation harness passes unchanged.
- Tests: `TestMarkerNavParity` contract tests + a new real-Chromium
  e2e harness for the export bar
  (`tests/e2e/test_export_marker_nav.py`, 9 scenarios: full traversal
  order, back navigation, buttons, labels, popup content/global
  numbering, popup click, hidden deep links, no-hidden-marker document
  unchanged).

## [0.7.27] — 2026-08-30

### Added

- **Deep links into a paginated book — `?marker=` / `?page=`** (#42). A
  link from one deck to another could only land on page 1. `st_book(
  paginate=True)` now honours, on the first run of a session, `?marker=
  <key-or-slug>` (the `key=` given to `st_marker()`, or the slug of the
  marker label) and `?page=<n>` (1-based); `?marker=` wins, invalid values
  are ignored, and no other parameter (`?lang=`…) is read or modified. The
  server resolves the page from the existing marker cache (no extra
  render) and hands the marker index to the navigation JS as the initial
  `_stxMarkerStartIdx`, so the widget scrolls to a mid-page marker through
  the already-proven cross-page path. (`streamtex/deeplink.py`,
  `streamtex/book.py`)
- **`st_marker(label, key="…")`** — optional stable identifier for deep
  links, independent of the label so it survives a translation or a
  rewording (`st_marker(T(leaf, lang), key="electricity")`). Stored in
  the marker cache as `entry["key"]`. (`streamtex/marker.py`)
- **Static HTML export honours the same links, client-side** — a small
  script reads `?marker=` / `?page=` **and** `#<key>` / `#stx-marker-…` /
  `#stx-goto-<n>`, scrolls to the marker and syncs the floating bar; the
  static server ignores the query, so one URL form works for the app and
  the export; a page without markers resolves to its first TOC heading;
  after the initial landing, a hash change (sidebar click) resolves the
  hash only. Inert without a parameter. Verified in Chromium on the
  advanced manual (8 URL forms). (`streamtex/export_enrich.py`)
- **`stx.page_url(base, marker=…, page=…, **params)`** — builds such a
  link while keeping the query `base` already carries (a hub can wrap its
  own `with_lang()` link); blocks never compute page numbers.

## [0.7.26] — 2026-08-29

Multilingual documents — three library gaps found by the POSTAIR / AI Day
2026 bilingual decks (EN/FR on 0.7.25, `st_book(block_kwargs={"lang": …})`),
closed here so that the project no longer needs local workarounds.
Issues #37–#41.

### Added

- **`stx export html --lang CODE` and `ExportConfig.lang`** (#38) — the
  `<html lang>` attribute of the exported document is no longer hard-coded
  to `"en"`. Resolution order: `--lang` > `$STX_LANG` > `"en"`. Reading
  `STX_LANG` means the one variable a `book.py` already reads to pick the
  language of its blocks also sets the document language — a single
  `STX_LANG=fr stx export html .` does both. The value is validated as a
  BCP 47-looking tag (`fr`, `de-CH`); anything else falls back to `"en"`
  rather than breaking the `<head>`. (`streamtex/export.py`,
  `streamtex/cli/export_cmd.py`)
- **`stx export html --suffix TEXT`** (#38) — appended to the output
  basename (`--suffix -fr` → `<project>-fr.html` + `<project>-fr/` assets)
  so one output directory can hold every language of a document.
- **Pagination cache keyed by `block_kwargs`** (#40) —
  `_compute_cache_hash()` now folds a deterministic fingerprint of the
  forwarded `block_args` / `block_kwargs` into the cache key, and the
  persistent file becomes `.stx_cache/page_cache-<fp8>.json` when they are
  non-empty. A deck opened with `?lang=fr` after an EN warmup rebuilds its
  TOC / markers / page titles in French instead of reusing the English
  sidebar, and the EN and FR caches coexist on disk instead of overwriting
  each other at every switch. Projects that forward nothing keep the exact
  same hash and file name. Keep forwarded kwargs to plain data (str / int /
  bool / lists / dicts): an object whose `repr` embeds a memory address
  would invalidate the cache on every run. `stx cache warmup` reports every
  `page_cache*.json` it wrote. (`streamtex/book.py`,
  `streamtex/cli/cache_cmd.py`)

### Fixed

- **`BibConfig.locale` is now read by the formatters** (#39) — the field
  was declared and documented ("en" or "fr" for connector words) but never
  used. A `_LOCALE_WORDS` table now drives `authors_short` ("Vaswani &
  Shazeer" → "Vaswani et Shazeer"), APA (", & " → ", et ", "In" → "Dans"),
  IEEE (" and " → " et ", "in" → "dans"), and the `pp.` / `vol.` / `no.`
  abbreviations of MLA, IEEE, Chicago and Harvard (`p.`, `vol.`, `n°` in
  French). `locale="en"` output is byte-identical to before; an unknown
  locale falls back to English with a single warning, a region tag
  (`fr-BE`) falls back to its base language. (`streamtex/bib.py`)

### Documentation

- `st_book(block_args=, block_kwargs=)` documented outside the CHANGELOG
  (#37): cheatsheet "st_book — Full Signature" and a new section of the
  advanced manual, with the reference example "a language passed to every
  `build(lang)`".
- New advanced-manual chapter **Multilingual Documents** (#41): leaves
  `{"en": …, "fr": …}` + `T()` / `TF()`, language in the address
  (`STX_LANG` > `?lang=` > default), double export, i18n quality gate —
  POSTAIR (`sumvadis-streamtex`) as the reference implementation.

## [0.7.25] — 2026-08-22

### Fixed

- **`crop=` now measures images served via `configure_image_path`** —
  the "served, never inlined" pattern deliberately keeps the URI out of
  the static sources so `get_image_src` emits a served URL instead of
  inlining base64; `crop=` used to fail there with
  `ValueError: cannot locate local image` even though the bytes are on
  the server's disk. `get_natural_size()` now locates them, in priority
  order, before falling back to the unchanged explicit error:

  1. the new explicit `fs_root=` (see below);
  2. Streamlit's `app/static` serving convention — a base path
     `app/static[/rest]` maps to `<main script dir>/static/rest`, with
     the main script resolved from the ScriptRunContext (never from the
     cwd when a runtime is active), and a cwd anchor only in headless
     contexts (CLI export, which chdirs to the project dir). Every
     anchor is guarded by a file-existence check — a wrong anchor falls
     through to the explicit error, never a mis-measurement.

  The URL-vs-base64 decision of `get_image_src` is untouched, and
  `natural_size=` remains prioritary with zero disk access.

### Added

- **`configure_image_path(base_path, fs_root=None)`** — optional
  filesystem directory holding the bytes behind the served prefix
  (e.g. `fs_root=Path(__file__).parent / "static/media"`). Only used by
  `crop=` to read natural dimensions; also covers prefixes outside
  `app/static` (CDN or reverse-proxy setups with a local mirror) where
  the automatic derivation cannot help.

## [0.7.24] — 2026-08-21

### Added

- **Edge cropping in `st_image` — `crop=`** — cut a percentage of each
  edge of an image at display time (status bar, banner, margin of a
  screenshot) without producing a cropped derivative at the source:

  ```python
  # % cut from each edge, CSS inset order: (top, right, bottom, left)
  st_image(width="44vw", uri="captures/x.png", crop=(4, 0, 10, 6))

  # Remote URI: pass the natural dimensions explicitly
  st_image(uri="https://cdn.example/x.png", crop=(4, 0, 10, 6),
           natural_size=(2560, 1800))
  ```

  - `crop=` accepts a 4-value tuple in CSS inset order (same convention
    as `clip-path: inset(...)`, `margin`, `padding`) or a `CropConfig`
    dataclass (new module `streamtex/image_crop.py`, exported from the
    package root). Values are percentages of the *natural* dimensions,
    floats allowed. `width` designates the **visible zone** (the crop
    result); `height` must stay `"auto"` in this version.
  - Pure-CSS implementation, no JavaScript: an `overflow:hidden`
    container with the visible zone's `aspect-ratio`, the img enlarged
    to `100% / (1 - left - right)` and shifted with
    `transform: translate(-left%, -top%)` — percentage translations
    refer to the img's own box, so the cropped edges align exactly.
    Passes through the HTML export untouched.
  - Natural dimensions resolved in priority order: `natural_size=`
    (as-is, no read), local file bytes (Pillow for bitmaps, SVG
    `width`/`height`/`viewBox` parsing — cached by `(path, mtime)` like
    the base64 encoding), http(s) URIs (explicit `natural_size=`
    required in this version; automatic header sniffing is planned).
  - Noisy validation, never a silently empty or distorted rendering:
    values outside `[0, 100)`, `top+bottom >= 100`, `left+right >= 100`,
    explicit `height=` with `crop=`, `natural_size=` without `crop=`,
    unreadable dimensions — each raises an explicit `ValueError`.
  - Interactions covered by tests: `overlay=` (the `MediaOverlay` badge
    anchors on the visible zone, never on the cropped-away bands),
    managed images (`display_width`/`display_zoom` apply to the crop
    container; the editor panel shows the full source), `link=`/`hover`
    (wrap the container), `st_zoom` (CSS zoom multiplies correctly),
    HTML export (same fragment as the live app).
  - E2E pixel-measurement suite in headless Chromium
    (`tests/e2e/test_crop_geometry.py`): visible-zone box, landmark
    pixel alignment, zoom multiplication, badge position, export parity.
  - `crop=None` (default) keeps the emitted HTML byte-identical to
    previous versions (guarded by non-regression tests).

### Changed

- **Pillow promoted to a core dependency** (`Pillow>=10.0`) — required
  by the crop feature to read local image dimensions. It was already
  installed transitively via matplotlib, so the effective installation
  footprint is unchanged.

## [0.7.23] — 2026-08-13

### Added

- **Native overlay slot in `st_image` — `MediaOverlay`** — a badge
  ("pastille") rendered by `st_image` itself inside the image's final
  display box, e.g. an AI-transparency mark ("✦ AI"):

  ```python
  st_image(uri="hero.png", overlay=MediaOverlay(
      text="✦ AI", position="bottom-right",
      aria_label="This image was generated by an AI model",
  ))
  ```

  - `MediaOverlay(text, position="bottom-right", css="", aria_label="")`
    (new module `streamtex/media_overlay.py`, exported from the package
    root). Positions: `bottom-right`, `top-right`, `bottom-left`,
    `top-left`. `css` is appended after the neutral default pill so
    project conventions win in cascade order; `aria_label` emits the
    accessible disclosure (art. 50 AI Act). `text` and `aria_label` are
    HTML-escaped.
  - The emission wraps the `<img>` in a `<span class="stx-media-box">`
    (`position:relative`) holding the badge
    `<span class="stx-media-overlay" role="note">`. The wrapper is
    emitted **after** the managed display settings (`display_zoom`,
    `display_width`) are resolved and carries the resolved width, so the
    badge anchors on the image's real box whatever zoom or width —
    downstream projects no longer need to recompute offsets from the
    sidecar. Auto margins (centering) found in the caller style are
    transferred onto the wrapper.
  - The badge is `pointer-events:none` (a `link=` stays fully
    clickable — the anchor wraps the whole box; the hover class stays on
    the anchor), travels inside the image element in the HTML export,
    and in editor mode wraps only the `<img>` (the "Edit Image" panel
    stays outside).
  - `overlay=None` (default) keeps the emitted HTML **byte-identical**
    to 0.7.22 — guarded by a character-exact non-regression test.
  - New chapter "Media Overlays" in the advanced manual
    (`streamtex-docs/manuals/stx_manual_advanced`) with the
    AI-transparency mark example.

### Fixed

- **`stx publish check` false negative on `__version__`** — the check only
  accepted a top-level literal `__version__ = "x.y.z"` line, so the
  library's own dynamic resolution
  (`__version__ = _pkg_version("streamtex")`, indented inside the import
  guard) failed the check and blocked `stx publish pypi`. Dynamic
  `importlib.metadata` resolution is now recognized and passes (it matches
  `pyproject.toml` by construction).

## [0.7.22] — 2026-08-01

### Added

- **`MarkerConfig.scroll_offset`** — the gap left above a marker when
  navigation scrolls to it is now configurable (default `80`, unchanged
  behaviour). It was hard-coded in three places: the JS `OFFSET` used by
  `scrollToTarget()` and the two `scroll-margin-top: 80px` rules of the
  marker anchors, with no way to override it.

  The 80 px leave room for a header, but they break full-height slides:
  a section reached **by scrolling** — that is, every `st_slide_break`
  section after the first one of a block — starts 80 px lower, so a slide
  sized to fill the viewport no longer fits and its bottom is cut off. The
  first section of a block is unaffected, because a page change resets the
  scroll to 0 — hence the puzzling asymmetry between the first slide of a
  block and the next ones. Presentation decks can now set
  `MarkerConfig(scroll_offset=0)` once in `book.py` instead of
  compensating with negative spacing at every slide break.

  The CSS anchor offset and the JS scroll offset are derived from the same
  field, so a keyboard jump and an anchor jump always land at the same
  position (covered by a test).

## [0.7.21] — 2026-07-29

### Fixed

- **`st_book` cache build crash on Streamlit ≥ 1.60** — Streamlit 1.60 removed
  `widget_user_keys_this_run` / `widget_ids_this_run` from `ScriptRunContext`
  and moved them to the new `SharedRunState` exposed as `ctx.shared`, so
  `_isolate_widget_keys` raised `AttributeError: 'ScriptRunContext' object has
  no attribute 'widget_user_keys_this_run'` on every paginated render (the
  0.7.19 fix only covered the 1.58 `ThreadSafeSet` change). A new
  `_widget_key_holder` resolver finds the key sets on the context (<1.60) or
  on `ctx.shared` (≥1.60), and skips isolation gracefully on any future
  layout instead of crashing the cache build.
- **`generate_image(base_image=...)` rejected by OpenAI** — raw `bytes` reached
  `client.images.edit` without a filename, so the multipart part was sent as
  `application/octet-stream` and the API answered
  `unsupported_file_mimetype`. Bytes are now wrapped in a named file-like
  object (`_as_named_image_file`), with the extension sniffed from the magic
  bytes (PNG / JPEG / WebP); file-like inputs pass through unchanged.

## [0.7.20] — 2026-06-29

### Added

- **`BibConfig` citation / hover-card styling** — four optional fields let a deck
  restyle citations without hand-written CSS against private class names:
  - `cite_color` — in-text citation colour (`None` = inherit surrounding text,
    the previous behaviour).
  - `card_width` — hover-card width (`None` = library default 420px).
  - `card_font_scale` — multiplier on every card text size (1.0 = default; 2.0
    doubles them). The card is `position:fixed`, so this is independent of slide
    zoom.
  - `card_css` — raw CSS appended last as an escape hatch for any property not
    covered above (e.g. `#stx-bib-card{max-height:70vh;overflow-y:auto;}`).

  All four default to a no-op, so existing decks render identically. The scaffold
  emits a second `<style>` only when at least one field is set.

## [0.7.19] — 2026-06-29

### Fixed

- **`st_book` cache build crash on Streamlit ≥ 1.58** — `_isolate_widget_keys`
  called `.copy()` on `ScriptRunContext.widget_user_keys_this_run` /
  `widget_ids_this_run`, which Streamlit 1.58 changed from a plain `set` to a
  `ThreadSafeSet` (no `.copy()`), raising `AttributeError: 'ThreadSafeSet'
  object has no attribute 'copy'` on every paginated render. Snapshot/restore
  is now version-agnostic (`_snapshot_widget_keys` / `_restore_widget_keys`):
  it uses `.snapshot()` on a `ThreadSafeSet`, `set()` on a plain set, and
  restores in place (`.check_and_add` / `.update`) so the thread-safe
  container type is preserved. Verified end-to-end against Streamlit 1.58.

## [0.7.18] — 2026-06-29

### Fixed

- **`stx pack add --dev` for monorepo packs** — the command conflated a
  local pack's *manifest directory* (`_pack_manifest.toml`, in the inner
  package module) with its *distribution root* (`pyproject.toml` /
  `setup.py`, what `uv` installs). Pointing at the repo root failed
  manifest validation (`PV001`), while pointing at the package module
  recorded a uv source `uv sync` could not build. `add` now resolves both
  anchors independently (`_resolve_local_pack_layout`): it validates the
  manifest wherever it lives and always records the buildable distribution
  root as the editable source. Either input path (repo root or package
  module) now yields a working editable install. Regression tests added.

## [0.7.17] — 2026-05-26 — generic artifact engine (manifest 0.2)

### Added

- **`streamtex.core.artifacts` subpackage** — generic engine for extended
  pack artifacts under the additive `[pack.data]` section of manifest
  format **0.2**. Eight categories supported:
  - `palette` — JSON canonical, Python view at import (composable Style atoms)
  - `ai_prompt` — prefix + per-orientation suffixes for AI image generation
  - `archetype` — markdown + YAML frontmatter, reusable visual scene patterns
  - `guideline` — markdown + YAML frontmatter, opposable R-rules
  - `skill` / `agent` — pack-scoped Claude Code skill/agent (install hook
    to `.claude/custom/<subdir>/<pack_slug>__<name>.md`)
  - `asset` — `_manifest.toml` + binary files with license tracking
  - `integration` — open-contract recipe per third-party framework
- Per-category modules (`palette.py`, `ai_prompt.py`, …) each ship a
  TypedDict / dataclass view, a dedicated validator (`PAV*` / `APV*` /
  `ARV*` / `GLV*` / `SKV*` / `AGV*` / `ASV*` / `INV*` codes), and a
  typed loader.
- `streamtex/cli/artifact_cmd.py` — new CLI surface
  `stx artifact list|show|validate|install [--kind <k>] [--pack <p>]`.
- Lifecycle hook for skills/agents: `install_claude_artifact()` copies
  pack-shipped Claude artifacts into `<project>/.claude/custom/` with a
  namespaced filename. Confirmation prompt by default at the CLI;
  `--yes` to skip.
- `contracts.PackManifest` gains optional `PackDataSection` (TypedDict).
- Reference example: `streamtex-pack-gse v2.0.0` ships 17 artifacts
  across 6 of the 8 categories.

### Notes

- Format **0.2** is additive. Existing format-0.1 packs (pack-design
  v0.3.0, pack-manuals v0.2.0) work unchanged. A 0.2 pack with no
  `[pack.data]` section is identical to a 0.1 pack.
- Supersedes the now-removed `streamtex-shared/graphic-designs/gse/`
  legacy file-copy system.

## [0.7.16] — 2026-05-25 — optional `FontsBundle` Protocol + `stx --help` quick-start

### Added

- **`FontsBundle` Protocol** in `streamtex.core.contracts` — declares the
  shape a design system MAY expose for typography (`body_family`,
  `heading_family`, `code_family` as composable `Style` objects). Kept as
  an **optional** bundle (not in `REQUIRED_BUNDLES`) so existing third-party
  design systems remain conforming without modification. The three slots are
  intentionally kept distinct (body vs heading vs code) so downstream
  documents can diverge typography per role without touching the pack.
  Referenced by `streamtex-pack-design 0.3.0` which adds a `_Fonts` bundle
  on all three of its design systems.
- Optional-bundles docstring next to `REQUIRED_BUNDLES` updated to mention
  `fonts` in the optional set.

### Changed

- **`stx --help` shows a quick-start header** — the top-level CLI docstring
  now surfaces the streamtex.org link, the three commands a new user needs
  (`stx install .`, `stx project new <name>`, `stx run`), and a pointer to
  the `/stx-guide` slash command in Claude Code. Replaces the previous
  one-liner that gave no entry point for first-time users. Test:
  `test_cli_help_shows_quickstart`.

## [0.7.15] — 2026-05-25 — `stx sync` + deterministic `stx update --locked`

### Added

- **New top-level command `stx sync`** — project-level dependency sync.
  Wraps `uv sync --locked` (deterministic, idempotent) for any directory
  containing a `pyproject.toml`. Walks up from the cwd to find the
  project root; `stx sync <path>` targets a specific directory.
- **`stx sync --upgrade-deps`** removes `--locked` so `uv sync` may
  refresh `uv.lock` from `pyproject.toml`. Use when pyproject changes
  intentionally.
- **`stx update --upgrade-deps`** flag: opt back into the legacy
  behaviour (`uv lock --upgrade-package streamtex` + plain `uv sync`).
  Required when bumping streamtex after a new PyPI release.

### Changed

- **`stx update` now uses `uv sync --locked` by default.** Routine
  updates no longer rewrite `uv.lock` — they fail loudly when the lock
  diverges from `pyproject.toml`, with a hint pointing to
  `--upgrade-deps`. Eliminates silent lock flip-flop between editable
  and PyPI modes.
- The `--no-sources` fallback (used when a local editable source is
  missing) still rewrites the lock; `_restore_uv_lock_if_only_dirty`
  brings it back to the committed state after sync.

## [0.7.14] — 2026-05-24 — `stx claude update` redesign

### Changed

- **`stx claude update` now removes orphan files by default.** Files
  installed previously but no longer declared by any `streamtex-claude`
  manifest are removed automatically. Empty parent directories left
  behind are cleaned up too.
- **A confirmation prompt is shown** before any destructive action
  (orphan removal, modified-file overwrite). The recap lists every
  affected path so user-added files in `.claude/commands/` can be spotted
  and the operation cancelled if needed.
- **`--force` semantics unchanged**: still required to overwrite
  locally-modified files (with auto-backup to `.claude/.backup/`).
  Without `--force`, modified files are preserved.
- Protected paths (NEVER touched, even at `--force --yes`):
  `.claude/custom/`, `.claude/.backup/`, `.claude/.stx-profile`.

### Added

- **`-y` / `--yes` flag** to bypass the confirmation prompt (for CI /
  scripted updates). Combine with `--force` for full auto mode:
  `stx claude update --force --yes`.

### Removed

- **`--prune` flag**. Pruning is now the default behaviour; the flag was
  opt-in for one local release cycle and never reached PyPI, so no
  external script depends on it.

## [0.7.13] — 2026-05-21 — Navigation refactor Phase 4c: scroll-spy hears the real scroll container

### Fixed

- **Sidebar highlight was frozen in live continuous mode.** The
  cross-context scroll-spy (`stx_scroll_spy.js`) installed a plain `window`
  scroll listener, but in live Streamlit the page scrolls inside `.stMain`
  (a scrollable `<section>`), whose scroll events never reach a `window`
  listener — so the highlight never updated while scrolling (companion
  §6.15, the scroll-container gap, found alongside the export off-by-one).
  The listener now runs in the **capture phase**, which receives scroll
  events from any descendant scroller — covering `window` (static export)
  and `.stMain` (live) uniformly. Validated by a new deterministic e2e
  scenario (S10): scrolling a nested `overflow:auto` container now moves the
  active entry (frozen before the fix).

## [0.7.12] — 2026-05-21 — Navigation refactor Phase 4b: scroll-spy closest-to-line

### Fixed

- **Sidebar highlight lagged one entry behind in the static HTML export**
  (and any window-scroll context). The cross-context scroll-spy
  (`stx_scroll_spy.js`) chose the active entry as *"the heading with the
  largest top still ≤ TOP_OFFSET"* (the most recently scrolled-past
  heading). But the floating widget parks the **marker** at its scroll
  offset while the sidebar tracks **heading** anchors that sit just below
  their marker — landing just past the 120 px line — so the rule selected
  the **previous** heading (companion issues 6.3 / 6.9). `findClosestAnchor`
  now picks the heading **closest** to the reading line, which tracks the
  displayed section without the off-by-one. Trade-off: while free-scrolling
  a tall section the highlight may advance to the next heading slightly
  early. Validated by a new deterministic e2e scenario (S9) that injects the
  real scroll-spy into a controlled DOM and asserts closest-to-line
  selection.

### Known (separate issue, not addressed here)

- In **live** Streamlit the scroll container is `.stMain`, but scroll-spy
  listens on `window` scroll — so its recompute does not fire there, leaving
  the live continuous-mode sidebar highlight static. This is the
  scroll-container resolver gap (companion §6.15) and is tracked separately.

## [0.7.11] — 2026-05-21 — Navigation refactor Phase 4a: single active sidebar entry

### Fixed

- **Sidebar group-highlight** (paginated mode): a page with multiple
  headings (H1 + H2…) or multiple markers used to light **every**
  same-page entry in the TOC / Markers sidebar simultaneously, because the
  builder applied `color:var(--stx-link-active-color)` to all entries whose
  `page_idx == current_page` (companion issue 6.13 — the central UX
  complaint behind the 0.6.36→0.6.41 series). `_build_paginated_sidebar`
  now applies the active colour to **only the first** current-page entry in
  each tab; the remaining same-page entries keep their in-page anchor link
  without the active colour. Tactical, server-side only — no scroll-spy
  changes, so it cannot reintroduce the reverted frozen-highlight bug.
  Verified by the real-browser harness (scenario S6 flipped to passing).

## [0.7.10] — 2026-05-21 — Navigation refactor Phase 2: coalesce dropped page navigations

### Fixed

- **Double-press / double-click navigation no longer gets stuck one page
  short** (paginated mode). The paginated `navigateToPage` re-entry guard
  used to *silently drop* any navigation that arrived while a Streamlit
  rerun was already in flight (`if (navigating) return;` — companion issue
  6.2). A fast double `PageDown`/`ArrowRight` or a double-click on the
  floating ▶ arrow therefore advanced only one page while the widget
  counter had already moved to +2. The guard now **coalesces** the surplus
  request (`_stxPendingPage`) and applies it once the rerun lands, so a
  rapid double-press advances two pages and the counter stays consistent
  with the rendered page. Verified by the Phase-0 real-browser harness
  (scenarios S3/S4 flipped from `xfail` to passing). No public API change.

## [0.7.9] — 2026-05-21 — Navigation refactor Phase 0: real-browser regression harness

### Added

- **Real-browser navigation e2e harness** (`tests/e2e/test_nav_active_state.py`,
  `tests/e2e/_nav_harness.py`, fixture `tests/e2e/fixtures/nav_active_app/`).
  Phase 0 of the navigation-subsystem refactor
  (`documentation/maintenance/navigation_system/navigation-refactor-plan-v01.md`).
  Drives Chromium against a paginated, search-enabled deck and asserts on
  DOM/CSS state (the five invariants in the plan), since the reverted
  0.6.36→0.6.40 series proved headless probes do not reproduce the
  frozen-highlight / counter-desync bugs. Test-only; no library code changed.
- Three acceptance scenarios reproduce the open bugs as `xfail(strict=True)`
  so they flip to hard failures the moment a later phase fixes them:
  S3 (double PageDown drops the 2nd nav + counter desync),
  S4 (double-click ▶ same), S6 (multi-heading page lights the whole group).
  Scenarios S1/S2/S7 + a smoke check guard the consistent baseline.
- Harness runs headless by default (fast smoke) and headed under
  `STX_E2E_HEADED=1` (the real gate); `STX_NAV_E2E_DECK=/abs/deck` points it
  at an external deck (e.g. the draft bench) for manual verification. Requires
  `STX_USE_MARKER_RUNTIME=1` (set automatically by the launcher).

## [0.7.8] — 2026-05-21 — Visual-review foundation: `stx screenshot`, `st_hover_tooltip`, auto-Chromium

### Added

- **`st_hover_tooltip`** — new public widget: an inline icon that reveals a
  panel on CSS `:hover`, enabling the "telegraphic slide + detail-on-hover"
  technique (keywords on the slide, explanations one hover away). Palette-
  neutral by design (override colours/background via `*_style` / `bg_color`);
  routes through `st_html` so it is export/PDF-aware. Supports `position`
  (`left`/`center`/`right`) and `direction` (`up`/`down`) so the panel always
  opens on the side opposite the icon and stays on-slide, plus `max_height`
  with an internal scrollbar. Promoted from the proven ai4se6d/FC presentation
  widget. New module `streamtex/hover_tooltip.py`; tests in
  `tests/test_hover_tooltip.py`.
- **`stx screenshot`** — render a StreamTeX project to PNG images via headless
  Chromium (Playwright). Captures one PNG per slide (`.stx-block`) plus a
  full-page render, with a `manifest.json` index, into `docs/_screens/` by
  default. Intended to feed automated vision review (the CE PROTOTYPE visual
  gate) so unreadable fonts, content overflow, or empty viewports are caught
  before asking the user to validate. Requires the `pdf` extra + Chromium
  (`playwright install chromium`). New module
  `streamtex/cli/screenshot_cmd.py` exposing the reusable
  `capture_screenshots()` helper; E2E coverage in
  `tests/e2e/test_screenshot_cmd.py`.

### Changed

- **`stx install` now downloads Chromium automatically** (final step, all
  presets) so `stx screenshot` and PDF export work out of the box, instead of
  only printing a hint. Cross-platform, idempotent, and non-fatal on failure
  (prints the manual command and continues). Set `STX_SKIP_BROWSER_INSTALL=1`
  to opt out (CI / offline / hermetic environments).
- **`stx status`** now reports whether the Chromium browser is downloaded
  (Environment section), detected from the `ms-playwright` cache.

### Notes (ecosystem)

- The pack ecosystem migrated on 2026-05-20 to a single monorepo
  `nicolasguelfi/streamtex-packs`. Pip names follow the convention
  `streamtex-pack-{name}`. Python module names are **preserved**
  (`streamtex_design`, `streamtex_manuals`) so no impact on the
  streamtex library — `import streamtex` and all downstream code
  paths are unchanged. The legacy `nicolasguelfi/streamtex-design`
  repo is archived. The previously local-only `streamtex-manuals`
  is now formalized as `streamtex-pack-manuals` in the monorepo.
  Full migration plan: `streamtex/documentation/maintenance/pack_monorepo/PLAN.md`.

## [0.7.7] — 2026-05-20 — Fix: missing scale_curves.toml in wheel

### Fixed

- **Packaging**: `streamtex/styles/scale_curves.toml` is now included
  in the wheel (`[tool.setuptools.package-data]` extended with
  `"streamtex.styles" = ["*.toml"]`). Before this fix every fresh
  install of 0.7.6 was broken — `import streamtex` raised
  `FileNotFoundError` at `streamtex/styles/scale.py:48`.
- **Import diagnostics**: the stderr redirect in
  `streamtex/__init__.py` (used to silence Streamlit's "No runtime
  found" warnings during the import cascade) no longer swallows
  tracebacks. Any exception raised during the redirect window now
  flushes the buffered stderr to the real stderr before re-raising,
  instead of failing with a silent `exit 1`. This is what hid the
  packaging bug above.

## [0.7.6] — 2026-05-20 — Indexed font scale: relative architecture

### Changed

- `scale_curves.toml` rewritten to v0.2 **relative** schema: one
  `base_pt_desktop` value (default 18) + 29 adimensional ratios per
  curve. Changing the base re-scales every palier, every breakpoint,
  every curve proportionally. The v0.1 absolute-pt format (87 ints per
  curve) is gone.
- `ScaleConfig` gains 4 optional override fields: `base_pt_desktop`,
  `base_idx`, `tablet_scale`, `mobile_scale`. Per-document fine-tuning
  no longer requires constructing custom 29-value lists.
- Tablet/mobile pt values are now derived (`tablet = desktop × 0.85`,
  `mobile = desktop × 0.70`) instead of hand-tuned per palier. Most
  tablet/mobile pt values shift by ±1-3pt as a result.
- All 4 named curves (`word_processor`, `geometric`, `body_centric`,
  `bell`) now share the SAME base palier (idx_7 = `base_pt_desktop`).
  Previously each curve had its own absolute scale. `GEOMETRIC` and
  `BELL` therefore render at smaller default pt values than in 0.7.5
  — switch via `ScaleConfig(base_pt_desktop=X)` to compensate if you
  relied on the previous larger geometric scale.
- Tailwind aliases **rebased on the BASE palier**:
  `s.text_base = idx_7 = 18pt` (was `idx_4 = 12pt`). Smaller aliases
  (`text_xs/sm`) now resolve to paliers ≥ 14pt = 18.67px on desktop,
  respecting the ≥18px content floor automatically. Larger aliases
  shift by +3 palier indices to keep the visual spread.
- `default.css` regenerated with the new derivation; desktop palier
  pt values unchanged from 0.7.5 (round-trip exact), tablet/mobile
  shift ±1-3pt.

### Migration

- Code using `s.text_xs` / `s.text_sm` / `s.text_base` for body copy
  now renders at floor-respecting sizes automatically. Blocks that
  used `s.text_base` expecting 12pt → now get 18pt; verify any layout
  that depended on the previous smaller size.
- Code using `s.scale[N]` or `s.idx_N` (direct palier access) is
  unaffected on the default WORD_PROCESSOR curve (round-trip exact);
  GEOMETRIC / BELL curves shift due to the harmonized base.
- Custom curve overrides previously passed `list[int]` of 29 pt
  values; they now accept `list[float]` of ratios. A backward-
  compat shim auto-detects integer lists ≥ 6 and treats them as
  legacy pt-list (deprecation warning logged, auto-normalized to
  ratios).

### Added

- `streamtex/scripts/migrate_curves_to_relative.py` — one-shot
  migration helper that converts a v0.1 TOML to v0.2.
- 9 new tests in `test_scale.py::TestRelativeArchitectureV02`
  covering base override, breakpoint scale override, alias re-
  anchoring, curve-base harmonization, ratio validation.
- `_BASE_PT_DESKTOP_DEFAULT`, `_BASE_IDX_DEFAULT`,
  `_TABLET_SCALE_DEFAULT`, `_MOBILE_SCALE_DEFAULT` module constants
  exposed from `streamtex.styles.scale` for introspection.

## [0.7.5] — 2026-05-20 — Indexed responsive font scale

### Added

- Indexed responsive font scale: 29-palier scale with 4 named curves
  (`word_processor`, `geometric`, `body_centric`, `bell`). Three access
  modes: attribute (`s.idx_N`), subscript (`s.scale[N]`), Tailwind alias
  (`s.text_xs` … `s.text_9xl`).
- New API: `ScaleConfig` dataclass + `ScaleCurve` enum +
  `compute_scale()` + `emit_scale_css()` exported from `streamtex`.
- Per-document configuration via `st_book(scale=ScaleConfig(...))` —
  inline `<style>` block injected after `default.css` load.
- Data-driven curves stored in `streamtex/styles/scale_curves.toml`;
  editable without code changes.
- Out-of-range subscript indices clamped (no exceptions) with debug
  logging — `s.scale[-5]` → `s.scale[0]`, `s.scale[100]` → `s.scale[28]`.

### Changed

- `default.css` extended with 87 new CSS custom properties
  (`--stx-scale-0..28` × 3 breakpoints) inside a BEGIN/END marker block
  generated from `scale_curves.toml`.
- No existing tokens or CSS variables removed; full backwards compatibility
  for `s.tiny`/`s.medium`/`s.LARGE`/… and `s.pt4`/`s.pt196` scales.

## [0.7.4] — 2026-05-19 — Pack Engineering availability (docs-only)

Documents the availability of the **Pack Engineering (PE)** module that
shipped in `streamtex-claude` 0.3.0. No library code changes — this release
exists so the streamtex library's own `.claude/references/` cheatsheet and
README stay in sync with the broader ecosystem.

### Changed

- `README.md` — "AI-Powered Features" section updated to reference
  `stx-pe` (7 commands) alongside `stx-block` and `stx-ce`. New
  "Pack Engineering (`/stx-pe`)" subsection. `pack-orchestrator` added
  to the AI Agents table.
- The local `.claude/references/streamtex_cheatsheet_en.md` and
  `.claude/references/pe_cheatsheet_en.md` files are synced from the
  `streamtex-claude` 0.3.0 source via `stx claude update`. They are
  gitignored by design (`.claude/*` is managed by the profile
  installer, not by git).

### About the PE module

PE is a Claude-driven orchestrated lifecycle for extracting, forking,
refining, auditing, adopting, and publishing reuse packs across N
projects. It drives the deterministic `stx component / pack / kit / validate`
CLI commands (which already exist in `streamtex 0.7.x`) and adds the
AI-assisted analysis, design, and retrofit phases that those commands
cannot perform deterministically.

The module itself ships in **streamtex-claude 0.3.0** as a project-profile
sub-directory (`profiles/project/pack-engineering/`) and is installed by
`stx claude install project <target>`. No `streamtex` library changes
are required to use PE.

## [0.7.3] — 2026-05-19 (L5 — TOCConfig.numerate_titles removed)

Final piece of the Q10 legacy purge: the `numerate_titles` field on
`TOCConfig` is removed in favour of the `numbering` field
(`NumberingMode.{BOTH,SIDEBAR_ONLY,MAIN_ONLY,NONE}`). The field had
been documented as legacy since the `numbering` field was introduced
but kept for backward compatibility; pre-distribution legacy mandate
applies. Full test suite still green (2112 passed, 1 skipped).

### Removed
- `TOCConfig.numerate_titles` field — replaced by `numbering`
  (`NumberingMode.BOTH` is now the default; `NumberingMode.NONE`
  replaces the legacy `numerate_titles=False`).
- The two-branch fallback in `TOCConfig.effective_numbering` is
  reduced to `return self.numbering`.

### Changed
- `tests/test_toc.py` — 4 tests migrated from `numerate_titles=` to
  `numbering=NumberingMode.X`. The class `TestNumberingMode` renames
  `test_numerate_false_gives_none` → `test_numbering_none` and
  `test_numbering_overrides_numerate_titles` → `test_numbering_sidebar_only`.
  `test_defaults` now asserts `numbering == NumberingMode.BOTH`.

## [0.7.2] — 2026-05-19 (Q10 — Library legacy API removal)

Pre-distribution legacy purge: removes deprecated functions, params, and
flags that had been kept for backward compatibility with versions prior
to 0.7. All have clear replacements (cited below). Full test suite
green (2112 passed, 1 skipped).

### Removed
- **`st_ai_image()` and `st_ai_image_widget()`** — both deprecated
  since v0.4. Replacement: `st_image(prompt=..., editable=True,
  name=...)` for declarative AI image rendering and
  `st_image(editable=True)` with the editor panel's AI tab for
  interactive generation. The whole `streamtex/ai_image.py` module
  is deleted along with `tests/test_ai_image.py`. The
  `streamtex.__init__` no longer re-exports these symbols.
- **`monties_color` parameter** of `st_book()` — was a deprecated
  alias for `banner_color`/`banner=`. Removed from the signature and
  the resolution branch in `book.py`. The `TestBackwardCompatibility`
  class in `test_banner.py` (carrying the `test_monties_color_*`
  case) is renamed to `TestBannerColorResolution` and trimmed
  accordingly.
- **`*args` and `**_legacy_kwargs` "transparent forwarding"** to
  `block.build()` in `st_book()`. The signature now accepts only the
  explicit `block_args=(...)` and `block_kwargs={...}` paths. Passing
  unknown kwargs directly to `st_book()` now raises `TypeError`
  immediately (was a `DeprecationWarning` deferred to the next major).
  `test_book_integration.py::test_legacy_unknown_kwarg_emits_deprecation_warning`
  is replaced by `test_unknown_kwarg_raises_typeerror`; the two
  legacy-forwarding tests
  (`test_legacy_kwargs_still_forwarded_for_backward_compat`,
  `test_block_kwargs_overrides_legacy_kwargs`) are consolidated into
  the clean-path `test_block_kwargs_only_path_works`.
- **`--no-patterns` CLI flag** on `stx install` — was a hidden
  deprecated alias for `--no-design-pack` with a yellow warning.
  Removed; the `install_cmd.py` branch that printed the deprecation
  notice is gone.
- **Stale "MIG-2 → MIG-5 coexistence" comment** in
  `streamtex/cli/pack_cmd.py` module docstring — the legacy
  `stx patterns *` CLI group it referred to was removed entirely in
  earlier 0.7.x patches.

### Provider error messages updated
- `streamtex/ai/providers/{google,fal,openai}.py` — API-key error
  messages no longer mention `st_ai_image()`; now reference
  `st_image()`.

### Deferred (not in this release)
- `numerate_titles` field on `TOCConfig` — still used by tests and
  the `streamtex-quick-reference.md` skill. Removing it requires a
  caller migration to `numbering=NumberingMode.X` first.

## [0.7.1] — 2026-05-19 (Legacy purge — Render removed)

Pre-distribution cleanup pass: removes the `Render` deployment platform
that had been replaced by `Hetzner/Coolify` per
`feedback_hetzner_only.md`. The patches in 0.7.0 had kept Render as a
co-existing alternative; this release makes the production stance
explicit and reduces the deploy surface.

### Removed
- `stx deploy render` CLI command (`render_cmd`) + 6 supporting helpers:
  `generate_render_service`, `generate_render_yaml`,
  `parse_render_yaml_services`, `render_service_url`,
  `check_render_status`, env-sync's `render_yaml` branch.
- `stx deploy env-sync` CLI command (was Render-API only) and its
  helpers (`_read_render_cli_config`, `_parse_render_yaml_env_vars`,
  `_render_api_get/put/post`, `_resolve_render_service_ids`).
- `stx deploy status render` mode — `PLATFORM` choice now restricted to
  `huggingface | coolify`.
- ~20 tests covering the removed Render code paths.

### Migration
- For deployment, use `stx deploy hetzner` / `stx deploy update` /
  `stx deploy status coolify` (or `stx deploy huggingface` for
  HuggingFace Spaces).
- The mapping is 1:1: `stx deploy render` → `stx deploy hetzner`,
  `stx deploy env-sync` → manage env vars via Coolify UI / API.

### Rationale
- The Render code path had been informally deprecated since the
  Hetzner/Coolify migration but was kept as "co-existing alternative".
  No StreamTeX project is deployed on Render today, no PyPI release of
  streamtex was distributed before this consolidation, so this is a
  clean strict-pruning of unused code.

## [0.7.0] — 2026-05-19 (Wave 4 — Reuse architecture milestone)

Consolidation milestone (PLAN Q15 / D15). Bundles the structural changes
shipped across 0.6.42 → 0.6.45 (Waves 1-2) and signals to consumers that
the pattern-flow is gone and the pack-based reuse architecture is the
new contract. Per `feedback_no_minor_bump.md` (now amended): the
`0.7.x` track was reserved for this consolidation; from `0.7.0` onward
patch-only releases on the `0.7.x` track until the next consolidation.

### Added (cumulative — see 0.6.42 / 0.6.43 / 0.6.44 / 0.6.45 below)
- `streamtex.core.*` — contracts (`DesignSystemProtocol`, `ComponentMeta`,
  `KitManifest`, `PackManifest`, `StxTomlPackEntry`, `ReuseArchitectureError`),
  validation (CV/DV/KV/PV/BV codes), and discovery
  (`discover_packs`, `get_primary_local_pack`, `get_bundle_attr`).
- New CLI groups: `stx pack`, `stx component`, `stx ds`, `stx kit`,
  `stx validate` (Q9 MIG-2 → MIG-6).
- `stx project new --kit <pack>:<kit_name>` + `--pack`, `--pack-name`,
  `--no-mypack` (Q7 / Q8 MIG-3). Generates `stx.toml`, scaffolds the
  primary local pack `mypack/`, installs it editable.
- `stx install` auto-adds the `streamtex-design` pack to projects on
  preset `standard`/`power`/`developer` (Q9 MIG-4); new `--no-design-pack`
  (`--no-patterns` retained as deprecated alias).
- Top-level re-exports (PLAN §5.0): `DesignSystemProtocol`,
  `ComponentMeta`, `ReuseArchitectureError`.
- `tests/test_integration_multipack.py::test_invariants_1_to_5` — the
  multi-pack E2E matrix demonstrating D5 (PLAN §11.4).

### BREAKING (0.6.45 — already shipped)
- `stx patterns *` removed (replaced by `stx pack/component/ds/kit/validate`).
- `streamtex.patterns` module removed (`streamtex.core.*` is the new
  contracts layer).

### Notes
- `streamtex-design` v0.1.0 is the reference pack
  (`github.com/nicolasguelfi/streamtex-design`).
- `streamtex-claude` v0.2.0 ships the new `reuse-architecture` skill
  and the `stx-pack/component/ds/kit/validate/new` shared commands.
- `streamtex-docs` `docs-patterns.streamtex.org` now serves
  `stx_manual_reuse` (Wave 3 Phase 6.5 — same Coolify slot, env var
  `FOLDER` patched).
- Full suite at this tag: 2113 passing.

## [0.6.45] — 2026-05-19 (Wave 2 MIG-6 — atomic suppression of legacy patterns)

### BREAKING (removed)
- `stx patterns *` command group removed in full. Replaced by `stx pack`,
  `stx component`, `stx ds`, `stx kit`, `stx validate` (introduced in
  Wave 1 MIG-2). Per PLAN §29.8 / Q9.
- `streamtex.patterns` Python module deleted (10 files / 2973 lines):
  `__init__.py`, `index.py`, `installer.py`, `manifest.py`, `picker.py`,
  `preset.py`, `project_toml.py`, `resolver.py`, `updater.py`,
  `validator.py`.
- `streamtex/cli/patterns_cmd.py` (1173 lines) removed.
- `streamtex/cli/install_cmd.py`: `_maybe_offer_patterns` helper removed.
  The new replacement `_add_default_design_pack` (MIG-4) is the active
  code path.
- 6 test files removed (2201 lines):
  `tests/test_patterns_smoke.py`, `test_patterns_meta_v3.py`,
  `test_patterns_picker.py`, `test_patterns_composite.py`,
  `test_patterns_source_cmd.py`, `test_install_patterns_offer.py`.
- README.md "Design Patterns (`stx patterns`)" section rewritten as
  "Reuse architecture (`stx pack`/`component`/`ds`/`kit`)".

### Notes
- MIG-5 checkpoint SHA: `ccabd695ad0151096eccdf1466a7a0e18f08ffde`.
- Q14 orphan checks (PLAN §29.8): `grep "patterns-meta"`,
  `grep "from streamtex.patterns"` both return 0 occurrences across
  `streamtex/` and `tests/` (verified at MIG-6 commit time).
- 4 conceptual patterns (exception hierarchy, composite v3 QCM,
  `extends` mechanism, TraceEntry audit) were extracted and ported to
  `streamtex/core/*` in Wave 1 MIG-1 before deletion (see PLAN §28).
- Full suite: 2111 passed (down from 2223 in 0.6.44, −112 patterns tests
  removed; no production code uncovered).

### MIG-5 checkpoint

Audit run at SHA `ccabd695ad0151096eccdf1466a7a0e18f08ffde` (post-MIG-4).
`grep -rln "from streamtex\.patterns\|import streamtex\.patterns" streamtex/
tests/` yields **8 files** (PLAN §29.7 expected 7):

- `streamtex/cli/patterns_cmd.py` (multiple imports — to be deleted in MIG-6)
- `streamtex/cli/install_cmd.py` (**deviation**: dormant `_maybe_offer_patterns`
  preserved with its inner imports so `test_install_patterns_offer.py` keeps
  importing cleanly; the install flow no longer calls it. Removed atomically
  in MIG-6.)
- `tests/test_patterns_smoke.py`
- `tests/test_patterns_meta_v3.py`
- `tests/test_patterns_picker.py`
- `tests/test_patterns_composite.py`
- `tests/test_patterns_source_cmd.py`
- `tests/test_install_patterns_offer.py`

No unexpected consumer was introduced. MIG-5 go.

## [0.6.44] — 2026-05-19 (Wave 2 MIG-4 — `stx install` switches to design pack)

### Added
- `stx install` now auto-adds the official `streamtex-design` pack to the
  project's `stx.toml` after creation, for presets `standard`, `power`,
  and `developer` (PLAN §29.6 / Q9). New helper
  `_add_default_design_pack(ws_root, project, preset, console)`.
- `--no-design-pack` flag on `stx install` to opt out.

### Changed
- `--no-patterns` is now a deprecated alias for `--no-design-pack`
  (kept for retro-compat; prints a yellow warning when used). The legacy
  `_maybe_offer_patterns` is no longer invoked from the install flow but
  remains in the file (dormant, removed atomically in MIG-6 alongside
  its dedicated test file).
- 8 new tests in `tests/test_install_design_pack.py`. Full suite: 2223 passed.

## [0.6.43] — 2026-05-19 (Wave 2 MIG-3 — `stx project new` modernised)

### Added
- `stx project new` accepts the new reuse-architecture flags
  (PLAN §7.1 / Q7 + Q8): `--kit <pack>:<kit_name>`,
  `--pack <ref>` (repeatable), `--pack-name <name>` (default `mypack`),
  `--no-mypack`.
- `stx project new` now generates `stx.toml` at the project root
  (PLAN §6.1) and scaffolds the local primary pack (`<pack_name>/`)
  with its `pyproject.toml`, `_pack_manifest.toml`, and the four
  subdirectories (`components/`, `design_systems/`, `cli_templates/`,
  `kits/`). After `uv sync` the pack is installed in editable mode
  (`uv pip install -e ./<pack_name>`).
- Project validation: 4 new checks (11-14) — `stx.toml` parsability,
  primary pack directory + manifest, primary pack importability,
  exactly-one-primary uniqueness.
- New helpers in `streamtex/cli/project_cmd.py`:
  `generate_stx_toml`, `generate_mypack_pyproject_toml`,
  `generate_mypack_manifest`, `scaffold_mypack`, `_resolve_kit`,
  `_split_kit_ref`.
- Legacy `--template <X>` is preserved as an alias to
  `--kit streamtex_design:<X>-default` (or `slides-modern-dark` for
  `--template slides`) — falls back to the rich template path when the
  kit cannot be resolved.
- 10 new tests in `tests/test_cli_project.py`. Full suite: 2215 passed.

## [0.6.42] — 2026-05-19 (Wave 1 — reuse architecture foundations)

### Added
- `streamtex.core.*` — reuse architecture contracts, validation, discovery
  (MIG-1 per PLAN.md §29.3). Implements `DesignSystemProtocol`,
  `ComponentMeta`, `KitManifest`, `PackManifest`, `StxTomlPackEntry` plus
  the bundle Protocols (Colors/Titles/Callouts/StatHero/CardGrid/
  ComparisonTable/Takeaways/Body/Citation/InlineEmphasis/Lists).
  Validation API: `validate_component` (CV001-CV011),
  `validate_design_system` (DV001-DV006), `validate_kit` (KV001-KV005),
  `validate_pack` (PV001-PV010), `validate_bundles_required` (BV001-BV002).
  Discovery surfaces the 5 pack lifecycle states (§5.6bis) and includes
  `get_primary_local_pack` (Q7), `get_bundle_attr` (Q2). Exception
  hierarchy: `ReuseArchitectureError` + 5 subclasses.
- Top-level re-exports (PLAN §5.0 convention hybride):
  `DesignSystemProtocol`, `ComponentMeta`, `ReuseArchitectureError`.
- New CLI groups (`stx pack/component/ds/kit/validate`) shipped alongside
  the legacy `stx patterns *` (MIG-2 per §29.4). Includes
  `stx pack add --dev <path>` (Q17), the four-branch
  `stx component promote` routing helper (Q12), and
  `stx pack list --trace`.
- Shared CLI helpers `streamtex/cli/_toml_helpers.py` and
  `streamtex/cli/_stx_toml.py`.
- 62 new tests (31 core + 31 CLI). Full suite: 2205 passed.

### Unchanged (legacy preserved for MIG-6 in Wave 2)
- `streamtex.patterns.*` (2971 lines) and `streamtex/cli/patterns_cmd.py`
  (1173 lines) continue to function unchanged. Atomic removal scheduled
  for Wave 2 MIG-6.

### Fixed
- **Composite picker: empty checkbox submission no longer silently
  cancels an add.** The classic questionary trap — pressing ENTER
  without first using SPACE to toggle items — used to return the user
  silently to the main menu with no preset / no pattern added, leaving
  them confused (the report was *"the picker did not even propose
  preset contents"* — in reality the picker did, but the empty
  submission discarded everything). Two complementary mitigations:
  * Every multi-select prompt now prints a dim help line just above the
    checkbox: `(↑↓ navigate · SPACE to toggle · ENTER to confirm · ESC to cancel)`.
  * `Add preset(s)` and `Add individual pattern(s)` use a new
    `_checkbox_with_empty_retry()` helper: on an empty submission, a
    yellow warning explains the SPACE step and the prompt is re-opened
    once. A second empty submission returns to the menu (no infinite
    loop). ESC / Ctrl-C still propagates as a genuine cancel without
    going through the retry path.
  * `Customize a preset` and `Remove` keep their existing semantics
    (empty submission there is legitimate — "drop everything from this
    preset" or "I changed my mind, remove nothing") and only get the
    help line, not the retry.
  (`streamtex/patterns/picker.py`)
- **Invisible JS-bus iframes no longer render as visible light bars.**
  StreamTeX injects JavaScript into the parent document via
  `st.iframe(js, height=1)` from 10+ call sites (loading overlay,
  marker navigation, banner, paginated nav, search refresh, bib
  hover-preview, Chrome banner, password keyboard capture). Streamlit's
  default iframe chrome (light background + border) made each 1px host
  appear as a thin horizontal line — particularly noticeable in dark
  themes. Added a single CSS rule in `streamtex/static/default.css`
  that collapses `iframe[height="1"]` to `height: 0` and uses
  `visibility: hidden` (not `display: none`, which would prevent
  the JS from loading). (`streamtex/static/default.css`)
- **`generate_book_py()` no longer passes `title="{name}"` to `st_book`.**
  That kwarg is not part of `st_book`'s API; under the legacy forwarding
  it was sent verbatim to every `block.build()` and crashed any block
  whose signature didn't accept it (i.e. every scaffolded block). The
  page title is already set via `st.set_page_config(page_title=...)`
  earlier in the generated file, so this argument was redundant on top
  of being broken. (`streamtex/cli/project_cmd.py`)
- **`stx install`: skip cloning repos that are dev-linked.** Step 2
  ("Clone missing repos") now calls `resolve_repo_path()` to detect
  repos registered via `stx dev register` and skips `git clone` for
  them, matching the existing behaviour of `stx update`. Avoids
  creating redundant `<workspace>/streamtex-claude/` and
  `<workspace>/streamtex-docs/` clones when a global dev link is
  active. (`streamtex/cli/install_cmd.py`)
- **`stx project new --template` / `stx install --template`: honor
  dev-linked `streamtex-docs`.** `_copy_rich_template()` now resolves
  the docs repo through `resolve_repo_path()` instead of hardcoding
  `<workspace>/streamtex-docs/templates/…`, so rich templates work
  when docs is dev-linked rather than cloned into the workspace.
  (`streamtex/cli/project_cmd.py`)
- **`stx install`: don't offer to clone `streamtex-docs` if it is
  dev-linked.** `_maybe_clone_docs_for_template()` checks
  `resolve_repo_path()` before testing the workspace path and reports
  the dev link as satisfying the template requirement.
  (`streamtex/cli/install_cmd.py`)
- **`stx status`: read library version from the dev-linked source.**
  `_get_source_version()` now resolves the library repo through
  `resolve_repo_path()` so the displayed source version reflects the
  dev-linked checkout when one is registered.
  (`streamtex/cli/status_cmd.py`)
- **Scaffolded `blocks/__init__.py` now passes the parent directory to
  `ProjectBlockRegistry`, not `__file__`.** Root cause of the "StreamTeX
  Initializing…" loading loop seen on freshly-scaffolded projects:
  `ProjectBlockRegistry(__file__)` made `self.blocks_dir` a file path,
  `Path.glob("bck_*.py")` silently returned empty, the manifest stayed
  empty, `_paginated_book` early-returned on `total == 0` without
  removing the loading overlay. Generator now emits
  `ProjectBlockRegistry(Path(__file__).parent)` (matches the docstring
  and the `streamtex-docs` template). (`streamtex/cli/project_cmd.py`)
- **`ProjectBlockRegistry.__init__` now validates that the path is a
  directory.** Passing a file (or non-existent path) now raises a clear
  `ValueError` with the correct usage hint, instead of silently
  producing an empty registry. Catches the bug above at the lib level
  for any user writing `blocks/__init__.py` by hand. (`streamtex/blocks.py`)
- **`_paginated_book` removes the loading overlay before the
  `total == 0` early-return.** Defensive cleanup so a legitimately
  empty book (or any other path that produces `total == 0`) no longer
  leaves the "Initializing…" overlay stuck on screen.
  (`streamtex/book.py`)
- **`ProjectBlockRegistry` implements the Python sequence protocol
  (`__len__` / `__iter__` / `__getitem__`).** Fixes `TypeError: object
  of type 'ProjectBlockRegistry' has no len()` raised by
  `st_book(registry, ...)` — the form produced by `generate_book_py()`
  for new projects. Per-block lazy loading is preserved: `__len__`
  reads the manifest without importing anything, and `__iter__` yields
  blocks one at a time so `st_book` only imports the blocks it
  actually renders. Blocks are ordered alphabetically by name (use the
  convention `bck_NN_xxx.py` for explicit ordering).
  (`streamtex/blocks.py`)

### Changed
- **Composite picker: per-preset 'Customize?' after add + Remove choices
  grouped by provenance.** Closes a discoverability gap in the v3
  picker: when the user added a preset, its contents were absorbed
  silently and the only way to drop one of its patterns was to navigate
  to the separate Remove action — non-obvious. Now:
  * After multi-selecting presets, the picker asks
    *"Customize '<preset>'? [y/N]"* once per newly-added preset (default
    No). Saying Yes opens a checkbox of that preset's patterns with all
    currently-kept items pre-checked; unchecked patterns are added to
    `working.excludes`. Excludes remain global by design (consistent
    with declarative `--exclude` and with how a single excluded pattern
    affects every preset that brings it).
  * The Remove action now groups choices by provenance with one
    `── preset:<name> ──` / `── individual ──` / `── all ──` separator
    per group, so the user can see where each pattern comes from when
    deciding what to drop.
  New helper `_compute_provenance(working, resolved, source)` returns
  the per-pattern provenance label and is reused by both flows.
  (`streamtex/patterns/picker.py`)
- **`SourceNotFoundError` now points at the new tooling.** The error
  message includes the per-level R4 trace and ends with a hint listing
  `stx patterns source clone | link | set | show` so users know how to
  resolve the situation without grepping the source. The resolver no
  longer collects ad-hoc strings; it delegates to `trace_source()`.
  (`streamtex/patterns/resolver.py`)
- **`stx install --dev`: auto-link the registered streamtex source into a
  new project's venv.** When creating a project with `--project NAME`,
  passing `--dev` runs the equivalent of `stx dev link streamtex` inside
  the freshly-scaffolded project: writes `[tool.uv.sources]` to its
  `pyproject.toml` and re-syncs uv so the project uses the dev-source
  immediately, no manual follow-up needed. No-op (with a hint) when
  `streamtex` is not registered globally via `stx dev register`.
  (`streamtex/cli/install_cmd.py`)

### Added
- **`.patterns-meta.json` schema v3 — composite selection.** The
  ``selection`` field generalises from a single mode+items pair into
  four composable parts: ``presets[]`` (taken in full), ``individuals[]``
  (added on top), ``excludes[]`` (subtracted from the resolved set),
  and an ``all`` flag (everything in the source, still subject to
  excludes). v1 and v2 selections migrate silently in-memory on load;
  v1/v2 shapes are also still accepted on read in ``stx.toml`` for
  hand-edited files. Bumps ``__version_schema__`` to 3,
  ``SUPPORTED_SCHEMA_VERSIONS`` to ``(1, 2, 3)``. The legacy ``mode`` /
  ``items`` attributes are gone from ``PatternSelection``; a derived
  ``effective_mode`` property classifies a selection as
  ``empty``/``preset``/``individual``/``all``/``composite``.
  (`streamtex/patterns/__init__.py`, `streamtex/patterns/manifest.py`,
  `streamtex/patterns/installer.py`, `streamtex/patterns/project_toml.py`)
- **`stx patterns install` — composite menu-driven picker.** When no
  selector flag is passed in a TTY, the interactive mode now opens a
  persistent menu loop instead of a single multi-select:
  *Add preset(s)* / *Add individual pattern(s)* / *Remove pattern(s)
  from current selection* / *Toggle 'all' mode* / *Show summary* /
  *Done* / *Cancel*. Each action mutates a working ``PatternSelection``
  v3, with a header line showing the current composition and the
  resolved pattern count. The flat picker (one screen, multi-select
  grouped by scope) is still available via ``--tag VALUE``.
  (`streamtex/patterns/picker.py`, `streamtex/cli/patterns_cmd.py`)
- **Composable declarative CLI.** ``--preset`` is now repeatable
  (``--preset slides --preset docs``); ``--preset`` + ``--pattern``
  + ``--exclude`` may be combined freely; ``--all`` is exclusive with
  ``--preset/--pattern`` but still accepts ``--exclude``. The composite
  selection is built from flags and persisted to
  ``stx.toml [patterns.selection]`` in canonical v3 form.
  (`streamtex/cli/patterns_cmd.py`)
- **``resolve_selection(selection, source)`` helper.** Pure function
  that resolves a v3 selection against a source repo into a sorted
  tuple of pattern names. Algorithm: ``all_flag`` ⇒ every pattern;
  else union of ``patterns(preset)`` for each preset + ``individuals``;
  always subtract ``excludes``. Used by ``install``, ``sync``, and the
  picker's summary view. (`streamtex/patterns/installer.py`)
- **`stx install --project NAME`: opt-in design-patterns prompt at the
  end of project creation.** Two-stage, both default to NO; the whole
  helper is skipped silently in non-TTY contexts so CI/scripts remain
  reproducible. (1) If no patterns source is resolvable for the new
  project, ask whether to clone `streamtex-patterns` into the workspace
  (URL inherits from `[repos.streamtex-patterns].url` if declared, else
  the official repo). (2) Then, if a source is reachable, ask whether to
  open the interactive picker; selected patterns are installed into
  `<project>/.claude/custom/streamtex-patterns/` and the choice is
  persisted as `[patterns.selection]` in the project `stx.toml`. New
  flag `--no-patterns` short-circuits both stages. Clone/install
  failures degrade to a warning — they never break `stx install`.
  (`streamtex/cli/install_cmd.py`)
- **Reusable `clone_patterns_source(url, target, branch=None, force=False)`.**
  Extracted from `stx patterns source clone` so the opt-in prompt above
  and the explicit subcommand share one validated implementation
  (git presence check, empty-dir handling, manifest verification,
  subprocess timeout). (`streamtex/patterns/installer.py`)
- **`stx patterns install` — interactive multi-select picker when no
  selector is passed.** Running `stx patterns install` (no `--preset`,
  no `--pattern`, no `--all`) in a TTY now opens a `questionary`
  checkbox grouped by scope (`core`, `slides`, `docs`, `projects/<id>`).
  Already-installed patterns are pre-checked, so a re-run shows current
  state and lets you toggle. Empty selection or Ctrl-C aborts cleanly.
  New flag `--tag VALUE` narrows the picker to patterns whose frontmatter
  tags include `VALUE` (case-insensitive). Non-TTY contexts (CI, scripts)
  refuse with a clear error pointing at the explicit flags — no hidden
  install ever happens. (`streamtex/patterns/picker.py`,
  `streamtex/cli/patterns_cmd.py`)
- **`collect_pattern_catalog()` + `filter_by_tag()` helpers.** Walk a
  source repo and return one `CatalogEntry(name, scope, description,
  tags, path, extrapolable, since)` per pattern, skipping malformed
  files with a warning so the picker never crashes on bad input.
  (`streamtex/patterns/picker.py`)
- **`st_book(..., block_args=(...), block_kwargs={...})`: explicit
  forwarding of args/kwargs to each `block.build()`.** Replaces the
  previous implicit `*args/**kwargs` capture, which silently forwarded
  any unknown kwarg to every block and caused confusing deep
  `TypeError: build() got an unexpected keyword argument ...` cascades
  (e.g. when a scaffolded `book.py` passed `title="..."` to st_book).
  The explicit API gives clear IDE/type-check support and a single
  documented contract; internal helpers (`_paginated_book`,
  `_build_page_cache`, `_warmup_build_cache`) lost their `*args/**kwargs`
  pass-through and now take `block_args`/`block_kwargs` directly.
  (`streamtex/book.py`)
- **New subgroup `stx patterns source` — inspect & configure the patterns
  source path.** Four subcommands replace the previous "edit `stx.toml` by
  hand or guess" workflow:
  - `stx patterns source show` — print the R4 resolution chain (which level
    matched, what each level probed, why others failed) plus next-step
    suggestions when nothing resolves.
  - `stx patterns source clone [--url URL] [--branch B] [--target DIR] [--force]` —
    git-clone the patterns repo into `<workspace>/streamtex-patterns` (or a
    custom target). Default URL is read from `[repos.streamtex-patterns].url`
    in the workspace `stx.toml`, falling back to the official repo. Refuses
    cloning into a non-empty directory without `--force`.
  - `stx patterns source link PATH [--force]` — symlink
    `<workspace>/streamtex-patterns` to an existing local clone (for sharing
    one checkout across many workspaces, or for pattern-author iteration).
  - `stx patterns source set PATH [--scope project|workspace] [--allow-missing]` —
    record `[patterns].source = PATH` in `stx.toml` (or `pyproject.toml`
    under `[tool.patterns]` when no `stx.toml` exists) via `tomlkit`,
    preserving comments and unrelated keys.
  (`streamtex/cli/patterns_cmd.py`, `streamtex/patterns/project_toml.py`)
- **`trace_source()` — structured introspection of the R4 chain.** Returns
  per-level `(status, candidate, detail)` entries without raising; reused
  by `source show` and by `SourceNotFoundError`'s enriched message.
  (`streamtex/patterns/resolver.py`)
- **`.patterns-meta.json` schema v2 — record user install intent.** Adds a
  new `selection` field (`{mode: "preset"|"individual"|"all", items: [...]}`)
  so `stx patterns sync` can restore a hand-picked selection on a fresh
  clone, not just a preset. v1 files load transparently (silent in-memory
  migration; `preset`-only files are upgraded to `selection.mode="preset"`).
  (`streamtex/patterns/__init__.py`, `streamtex/patterns/manifest.py`,
  `streamtex/patterns/installer.py`)
- **`stx patterns` writes user intent to the project TOML.** After every
  successful `stx patterns install`, the chosen preset/pattern list is
  persisted to `<project>/stx.toml` under `[patterns.selection]` (or to
  `[tool.patterns]` in `pyproject.toml` when `stx.toml` is absent). Three
  shortcut forms are accepted on read for hand-edited files:
  `preset = "..."`, `selected = [...]`, `all = true`. The canonical
  sub-table is written back, removing legacy shortcuts. Comments and
  unrelated keys are preserved via `tomlkit`. (new module
  `streamtex/patterns/project_toml.py`, `streamtex/cli/patterns_cmd.py`)
- **`stx patterns sync` honors recorded intent.** Precedence order:
  `stx.toml [patterns.selection]` → `.patterns-meta.json` `selection` →
  legacy `preset` field → fallback to a plain refresh of installed files.
  Missing patterns are installed without overwriting the recorded intent
  (new `build_install_plan(record_selection=False)` flag).
  (`streamtex/cli/patterns_cmd.py`, `streamtex/patterns/installer.py`)
- **CLI extra `[cli]` gains `tomlkit>=0.13` and `questionary>=2.0`.**
  `tomlkit` is used for round-trip-safe edits of `stx.toml`/`pyproject.toml`;
  `questionary` is prepared for the upcoming interactive multi-select
  picker (`stx patterns install` without arguments). (`pyproject.toml`)

### Deprecated
- **Passing extra args/kwargs directly to `st_book` is now deprecated.**
  `st_book(modules, theme="dark")` still forwards `theme` to each
  `block.build()` but emits a `DeprecationWarning`. Use the explicit
  `st_book(modules, block_kwargs={"theme": "dark"})` instead. The
  legacy capture will be removed in a future major release; unknown
  kwargs will then raise `TypeError` at the call site rather than
  crashing deep inside block code. (`streamtex/book.py`)

### Documentation
- **End-to-end install flow documented in three places.** (1) New block
  `bck_install_flow.py` in `streamtex-docs/manuals/stx_manual_patterns/`
  walks through source resolution, interactive picker, declarative flags,
  the opt-in prompt at project creation, and intent persistence for
  `sync`. (2) `bck_cli_overview.py` reorganised into four thematic
  groups (lifecycle / source / catalog / authoring) covering all 15
  subcommands. (3) New "Design Patterns" section in
  `streamtex/README.md` with a 4-step quickstart and a link to the
  manual. (4) `streamtex-patterns/README.md` rewritten around the
  interactive picker, the `source` subgroup, and `[patterns.selection]`.

## [0.6.41] — 2026-05-14

### Reverted
- **Restored navigation/highlight code to the 0.6.34 baseline.** The
  series of scroll-spy / TOC / Markers modifications shipped in
  0.6.36 → 0.6.40 (commits b7de23a, 69e635e, 2233d18, 91d4b99,
  a691168) introduced a regression where double clicking the
  floating-arrow widget or pressing arrow keys twice in quick
  succession left the active-entry highlight permanently missing
  in real browsers — despite headless E2E probes passing. The bug
  could not be reproduced in headless Chromium (the Streamlit
  rerun cycle completes too quickly for the mutation cadence issue
  to surface), so successive forward-only patches accumulated
  without addressing the real failure mode.

  Files reverted to the `727bfba` (0.6.34) state:
  - `streamtex/static/js/stx_scroll_spy.js`
  - `streamtex/book.py` (TOC + Markers sidebar HTML)
  - `tests/test_export_enrich.py` (scroll-spy test assertions)

  CSS active-link colour rule (the `color-mix` brighter-text rule
  added in 0.6.36) removed from `streamtex/static/css/stx_global.css`.

  One-shot E2E probe scripts removed from `tests/e2e/` (those were
  one-off validation runs tied to the reverted behaviour).

### Preserved (intentionally kept from 0.6.35)
- `3e8d6a7` — ordered-list counter rescue (CSS re-emission +
  DOMPurify escape in `marker_runtime.py`).
- `0d07d40` — `.stx-zoom` centering fix (`align-items: stretch`
  + `width: 100%` in `stx_global.css`).

These two addressed real bugs (counter rendering on long decks;
centering loss on wide viewports) and are unrelated to the
highlight regression.

## [0.6.40] — 2026-05-13

### Fixed
- **Highlight still missing after two-click navigation, where 0.6.39
  was insufficient.** User reported that even with the no-clear-on-
  null fix, two consecutive floating-arrow clicks (or arrow-key
  presses) still left the highlight permanently missing.

  Deeper root cause: in paginated mode, the floating-arrow widget
  in `marker.py` calls `_stxMarkerGoToPage` → `navigateToPage` in
  `book.py`, which has a `if (navigating) return` re-entry guard.
  Click #2 is silently dropped while click #1's Streamlit rerun is
  in-flight, but `marker.py` has already advanced its internal
  `currentIdx`. The MutationObserver in `stx_scroll_spy.js` fires
  during the rerun, but the cadence of `childList` events can
  settle (in some browsers / network conditions) WITHOUT a final
  mutation after the page becomes stable — so the last
  `fireRecompute()` call runs against a half-rendered DOM, returns
  `null`, and 0.6.39 correctly does not clear, but no later
  mutation re-triggers a fire against the now-stable DOM either.

  Fix: post-navigation safety net. Every click on the host body
  and every Page/Arrow/Home/End/Space keydown on the host window
  schedules three additional `scheduleRecompute` calls at
  +500/+1500/+3000 ms. Each is throttled and idempotent — if the
  state is already correct (the normal case), the extra fires are
  no-ops. If the MutationObserver cadence settled prematurely,
  these guarantee a recompute against the stable post-rerun DOM.

  Cost: at most three extra `setTimeout` + `setActive` invocations
  per interaction. No new dependencies, no behaviour change for
  scroll-only interactions.

## [0.6.39] — 2026-05-13

### Fixed
- **Highlight disappeared after floating-arrow / keyboard-arrow
  navigation (regression from 0.6.37).** A user reported that after
  clicking a floating navigation arrow or pressing ArrowRight /
  PageDown, the active indicator (bar + brighter text) would
  disappear and not return — and that two rapid clicks made the
  highlight never reappear at all.

  Root cause: 0.6.37 made `setActive()` the sole writer of
  `.stx-nav-active` and called it *unconditionally* on every
  recompute, including when `findClosestAnchor()` returned `null`.
  During a paginated navigation rerun there is a brief window where
  the old page's target headings have been removed but the new
  page's headings are not yet in the DOM — `findClosestAnchor()`
  returns `null` and `setActive(null)` strips every highlight. If
  no further mutation arrives at the right moment (Streamlit can
  settle without emitting a final childList change after a
  paginated rerun in some timing patterns), the highlight stays
  cleared. Two clicks compound the problem because click #2 lands
  mid-rerun from click #1.

  Fix: `fireRecompute()` now only calls `setActive()` when
  `findClosestAnchor()` returns a non-null value. The "same anchor
  → different DOM node after reconciliation" case is still handled
  because `setActive(a)` strips the class from non-matching entries
  as it adds it to the matching one (the original purpose of the
  0.6.37 unconditional-call change). Null results — only ever
  transient in practice — leave the existing highlight in place,
  and the next mutation that produces a valid anchor replaces it.

  Validated with the existing instability / nav-matrix probes plus
  a new `_arrow_burst_probe.py` that fires two consecutive arrow
  clicks 200 ms apart and samples state every 50 ms.

## [0.6.38] — 2026-05-13

### Added
- **Scroll-spy class-strip safety net.** The `MutationObserver` in
  `stx_scroll_spy.js` now also watches `class` attribute mutations
  (in addition to `childList`) and routes them through the same
  throttled `scheduleRecompute` path. This closes the only remaining
  theoretical regression window from 0.6.37: if anything were to
  strip `.stx-nav-active` via a pure attribute mutation with no
  surrounding DOM change, the recompute would still fire and the
  single-writer `setActive()` would re-apply the class within
  ~100 ms. In practice Streamlit reconciles by node replacement
  (childList), so this is belt-and-braces — but it is purely
  additive: the safety net cannot cause class flapping because
  `setActive()` reads current state before writing.
- **Navigation-matrix E2E probe** (`tests/e2e/_nav_matrix_probe.py`)
  exercises 5 paths not covered by `_instability_probe.py`:
  TOC↔Markers tab swap, URL hash navigation (validates the
  `hashchange` listener added in 0.6.37), search-filter activation
  while highlight is set, mid-navigation tab swap (PageDown twice
  then immediate tab switch), and direct class strip via JS
  (regression test for the new safety net). All assertions pass on
  the FC deck at 1920×1080.

### Notes
- Audit of all changes since 0.6.34 was completed. The
  attribute-observation safety net is the only addition; no
  behaviour was modified or removed.

## [0.6.37] — 2026-05-13

### Fixed
- **Active TOC/Markers indicator was unstable across navigation modes.**
  After 0.6.36 made the scroll-spy follow paginated navigation, three
  remaining failure modes surfaced in real use:
  1. After a PageDown / floating-arrow / marker click, the
     `.stx-nav-active` class sometimes stayed on the **previous**
     entry's DOM node for 200-500 ms. Streamlit reconciliation
     reuses the outer `<div data-stx-block>` node but flips its
     inner `<a href>` between a content anchor and the page-nav
     `#stx-goto-N` anchor depending on which page is current —
     so the class persists on a node whose anchor *value* has just
     shifted, while the previous *content-anchor* no longer maps to
     any DOM entry.
  2. The recompute debounce (250 ms after last mutation, 750 ms
     hard cap) could be postponed indefinitely if Streamlit emitted
     a trailing stream of mutations after a rerun (lazy components,
     async images). The user's "highlight never reappears after a
     double-PageDown" bug.
  3. `findClosestAnchor` ranked the hidden `#stx-goto-N` navigation
     buttons alongside real content markers. Those buttons sit at
     a degenerate document-flow position (absolute, `left:-9999px`,
     `top:auto`), so their `getBoundingClientRect().top` polluted
     the closest-anchor pick on certain pages.
  
  Three coordinated fixes in `stx_scroll_spy.js`:
  - `findClosestAnchor` now skips any anchor starting with
    `stx-goto-` — only real content anchors compete.
  - `setActive` is the **sole writer** of `.stx-nav-active` (add +
    remove). On every recompute we call `setActive(findClosestAnchor())`
    unconditionally — never gated on
    `anchor !== currentActiveAnchor`. `setActive(null)` clears every
    active class (with a strict null guard so empty entries stay
    inactive).
  - The previous debounce-with-cap was replaced by a **throttle**:
    `scheduleRecompute` fires at most once every 100 ms and
    **always** fires within 100 ms of any pending signal. So even
    if Streamlit emits mutations continuously for several seconds,
    the active entry converges within 100 ms of the DOM
    stabilising. Validated on the FC deck at 1920×1080: single
    PageDown settles in 150 ms (was 500 ms), double PageDown in
    100 ms (was 500 ms + risk of never), 5-rapid-PageDown burst in
    100 ms after the last keypress.
  
  Test contract updated:
  `test_scroll_spy_recomputes_on_content_change` replaces the
  former `test_scroll_spy_reapplies_class_on_reconciliation` — the
  observer no longer watches `class` attribute mutations because
  the single-source-of-truth `setActive` path handles both add and
  remove on every recompute.

## [0.6.36] — 2026-05-13

### Fixed
- **TOC/Markers sidebar: multiple entries appeared highlighted instead of
  the single active one.** When paginated decks displayed several markers
  or TOC entries pointing to the same Streamlit page, all of them
  received an inline `color:var(--stx-link-active-color)` style — every
  entry on the current page looked identically "highlighted". On top of
  that, the cross-context scroll-spy's 3 px `::before` accent bar (the
  signal for the *single* active entry) was being clipped away in live
  context by the same `overflow:hidden` quirk that 0.6.33 had already
  fixed on the export side. Net visible result: clicking marker N
  highlighted markers N through N+k (k = number of other markers on the
  same page), with no way to identify the truly active one.
  
  Three coordinated fixes, on `fix/single-active-toc-marker-entry`:
  - `book.py` (live, paginated and search-enabled paths for TOC + Markers):
    drop the `style="color:var(--stx-link-active-color)"` from current-page
    anchors. The cross-context scroll-spy is now the **single source of
    truth** for which entry is active.
  - `book.py` (same four paths): wrap the entry content in an inner
    `<span style="display:block; overflow:hidden; text-overflow:ellipsis;
    white-space:nowrap;">` so the outer `[data-stx-block]` no longer
    clips its `::before` bar (mirrors the 0.6.33 export fix).
  - `stx_global.css`: add the brighter active-link colour for live —
    `[data-stx-block].stx-nav-active a { color: color-mix(…65%, white) }`
    — that the export side already had since 0.6.34. The `!important`
    keeps it winning over any Streamlit per-page coloring that might
    reappear in future releases.

- **Scroll-spy didn't follow Streamlit paginated navigation.** The
  cross-context scroll-spy listened for `scroll` events to recompute the
  closest anchor. But Streamlit's paginated mode (PageDown / banner /
  TOC page-link click) tears down the main content and rebuilds it —
  there is no `scroll` event. The previously-active entry stayed
  highlighted forever, even after the user moved to a different slide.
  
  Fix in `stx_scroll_spy.js`: also recompute on `hashchange` (Streamlit
  updates the URL to `#stx-goto-N` on page change), and let the existing
  MutationObserver trigger a debounced recompute whenever the main DOM
  is rebuilt (`childList` mutations). Validated end-to-end on the real
  FC deck at 1920×1080: 10 consecutive PageDowns each correctly move
  the active entry to the new slide's marker (Bloc 2 → "2. Problem
  statement", Bloc 3 → "3 A Historic Moment", …).

## [0.6.35] — 2026-05-13

### Fixed
- **Ordered-list counters rendering as `0.` on long decks (FC "Fifteen
  Propositions" regression).** Two independent issues conspired in
  `inject_marker_runtime` to drop the global stylesheet between reruns:
  - The shipped `stx_global.css` references literal `<style>` /
    `</style>` substrings inside documentation comments. Streamlit's
    `st.html` pipeline runs DOMPurify on the payload, which treats those
    substrings as a forbidden nested style tag and rejects the entire
    injection. We now escape those two tokens with a single invisible
    whitespace before injection — the CSS parser ignores the whitespace
    inside `/* … */` but the DOMPurify tag-open lexer no longer fires.
  - `inject_marker_runtime` was gated by a single `_SESSION_KEY` flag,
    so CSS *and* observer registration both fired only on the first
    rerun. Streamlit reconciliation then removed the resulting `<style>`
    element on every subsequent rerun (no corresponding call from the
    new run), and `counter-reset` / `counter-increment` rules silently
    disappeared. The gate is now split: CSS is re-emitted on every
    `inject_marker_runtime` call (Streamlit reconciles identical
    payloads in place), while the `st.components.v2.component`
    registration still fires once per session — re-registering would
    log `Component … is already registered` warnings. The observer's
    self-installed `window.__stxMarkerObsHandle` survives reconciliation
    of the component host, so single-shot registration remains
    sufficient.
- **Centered titles wrapped in `st_zoom` rendered left-aligned on wide
  viewports.** Pre-existing CSS rule
  `.stx-zoom > [data-testid="stElementContainer"] { width: auto; }` was
  intended to delegate cross-axis sizing to the flex parent (the
  `.stx-grid` rule uses the same pattern). But `.stx-zoom` was missing
  the matching `align-items: stretch`, so when Streamlit's default
  `align-items` on `stVerticalBlock` resolved to a non-stretch value the
  rule collapsed to *shrink-to-fit* and the element ended up narrower
  than its parent. Combined with `text-align: center` on the surrounding
  block, the title then appeared inside a narrower frame anchored at the
  left of its parent — visually centered when the text wrapped to two
  lines, visually left-aligned when the viewport was wide enough to keep
  the text on one line. The previous `inject_marker_runtime` bug
  (CSS-stripped-on-rerun) hid this regression because the rule itself
  disappeared along with the rest of the global stylesheet on every
  rerun; now that the stylesheet survives, the asymmetry between
  `.stx-grid` and `.stx-zoom` is no longer masked. We add the same
  `align-items: stretch !important` to `.stx-zoom` that `.stx-grid`
  already had, and change `width: auto` to `width: 100%` so the
  intent — "child fills the zoom container" — is explicit regardless of
  flex defaults.

### Changed
- **CE lifecycle refonte (cross-repo, see `streamtex-claude` branch `feat/ce-lifecycle-incremental`)**.
  The CE cycle now supports iterative and incremental production: a cycle can
  cover the full document or a single increment (part, section, blocks). A new
  PROTOTYPE phase sits between PLAN and PRODUCE to validate styles by example
  and capture reusable graphic patterns. Project state is driven by a living
  master plan (`docs/master-plan.yaml` pilotage + `docs/master-plan.md`
  contenu détaillé), versioned via paired snapshots in
  `docs/master-plan/archive/`. All user interactions are unified QCMs with a
  recommended default plus `Discutons-en` and `Autre` escapes; the producer
  profile `dialog_level` field (`minimal` / `guided` / `exhaustive`) modulates
  frequency. The pattern catalog now has three explicit levels: draft, local
  (`.claude/custom/streamtex-patterns/`), shared (`streamtex-patterns` repo).
  The library itself is unchanged — all changes are in the Claude profile and
  the documentation manuals. See
  `documentation/maintenance/CE/plan_ce_lifecycle_incremental.md` and
  `documentation/maintenance/CE/scenario_e2e.md`.

## [0.6.34] — 2026-05-13

### Added
- **Static export: brighter cyan text on the active TOC entry.**  The
  3 px ``::before`` bar introduced in 0.6.31 (and unclipped in 0.6.33)
  was correct but too subtle on its own.  The active entry's ``<a>``
  text now uses ``color-mix(in srgb, var(--stx-export-link) 65%,
  white)`` so it shifts visibly lighter than its neighbours — same
  read as the live Streamlit sidebar where the current-page entries
  switch to ``--stx-link-active-color``.  No separate theme variable
  required; the brighter shade is derived at render time from the
  project's ``theme.linkColor``.

  Verified via Playwright: active entry text computes to
  ``srgb(0.52, 0.78, 0.99)`` vs inactive ``rgb(67, 169, 251)`` =
  ``(0.26, 0.66, 0.98)`` — clearly distinct.

  Falls through to ``--stx-export-link`` on browsers without
  ``color-mix()`` (Safari < 16.2 / Chrome < 111).

  Regression test added in
  ``test_export_enrich.py::TestSidebarCssVars::test_active_entry_text_uses_brighter_link_color``.

## [0.6.33] — 2026-05-13

### Fixed
- **Static export: active TOC entry indicator was invisible.**  The
  cyan ``::before`` bar introduced in 0.6.31 and driven by the
  cross-context scroll-spy in 0.6.32 lived at ``left: -8px`` from the
  entry box.  But ``.stx-toc-entry`` itself carried ``overflow:
  hidden`` (for text-ellipsis truncation), and browsers clip
  ``position: absolute`` descendants at the element's overflow box —
  so the bar was entirely clipped away in the static export.  Live
  Streamlit users didn't notice because the live sidebar also
  highlights the current page via ``--stx-link-active-color`` on the
  ``<a>`` (an independent per-page mechanism), which masked the
  invisible bar.

  Fix: move ``overflow: hidden; text-overflow: ellipsis; white-space:
  nowrap`` from ``.stx-toc-entry`` down to the inner ``.stx-toc-entry
  a`` (now ``display: block``).  The entry no longer clips, the
  ``::before`` bar renders correctly, and text-ellipsis still works
  because the ``<a>`` is the element that actually wraps the text.

  Regression test added in
  ``test_export_enrich.py::TestSidebarCssVars::test_toc_entry_does_not_clip_active_indicator``.

## [0.6.32] — 2026-05-13

### Added
- **Cross-context scroll-spy for TOC / Markers navigation.**  A new
  unified JavaScript module (``streamtex/static/js/stx_scroll_spy.js``)
  drives the cyan active-entry indicator across all three contexts the
  reader can encounter:

  1. Live Streamlit + sidebar tab "TOC"
  2. Live Streamlit + sidebar tab "Markers"
  3. Static HTML export sidebar

  All three contexts already share the ``[data-stx-block]`` attribute on
  each navigation entry, which makes a single data-driven module
  possible.  Behaviour:

  - Clicking any entry (any depth, not just L1) marks it active
    immediately and suppresses the scroll handler for 400 ms so the
    smooth-scroll animation doesn't bounce the active state away.
  - On scroll, the entry whose anchor target is closest to (but at or
    above) ~120 px from the viewport top wins.  At the very top of the
    document the first anchor below the line wins.

  Robustness: ``window.__stxScrollSpy`` guard prevents double-mount on
  Streamlit reruns, and a ``MutationObserver`` re-applies the active
  class if Streamlit's reconciliation strips it.

### Changed
- **Renamed CSS class ``.stx-toc-active`` → ``.stx-nav-active``.**  The
  active-entry indicator is no longer TOC-specific — it covers TOC,
  Markers, and export in one rule.  The selector lives in
  ``streamtex/static/css/stx_global.css`` (so live mode gets it via the
  marker-observer injection) and is mirrored in the export sidebar CSS
  for static exports.
- ``_MARKER_NAV_JS.updateUI()`` no longer touches the sidebar's active
  class — scroll-spy now owns this responsibility across all contexts,
  removing the previous coupling between the marker-navigation runtime
  and the sidebar's visual state.

## [0.6.31] — 2026-05-13

### Added
- **Resizable sidebar in the static HTML export.**  A drag handle on
  the sidebar's right edge lets the reader pick any width between
  180px and 50% of the viewport.  The main content's ``margin-left``
  shares the same ``--stx-sidebar-width`` CSS variable, so the content
  area reflows in real time with the same "respiration" effect the
  open/close toggle already produces.  Double-clicking the handle
  resets to the 280px default.  The chosen width is persisted in
  ``localStorage`` and restored on subsequent page loads.

  Accessibility: the handle is keyboard-focusable
  (``role="separator"`` + ``tabindex="0"``) and reacts to
  ``ArrowLeft`` / ``ArrowRight`` (Shift = ×5 step).  Touch + pen
  inputs work via pointer events.  Mobile (≤768px viewport) keeps the
  existing slide-in toggle behaviour and disables resize.

  Implementation: new ``_SIDEBAR_RESIZE_JS`` block wired in
  ``enrich_export_html`` alongside ``_SIDEBAR_TOGGLE_JS``; both share
  the same ``--stx-sidebar-width`` variable so toggling and resizing
  stay in lockstep.

### Changed
- **TOC entries are no longer bolded.**  Previously the L1 level had
  ``font-weight: 600`` and the active entry had ``font-weight: 700``.
  Per user request the entries now render at the default weight; the
  active entry is marked by a subtle left-border (``::before``
  pseudo-element in ``var(--stx-export-link)``) instead of a heavier
  font weight, so the typography stays uniform.

## [0.6.30] — 2026-05-13

### Fixed
- **Static HTML export: TOC entries appeared in white text instead of
  the project's ``linkColor`` (follow-up to 0.6.29).**  0.6.29 aligned
  the sidebar background with the project theme but left the TOC
  entries themselves as ``color: inherit; text-decoration: none`` —
  i.e. plain text in the project's ``textColor``.  On a dark theme
  this produced bold-white labels, while the live Streamlit sidebar
  renders them as underlined hyperlinks in ``linkColor``
  (``#43A9FB`` by default in dark mode).

  ``_SIDEBAR_CSS`` now styles ``.stx-toc-entry a`` as a real hyperlink:
  ``color: var(--stx-export-link, …); text-decoration: underline``.  The
  active-entry marker keeps ``font-weight: 700`` for visual distinction.

  The CSS variable previously named ``--stx-export-link-active`` is
  renamed to ``--stx-export-link`` since it represents the project's
  link colour, not an "active" state.  Internal-only, no public API
  change.

### Changed
- **Commented out the ``[DIAG:LOAD]`` / ``[DIAG:APPLY]`` console logs**
  in ``streamtex/image_editor.py`` and ``streamtex/image.py``.  These
  were diagnostic ``logger.warning`` calls that surfaced in every
  project's console output (one per image-editor mount).  Lines are
  preserved as comments so they can be re-enabled by uncommenting
  during future debugging.

## [0.6.29] — 2026-05-13

### Changed
- **Static HTML export sidebar now follows the project's theme instead
  of the reader's OS preference.**  Previously, ``export_enrich.py``
  baked a light palette into the sidebar CSS with an ``@media
  (prefers-color-scheme: dark)`` block that swapped to a hardcoded dark
  palette (``#1a1a2e`` background, ``#42D0F3`` active link, …) based on
  the reader's operating system.  The live Streamlit app, in contrast,
  picks up the project's ``.streamlit/config.toml`` ``[theme]`` block
  — meaning the static export and the live app could diverge on the
  same machine, and an author's dark-themed project would render light
  on a reader with a Light OS preference.

  ``_SIDEBAR_CSS`` is refactored to resolve every theme-sensitive
  value through CSS custom properties (``var(--stx-export-sidebar-bg)``,
  ``var(--stx-export-sidebar-fg)``, ``var(--stx-export-link-active)``,
  …).  A new ``_build_theme_vars_css()`` emits a ``:root`` block at
  the top of the injected CSS that reads those values via
  ``_get_theme_color`` (already used by ``generate_full_html`` for the
  main content area), so the project's ``.streamlit/config.toml`` is
  now the single source of truth for both live and static rendering.

  Fallbacks for projects that declare only ``base = "dark"`` without
  per-key overrides are encoded in ``_get_theme_color``'s
  ``_dark_defaults``: ``secondaryBackgroundColor = "#1C1E1F"`` (the
  sidebar background) and ``linkColor = "#43A9FB"`` (links) — the
  exact values Streamlit 1.56's frontend computes at runtime.

  No public API change.  Projects that customise ``[theme]``
  ``secondaryBackgroundColor`` / ``textColor`` / ``linkColor`` see their
  values flow into the exported sidebar automatically; projects that
  declare only ``base = "dark"`` get the Streamlit defaults baked in
  rather than the previous hardcoded violet-dark palette.

### Added
- ``tests/test_export_enrich.py`` — 15 tests covering the extended
  dark defaults in ``_get_theme_color``, the ``:root`` block emission
  in ``_build_theme_vars_css``, the ``var()`` usage in ``_SIDEBAR_CSS``
  (with explicit assertions that the previous hardcoded dark palette
  and ``prefers-color-scheme`` overrides are gone), and the full
  ``enrich_export_html`` integration with both light and dark base.

### Notes
- The marker navigation bar (floating bottom bar in paginated mode)
  is intentionally left out of this change — its colours are a separate
  concern that does not affect the sidebar bug reported here.  A
  follow-up can apply the same ``var()`` treatment if desired.

## [0.6.28] — 2026-05-12

### Fixed
- **First list-item invisible on first render after cache clear (pre-existing
  bug, several versions old).**  On the FC-260507-NG-SLIDES "Operational, Not
  Theoretical — The Luxembourg Framework" slide, the first bullet
  ("Supervisory authority — ILR …") showed the bullet character but no
  text on the very first ``streamlit run`` after wiping ``.stx_cache``.
  A browser force-reload made the missing text reappear.

  Root cause was a Streamlit first-paint reconciliation race that
  briefly co-located the list-item ``<span class="stx-marker">`` inside
  the stElementContainer that ultimately hosts the user content.  At
  that transient instant the canonical ``EC > stHtml > span.stx-marker``
  structure was indistinguishable from a real marker cell, so
  ``hideMarkerCell`` correctly stamped ``display: none !important`` on
  it.  Streamlit then reconciled the EC's children to the user's
  ``st_write`` output while also stripping the ``stx-marker-cell`` class
  — leaving an EC that no longer hosted a marker, no longer carried the
  class, yet remained ``display: none``.  Subsequent items were not
  affected because Streamlit's delta rhythm stabilises after the first
  item; the visible effect was strictly first-item-only and strictly
  first-render-only.

  The fix in ``streamtex/static/js/stx_marker_observer.js`` is twofold:

  1. ``hideMarkerCell`` now resolves the cell through the strict
     structural relation ``EC > stHtml > span.stx-marker``, never via
     ``markerSpan.closest(EC_SEL)``.  When the markerSpan is co-located
     with non-marker siblings (mixed stHtml children) or the EC carries
     more than one child element, ``hideMarkerCell`` bails out cleanly;
     the observer fires again as soon as Streamlit moves the marker to
     its proper cell.

  2. A new ``hiddenECs`` ``Set`` tracks every EC ``hideMarkerCell`` has
     stamped, and the new ``auditMarkerCells()`` runs after any batch
     that detached a marker.  It walks the tracking set (not
     ``.stx-marker-cell`` — Streamlit reconciliation may have stripped
     the class) and restores any EC that no longer hosts a marker by
     stripping the lingering class and the inline ``display: none
     !important``.

  Reproduced and pinned by ``tests/e2e/test_first_item_invisible_fc.py``
  against the real FC deck (auto-skipped on machines without the
  project).  All 1976 unit tests pass and the
  ``test_paginated_bleedthrough_fc.py`` e2e still reports zero bleeds,
  confirming no regression on the 0.6.27 fix.

### Added
- ``test_js_hide_marker_cell_has_structural_guards`` in
  ``tests/test_marker_runtime.py`` — pins the parent → grandparent
  resolution and asserts ``.closest()`` is no longer used inside
  ``hideMarkerCell``.
- ``test_js_observer_auto_heals_stranded_marker_cells`` — asserts the
  ``hiddenECs`` tracking + ``auditMarkerCells`` contract.

### Notes
- No public Python API change.  All other invariants from 0.6.21–0.6.27
  (cache-build freeze, paginated bleed-through, attribute-strip
  recovery, KIND_SPECS single source) remain intact.

## [0.6.27] — 2026-05-12

### Fixed
- **Paginated marker bleed-through: stale inline-styles from a previous
  slide survived navigation and skewed the next slide's layout.**  When
  Streamlit paginated navigation unmounted a slide, the marker
  ``<span class="stx-marker">`` was removed from the DOM but the parent
  ``[data-testid="stVerticalBlock"]`` that ``applyMarker`` had decorated
  retained its ``stx-{kind}`` class, ``data-stx-{kind}-uid`` attribute,
  CSS custom properties and inline ``grid-template-columns`` / ``zoom``
  / ``display:flex`` / etc.  If React reused that DOM element for a
  different construct on the next slide, the new slide inherited the
  previous slide's layout — visible on FC-260507-NG-SLIDES as a "mix-up
  between zoom and cells" when the user navigated forward then back
  (screenshots provided by the user).

  The fix introduces ``clearMarker`` in
  ``streamtex/static/js/stx_marker_observer.js`` — the inverse of
  ``applyMarker``.  ``handleBatch`` now consumes ``MutationRecord.
  removedNodes`` in addition to ``addedNodes``, and on every removed
  marker span ``clearMarker`` strips the class, the uid attribute, every
  CSS custom property forwarded from the marker's ``data-stx-*`` attrs,
  and the inline layout properties (``grid-template-columns``, ``zoom``,
  etc.) listed in ``INLINE_PROPS_BY_KIND``.  A "marker with same uid is
  still attached?" guard makes the operation idempotent under React
  move-style reconciliation (remove + re-add in one batch leaves state
  untouched).

  Reproduced and pinned by ``tests/e2e/test_paginated_bleedthrough.py``
  (synthetic 3-slide fixture, fast) and
  ``tests/e2e/test_paginated_bleedthrough_fc.py`` (real-world deck —
  auto-skipped on machines that don't have the FC project at the fixed
  Dropbox path).  Pre-fix the FC test reported bleed on 8 of 9 slides;
  post-fix it reports zero.

### Changed
- **Marker observer refactored around a ``KIND_SPECS`` single source of
  truth.**  Previously, per-kind behavior was scattered in three places
  inside ``stx_marker_observer.js``: ``KIND_TO_CLASS`` (class to add),
  ``INLINE_PROPS_BY_KIND`` (props to strip), and inline ``if (kind ===
  '…') { setInlineImportant(parent, '…', …) }`` branches in
  ``applyMarker`` (props to write).  Three lists to keep synchronised
  meant three drift opportunities — exactly the kind of fragility that
  introduced the bleed-through bug above.

  The refactor lifts all three into a single per-kind ``KIND_SPECS``
  table declaring ``{ cls, inlineStyles(span), booleanModifiers }``.
  ``applyMarker`` writes from the spec; ``clearMarker`` reads the SAME
  spec to discover which property KEYS to strip.  Adding a new kind, or
  a new inline property on an existing kind, only requires editing the
  spec entry — both code paths pick it up automatically, so drift is
  impossible by construction.

  Two contract tests pin the design:
  - ``test_js_observer_uses_kind_specs_single_source_of_truth`` — the
    spec table exists, has every known kind, and both ``spec.cls`` /
    ``spec.inlineStyles`` / ``spec.booleanModifiers`` appear in the
    consumer code.
  - ``test_js_apply_marker_writes_no_inline_style_outside_spec`` —
    scans for ``setInlineImportant(parent, '<literal>', …)`` calls and
    asserts there are zero.  A future refactor that bypasses the spec
    fails this check immediately rather than introducing a silent
    bleed-through regression.

  No public Python API change; no runtime behavior change (the
  ``test_paginated_bleedthrough_fc.py`` e2e still reports 0/9 bleeds).

### Added
- ``test_js_observer_clears_marker_state_on_removal`` in
  ``tests/test_marker_runtime.py`` — asserts ``clearMarker`` is wired
  into the batch handler and reverses every state change.
- ``test_js_observer_uses_kind_specs_single_source_of_truth`` and
  ``test_js_apply_marker_writes_no_inline_style_outside_spec`` — the
  two contract tests described above.

### Notes
- No public Python API change.  The 0.6.26 surgical mutation handling
  is preserved, the 0.6.21–0.6.24 attribute-strip-recovery invariants
  remain exercised by ``test_marker_observer_regression.py``, and the
  cache-build freeze regression test still passes.

## [0.6.26] — 2026-05-12

### Fixed
- **Chrome cache-build freeze on decks of ~40+ blocks (regression introduced
  by the 0.6.21–0.6.24 layout fixes).**  Two root causes addressed.

  1. **`stx_marker_observer.js` — surgical mutation handling.**  The
     `MutationObserver` callback previously schedules a full
     `document.querySelectorAll('span.stx-marker')` walk on every batch of
     mutations, then re-applies every marker.  During the paginated cache
     build of a 60-block deck this produced ~780 000 mutations and ~1 100
     full-document scans, saturating Chrome's main thread for tens of
     seconds (Firefox/Safari coped thanks to lighter MutationObserver +
     more aggressive rAF batching).  The handler now consumes
     `MutationRecord.addedNodes` (for new markers) and the specific
     parent `stVerticalBlock` whose `class` / `style` / `data-stx-*-uid`
     was reconciled (re-applies that marker only), dedup'd via `Set`.
     Bootstrap initial pass is unchanged.  The 0.6.21–0.6.24 invariants
     (attribute-strip recovery, idempotent re-apply) remain exercised by
     `tests/e2e/test_marker_observer_regression.py`.

  2. **`_build_page_cache` — suppress DOM emit during the hidden render.**
     The Tier-3 cache rebuild runs all blocks inside `st.empty().container()`
     that is immediately `.empty()`-cleared once TOC, marker registry,
     search index, and export buffer have been populated server-side.  The
     intermediate DOM still travelled over the WebSocket and was reconciled
     by React (per-instance attribute-selector `<style>` blocks parsed,
     marker spans inserted) before being discarded, blocking the
     `remove_loading_overlay()` iframe at the tail of the run.  A new
     context manager `_suppress_cache_build_dom` monkey-patches the
     DOM-emitting streamlit primitives (`st.html`, `st.markdown`,
     `st.write`, `st.text`, `st.code`, `st.caption`, `st.header`,
     `st.subheader`, `st.title`, `st.divider`) to no-ops for the span of
     the cache-build loop.  `st.container` and `st.iframe` are preserved
     — the former because the with-statement structure of streamtex
     primitives depends on it, the latter because
     `update_loading_progress()` re-emits a progress iframe between
     blocks.  Python-side state (TOC entries, marker registry, search
     index, export buffer) is populated *before* the primitives emit and
     is therefore unaffected.

  Combined measurement on a 60-block synthetic fixture matching the
  FC-260507-NG-SLIDES profile (`tests/e2e/test_cache_build_freeze.py`):
  cold-load cache-build window 60+ s → 0.85 s (≈70 × speed-up); observer
  mutations 782 499 → 409; full-document marker scans 1 088 → 1 (bootstrap
  only); long-task total 57 338 ms → 327 ms.

### Added
- `tests/e2e/test_cache_build_freeze.py` + fixture under
  `tests/e2e/fixtures/cache_build_freeze_app/`: a Playwright regression
  guarding the cold-load wall-clock window and the
  `marker-scan` count on Chromium for a 60-block paginated deck.
- `tests/test_marker_runtime.py::TestStaticAssets::test_js_observer_coalesces_via_animation_frame`
  updated to assert the new `pendingBatch` / `pendingScheduled`
  coalescing tokens (intent unchanged: many mutations must collapse into
  one animation-frame-debounced handler).

### Notes
- No public Python API change; no removal.  The behavioural envelope of
  the 0.6.21–0.6.24 layout fixes is preserved — the existing
  `test_marker_observer_regression.py` Playwright tests continue to pass
  unchanged, ensuring attribute-strip recovery and Streamlit-1.56+
  `display:flex` overrides still survive reconciliation.

## [0.6.25] — 2026-05-12

### Changed
- **Chrome recommendation banner: off by default in `st_book`.**  The
  banner was introduced when streamtex relied on CSS `:has()` selectors,
  which caused a 3–4 s freeze on Chrome cold load and were unsupported in
  Firefox until v121 (2023-12).  The marker-runtime migration (0.6.11 →
  0.6.16) eliminated both issues: `:has()` is no longer used, and the new
  MutationObserver-based path is universally supported.  At this point
  Chrome no longer offers a meaningful advantage for streamtex content,
  so `st_book(chrome_banner=False)` is now the default.  The
  `st_chrome_banner()` helper remains exported for users who want to opt
  back in explicitly.  See `streamtex/browser.py` docstring for the full
  rationale.

## [0.6.24] — 2026-05-12

### Fixed
- **Sidebar settings sliders (zoom / page_width) wiped per-instance
  backgrounds and borders.**  When the user moved a sliders in the
  paginated-mode settings panel, Streamlit's reconciliation stripped our
  `class`, `data-stx-*-uid`, and inline `style` from existing
  `stVerticalBlock` elements *without adding or removing any children*.
  The marker observer was watching `childList` only, so it never saw the
  strip and never re-applied — per-instance CSS rules (which target
  `[data-stx-block-uid="…"]`) no longer matched anything → cells lost
  their backgrounds and borders even though the markers themselves were
  still in the DOM.

  Fix:
  - MutationObserver now also watches `attributes` (filtered to
    `class`, `style`, and each `data-stx-*-uid`).  Any mutation
    schedules a debounced full scan on the next animation frame.
  - `applyMarker` is now fully idempotent: every write (`classList.add`,
    `setProperty`, `setAttribute`) is guarded by a read so that
    re-running on an already-applied marker fires **zero** mutations —
    this is what stops the attribute-watching observer from looping on
    itself.
  - A new helper `setInlineImportant(el, prop, value)` makes the no-op
    guard for `!important` inline styles a one-liner.

## [0.6.23] — 2026-05-12

### Fixed
- **Marker cell stayed visible on Streamlit 1.56+.** The observer used
  `markerSpan.closest('.element-container')` to find the cell containing
  the sentinel, but Streamlit ≥ 1.56 renamed that class to
  `stElementContainer` (only the testid is reliable across versions).  The
  selector now matches both:
  `[data-testid="stElementContainer"], .element-container`.  Symptom: in a
  2-column `.stx-grid`, the invisible marker cell took grid slot #1 and
  shifted every subsequent cell by one (e.g. the FC deck's "Three
  Frameworks" slide rendered GDPR in the top-right slot instead of
  top-left).
- **Marker cell now hidden inline with `!important`** in addition to the
  CSS class — bulletproof against any future cascade surprise.
- **Settings change (sidebar width/zoom) wiped grid layout.**  The observer
  used a one-shot `data-stx-processed` attribute on each marker to avoid
  reprocessing.  Streamlit's reconciliation can replace the parent
  `stVerticalBlock` on rerun *while reusing the marker* — leaving the new
  parent without the `.stx-grid` class or inline layout styles, and the
  observer silently skipping it.  The observer now drops the one-shot gate
  and re-validates on every pass; `applyMarker` is fully idempotent thanks
  to a `parent.classList.contains(cls)` fast-path that only runs the
  expensive work when the parent state was wiped.

## [0.6.22] — 2026-05-12

### Fixed
- **Marker observer: inline-style fallback for layout-critical declarations.**
  Streamlit 1.56+ applies `display: flex; flex-direction: column` on every
  `[data-testid="stVerticalBlock"]` via an inline style (or a `!important`
  rule loaded after our stylesheet, depending on the build), which beat the
  global stylesheet even with `!important`.  The MutationObserver now sets
  the layout-critical properties **directly on the element** with the
  `!important` flag via `element.style.setProperty(prop, value, 'important')`.
  This guarantees correct layout regardless of CSS cascade or stylesheet
  load order:

  | Marker kind | Inline properties applied                                       |
  |-------------|-----------------------------------------------------------------|
  | `grid`      | `display: grid`, `grid-template-columns`, `gap`, `align-items`  |
  | `span`      | `display: flex`, `flex-direction: row`, `white-space: pre`      |
  | `list-item` | `display: flex`, `flex-direction: row`, `align-items: baseline` |
  | `zoom`      | `zoom: <factor>`                                                |

  CSS rules are kept as a safety net for browsers/devtools introspection but
  no longer load-bearing for these four kinds.
- Fixes "Three Frameworks — At a Glance" 3-cell grid rendering vertically
  on the FC presentation deck (verified via `slides/STX_DIAG_GRID/`
  diagnostic harness).

## [0.6.21] — 2026-05-12

### Fixed
- **Layout broken on Streamlit ≥ 1.56** — visible regression on the FC presentation deck's "Three Frameworks — At a Glance" slide (and other multi-grid layouts): the 3 boxes collapsed into a vertical stack regardless of the grid template. Root cause traced through the diagnostic project `slides/STX_DIAG_GRID/` to **stale CSS selectors** in `stx_global.css` that targeted the old Streamlit DOM:
  - `.element-container` (Streamlit ≤ 1.55) is now `[data-testid="stElementContainer"]` (Streamlit ≥ 1.56);
  - Streamlit ≥ 1.56 wraps every cell/container in an additional `[data-testid="stLayoutWrapper"]` parent;
  - Streamlit's default `display: flex; flex-direction: column;` on every `stVerticalBlock` overrides our `display: grid` rule unless we use `!important`.
  - The marker observer was always working correctly (verified empirically: `obs=true`, `handle=true`, all marker `data-stx-processed`, `data-stx-{kind}-uid` set). The chain broke at the CSS-to-DOM mapping.

### Changed
- `streamtex/static/css/stx_global.css` — Phase-4 update for Streamlit 1.56+ DOM:
  - Every `.element-container` selector now also matches `[data-testid="stElementContainer"]` (compat with both old and new Streamlit).
  - Every `> [data-testid="stVerticalBlock"]` cell selector now ALSO matches `> [data-testid="stLayoutWrapper"]` (compat with both wrap structures).
  - Display overrides (`display: grid` on `.stx-grid`, `display: flex` on `.stx-span` / `.stx-list-item`, `grid-template-columns` / `gap` on `.stx-grid`) gain `!important` to beat Streamlit's inline cascade.
  - Inner `stLayoutWrapper > stVerticalBlock` is sized to fill its grid slot so per-instance background/padding styles render correctly inside grid cells.
- **`streamtex/marker_runtime.py:inject_marker_runtime()` migrated from `streamlit.components.v1.html` to `st.components.v2.component(name, js=…, isolate_styles=False)`** — the V2 custom-component API (stable, added in 1.56). With `isolate_styles=False`, the observer JS executes **inline in the host page** (no iframe, no shadow DOM) so it has direct access to `document` without `window.parent` indirection. The component is reconciled by Streamlit across reruns (verified in `slides/STX_DIAG_GRID/`), so the `MutationObserver` stays alive throughout the session.
- **`components.v1.html` is no longer used anywhere in the streamtex codebase.** The deprecation debt accepted in 0.6.20 is now cleared, ahead of the 2026-06-01 removal deadline.
- `tests/test_marker_runtime.py` — `test_js_via_components_html` → `test_js_via_v2_component`. Asserts the V2 component is registered with `isolate_styles=False`, the JS payload is wrapped in `export default function`, the wrapped component callable is invoked once. Mock target: `streamtex.marker_runtime.st.components.v2.component`.

### Notes
- All other 0.6.19 migrations from `components.v1.html` → `st.iframe` (17 other call sites) are preserved as-is. They worked correctly because they don't rely on long-lived `MutationObserver`s; only the marker observer needed the special V2 treatment.
- Verified via `slides/STX_DIAG_GRID/` (the diagnostic mini-project shipped with this PR) that `v2-component` reaches `OBSERVER OK` status on all 4 test slides including the "Three Frameworks" replica.
- Public API unchanged. No env var, no signature change. Users on 0.6.20 simply upgrade.

## [0.6.20] — 2026-05-12

### Fixed
- **Marker observer over-tagging and Chrome freeze** introduced by the 0.6.19 `st.iframe` migration of the observer iframe specifically. Symptoms on the FC presentation deck: at 0.6.19 the "Three Frameworks — At a Glance" slide had 1 grid marker un-processed (visible regression — boxes stacked vertically); at a transient never-shipped variant (disconnect-then-reinstall pattern) the same scene generated **47 `.stx-grid` classes** instead of 3 plus a Chrome cold-load freeze. Root cause not fully understood, but empirically the legacy `streamlit.components.v1.html` works reliably for this specific call site whereas `st.iframe` does not.

### Changed
- `streamtex/marker_runtime.py:inject_marker_runtime()` — reverted to `streamlit.components.v1.html(..., height=0)` for the observer JS injection only. The CSS goes via `st.html("<style>…</style>")` unchanged. The Python-side `session_state` guard is kept (so the observer iframe is emitted once per session; Streamlit treats `components.v1.html` as a persistent custom component whose iframe survives reruns and keeps the `MutationObserver` alive).
- `streamtex/static/js/stx_marker_observer.js` — flag-only `hostWin.__stxMarkerObs` idempotency guard restored.
- `tests/test_marker_runtime.py` — `test_js_via_st_iframe` → `test_js_via_components_html` (asserts the `components.html` call path with `height=0`).

### Notes
- **All other 0.6.19 migrations are preserved**: 17 of the 18 original `components.v1.html` call sites remain on `st.iframe`. Only the marker observer (1 site, in `marker_runtime.py`) keeps `components.v1.html`. The `cli/cache_cmd.py` monkey-patch still patches both APIs.
- **Deprecation debt acknowledged**: `streamlit.components.v1.html` is officially deprecated since Streamlit 1.56 with announced removal after 2026-06-01. This release accepts that debt for one specific call site, deferring the root-cause analysis of why `st.iframe` breaks the marker observer specifically (while working fine for 17 other JS-injection call sites in the same release). Investigation continues under `documentation/maintenance/components.v1_issue/`.
- `streamlit>=1.56.0` floor preserved (still required for the other 17 `st.iframe` call sites).

## [0.6.19] — 2026-05-12

### Changed
- **All `streamlit.components.v1.html` calls migrated to `st.iframe`** (added in Streamlit 1.56; the official replacement per the runtime warning "`st.components.v1.html` will be removed after 2026-06-01. Please replace with `st.iframe`."). 18 call sites across `marker_runtime.py`, `marker.py`, `bib_preview.py`, `loading.py` (3), `auth.py`, `browser.py`, `book.py` (5), `mermaid.py`, `plantuml.py`, `latex.py`, `tikz.py`, `export.py`; plus the cache-pre-generation monkey-patch in `cli/cache_cmd.py` now patches both `st.iframe` (the new path) and `streamlit.components.v1.html` (legacy user code) so unmigrated callers stay neutralised.
- **Minimum Streamlit bumped to `>=1.56.0`** in `streamtex/pyproject.toml` — `st.iframe` was added in 1.56. Anyone on 1.54/1.55 must upgrade.
- `st_html(..., scrolling=…)` — `scrolling` kwarg kept in the signature for backwards compat but is now a **no-op**; `st.iframe` has no `scrolling` parameter and uses native iframe scrollbars when content overflows the configured height. Visual verification on Mermaid / PlantUML / LaTeX / TikZ / export is the responsibility of the integrator.
- All previously-tested behaviour preserved: marker observer still injected via iframe → reaches `window.parent.document`, idempotency guard on `hostWin.__stxMarkerObs` unchanged, sentinel-class logic unchanged, all 1.9k tests still pass.

### Notes
- Why not use `st.html(unsafe_allow_javascript=True)` instead — the doc-recommended path? **Verified empirically on Streamlit 1.52 → 1.57 with a 5-probe reproducer** (`documentation/maintenance/components.v1_issue/reproducer/app.py`): `st.html(..., unsafe_allow_javascript=True)` does **not** execute injected JavaScript (neither `<script>` tags nor DOM event handlers `onload`/`onerror`). The proto flag is forwarded by the Python API but the released frontend strips JS regardless. `st.iframe` is the only working JS-execution path as of 2026-05-12.
- Test mocks across 7 test files (`test_marker.py`, `test_marker_runtime.py`, `test_bib_preview.py`, `test_browser.py`, `test_auth.py`, `test_loading.py`, `test_latex.py`, `test_mermaid.py`, `test_plantuml.py`, `test_tikz.py`, `test_export.py`, `test_export_guard.py`) rewired from `streamtex.MODULE.components.html` / `streamlit.components.v1.html` to `streamtex.MODULE.st.iframe`.
- The maintenance directory `documentation/maintenance/components.v1_issue/` (gitignored, local-only) contains the reproducer, the migration plan, and the (now-obsolete) upstream-issue draft against `st.html`'s broken `unsafe_allow_javascript` flag.

## [0.6.18] — 2026-05-12

### Fixed
- **Marker-runtime observer now actually executes (real fix)**: 0.6.17 attempted to keep the observer inline in the host page via `st.html(..., unsafe_allow_javascript=True)`, but verification on Streamlit 1.57.0 (and 1.54+) showed `window.__stxMarkerObs === undefined` and `.stx-grid` count `0`. The `unsafe_allow_javascript` proto field is forwarded by the Python API but the released Streamlit frontend does not honor it in any version checked (1.52 through 1.57) — neither for `<script>` tags nor for DOM event handlers (`onload`, `onerror`). The visible regressions from 0.6.16 (broken grids, missing `st_zoom` containment, ignored custom font sizes, AI-image WYSIWYG zoom dropping to 100%) persisted in 0.6.17.
- `streamtex/marker_runtime.py:inject_marker_runtime()` now splits injection: CSS through `st.html("<style>…</style>")` (inline, host page) and JS through `streamlit.components.v1.html("<script>…</script>", height=0)` (0-pixel iframe). Same pattern already proven by `streamtex/marker.py` and `streamtex/bib_preview.py`.
- `streamtex/static/js/stx_marker_observer.js` rewritten to operate on `window.parent.document`: idempotency guard moves to `hostWin.__stxMarkerObs`, `scan()` walks the parent body, the `MutationObserver` is constructed via `hostWin.MutationObserver` and observes `hostDoc.body`. Same-origin Streamlit allows the iframe to reach back into the host DOM.
- `tests/test_marker_runtime.py`: `test_injects_once_per_session` now patches both `st.html` and `components.html`; new `test_css_via_st_html` and `test_js_via_components_html` lock in the split-call contract (CSS goes through `st.html`, JS goes through `components.html` with `height=0`); `test_js_observer_has_idempotency_guard` asserts `hostWin.__stxMarkerObs`.

### Notes
- No public API change. No new env var. Users on 0.6.17 (or 0.6.16) just need to upgrade.
- **Acknowledged deprecation debt**: `streamlit.components.v1.html` is officially deprecated in Streamlit 1.56 (docs name `st.html` as the replacement). However, the replacement does not honor `unsafe_allow_javascript=True` on the frontend — verified on 1.57.0 with a self-contained reproducer for `<script>`, `<svg onload>`, and `<img onerror>`. Until Streamlit fixes the flag on the frontend, `components.v1.html` is the **only** path that actually runs injected JavaScript. See `documentation/maintenance/components.v1_issue/` for the reproducer, the upstream issue draft, and the migration plan.
- Browser verification: `window.__stxMarkerObs === true`, `document.querySelectorAll('.stx-grid').length > 0`, `document.querySelectorAll('.stx-marker-cell').length > 0`.

## [0.6.17] — 2026-05-12

### Fixed
- **Marker-runtime observer now actually executes**: critical hotfix on top of 0.6.16. Streamlit ≥ 1.54 silently strips `<script>` tags from `st.html()` payloads by default. Without execution of the observer, every marker-based CSS rule (`.stx-grid`, `.stx-zoom`, `.stx-list-item`, per-instance `[data-stx-block-uid="…"]`, …) silently no-oped, which surfaced as broken grids, missing `st_zoom` containment, ignored custom font sizes, and AI-image WYSIWYG zoom dropping to 100%.
- `streamtex/marker_runtime.py:inject_marker_runtime()` now calls `st.html(..., unsafe_allow_javascript=True)` so the bundled `static/js/stx_marker_observer.js` runs in the host-page context (no iframe, no `parent.document` indirection). Pattern aligned with Streamlit's deprecation of `st.components.v1.html` in 1.56.
- `tests/test_marker_runtime.py` gains `test_passes_unsafe_allow_javascript_flag` which would have caught the regression at unit-test time.

### Notes
- No public API change. No new env var. Users on 0.6.16 simply need to upgrade.
- The bundled observer is a fixed, version-controlled asset — the `unsafe_allow_javascript=True` flag is bounded to that single trusted payload.
- **Did not fix the regression in practice** — see 0.6.18 for the working fix.

## [0.6.16] — 2026-05-12

### Removed
- **Legacy `:has()` scoping pattern** (Phase 5 — final phase of the `:has()` removal plan). Removed from `streamtex/container.py`, `streamtex/list.py`, `streamtex/grid.py`, `streamtex/zoom.py`, `streamtex/block_helpers.py`. The marker-runtime path is now the only path; there is no fallback.
- Environment variables `STX_USE_MARKER_RUNTIME` and `STX_USE_LEGACY_HAS` are removed. `is_marker_runtime_enabled()` is removed from `streamtex/marker_runtime.py`. Setting either env var has no effect.
- Progress-emit throttle in `streamtex/loading.py` (introduced in 0.6.11). It was a defensive patch built on an incorrect hypothesis (iframe storm) and is no longer needed once the actual cause — `:has()` selector explosion — is gone.
- `TestProgressThrottle` test class in `tests/test_loading.py` (4 tests).
- All `_force_legacy_by_default` and `_marker_runtime_on` test fixtures across `tests/test_container.py`, `tests/test_list.py`, `tests/test_grid.py`, `tests/test_zoom.py`, `tests/test_section_zoom.py` — no longer needed.
- `TestStBlockMarkerPath` / `TestStSpanMarkerPath` / `TestStGridMarkerPath` / `TestStZoomMarkerPath` / `TestStListMarkerPath` / `TestListItemMarkerPath` classes folded into the regular test classes (the marker pattern is the only behavior).

### Changed
- `tests/test_export_guard.py`: `container.py` 2, `grid.py` 1 (was 3 with dual paths), `list.py` 2 (was 6), `block_helpers.py` 1 (was 3) — reflecting the now-single emit path.
- Several legacy-asserting tests in `tests/test_container.py`, `tests/test_list.py`, `tests/test_grid.py`, `tests/test_section_zoom.py` rewritten to assert the marker emit pattern.

### Notes
- The freeze fix is now permanent. Users on `0.6.15` who set `STX_USE_LEGACY_HAS=1` as a workaround must remove it before upgrading.
- See `documentation/maintenance/freeze-has/fix-plan.md`.

## [0.6.15] — 2026-05-12

### Changed
- **Marker runtime is now the default** (Phase 4 of the `:has()` removal plan). `is_marker_runtime_enabled()` returns `True` unless `STX_USE_LEGACY_HAS=1` is set or `STX_USE_MARKER_RUNTIME=0` is set explicitly. Every StreamTeX construct that used to emit `:has()`-scoped stylesheets (st_block, st_span, st_list, ListController.item, st_grid, st_zoom, _render_md_body) now emits sentinel marker spans + a global stylesheet + a `MutationObserver` by default.
- Tests that assert the legacy `:has()` emit pattern now use an autouse `_force_legacy_by_default` fixture (in `tests/test_container.py`, `tests/test_list.py`, `tests/test_grid.py`, `tests/test_zoom.py`, `tests/test_section_zoom.py`) to opt back into legacy. The `_marker_runtime_on` fixture used by marker-path tests now also unsets `STX_USE_LEGACY_HAS` so it overrides the autouse default.

### Notes
- **Escape hatch**: `export STX_USE_LEGACY_HAS=1` reverts to the legacy `:has()` path for users hitting an unforeseen regression. Removed in 0.6.16.
- **Expected impact**: Chrome cold-load freeze (~3-4 s) eliminated. The `<style>` element count on a typical manual drops from ~1 054 to < 50; the `:has()` selector count drops from ~958 to 0 (legacy off).
- See `documentation/maintenance/freeze-has/fix-plan.md`.

## [0.6.14] — 2026-05-11

### Added
- **`st_grid` marker-runtime path** (Phase 3 of the `:has()` removal plan). When `STX_USE_MARKER_RUNTIME=1` is set, `streamtex/grid.py` emits a sentinel `data-stx-kind="grid"` marker plus `data-stx-grid-template` / `data-stx-grid-gap` attributes that the observer forwards as CSS custom properties. Optional `grid_style` and `breakpoint` overrides become tiny per-instance stylesheets keyed by `[data-stx-grid-uid="…"]` (the `@container` query stays per-instance because CSS `var()` is not reliable inside query conditions across browsers).
- **`st_zoom` marker-runtime path**: `streamtex/zoom.py` emits a `data-stx-kind="zoom"` marker with `data-stx-zoom-factor` consumed by the global `.stx-zoom` rule via CSS custom property.
- **`_render_md_body` marker-runtime path**: `streamtex/block_helpers.py` emits a `data-stx-kind="md-big"` marker with a tiny per-instance stylesheet for the `StxStyles.big` font-size override (preserves the legacy `<p>`/`<li>` cascade override 1:1).
- `.stx-grid`, `.stx-zoom`, `.stx-md-big` rules in `streamtex/static/css/stx_global.css`. The grid's "hide non-cell element-container" behavior is collapsed into a single `.stx-grid > .element-container { display: none !important; }` rule (replacing the legacy three-way `:has(style|script|span)` union).
- New test classes `TestStGridMarkerPath` (7 tests), `TestStZoomMarkerPath` (3 tests) in `tests/test_grid.py` / `tests/test_zoom.py`.

### Notes
- Legacy `:has()` path remains the default (flag off). All existing tests for legacy emit continue to pass byte-identically.
- This release completes the migration of every StreamTeX construct using `:has()` for scoping. Phase 4 (0.6.15) flips the flag default to ON; Phase 5 (0.6.16) deletes the legacy code paths.
- See `documentation/maintenance/freeze-has/fix-plan.md`.

## [0.6.13] — 2026-05-11

### Added
- **`st_list` / `ListController.item` marker-runtime path** (Phase 2 of the `:has()` removal plan). When `STX_USE_MARKER_RUNTIME=1` is set, `streamtex/list.py` emits sentinel markers (`data-stx-kind="list"`, `data-stx-kind="list-item"`) instead of `:has()`-scoped stylesheets. Bullet `content` (including ordered counters like `counter(streamtex-counter, decimal) '.'`) is carried by a tiny per-item stylesheet keyed by `[data-stx-list-item-uid="…"]` — necessary because CSS `var()` cannot reliably carry a `counter()` function call across all browsers.
- `.stx-list` and `.stx-list-item` rules in `streamtex/static/css/stx_global.css`. Layout, gap, baseline alignment, marker-cell hide, and inner content wrapper now live in the global stylesheet.
- New test classes `TestStListMarkerPath`, `TestListItemMarkerPath` in `tests/test_list.py` (8 new tests).

### Changed
- **Observer kind-prefixed UID attribute**: `streamtex/static/js/stx_marker_observer.js` now sets `data-stx-{kind}-uid` (e.g. `data-stx-block-uid`, `data-stx-list-item-uid`) on the parent `stVerticalBlock` rather than a single `data-stx-uid`. This is required because a `ListController.item` wraps a `st_block` — both markers point at the same parent and a flat attribute would let one overwrite the other.
- `streamtex/container.py` marker path: per-instance stylesheets now use `[data-stx-block-uid="…"]` / `[data-stx-span-uid="…"]` instead of `[data-stx-uid="…"]`.
- `tests/test_container.py`, `tests/test_marker_runtime.py` updated for the kind-prefixed attribute.

### Notes
- Legacy `:has()` path remains the default (flag off). Every legacy test in `tests/test_list.py`, `tests/test_container.py` continues to pass byte-identically.
- See `documentation/maintenance/freeze-has/fix-plan.md` for the multi-phase plan.

## [0.6.12] — 2026-05-11

### Added
- **`st_block` / `st_span` marker-runtime path** (Phase 1 of the `:has()` removal plan). When `STX_USE_MARKER_RUNTIME=1` is set, `streamtex/container.py` emits a `<span class="stx-marker" data-stx-kind="block|span" data-stx-uid="…">` sentinel instead of a `:has()`-scoped stylesheet. Custom user `style=` is carried by a per-instance `[data-stx-uid="…"]` attribute-selector stylesheet (Option B — preserves cascade semantics 1:1).
- `.stx-span` rules in `streamtex/static/css/stx_global.css` (display:flex / flex-direction:row / white-space:pre / `>* {width:auto}`).
- New test classes `TestStBlockMarkerPath`, `TestStSpanMarkerPath`, `TestExportUnaffectedByMarkerPath` in `tests/test_container.py` covering the marker emit pattern, the absence of `:has()` in the new path, and the byte-identical export wrappers across both paths.

### Notes
- Legacy `:has()` path remains the default (flag off). Existing tests for the legacy emit pattern continue to pass unchanged.
- The same per-instance `<style>` count drops to 0 for blocks/spans when the new path is on and no `style=` is passed; rises to 1 when a user style is supplied.
- See `documentation/maintenance/freeze-has/fix-plan.md` for the multi-phase plan.

## [0.6.11] — 2026-05-11

### Added
- **Marker runtime scaffold** (Phase 0 of the `:has()` removal plan): new internal module `streamtex/marker_runtime.py` plus two shipped assets `streamtex/static/css/stx_global.css` and `streamtex/static/js/stx_marker_observer.js`. When the env var `STX_USE_MARKER_RUNTIME=1` is set, `st_book` injects a global stylesheet and a `MutationObserver` that will replace the per-instance `:has()` CSS scoping pattern in later phases. Default behavior is unchanged (flag off → legacy `:has()` path).
- Internal escape hatch `STX_USE_LEGACY_HAS=1` reserved for Phase 4 — currently a no-op since the legacy path is the default.
- Package data now includes `streamtex/static/css/*.css` and `streamtex/static/js/*.js`.
- New test module `tests/test_marker_runtime.py` covering the env-flag gating, idempotency within a session, and the presence of the static assets.

### Notes
- No user-facing API change; no rendering behavior change with the flag off.
- See `documentation/maintenance/freeze-has/fix-plan.md` for the multi-phase plan replacing the `:has()` selector storm that causes a 1.5–3.5 s freeze on Chrome at cold load.

## [0.6.10] — 2026-04-15

### Added
- **Slide break before/after spacing**: `SlideBreakDisplayConfig` now has `before` and `after` fields (replacing single `space`), allowing independent control of vertical spacing above and below the horizontal rule. Backward-compatible `space` property alias retained.
- **`space_before` in `SlideBreakConfig`**: new CSS-level `space_before` field for spacer div rendered before the rule.
- **`marker_hidden` in `SlideBreakConfig`**: controls whether navigation markers appear in the popup marker list (visible) or remain counter-only (hidden).
- **`MARKER_ONLY` and `HIDDEN` slide break modes**: two new `SlideBreakMode` variants now available in the sidebar selectbox.
- **Print CSS for before-spacer**: `.stx-slide-break-spacer-before` collapses to `height: 0` in print media.

### Fixed
- **`test_negative_int_size`**: test assertion corrected to match `margin-top` (not `height`) for negative `st_space()` values, aligning with the v0.6.9 implementation.

## [0.6.9] — 2026-04-08

### Added
- **Negative spacing in `st_space()`**: support for negative `size` values (e.g. `"-2em"`, `-3`). Negative vertical spacing uses `margin-top` instead of `height`; negative horizontal uses `margin-left` instead of `padding-left`. Enables pulling content closer together or overlapping elements.

## [0.6.8] — 2026-04-07

### Added
- **Diagnostic logging for image display persistence**: added `[DIAG:LOAD]`, `[DIAG:PERSIST]`, and `[DIAG:APPLY]` warning-level logs in `image.py` and `image_editor.py` to trace zoom/scale settings through the load → apply → persist pipeline. Helps diagnose zoom reset issues (see #18).

## [0.6.7] — 2026-04-05

### Added
- **`breaks` parameter in `st_write()`**: when `True` (default), newlines in text are converted to `<br>` for visible line breaks. When `False`, all newlines and `<br>` tags are collapsed to spaces. Enables natural triple-quoted strings with preserved line breaks.

## [0.6.6] — 2026-04-05

### Added
- **`/stx-ce:pause` command**: new session checkpoint command that captures in-progress work items, decisions log, pending issues, and context for the next session. Writes `docs/ce-checkpoint.md`.
- **Checkpoint template**: new `checkpoint.md` template for structured session state capture.
- **Checkpoint restoration in `/stx-ce:continue`**: Step 0 reads `docs/ce-checkpoint.md` if present, displays a restoration banner, integrates checkpoint items as HIGH-priority proposals, and archives the checkpoint after use.
- **Checkpoint display in `/stx-ce:status`**: dashboard now shows checkpoint info when `docs/ce-checkpoint.md` exists.

### Changed
- **CE cheatsheet**: updated to 12 commands (was 11) and 17 templates (was 16), added `/stx-ce:pause` section, updated `/stx-ce:continue` section with checkpoint restore step.

## [0.6.5] — 2026-04-04

### Fixed
- **Remove jinja2 from cli extras**: `jinja2` removed from `[cli]` optional dependencies — no longer needed after template refactoring.
- **Dockerfile template `--no-sources`**: added `--no-sources` flag to `uv sync` in generated Dockerfiles, reducing image size.
- **Silent except:pass replaced with logger.debug**: 31 bare `except: pass` blocks across 15 files now log exceptions via `logger.debug`, improving debuggability.
- **CLI test assertions**: updated test expectations to reflect `cli` extra always injected in `pyproject.toml`.
- **README stx-migration → stx-import**: replaced stale `stx-migration` namespace references with `stx-import`.

## [0.6.4] — 2026-04-01

### Fixed
- **AI managed images in Docker**: `_detect_project_root()` now prefers CWD (with `book.py`) over `__main__.__file__`, fixing 27 missing images in static HTML export when running via `uv run stx` in containers.

## [0.6.3] — 2026-04-01

### Added
- **PDF bookmarks from TOC**: `export_pdf()` now generates native PDF bookmarks (outlines) from the table of contents. Invisible headings are injected at TOC anchor positions; Chromium builds the bookmark tree with `outline=True` + `tagged=True`.
- **Dark theme in static HTML export**: `stx export html` reads `.streamlit/config.toml` before entering headless context and preserves dark theme colors. New CLI options: `--theme auto|dark|light`, `--theme-bg`, `--theme-text`.
- **Post-deploy smoke test**: `stx deploy hetzner` and `stx deploy update` verify `/html/` returns Nginx and `/` returns 200.
- **`cli` extra included by default**: all presets and project templates ship with `streamtex[cli]`.
- **Deploy files in project scaffold**: `stx project new` generates `Dockerfile`, `nginx.conf`, and `entrypoint.sh`.
- **Concurrent deploy limit**: `MAX_CONCURRENT_DEPLOYS=4` and `rebuild_batch()` for server-wide throttling.
- **Nginx 302 redirect** for `/html/` instead of meta refresh.

### Fixed
- **Dual-mode deployment end-to-end**: Traefik labels updated alongside `ports_exposes` when changing serve mode.
- **`stx export html` in Docker**: `rich` and `jinja2` installed via `[cli]` extra.
- **`set_env_var`**: handles existing vars (409 → PATCH fallback), omits `is_build_time` when False.

### Changed
- **Default serve mode is `dual`**: `stx deploy hetzner --serve-mode` defaults to `dual`.

## [0.6.2] — 2026-04-01

Intermediate release published to PyPI between 0.6.1 and 0.6.3. Introduced the
dual-mode deployment scaffold (Nginx static + Streamlit interactive) and PDF
TOC bookmarks. The polished/end-to-end versions of these features ship in
0.6.3, which supersedes 0.6.2 for new installs.

### Added
- **Dual-mode deployment templates**: Nginx + Streamlit Dockerfile/nginx.conf/entrypoint scaffold (`generate_dockerfile`, `generate_nginx_conf`, `generate_entrypoint`).
- **PDF bookmarks (initial)**: `export_pdf()` outline generation from TOC anchors.

## [0.6.1] — 2026-04-01

### Added
- **Dual-mode Dockerfile generator**: `generate_dockerfile()` now produces a container running both Nginx (static HTML on `/html/`) and Streamlit (interactive on `/`), controlled by `STX_SERVE_MODE` env var.
- **Nginx config generator**: `generate_nginx_conf()` for static file serving alongside Streamlit.
- **Entrypoint script generator**: `generate_entrypoint()` manages dual-mode startup with health checks.
- **Coherence audit expansion**: 45 checks (was 28) — added 13 AI-quality checks (ghost API, dead code, explanation drift, cross-block contradictions, test quality, secret leaks, etc.) and 4 CLI checks (help↔code, stx-guide↔CLI, deploy↔Docker, optional deps↔imports).

### Changed
- **Deploy CLI**: `stx deploy` templates updated for dual-mode serving with Nginx + Streamlit.

## [0.6.0] — 2026-04-01

### Added
- **Enriched HTML export from sidebar**: "Download as HTML" now offers a checkbox "Enriched navigation" (TOC sidebar, marker bar, search) and a customizable document title — equivalent to CLI `--no-nav` and `--title`.
- **Collapsible sidebar in HTML export**: hamburger button inside the sidebar hides/shows it with smooth transition. Preference persisted in localStorage.
- **"Powered with StreamTeX"**: sidebar header shows the real StreamTeX logo (logo-stx-tiny.png) linked to streamtex.org.
- **Serve modes** (`--serve-mode`): `dual` (Nginx + Streamlit), `static-only`, `streamlit-only` on `stx deploy hetzner` and `stx deploy update`.
- **`stx export html`** CLI command with `--output`, `--asset-mode`, `--title`, `--no-nav` options.
- **Horizontal scaling**: `stx deploy scale TARGET --replicas N` for load-balanced containers.

### Fixed
- **PDF export no longer includes sidebar TOC**: enrichment applied to HTML copy only, raw HTML preserved for PDF.
- **Keyboard navigation in HTML export**: Arrow keys (all 4) + PageUp/PageDown navigate between markers (previously required Ctrl+Arrow).

## [0.5.22] — 2026-03-31

### Fixed
- **Display zoom/size not applied in deployed mode**: `_load_display_from_metadata()` was gated behind `editable and name` — deployed apps never loaded zoom, width, or height from metadata JSON. Changed to `name` only, consistent with the managed image lookup fix in v0.5.21.

## [0.5.21] — 2026-03-31

### Fixed
- **Managed images not shown in deployed (non-editable) mode**: `get_current(name)` lookup was gated behind `editable and name` — deployed apps with `editable=False` never resolved managed images from `static/images/managed/`. Changed condition to `name` only, so managed images are found regardless of editable flag.

## [0.5.20] — 2026-03-31

### Fixed
- **AI auto-generate not triggering**: `get_image_src("")` returned a non-empty fallback path (`app/static/images/`) instead of empty string, preventing the AI generation fallback from activating. Added early return for empty URI.
- **Silent AI generation failures**: replaced `except Exception: pass` with `logger.warning(...)` in the auto-generate fallback so API errors are visible in the console.

### Changed
- **WebP-first lookup**: `get_current()` and `rollback()` in `history.py` now check `.webp` before `.png` for faster resolution when images are in WebP format.

## [0.5.19] — 2026-03-31

### Fixed
- **HTML/PDF export vertical stacking**: each `st_html()` fragment is now wrapped in a block-level `<div class="stx-el">` to reproduce Streamlit's element container behavior. `st_block()` export prepends `display:flex;flex-direction:column;gap:0.1rem` (mirrors Streamlit's `stVerticalBlock`).
- **Export alignment**: `.stx-block > * { align-self: stretch }` CSS rule ensures grid/list/block wrappers take full width (prevents `align-items:center` from shrinking children). `ol, ul { text-align: left }` prevents `text-align:center` inheritance through the flat DOM.
- **Generate button sidebar pollution**: export rebuild now uses a pre-created `st.empty()` placeholder in the main area, preventing blocks from rendering inside the sidebar on first "Generate" click.

### Added
- **AI auto-generate in `st_image()`**: `st_image(prompt=..., editable=True)` now handles AI generation natively — checks cache, auto-generates if `AIImageConfig.auto_generate=True`, and saves to managed history when `name=` is given.
- **WebP default for AI images**: new `AIImageConfig.save_format` (default `"webp"`) and `save_quality` (default `90`) fields. Generated images are transcoded via Pillow before saving, yielding ~10× smaller files. Graceful fallback to PNG if Pillow is not installed.
- **Pillow optional dependency**: added to all `ai` extras (`ai`, `ai-openai`, `ai-google`, `ai-fal`).

### Deprecated
- **`st_ai_image()`**: now emits `DeprecationWarning` at runtime. Use `st_image(prompt=..., editable=True, name=...)` instead.
- **`st_ai_image_widget()`**: now emits `DeprecationWarning`. Use `st_image(editable=True)` with the editor panel's AI tab instead.

## [0.5.18] — 2026-03-30

### Fixed
- **Deploy timestamps in local timezone**: `stx deploy status coolify` now displays last deploy timestamps converted to local timezone instead of raw UTC.
- **`stx deploy setup` Coolify token prompt**: setup now interactively asks for the Coolify API token and preserves existing values in `.stx-deploy.env` instead of silently skipping.

### Added
- **Last deploy timestamp**: `stx deploy status coolify` shows the last deployment timestamp for each service.

### Changed
- **PR #7 (Fre-Ar)**: `stx dev` CLI commands now use `uv` directly instead of `uv run`.

## [0.5.17] — 2026-03-30

### Fixed
- **Marker navigation jump-to-start**: fixed multiple falsy-zero bugs where `_stxMarkerStartIdx = 0` was treated as unset, causing navigation to reset to marker 0 (page "Who?") on Streamlit reruns. All null checks now use `== null` instead of `!value` or `|| 0`.
- **Navigation during init window**: added `_initialized` guard to `navigateTo()` and `keyHandler()` — keyboard/button navigation is blocked during the 500ms marker init, preventing jumps to wrong pages when `currentIdx` is still 0.
- **Scroll tracker race condition**: scroll handler now checks `_initialized` flag before updating `currentIdx`, preventing `doScrollReset()` from corrupting marker state during page transitions.
- **AI image regeneration display**: renamed `_mtime` parameter to `mtime` in `_get_base64_encoded_image()` — Streamlit's `@st.cache_data` excludes underscore-prefixed params from the cache key, causing regenerated images to display stale base64 data.

### Added
- **Navigation bar toggle**: added a "Navigation bar" toggle at the top of the Settings sidebar expander to show/hide the floating marker navigation widget at runtime. Keyboard navigation continues to work when the bar is hidden.
- **Nav bar position preservation**: `clampNav()` now skips position persistence when the nav widget is hidden (`display:none`), preventing localStorage from being overwritten with `{x:0, y:0}`.

## [0.5.16] — 2026-03-29

### Fixed
- **`stx update` CLI version check**: `_get_source_version` now reads from `pyproject.toml` instead of parsing `__init__.py`, which returned the literal string `_pkg_version("streamtex")` instead of the actual version — causing a reinstall attempt on every `stx update`.
- **`stx update` Python interpreter mismatch**: `_upgrade_cli_tool` now detects the Python interpreter used by the existing `uv tool` environment and passes `--python` to avoid falling back to the system interpreter (which may not satisfy `requires-python >= 3.11`).
- **Language consistency**: replaced French "la librairie" with English "the library" in CLAUDE.md terminology section across all profile templates.

## [0.5.15] — 2026-03-29

### Added
- **`stx dev` CLI commands**: `register`, `unregister`, `link`, `unlink`, `status` — manage development links between projects and local source repos (streamtex, streamtex-claude, streamtex-docs). Global registration persists in `~/.config/streamtex/dev.json`.
- **`ModelCapabilities` system**: each AI provider declares supported sizes, qualities, and defaults per model. `get_model_capabilities(provider, model)` returns a `ModelCapabilities` dataclass. The image editor uses this to populate size/quality dropdowns dynamically.
- **`Wrap.hyphens` style**: `s.text.wrap.hyphens` enables automatic CSS hyphenation (`hyphens: auto; overflow-wrap: break-word`) for large text in narrow containers.
- **Image Display tab persistence**: `display_zoom`, `display_width`, `display_height`, `display_keep_ratio` fields added to `ImageMetadata`. Display settings from the editor's Display tab are now applied to image rendering automatically.

### Fixed
- **Marker cross-page navigation**: the marker init now scrolls to the target marker after page transitions instead of leaving the viewport at the top while `currentIdx` points elsewhere. Fixes the issue where LEFT/RIGHT arrows skipped sections after cross-page navigation.

## [0.5.14] — 2026-03-26

### Fixed
- **`__version__` desync**: replaced hardcoded `__version__` string in `__init__.py` with dynamic `importlib.metadata.version("streamtex")` — version is now always read from `pyproject.toml`, eliminating the single/double source of truth problem that caused v0.5.13 to display "lib 0.5.12" at runtime.

## [0.5.13] — 2026-03-26

### Fixed
- **`stx` CLI shadowed in project venvs**: when streamtex is installed as a project dependency without `[cli]` extras, `.venv/bin/stx` now transparently delegates to the global `stx` tool install (`~/.local/bin/stx`) instead of showing a misleading "missing dependencies" error. Users can now run `stx status`, `stx run`, etc. with their project venv activated.

### Added
- **Auto-port resolution in `stx run`**: when no port is specified and no config exists, `stx run` now finds the first available port starting from 8501 instead of always using 8501. Prevents "port already in use" errors when running multiple projects.
- **`_find_global_stx()` helper**: locates the global stx executable by walking PATH (skipping venv entries) with fallback to `~/.local/bin/stx`.
- **`_is_port_free()` / `_find_free_port()` helpers**: socket-based port availability check for `stx run`.

## [0.5.12] — 2026-03-26

### Added
- **Hetzner/Coolify deployment CLI**: 7 new `stx deploy` commands — `setup`, `provision`, `secure`, `install-coolify`, `configure-domain`, `hetzner`, `update` — covering the full deployment lifecycle from zero.
- **`coolify.py` API client module**: `CoolifyClient` with `rebuild()`, `restart()`, `create_app()`, `delete_app()`, `wait_healthy()`, `set_env_var()`, `set_fqdn()`, `verify_token()`.
- **`DeployState` typed schema**: dataclasses for `.stx-deploy.json` (ServerInfo, DomainInfo, CoolifyInfo, AppEntry) with `to_dict()`/`from_dict()` serialization.
- **Shared constants**: `DEFAULT_SSH_KEY_PATH`, `DEFAULT_SERVER_TYPE`, `STREAMLIT_PORT`, etc. — single source of truth for CLI and Claude commands.
- **`stx deploy status coolify`**: new platform option to check Coolify service health.

### Changed
- **`stx deploy update`**: uses `/start` (full rebuild) by default, `--quick` for `/restart` (same image). Previously used `/restart` incorrectly.
- **Deploy commands refactored**: extracted `_assert_preflight()`, `_ensure_dockerfile()`, `_resolve_server_ip()` helpers to eliminate 60+ lines of duplication.
- **`render_service_url()`**: accepts configurable domain instead of hardcoding `streamtex.org`.
- **CLI commands write `phases_completed`**: `provision`, `secure`, `install-coolify`, `configure-domain` now write ISO timestamps to `.stx-deploy.json` for interop with Claude commands.

## [0.5.11] — 2026-03-25

### Added
- **Section Spacing system**: new `Spacing` and `SpacingConfig` dataclasses for configurable margins around blocks and sections.
- **5-level override hierarchy**: Built-in → Book (`set_spacing`) → Profile (`PresentationProfile.spacing`) → Block (`set_block_spacing`) → Call-site (`st_slide_break(spacing=)`).
- **Vertical spacing**: `block.top/bottom` replaces the hardcoded 70px inter-block gap. `section.top/bottom` controls gaps between `st_slide_break` sections.
- **Horizontal spacing**: `left/right` margins on sections affect both StreamTeX content (`_render()` wrapping) and Streamlit containers (`st_block`/`st_span` CSS `:has()` injection).
- **Double-spacing prevention**: `block.top` and `section.top` never stack at the start of a block.
- **`spacing` parameter on `st_write()`**: per-title spacing override when `auto_marker_on_toc` is active.
- **Block-level horizontal CSS injection**: `_inject_block_horizontal_css()` for `width`/`left`/`right` at block level.
- **74 new tests** in `test_spacing.py`: dataclasses, DI, resolution, double-spacing, container integration, render wrapping.
- **Manual blocks**: `bck_spacing` (intro) and `bck_spacing_profiles` (advanced).
- **Updated cheatsheet** with Section Spacing reference.
- **Updated project template** (`stx project new`) with `set_spacing()` example.

### Changed
- **`st_slide_break()` signature**: new `spacing: Spacing | None` parameter.
- **`st_book()` block loop**: injects `block.top`/`block.bottom` from resolved `SpacingConfig` instead of hardcoded `st_space("v", "70px")`.

## [0.5.10] — 2026-03-23

### Added
- **PDF presentation formats**: 16:9, 16:10, 4:3 and custom free-form ratios (e.g. "21:9", "2.35:1") in the PDF export page size selector.
- **`content_width` parameter on `PdfConfig`**: controls content width as a percentage (10-100%) of the PDF page, same logic as `PageLayout(width=...)` for on-screen display. Background fills full page, content is centered.
- **Auto-viewport in PDF export**: viewport width is automatically computed from page format, margins, and scale so content fills the PDF page width exactly. No more narrow content on landscape pages.
- **Page format dimension lookup**: `_page_dimensions_mm()` supports all standard paper formats and arbitrary W:H ratios.
- **22 new tests**: page dimensions, viewport calculation, content width CSS injection, format ratios.

### Changed
- **PDF Scale and Content width inputs**: replaced slider with `st.number_input` — integer percentage, +/- buttons step by 10, free keyboard entry for precise values.
- **PDF sidebar**: "Custom ratio" option with always-visible text input field (disabled when a preset format is selected).

### Fixed
- **Export slide breaks created phantom markers**: `st_slide_break()` called between blocks during export cache build now uses `marker=False`, preventing hidden markers from polluting the navigation registry.
- **Stale cache after library upgrade**: version was already in the cache hash but the v0.5.9 cache persisted because version wasn't bumped with the fix. Cache is now properly invalidated.
- **Content width CSS targeted wrong classes**: exported HTML uses `.streamtex-page`, not Streamlit's `.stMain` classes. CSS injection now targets the correct class.

## [0.5.9] — 2026-03-23

### Fixed
- **Marker counter desynchronized in paginated mode**: slide break markers inserted during export cache build were missing `page_idx` tags, causing pre-seed/post-seed to lose them. This desynchronized the floating bar counter and popup navigation.

## [0.5.8] — 2026-03-23

### Added
- **CE docs scaffold in `stx project new`**: New projects now include `docs/` directory structure for Compound Engineering artifacts (collect/, assess/, plans/, reviews/, solutions/ with 9 category subdirectories + governance/).

### Fixed
- **Version alignment**: `__init__.py` version now matches `pyproject.toml`.

## [0.5.7] — 2026-03-22

### Changed
- **CLAUDE.md updated**: Enhanced with stx-ce Compound Document Engineering workflow section (8 commands, 7-phase cycle).

## [0.5.6] — 2026-03-22

### Added
- **Bibliography entry styles**: `BibStyle.entry_style` and `BibStyle.number_style` for fine-grained control over bibliography rendering (font size, color, spacing).
- **PDF export dark theme support**: `PdfConfig` now detects `theme.base = "dark"` and adjusts export backgrounds. Fallback to `get_option("theme.base")` when config.toml detection fails.
- **pt scale system**: `PdfConfig.pt_scale` parameter for consistent font scaling in PDF output (default 1.0).

### Fixed
- **Bibliography `only_cited=True` empty in paginated mode**: cited keys were not collected across pages because each page had its own render context. Fix: cache cited keys in `st.session_state` across page renders.
- **Dark theme PDF export**: `theme.base = "dark"` was not detected by `get_option()` in some Streamlit versions. Added fallback to parse `.streamlit/config.toml` directly.
- **PDF widget persistence**: `PdfConfig` was disconnected from the export panel widgets. Widget key fingerprinting now ensures config stays in sync.

## [0.5.5] — 2026-03-22

### Fixed
- **`stx claude update` does not re-render CLAUDE.md from template**: `CLAUDE.md.j2` was copied as-is but never rendered to `CLAUDE.md`. Now both `stx claude install` and `stx claude update` render the template with `{{ project_name }}`, `{{ profile }}`, and `{% if %}` conditionals.
- **`stx claude update` skip message unclear**: improved the message when locally modified files are skipped, with explicit instructions to use `--force` and note about automatic backup.
- **`.claude/` files lose read-only protection after git operations**: git resets chmod 444 to 644 on checkout/pull. `.claude/` managed files are now excluded from git tracking via `.gitignore`. Migration is automatic: `stx update` adds the gitignore rules, untracks files, and auto-commits when safe.

### Changed
- **`generate_gitignore()`** now includes `.claude/*` exclusion rules (with `!.claude/custom/` and `!.claude/.stx-profile` exceptions) for new projects.

## [0.5.4] — 2026-03-21

- **Chrome banner shown on iOS Chrome**: banner incorrectly appeared because iOS Chrome uses `CriOS` (not `Chrome`) in its user-agent string. Now detects `CriOS` and skips the banner entirely on iOS since all iOS browsers use WebKit (no Chrome advantage).
- **Marker popup list not scrollable on touch devices**: touching inside the popup block list started a drag instead of scrolling. Fixed by excluding the popup from drag targets (`isDragTarget`) and toggling `touch-action` on the nav element when the popup opens/closes.

### Added
- **`view_modes` parameter on `st_book()`**: restrict available view modes in the sidebar. Pass `view_modes=[ViewMode.PAGINATED]` to lock paginated-only (hides the View radio), or `[ViewMode.PAGINATED, ViewMode.CONTINUOUS]` to allow both (default). Useful for deployed documents where continuous mode should be disabled.
- **Safety protections for `stx update` and `stx claude update`**:
  - `stx update`: skips `git pull` on repos with uncommitted changes (warns with file list). Now also detects staged changes.
  - `stx claude update`: skips all locally modified `.claude/` files (not just `CLAUDE.md`) unless `--force` is used.
  - `stx claude update --force`: creates a timestamped backup in `.claude/.backup/<timestamp>/` before overwriting modified files.
- **Loading overlay**: full-screen semi-transparent mauve overlay with progress percentage during app loading. Shows "Initializing…" with pulse animation during setup, then real-time `module X / Y` progress during block rendering. Works in both continuous and paginated modes (during cache build). New `loading` parameter on `st_book()` (default `True`). Automatically disabled in warmup mode.
- **Loading overlay UX improvements**: smoother progress bar (1.5s CSS transition), current module name displayed below counter (e.g. `bck_intro`), bouncing-dots heartbeat animation to show activity even when a heavy module stalls the progress bar.

## [0.5.3] — 2026-03-20

### Added
- **Mobile-friendly floating bar**: `max-width` constraint + `flex-wrap` for 2-line layout on mobile (<600px). Line 1: controls (profile, nav, list). Line 2: label, collapse, brand, grip.
- **Touch drag support**: `touchstart`/`touchmove`/`touchend` handlers alongside mouse handlers for mobile/tablet drag. Shared `startDrag()`/`moveDrag()`/`endDrag()` functions.
- **Drag grip handle**: braille dots (`⠿`) visible only in collapsed state, positioned at end of bar for touch-friendly repositioning.
- **`draggable` and `collapsible` default to `True`** in `MarkerConfig` — all users get drag and collapse without explicit config.

### Fixed
- **Hidden profile buttons visible in sidebar**: replaced one-shot hiding script with `MutationObserver` on sidebar. Buttons now hidden via inline `style.cssText` (no CSS class dependency). Eliminates race condition where `components.html` script ran before React rendered buttons.
- **Profile asterisk on first load**: `is_profile_modified()` now ignores missing `session_state` keys (returns `False` instead of `True` when widgets haven't rendered yet).
- **Profile reset button layout**: moved `↻` button inline with selectbox using `vertical_alignment="bottom"`, full-width selectbox with `label_visibility="collapsed"`.

### Changed
- **Floating bar drag refactored**: extracted `isDragTarget()`, `startDrag()`, `moveDrag()`, `endDrag()` shared between mouse and touch handlers.

### Removed
- **"Save configuration" expander** from sidebar (ProfileConfig remains in library API).
- **CSS class `.stx-hidden-btns`** — replaced by inline styles via MutationObserver (more reliable).

## [0.5.2] — 2026-03-20

### Added
- **README**: prerequisites section, pip alternative install instructions, uv install guidance.
- **CLI**: improved error messages when uv is not installed (shows install commands for all platforms).

## [0.5.1] — 2026-03-20

### Fixed
- **Slide break space default**: Changed from 60vh to 5vh everywhere — `SlideBreakDisplayConfig.space`, `presentation_preset()` Presenter profile, `_effective_config()` fallback, and `_from_dict()` deserialization default.

## [0.5.0] — 2026-03-19

### Added
- **Presentation profiles** (`PresentationProfile`): named display configurations switchable at runtime via sidebar or floating navigation bar. Each profile bundles mode, layout (width/zoom), wrap, and slide break settings.
- **`PageLayout`**: dataclass for page dimensions (width %, zoom %). No range limits — accepts any numeric value.
- **`ViewMode`** enum: `PAGINATED` / `CONTINUOUS` — document view mode.
- **`SlideBreakDisplayConfig`**: dataclass for slide break settings (enabled, mode, space) within a profile.
- **`ProfileConfig`**: JSON-serializable wrapper for a named list of profiles. Supports `to_json()`, `from_json()`, `save()`, `load()` for configuration export/import.
- **Factory presets**: `PresentationProfile.responsive_preset()` (Desktop/Tablet/Mobile), `.presentation_preset()` (Presenter/Audience/Handout), `.desktop_mobile_preset()` (Desktop/Mobile pair). All default to `PAGINATED` mode.
- **Sidebar profile selector**: phone icon (`📱`) + selectbox with `*` indicator for modified profiles + `↻` reset button.
- **Floating bar profile menu**: phone icon SVG button (left side of navigation bar) opens a popup with all profiles. Active profile highlighted, modified profiles show `*`.
- **Save configuration UI**: "Save configuration" expander in sidebar with download button for JSON export (appears when user-defined profiles are provided).
- **`presentation_profiles` parameter** on `st_book()`: accepts a list of `PresentationProfile` instances.
- **40+ tests** in `test_presentation_profile.py` covering data classes, factory presets, apply/modified detection, JSON round-trip serialization.

### Fixed
- **Paginated export panel kills marker navigation bar** — the export "Download as..." panel was rendered in the sidebar AFTER the marker iframe injection, causing Streamlit to rebuild the sidebar DOM and destroy the marker `components.html` iframe. Fixed by moving the export panel BEFORE `inject_marker_navigation()`.
- **On-demand full-book HTML rebuild** — replaced the synchronous `_build_page_cache()` rebuild (which created temporary iframes that interfered with navigation) with an on-demand callback triggered when the user clicks "Generate" in the export panel.

### Changed
- **All 6 manuals** now include `presentation_profiles=PresentationProfile.desktop_mobile_preset()` for Desktop + Mobile display switching.
- **Templates** (project, presentation) now include display profiles by default.

## [0.4.23] — 2026-03-18

### Added
- **External asset export** (`AssetMode.EXTERNAL`): HTML exports now extract media assets (images, audio, video) from base64 data URIs into a separate `data/` folder with relative paths. Download is a ZIP archive containing `document.html` + `data/{images,audio,video}/`. Deduplication by SHA-256 content hash.
- **`AssetMode` enum**: New public enum (`EMBEDDED`, `EXTERNAL`) controlling how media assets are stored in HTML exports.
- **`AssetCollector` class**: Collects, deduplicates, and packages media assets during export. Supports `rewrite_html()`, `to_zip()`, and `write_to_disk()` methods.
- **`ExportConfig.asset_mode`**: New field defaulting to `AssetMode.EXTERNAL`. Set to `AssetMode.EMBEDDED` for legacy single-file base64 behavior.
- **25 new tests** in `test_asset_collector.py` covering asset registration, deduplication, HTML rewriting, ZIP generation, and disk writing.
- **`PresentationConfig.counter_mode`**: New field (`"bloc"` or `"slide"`) controlling the footer counter display. `"bloc"` (default) shows "Bloc N / M" counting sections. `"slide"` shows "Slide N / M" synced with the floating marker navigation bar via JavaScript.

### Changed
- **HTML download button**: When asset mode is `EXTERNAL`, the download button label changes to "Download HTML (ZIP)" and serves a `.zip` file instead of a plain `.html` file.
- **Auto-export** (`ExportMode.ALWAYS`): When asset mode is `EXTERNAL`, auto-export writes a folder structure (`name/name.html` + `name/data/...`) instead of a single file.

## [0.4.22] — 2026-03-17

### Added
- **Browser tests**: New `test_browser.py` with 4 tests covering `st_chrome_banner()` — previously the only module with zero test coverage

### Fixed
- **Documentation examples**: Fixed incorrect kwargs in developer manual `show_code()` examples — `sidebar_depth` → `sidebar_max_level`, `auto_markers` → `auto_marker_on_toc`, `keyboard_nav` → `next_keys`/`prev_keys` (TOCConfig and MarkerConfig)
- **Enum reference**: Fixed `NumberingMode.INLINE` → `NumberingMode.BOTH` in advanced manual marker config block
- **Ghost API reference**: Removed `inject_slide_break_css()` from all documentation — this function never existed in the library; CSS variable injection is handled internally by `add_slide_break_options()` and `st_slide_break()`

## [0.4.21] — 2026-03-17

### Added
- **Auto-export to disk** (`exports=[ExportConfig(...)]`): New `exports` parameter on `st_book()` accepts a list of `ExportConfig` objects, each describing one output file (HTML or PDF) with format, filename, output directory, timestamp, and PDF settings. Three modes: `ExportMode.ALWAYS` (auto-export after every render), `ExportMode.MANUAL` (sidebar panel), `ExportMode.NEVER` (disabled). Multiple configs enable simultaneous export of different formats/settings (e.g. A4 portrait for print + landscape for projection + HTML archive).
- **`ExportMode` enum**: New public enum (`ALWAYS`, `MANUAL`, `NEVER`) controlling when export happens.
- **`build_export_filename()` helper**: Builds output paths with optional timestamp suffix (`-YYMMDD-HHMMSS`).
- **Timestamp support**: `ExportConfig(timestamp=True)` appends `-YYMMDD-HHMMSS` to the filename for versioned exports.

### Changed
- **`stx run` auto-detects Chrome**: When no `--browser` option is specified, `stx run` now automatically opens Chrome if available on the machine; falls back to the system default browser otherwise. The `--browser` flag still overrides this behavior.
- **README redesigned**: New "Why StreamTeX?" section with 10 reasons, user profiles, two-path table (zero-code / code-first), and embedded YouTube demo video. Tagline updated to "Think with AI. Present with StreamTeX."
- **`ExportConfig` extended**: New fields `format`, `mode`, `output_dir`, `filename`, `timestamp`, `pdf` for auto-export configuration. Fully backward-compatible — existing `enabled`/`page_title`/`page_width`/`page_padding`/`zoom` fields unchanged.

## [0.4.20] — 2026-03-17

### Fixed
- **Draggable marker navigation — viewport clamping**: the floating navigation bar can no longer be lost off-screen; a centralized `clampNav()` function clamps position to the visible viewport on restore, during drag (continuous, no snap), on `mouseup`, on window resize, and after collapse/expand toggle
- **HTML export lists**: ordered and unordered lists now render correctly in exported HTML — added `display: list-item`, `list-style-type`, and proper `padding-left` rules in `default.css` so `<ol>`/`<ul>`/`<li>` elements display with native browser list formatting instead of flowing inline

## [0.4.19] — 2026-03-16

### Fixed
- **PDF export on Render**: `_is_pdf_available()` now checks for the actual Chromium binary, not just the `playwright` import — prevents a non-functional PDF checkbox from appearing when the browser is missing
- **Full document PDF export in paginated mode**: Added "Full document" / "Current section" scope selector so users can export the entire book without switching to continuous view mode
- **Full export HTML always available**: When cache is restored from disk (Tier 2), a dedicated export pass now captures the full-book HTML automatically

### Changed
- **Export UI refactored**: "Download as..." panel reorganised with clear Content / PDF layout sections; format checkboxes (HTML/PDF) moved outside the form for dynamic show/hide of PDF options; radios replace truncated selectboxes for Scope and Section breaks
- **Section breaks terminology**: "Slide breaks: Paginated/Continuous" renamed to "Section breaks: Page break between sections / Continuous flow" — clearer and avoids confusion with the view mode
- **PDF margins**: `number_input` (integers, mm) replaces free-text input — prevents invalid CSS values
- **Dockerfile**: Added `playwright install --with-deps chromium` to install Chromium and system dependencies for PDF export on Render

## [0.4.18] — 2026-03-13

### Changed
- **`_install_global_commands` directory support**: `stx update` Step 4 now copies shared command directories (not just files) to `~/.claude/commands/`, enabling `/stx-issue:*` commands globally

## [0.4.17] — 2026-03-12

### Fixed
- **`stx run` uses project `.venv` via `uv run`**: `stx run` now delegates to `uv run streamlit run` instead of `sys.executable -m streamlit`, so project-specific extras (`streamtex[ai]`, `streamtex[pdf]`, etc.) are available at runtime (fixes #1)

### Changed
- **Command namespace `stx-` prefix convention**: All Claude command namespaces renamed to use `stx-` prefix — `/developer:` → `/stx-developer:`, `/project:` → `/stx-project:`, `/designer:` merged into `/stx-designer:`, `/migration:` → `/stx-migration:`, `/coherence:` → `/stx-coherence:`, `/presentation:` → `/stx-presentation:` (streamtex-claude#1)
- Updated all cross-references in AI_GUIDE.md, README.md, CONTRIBUTING.md, CLAUDE.md, and installed `.claude/` profile copies

## [0.4.16] — 2026-03-12

### Added
- **Test coverage**: 53 new tests — `test_bib_preview` (5), `test_link_config` (6), `test_link_preview` (13), `test_image_utils` (13), `test_image_editor` (10)
- **GitHub issue templates**: Bug report, feature request, question, and docs templates in `.github/ISSUE_TEMPLATE/`

## [0.4.15] — 2026-03-12

### Added
- **`stx run --force`**: Kill any process using the target port before starting — port resolved from `--port` arg, `.streamlit/config.toml`, or default (8501)

## [0.4.14] — 2026-03-12

### Added
- **`stx run` CLI command**: New shortcut to launch StreamTeX projects — `stx run` auto-detects `book.py`, supports `--port`, `--browser` (chrome/firefox/safari/edge), and `--headless` options

## [0.4.13] — 2026-03-12

### Fixed
- **Ordered lists with string `list_type`**: `ListType.__eq__` now accepts string comparison — `list_type="ol"` works correctly alongside `list_type=lt.ordered` (previously `"ol"` silently rendered as unordered)

## [0.4.12] — 2026-03-12

### Added
- **Draggable marker navigation**: `MarkerConfig(draggable=True)` lets users drag the floating navigation bar anywhere on screen (position persisted in localStorage)
- **Collapsible marker navigation**: `MarkerConfig(collapsible=True)` adds a ⋮ button to collapse/expand the navigation bar (state persisted in localStorage)

## [0.4.11] — 2026-03-12

### Fixed
- **Presentation footer in paginated mode**: `st_presentation_footer()` was not called in `_paginated_book()` — footer with slide counter and title now renders correctly in paginated mode
- **Grid cell text overflow**: added `overflow-wrap: break-word` to `st_grid` cell CSS so long text wraps instead of overflowing cell boundaries

## [0.4.10] — 2026-03-12

### Added
- **Coherence audit checks 18-19**: Manifest File Existence (validates all manifest.toml declarations against filesystem) and CLI Template Registry Sync (ensures AVAILABLE_TEMPLATES, click.Choice, template directories, and documentation are aligned)
- **Improved Check 4**: Source existence guard — verifies shared reference files exist before comparing copies
- **Improved Check 8**: Template and preset documentation validation against CLI code

### Fixed
- **Documentation profile manifest**: removed incorrect `stx-designer` command declarations (files never existed in this profile)
- **`presentation_cheatsheet_en.md`**: added missing source file to `shared/references/`
- **CLI `--template` sync**: `click.Choice` in `project_cmd.py` now matches `AVAILABLE_TEMPLATES` (was missing `slides`)
- **Documentation**: corrected CLI template lists across README, stx-guide, and install_cmd help text (was listing stx-designer templates instead of CLI templates)

## [0.4.9] — 2026-03-12

### Added
- **Presentation mode** (`presentation.py`): fullscreen 16/9 slide deck with footer and centering
  - `PresentationConfig` dataclass with aspect ratio, footer, centering, Streamlit UI hiding
  - `set_presentation_config()` / `get_presentation_config()` — DI pattern (matches AIImageConfig)
  - `st_presentation_footer()` — fixed footer bar with slide counter ("Slide N / M — Title")
  - `add_presentation_options()` — sidebar controls for presenter (footer toggle, fullscreen toggle)
  - CSS injection: aspect-ratio enforcement, vertical centering, Streamlit chrome hiding
  - Auto-integration with `st_book()`: footer rendered automatically when config is active
- **SlideBreakConfig.fullscreen** field: when True, forces `space="100vh"` regardless of configured value
  - Hidden mode with fullscreen still renders navigation markers for PageUp/PageDown
- **50+ new tests** in `test_presentation.py` covering config, DI, CSS injection, footer, sidebar
- **`--template slides`** option for `stx project new`: generates a minimal presentation project with 5 illustrative slides, projection-optimized styles, fullscreen 16/9 config, and dark theme

## [0.4.8] — 2026-03-11

### Added
- **Project migration system** (`stx project upgrade`): versioned structural migrations with AST-based compatibility checking
  - `--check` for compatibility verification only (no modifications)
  - `--dry-run` to preview changes before applying
  - `--skip-sync` / `--skip-claude` to skip post-upgrade steps
  - Migration v0.4.0: adds ruff lint config + pyright extraPaths + pre-commit
  - Migration v0.4.6: adds preset extras to dependencies + static/images/ + setup.py
  - `/stx-migrate` Claude skill for assisted code fixes when breaking changes are detected
- **40 new tests** for migration system, compatibility checker, and upgrade CLI
- **10 undocumented exports** now covered in manual blocks: `BlockImportError`, `BlockNotFoundError`, `toc_entries`, `st_chrome_banner`, `PdfMode`, `export_pdf`, `format_entry`, `set_bib_config`, `get_available_models`, `ImageMetadata`
- **New block** `bck_pdf_export.py` in advanced manual (PdfMode + export_pdf + PdfConfig)
- **Cheatsheet updated** with 8 missing exports (AI models, image history, st_chrome_banner)

### Fixed
- 8 incorrect `st_list()` examples in `bck_list_styles.py` (now use context manager pattern)
- `banner_config=` → `banner=` and removed invalid `link_preview=` in `bck_arch_book.py` show_code examples
- Removed invalid `editable=True` on `st_ai_image_widget()` in Claude profile artifacts
- Missing `static/pdf/sample_document.pdf` — added graceful fallback in `bck_static_assets.py`
- `stx-guide.md` synchronized across all 7 copies (was 3 different versions)
- Unused variables in `run-manuals.py` (`patterns`, `defaults`)

## [0.4.7] — 2026-03-11

### Changed
- **CLI refactoring**: `stx workspace` subcommands replaced by top-level commands
  - `stx workspace init . [--preset X]` → `stx install [--preset X]`
  - `stx workspace update` → `stx update`
  - `stx workspace upgrade X` → `stx install --preset X` (in existing workspace)
  - `stx workspace status` → `stx status`
- **New preset**: `power` added between `standard` and `developer` (repos: docs + claude, forces `--project`, extras: pdf, ai, inspector)
- **New options**: `stx install --project NAME --template TEMPLATE` for creating a project during install
  - Templates: project (default), presentation, collection, course
- **Extras per preset** (when `--project` is used): basic/user get pdf; standard gets pdf + ai; power/developer get pdf + ai + inspector
- **35 new tests** for install/update/status commands

### Removed
- `stx workspace` command group (no existing users — replaced by `stx install`/`stx update`/`stx status`)
- Deprecated subcommands: `stx workspace clone`, `stx workspace sync`, `stx workspace link`, `stx workspace hooks`

## [0.4.6] — 2026-03-10

### Added
- Preset extras mapping (`PRESET_EXTRAS`) for automatic dependency management per preset

## [0.4.5] — 2026-03-10

### Added
- AI image project root detection: images save relative to `book.py` instead of `os.getcwd()`
- Managed image versioning: `st_image(editable=True, name=)` checks for managed versions before rendering
- Rename collision guard: `rename_image()` raises `FileExistsError` instead of silently overwriting
- Coherence check 17: Claude component counter verification across profiles

### Changed
- Default `SlideBreakConfig.space` changed from `60vh` to `5vh`
- Default `rule_margin_top` and `rule_margin_bottom` set to `5em`
- `add_slide_break_options()` sidebar widget reads default space from project config instead of hardcoded 60

## [0.4.1] — 2026-03-09

### Fixed
- `stx claude install` no longer fails on read-only shared files

## [0.4.0] — 2026-03-09

### Added
- **AI image generation** (`streamtex.ai`): generate images with OpenAI (gpt-image-1), Google Imagen, and fal.ai (Stable Diffusion) directly in slides
- `st_ai_image(prompt)` — generate and display an AI image
- `st_ai_image_widget()` — interactive generation widget with provider/model selection
- `st_image(editable=True, name=, prompt=)` — unified image editing panel with AI generation
- `AIImageConfig` with DI pattern (`set_ai_image_config()` / `get_ai_image_config()`)
- Deterministic cache: `hash(prompt + provider + size + quality + seed)` avoids duplicate API calls
- Image history with versioned archive (`save_version`, `rollback`, `rename_image`)
- JSON sidecar metadata for full traceability (prompt, provider, model, timestamps)
- Optional extras: `streamtex[ai]`, `streamtex[ai-openai]`, `streamtex[ai-google]`, `streamtex[ai-fal]`

## [0.3.9] — 2026-03-08

### Changed
- `stx update` (formerly `stx workspace update`) now upgrades streamtex in all projects

## [0.3.8] — 2026-03-08

### Added
- `st_grid(breakpoint=)` — responsive breakpoint parameter using container queries
- Mobile navigation bar layout fix

## [0.3.7] — 2026-03-08

### Added
- Floating navigation bar with branding and logo support
- Trackpad inertia cooldown for paginated navigation
- Headless cache warmup mode for faster first-load

### Fixed
- LFS checkout in CI/publish workflow
- Logo packaging for PyPI distribution

## [0.3.6] — 2026-03-07

### Changed
- License changed from MIT to BUSL-1.1 (converts to Apache 2.0 on 2030-11-29)
- Added GitHub Sponsors badge and support section in README

## [0.3.3] — 2026-03-05

### Added
- `stx update` (formerly `stx workspace update`) — single command for all workspace operations: git pull, clone missing repos, uv sync, install pre-commit hooks, update Claude profiles, install global commands. Adds `--dry-run` and `--repair` flags
- `stx update --repair` — detects and fixes broken `.venv`, missing `__init__.py`, broken `[tool.uv.sources]` paths

### Changed
- `stx workspace clone/sync/link/hooks` — deprecated with warning, redirects to `stx update`
- `stx install --preset` output now says `stx update` instead of `stx workspace clone`
- User update workflow simplified from 5 commands to 2: `uv tool install "streamtex[cli]" -U` then `stx update`
- `stx deploy env-sync` — synchronize env vars from `render.yaml` to live Render services via the Render API (`--dry-run`, `--service` options, interactive redeploy prompt)
- `.github/workflows/render-deploy.yml` — GitHub Actions workflow for auto-deploying all Render services on push to `main` (bypasses Render's GitHub App, reads service names from `render.yaml`)
- `AI_GUIDE.md` — complete zero-code workflow guide for Claude/Cursor users (22 commands, 4 agents, 10 blueprints, 4 profiles, FAQ)
- `CONTRIBUTING.md` — contributor guidelines for code, content, and AI profile contributions
- `CODE_OF_CONDUCT.md` — Contributor Covenant v2.1 reference
- `.github/ISSUE_TEMPLATE/bug_report.md` — structured bug report template
- `.github/ISSUE_TEMPLATE/feature_request.md` — structured feature request template
- `.github/PULL_REQUEST_TEMPLATE.md` — pull request checklist template
- README badges: PyPI version, Python versions, License, CI status, Claude Code, Cursor

### Changed
- `README.md` — repositioned as "AI-powered content framework" with dual Getting Started (zero-code with Claude/Cursor + code-first with Python), AI-Powered Features section, Claude & Cursor Integration section
- `pyproject.toml` — updated description, keywords (`ai-assisted`, `claude`, `cursor`, `no-code`, `generative-ai`), classifiers (AI, Presentation), project URLs (AI Guide, Claude Profiles)
- `streamtex-claude/README.md` — enriched with end-user Quick Start, command overview tables, agent reference, cross-links to AI Guide

## [0.3.1] - 2026-03-03

### Fixed
- Fixed broken documentation URLs in README (intro, advanced, deploy manuals)
- Added missing Developer Guide link to README
- Fixed Cheatsheet and Coding Standards reference links (moved from `documentation/` to `.claude/references/`)
- Fixed examples section: repo name `streamtex-manuals` → `streamtex-docs`, corrected book.py path

## [0.3.0] - 2026-03-02

### Added
- First public release on PyPI
- BUSL-1.1 license (converts to Apache 2.0 on 2030-11-29)
- PyPI-oriented README with installation and quick start guide
- GitHub Actions workflow for automated publishing via Trusted Publishing
- CHANGELOG

### Changed
- Moved `streamlit-ace` from required to optional dependency (`pip install "streamtex[inspector]"`)
- Updated project metadata (authors, classifiers, keywords, URLs)

## [0.2.0] - 2026-02-20

### Added
- **Bibliography system** (`streamtex.bib`): BibTeX/RIS/CSL-JSON import, citations, formatted references
- **Collection system** (`streamtex.collection`): multi-project hubs with TOML configuration
- **Block helpers** (`streamtex.block_helpers`): hybrid helper system with 3 usage modes (functions, config injection, OOP inheritance)
- **Block registry** (`streamtex.blocks`): `ProjectBlockRegistry` for single-project lazy loading, `LazyBlockRegistry` for multi-source resolution
- **Google Sheets** (`streamtex.gsheet`): load spreadsheet data as DataFrames
- **Export system** (`streamtex.export`): self-contained HTML export with dual rendering pipeline
- **Export widgets** (`streamtex.export_widgets`): export-aware wrappers for Streamlit widgets
- **Diagram rendering**: Mermaid, PlantUML, TikZ with pan/zoom support
- **LaTeX rendering**: math formulas and full documents via LaTeX.js
- **Navigation markers** (`streamtex.marker`): slide-like PageUp/PageDown navigation
- **Banner system** (`streamtex.banner`): configurable paginated navigation (full/compact/hidden presets)
- **Zoom controls** (`streamtex.zoom`): CSS-based width and zoom adjustments
- **Block inspector** (`streamtex.inspector`): live code editor in sidebar
- **Link preview** (`streamtex.link_preview`): hover preview scaffold

### Core
- `st_write` with tuple support for inline mixed-style text
- `st_grid` for CSS Grid layouts with responsive columns
- `st_block` / `st_span` context managers
- `st_list` with ul/ol support and centered alignment
- `st_markdown` with file loading
- `st_image` with base64 encoding and MIME detection
- `st_code` with Pygments syntax highlighting
- `st_book` with paginated and continuous modes
- `st_toc` with auto-numbering and anchoring
- Style composition with `+` / `-` operators
