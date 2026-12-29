# Personal build: what this branch adds to upstream

`personal` (seanth/designcraft) is upstream `storytold/designcraft` `main` plus the items below,
which are not upstream yet. This file lives only on this branch. Update it whenever something is
added, or whenever upstream merges one of these items and it can be dropped from here.

Last updated: 2026-12-29. Based on upstream `main` at `a7202d5`.

`personal` is rebuilt from upstream `main` whenever upstream merges something it carried
(2026-10-13, 14, 15, 16, 28, 30, 31, 2026-11-08, 2026-11-14, 2026-11-20, 2026-11-27, 2026-12-02, 2026-12-25 and 2026-12-29; on 2026-12-03, 2026-12-06, 2026-12-10, 2026-12-12, 2026-12-14 and 2026-12-18 `main` was merged in instead). Each rebuild is joined to the previous `personal` history with a
merge that keeps the new content, so `git pull` still works and nothing needs a reset.

## How the branches fit together

| Branch | What it is |
|---|---|
| `main` | An exact mirror of upstream `main`. Update it only with GitHub's **Sync fork**, and never commit to it. |
| `personal` | This build: upstream `main` + the branches below (`frame-footnote-overrides` comes in through `frame-footnote-ui`). |
| `flexible-word-spacing` | Upstream `main` + Preferences › Composition › Word Spacing below Minimum. PR [#1190](https://github.com/storytold/designcraft/pull/1190), "Flexible word spacing for justified text" (review fixes 2026-11-06: only where it applies, Japanese composer left alone, squeezed lines within their measure and at discretionary hyphens; 2026-11-14: a new aiongg review is open, left alone for now). |
| `nested-footnotes` | Upstream `main` + footnotes in footnotes, numbered in reading order and printed under their note. PR [#2105](https://github.com/storytold/designcraft/pull/2105) (review fixes 2026-11-08: stories copied only when their ids repeat, notes past 5 levels written out on load, a stronger EPUB nesting test; 2026-11-14: main merged in, doc comments). Since #2101 landed (2026-12-09), the branch itself combines the two: one IDML label, and each footnote composed as a block with its nested notes, every part with its number or custom mark. |
| `endnote-typing` | Upstream `main` + text typed or pasted in an endnote's entry in the endnote frame goes into the endnote, and Insert Endnote puts the caret there; Accept/Reject All resolves tracked changes in endnotes. Builds on jayzed80's [#2716](https://github.com/storytold/designcraft/pull/2716) (merged 2026-12-08). Issue [#3525](https://github.com/storytold/designcraft/issues/3525); PR [#3845](https://github.com/storytold/designcraft/pull/3845) (review fixes 2026-12-08/10: edits placed by the caret, Track Changes marks kept, Accept/Reject All in every endnote). |
| `drop-fonts-on-window` | Upstream `main` + fonts dropped on the window (files, folders, zips) join the active document's fonts until quit. Replaces the older `drop-fonts`, which built on `web-document-fonts` (merged upstream as #2140): one commit on `main`, without the older branch's history. Offered upstream as [#4455](https://github.com/storytold/designcraft/pull/4455), related to [#1870](https://github.com/storytold/designcraft/issues/1870). |
| `frame-footnote-overrides` | Upstream `main` + RIESTERSupport's PR [#3219](https://github.com/storytold/designcraft/pull/3219) (open, part of [#3218](https://github.com/storytold/designcraft/issues/3218)), brought up to date with `main` (2026-12-12): each text frame can override the document's footnote layout (span footnotes across columns, minimum space before the first footnote, space between footnotes), read from and written to IDML. The Text Frame Options › Footnotes page is on `frame-footnote-ui`. |
| `frame-footnote-ui` | `frame-footnote-overrides` + a Footnotes page in Text Frame Options for a frame's own footnote options, and a `footnotes` parameter on `object.textFrameOptions`. Offered upstream as [#4118](https://github.com/storytold/designcraft/pull/4118), taking over #3219. |
| `endnote-go-to-reference` | `endnote-typing` + Type › Go to Endnote Reference, and Go to Footnote / Endnote Reference in the right-click menu for text in a note. Not yet offered upstream; it builds on #3845. |
| `idml-endnotes` | Upstream `main` + IDML import reads endnotes (#3941) and IDML export writes them as IDML endnotes (#2753), so endnotes round-trip through IDML. Offered upstream as [#4285](https://github.com/storytold/designcraft/pull/4285); claimed on #3941, asked jayzed80 on #2753 (13 December). |

Each branch is based on upstream `main` and merged into `personal` from there. On 2026-10-28 every branch took in upstream 0.14.0, whose clean-up split many large files into modules (`menus.rs`, `canvas.rs`, `ui-egui/src/lib.rs`, IDML import and export, PDF export, `cmd/file.rs`); each branch's change was carried into the new files. On 2026-12-02 the branches took in upstream `main` again for this rebuild: #3248 moved the dialogs onto the craft UI framework, so `custom-footnote-symbols` (Footnote Options › Custom…), `flexible-word-spacing` (Preferences › Composition), `web-document-fonts` (Find Font's Choose the Document's Folder…) and `drop-fonts` (Find Font's drop hint) had their dialog code carried into the new form files, each with a form test. On 2026-12-03 every branch took in upstream `main` (`120b46e`) again, and `personal` took in `main` and each branch. On 2026-12-06 `main` (`f64cd7e`) moved to zip 9 and kept a spread's items in an `ItemList`, which broke the build of five branches against it: `web-document-fonts`, `drop-fonts`, `custom-footnote-symbols`, `nested-footnotes` and `idml-alt-text` took in `main` and were adapted (zip entry names read through `zip_names`; Footnote Options' Apply moved to its own function to stay under clippy's complexity limit; `footnote.list` gives nested notes a page and bounds too, after #3009), and `personal` took in `main` and those branches. `flexible-word-spacing` conflicts with `main` in the line breaker; it was left alone, and the conflict is resolved here. On 2026-12-10 every open branch took in `main` (`e37b1eb`): `nested-footnotes` combined with the landed #2101 (custom marks), `flexible-word-spacing` with main's ragged-line overrun allowance in the line breaker (its flexible rating moved to `flex_rating` for clippy's complexity limit), and `personal` took in `main` and each branch. On 2026-12-12 `drop-fonts` and `personal` took in `main` (`7fa387a`): main's check against overwriting a changed file now records the version of a zipped package as it does of an IDML file, and `frame-footnote-overrides` composes footnotes with `nested-footnotes`' options. On 2026-12-14 `personal` took in `main` (`93bebee`) and the review fixes of #4141 (raised typing ends at a space or Return), #4124 (with #3845's: Find/Change edits in the endnote frame go where they were made, and an edit that can't be kept is refused), #4118, #4107 and #2105, and the bot's first two fixes on #2140; main's glow export sits beside `idml-endnotes`' `item_tag`, and Text Frame Options keeps both #4107's size fix and #4118's Footnotes page. On 2026-12-18 every open branch took in `main` (`73853d2`): `nested-footnotes` kept its tests beside main's, `flexible-word-spacing` combined its flexible rating with main's hanging of a line's last glyph in the line breaker, and #4285, #4455 and #4118 had ROADMAP conflicts only; #4118 then took in `main` (`9cda63d`) again for a new ROADMAP conflict. `personal` took in those branches, so `main` came with them; `drop-fonts-on-window` (#4455) replaced the older `drop-fonts` (its plural-aware status text and capped package check kept), and `web-document-fonts` (#2140), `footnote-options-fixed-size` (#4107), `text-frame-options-fixed-size` and `raised-after-note-reference` (#4141), all in `main` now, left the list. On 2026-12-25 every open branch took in `main` (`aa3b8c1`): `endnote-typing` (#3845) fitted its kept-edit counting around main's Find/Change undo changes; `endnote-go-to-reference` (#4124) took in that and keeps both its note-reference menu and main's Graphic menu; `frame-footnote-ui` (#4118) keeps its footnote reserve beside main's inline-object descent, and main's table code passes the frame index #3219 added; `flexible-word-spacing` (#1190) follows main's hyphenation ranks when it squeezes (a squeezed line doesn't reach a worse-ranked point), carries its Preferences row into main's reworked Preferences (shown only with a document open, reset by Reset Section), and lost its `allow(clippy::too_many_arguments)`. `personal` was then rebuilt from `main` and the branches (`frame-footnote-overrides`' two newer commits are only merges of an older `main`, and its content is in `frame-footnote-ui`): `Notes::new` takes `nested-footnotes`' options and `frame-footnote-ui`'s frames, `idml-endnotes`' endnote objects sit beside `endnote-typing`'s frame edits, and IDML import restores nested footnotes and then syncs the endnote frame. Together `nested-footnotes` and `idml-endnotes` put IDML export's `designmap` over clippy's complexity limit, so here its document labels are a function of their own (whichever of #2105 and #4285 lands second needs the same). On 2026-12-29 `personal` was rebuilt the same way on `main` at `a7202d5`, after review rounds on #3845 (rejects in the endnote frame, one Find/Change rule for generated endnote text, endnotes rebuilt once), #4124 (took those in), #1190 (an opt-in for IDML, strict for CJK text, a plain option label), #2105 (an image round-trip test; main's spread check on load sits after the note-id repair), #4118 (other selected frames keep their own footnote options; the first-line change recorded) and #4455 (main merged). The same inter-branch joins as on 2026-12-25 apply, and `designmap`'s document labels are again a function of their own. Later that day #4455 gained `add_font`, the export #1870 proposes for a host page, and `personal` took it in by a merge (main hadn't moved). Never open an
upstream PR from `personal` or `main`. Every branch above passes the checks on its own.

To bring in new upstream work: **Sync fork** on `main`, then merge `main` into `personal`.

Before posting a PR upstream, go through [`PR_CHECKLIST.txt`](PR_CHECKLIST.txt): what reviewers raised on our PRs so far, as a list to check against.

## What `personal` contains

### Our fixes (meant for upstream)

| Item | Branch / commits | Fixes | Upstream status |
|---|---|---|---|
| Justified lines may squeeze word spaces below the Minimum, as InDesign does | `flexible-word-spacing` | InDesign treats Minimum Word Spacing as a preference: it squeezes a line's spaces below it (to 25–30%) rather than set a much looser line. DesignCraft treated it as a limit, so lines broke differently (in the dictionary IDML, page 1's cat image moved to column 2 and every later page shifted). The rules were measured from InDesign's PDFs against their IDML (dictionary; Samhain story file with and without hyphenation): Single-line Composer fills to the Minimum and squeezes one more word when that falls short of Desired by less than 0.19× what the loose line exceeds it (97% of lines); Paragraph Composer costs each line ln(spacing ÷ Desired)², ×4 when squeezed (89% of paragraphs, 75% before). A document setting in Preferences › Composition: on for documents opened from IDML, off (as before) for new ones and old `.designcraft` files. The dictionary now matches 87.3% of InDesign's lines (72.5% before); page 1 now ends at *Antefa* as in InDesign. Hyphenated text still differs mostly by hyphenation points (DesignCraft and InDesign agree on ~60% of hyphenated words). | Open upstream as [#1190](https://github.com/storytold/designcraft/pull/1190) (2026-10-17). |
| Nested footnotes | `nested-footnotes` | GDT faked footnotes on footnotes with a superscript symbol and a forced line break in the parent note. Now Insert Footnote works inside footnote text (5 levels). One mark sequence in reading order: a note's nested notes take the marks right after it, before the next reference (\*, † in \*, ‡ in †, then § in the main text). Each nested note prints under the note it comes from, after the parent's last paragraph, with no first-line indent or space before. Deleting a note deletes its nested notes. EPUB nests the asides; IDML writes them flattened as GDT used to (mark, forced line break, text) and keeps them in a document label, so an unchanged file reads back with real nested notes. A file holding notes deeper than 5 levels opens with them written into the fifth-level note's text. Works with custom marks (#2101, now upstream): one IDML label holds both. | Open upstream as [#2105](https://github.com/storytold/designcraft/pull/2105). |
| Text typed in the endnote frame is kept, and Insert Endnote puts the caret there | `endnote-typing` | Insert Endnote left the caret in the body, and text typed or pasted in an endnote's entry was dropped when the frame's story was generated again after the edit. An edit within one endnote's text now goes into that endnote; edits to the number, separator or heading are dropped as before. | Open upstream as [#3845](https://github.com/storytold/designcraft/pull/3845), fixing [#3525](https://github.com/storytold/designcraft/issues/3525). |
| Footnote layout per text frame | `frame-footnote-overrides` | RIESTERSupport's #3219, updated to `main`: a text frame can span its footnotes across its columns, and set its own space before the first footnote and between footnotes, instead of the document's. Read from and written to IDML; set in DesignCraft through Text Frame Options › Footnotes (`frame-footnote-ui`). | RIESTERSupport's [#3219](https://github.com/storytold/designcraft/pull/3219) is open upstream; our copy only brings it up to date. Its commit says the defaults were measured in InDesign 2026, which the clean-room standard (§2.3) doesn't cover. |
| Footnotes per text frame, in the dialog | `frame-footnote-ui` | Text Frame Options › Footnotes: turn on a frame's own footnote options, then span its footnotes across its columns and set the space before the first footnote and between footnotes. Greyed out (showing the document's) until turned on; turned on, they start as the document's. | [#4118](https://github.com/storytold/designcraft/pull/4118), taking over #3219. |
| Go back to a note's reference | `endnote-go-to-reference` | Type › Go to Endnote Reference puts the caret back after the endnote's reference in the body text, as Go to Footnote Reference does for footnotes. Right-clicking in footnote or endnote text offers the matching one. Neither has a default key; one can be set in Edit › Keyboard Shortcuts…. | Not yet offered upstream; builds on #3845. |
| Endnotes through IDML | `idml-endnotes` | Opening an IDML with endnotes keeps them: the references, each endnote's text, the endnote frame and the endnote options. Saving or exporting IDML writes real endnotes InDesign reads as endnotes, instead of plain numbers and an ordinary text frame. An endnote whose text can't be matched is reported on import. | Offered upstream as [#4285](https://github.com/storytold/designcraft/pull/4285); format from the IDML schemas InDesign 2026 generates (published by metanorma/idml, BSD-2-Clause). |
| Drop fonts on the window | `drop-fonts-on-window` | A dropped `.ttf` was taken for a graphic to place, which failed. Now font files, folders of them and zips of them dropped on the window (desktop or web) join the active document's own fonts until DesignCraft quits, ahead of an installed font of the same name (the edited Palatino over the real one); a font dropped again takes over. Nothing is written beside the document. A dropped package folder opens its document; a zipped package opens from disk too. Find Font says fonts can be dropped and takes them while open. `font.add`. | Offered upstream as [#4455](https://github.com/storytold/designcraft/pull/4455). |

### Save documents as: how it behaves (merged upstream as #1105)

| Item | Branch / commits | What it does |
|---|---|---|
| Save documents as: DesignCraft or IDML | `save-format` (`7f209e2`; web `2477a82`; on #417 `09d2842`) | Preferences › File Handling › Saving › **Save documents as**. With **InDesign Markup (.idml)** chosen: Save suggests `Title.idml` for a new document (the save dialog filters on `.idml` and adds it to a name typed without it), and an opened `.idml` file is the document's file, so ⌘S writes IDML back to it instead of asking where to save. Save, Save As and Save a Copy write whatever format the file name says: a `.idml` name stays `.idml` (upstream would otherwise add `.designcraft`), any other name gets upstream's `.designcraft` rule. IDML saves embed the images. With **DesignCraft (.designcraft)** chosen (the default), everything is as upstream. Kept in `prefs.json` (`saveFormat`). |

With IDML chosen, an opened file is only treated as the document's file when it is **named**
`.idml` and didn't come through upstream's InDesign converter. A converted `.indd`/`.indt`, or an
IDML file recognised by its content but named otherwise, opens unsaved, so Save never overwrites
it.

**What IDML can't hold** is lost on every IDML save, without a warning, by design of this setting.
Known examples: placed Word/RTF/text files stay in the document but lose their link, and anything
newer than DesignCraft's IDML export. A layout that also lives in InDesign is unaffected; one that
uses DesignCraft-only features should be checked after reopening.

**In the web build**, Save is a download: `Title.idml` (an IDML package) with InDesign Markup
chosen, else `Title.designcraft`. A browser can't write back to the file it opened, so each Save
is a new download. The web app keeps the Preferences dialog's settings in the browser's local
storage, as the desktop app keeps `prefs.json`. You reported your builds working on 2026-10-15.

## Merged upstream (no longer needed here)

| Item | Upstream |
|---|---|
| Document Fonts on the web (ours, `web-document-fonts`) | [#2140](https://github.com/storytold/designcraft/pull/2140), 2026-12-16 |
| Document Footnote Options keeps one size (ours, `footnote-options-fixed-size`) | [#4107](https://github.com/storytold/designcraft/pull/4107), 2026-12-15 |
| Text Frame Options keeps one size (ours, `text-frame-options-fixed-size`) | Reached `main` on 2026-12-15 inside [#4224](https://github.com/storytold/designcraft/pull/4224)'s branch, which had taken it in |
| Commas between adjacent note references (ours, `raised-after-note-reference`) | [#4141](https://github.com/storytold/designcraft/pull/4141), 2026-12-15, with autocraft-bot's follow-up: raised typing ends at a space or return, and deleted text isn't counted |
| A note reference cut or copied on its own pastes back with its note (ours, `paste-note-reference`) | [#4125](https://github.com/storytold/designcraft/pull/4125), 2026-12-13 |
| Custom footnote marks (ours, `custom-footnote-symbols`) | [#2101](https://github.com/storytold/designcraft/pull/2101), 2026-12-09 |
| IDML keeps images' alt text (ours, `idml-alt-text`) | [#3812](https://github.com/storytold/designcraft/pull/3812), 2026-12-07; part of [#2974](https://github.com/storytold/designcraft/issues/2974). Builds on makesomethingshit's [#3462](https://github.com/storytold/designcraft/pull/3462), whose graphic-frame reader it replaced with one for every item |
| Hidden characters follow type on a path (ours, `hidden-characters-on-path`) | [#3793](https://github.com/storytold/designcraft/pull/3793), 2026-12-07; fixes [#3779](https://github.com/storytold/designcraft/issues/3779) |
| Text frames show their column guides and inset box (ours, `text-frame-column-guides`) | [#3356](https://github.com/storytold/designcraft/pull/3356), 2026-12-04; closes [#2398](https://github.com/storytold/designcraft/issues/2398). FredApps merged a newer `main` into the branch before landing it |
| Scripts shelf tests pass without craft-fonts (ours, `scripts-shelf-glyphs-without-craft-fonts`) | [#3479](https://github.com/storytold/designcraft/pull/3479), 2026-12-03; fixes [#3445](https://github.com/storytold/designcraft/issues/3445). Terra854's [#3454](https://github.com/storytold/designcraft/pull/3454), which skipped only the glyph check, was closed in its favour |
| View follows the caret (ours, `view-follows-caret`) | [#3451](https://github.com/storytold/designcraft/pull/3451), 2026-12-02; closes [#3405](https://github.com/storytold/designcraft/issues/3405). Review fixes before merge: only the caret's move scrolls (not Select All), and only the pane with the keyboard |
| Inline images selected and resized with the Selection tool (ours, `inline-object-select`) | [#1195](https://github.com/storytold/designcraft/pull/1195), 2026-12-01 |
| Type tool: a click on empty page or pasteboard deselects (ours, `type-tool-deselect`) | [#3358](https://github.com/storytold/designcraft/pull/3358), 2026-11-30; closes [#3357](https://github.com/storytold/designcraft/issues/3357) |
| Web: relink graphics from chosen files (ours, `web-relink`) | [#1244](https://github.com/storytold/designcraft/pull/1244), 2026-11-26; FredApps added a message for Relink… on a linked text file in the browser, and main's folder picker for Relink to Folder… on the desktop |
| Save documents as: DesignCraft or IDML (ours, `save-format`) | [#1105](https://github.com/storytold/designcraft/pull/1105), 2026-11-26; FredApps added a retry of a failed web preferences write at the next check, even when idle |
| Cross-references keep their edited text (ours, `xref-edited-text`) | [#1239](https://github.com/storytold/designcraft/pull/1239), 2026-10-31 |
| Parent pages: no stray ¶ marks while parents are edited (ours, `parent-page-display`) | [#1232](https://github.com/storytold/designcraft/pull/1232), 2026-10-31 |
| Parent pages: running-header placeholders (ours, `running-header-placeholder`) | [#2057](https://github.com/storytold/designcraft/pull/2057), 2026-10-31 |
| `.idml` dropped on the macOS app icon opens (ours, `idml-app-icon-drop`) | [#1183](https://github.com/storytold/designcraft/pull/1183); texjer's [#2053](https://github.com/storytold/designcraft/pull/2053) does the same for `.indd` and `.indt` |
| Inline pictures painted under their frame's text (ours, `inline-objects-under-text`) | [#1238](https://github.com/storytold/designcraft/pull/1238), 2026-10-30 |
| Running headers read a page in text order (ours, `running-header-order`) | [#1233](https://github.com/storytold/designcraft/pull/1233), 2026-10-30 |
| Drop caps scale with their point size (ours, `drop-cap-size`) | [#1184](https://github.com/storytold/designcraft/pull/1184), 2026-10-19 |
| Tool readouts use the document's units (ours, `tool-units`) | [#1196](https://github.com/storytold/designcraft/pull/1196), 2026-10-19 |
| Fonts installed while running: Type › Reload Fonts | MaridWSH's [#1163](https://github.com/storytold/designcraft/pull/1163), 2026-10-19. Our `font-rescan` (rescan when the window regains focus) is dropped from `personal`; a follow-up that runs upstream's reload on focus is still possible. |
| macOS: open documents from Finder and the Dock (our `macos-open-documents`) | aiongg's [#417](https://github.com/storytold/designcraft/pull/417) (`11532d9`), written independently the same day, merged 2026-10-16 with the integration branch. Our own PR for it, [#400](https://github.com/storytold/designcraft/pull/400), is still open and can be closed; the `macos-open-documents` branch can be deleted. Its Objective-C code lives in the `fmv-macos-events` crate, so the repo's no-`unsafe` rule is kept. Fixes #211. |
| macOS text clipboard follow-up: Paste without Formatting from the menu bar reads the system clipboard (our `paste-without-formatting`) | Upstream's own `app/clipboard.rs` does the same by 0.14.0; the branch can be deleted. |
| Copied objects paste on the spread in view | [#369](https://github.com/storytold/designcraft/pull/369), 2026-10-16 |
| Pages panel: double-clicking a parent shows that parent | [#635](https://github.com/storytold/designcraft/pull/635), 2026-10-16 |
| IDML text variables (running headers) | [#301](https://github.com/storytold/designcraft/pull/301), 2026-10-16 |
| Retry missing font fallbacks after a rescan | [#315](https://github.com/storytold/designcraft/pull/315), 2026-10-16 |
| Small frames (tombstones) set beside text wrap (ours) | [#589](https://github.com/storytold/designcraft/pull/589), 2026-10-15 |
| macOS text clipboard | [#349](https://github.com/storytold/designcraft/pull/349), 2026-10-15; `paste-without-formatting` (our ⇧⌘V follow-up) left out of `personal` on 2026-10-16 |
| A line is set when its baseline fits (what we took #106 for) | Upstream's own `d52ef6b6`, 2026-10-15 |
| Text editing, threading, 2–5 click selection; drop caps and first baselines | [#84](https://github.com/storytold/designcraft/pull/84) and [#83](https://github.com/storytold/designcraft/pull/83), 2026-10-13 (`0f4f382`) |
| Parent-page running headers by page index (ours) | [#523](https://github.com/storytold/designcraft/pull/523), 2026-10-12 (`a21e8db`) |

## Problems found but not fixed

- **"Page N" header text** (Def-e-nish IDML): needs the BarryGothicC font installed. Without it
  the fallback font's ascent puts the first baseline below the 11 pt frame.
- **Dictionary page layout differs from InDesign** (Def-e-nish, page 16): the left column starts
  halfway down and the footnotes sit differently. Not investigated.
- **The web build has only its built-in fonts** (Inter, Source Sans 3, Source Serif 4, JetBrains
  Mono): browsers don't let pages read installed fonts. Options discussed 2026-10-15 (load font
  files into the page; Chrome's Local Font Access); none built yet.
- **Copying objects between DesignCraft and other apps** isn't supported. Text copy and paste works.
- **The `designcraft-ui-egui` library tests run out of memory in one process** on a 7 GB machine (on upstream `main` too). The checks here run them in batches, and a batch that runs out one test per process.

- **Inline-picture lines are taller than InDesign's**: DesignCraft adds the part of an inline picture below the baseline (a negative Y offset) to the line's height; InDesign doesn't (its line is the picture's height above the baseline + 2.8 pt here). Def-e-nish page 7: 14 pt more space above the Flukemunschelfen picture.

## Not yet verified

- **On the Mac:**
  - `web-relink` (web build): open the dictionary IDML; the Links panel shows its pictures missing. Relink to Folder… → choose its Links folder → the pictures appear; one Undo removes them all. A dropped image is placed, not relinked.
  - With DesignCraft open, install a font in Font Book, switch back: the font is in the font menu,
    and text set in it (shown in a fallback while it was missing) now uses it.
  - A drop cap set larger than the body text is taller than one set at the body's size.
  - Save documents as IDML: open an `.idml`, edit, ⌘S, reopen (in DesignCraft and in InDesign):
    the edit is there. A new document's ⌘S suggests `Untitled-1.idml`.
  - Upstream's Finder/Dock opening (#417), which replaced ours: double-click an `.idml`, drop one
    on the Dock icon, Open With.
  - `flexible-word-spacing`: open the dictionary IDML; page 1 ends at *Antefa* with the cat in column 1. Preferences › Composition › Word Spacing below Minimum shows *InDesign-compatible*; choosing *Never (strict)* reflows it as before, and Undo puts it back.
  - `custom-footnote-symbols`: Type › Document Footnote Options › Style › Custom…: add marks (say ♩ ♪ ♫ ♬), give one a character style with a font that has the glyph, pick what follows the last mark; the preview and the footnotes follow. Restart every page starts the marks again. Save, reopen; export IDML and reopen it: the marks are kept.
  - Upstream's `.idml` (and `.indd`) icon drop, which came from our #1183: after installing the rebuilt app, launch it once, then drop a file on the app's icon in Finder.
- **The dialogs carried into the framework forms (2026-12-02)**, checked by form tests only so far: Document Footnote Options › Style › Custom… (rows, Add Mark, −, After the Last Mark, preview); Preferences › Composition › Word Spacing below Minimum; Find Font's drop hint and, in the web build, Choose the Document's Folder…. Open each and check it looks right.
- **After the 2026-11-14 merges of main**: Save as IDML on a document with linked images (main now saves images as links): the IDML has its images; the document still shows them. Relink… in the web build on a missing graphic: it shows, and the Links panel says embedded.
- **The web build after 0.14.0**: upstream rewrote the web shell (`WebShell::logic` and `raw_input_hook`); `save-format`'s preference storage and `web-relink`'s picker and drop code were carried into it but couldn't be compiled here. Build the web package and check Save documents as, Relink to Folder… and dropping the Links files.
- **The web build**: rebuild and repeat the 2026-10-15 browser check (Save documents as survives a
  reload; ⌘S downloads `.idml`), since upstream changed the download code underneath.
- **The web build compiles `drop-fonts-on-window`'s browser code** (fonts dropped as folders and zips): the wasm target can't be installed here; #4455's CI builds it. `web-relink`'s and `web-document-fonts`' browser code is in `main` now, where CI builds it.
- **The wasm check** (`xtask wasm`) for `flexible-word-spacing`: the wasm target can't be
  downloaded here. The change is plain arithmetic in the line breaker, so the web build should
  compile; building the web package checks it.
- Everything else passed on Linux, on `personal` and on each branch above separately: fmt,
  clippy `-D warnings`, all workspace tests, `xtask layers` and `xtask assets`.

## Removing an item when upstream merges it

1. **Sync fork** on `main`, then merge `main` into `personal`.
2. Where both sides changed the same code, keep upstream's version and drop ours.
3. Remove the item's row from this file, and delete its branch once nothing else needs it.
