# Editing the textbook

This is the day-to-day guide for the textbook's author. You need **a web
browser**: the book's own site, and the **author site**
([author.confused4now.org](https://author.confused4now.org)). There is no
terminal here and nothing to install, and you don't need Obsidian, though you can
use it if you like it.

That is not a simplification. The textbook has a lot of machinery around it —
a build, automated jobs, a repository, a review queue — but none of it is yours
to operate. Where a step is handled for you, this guide says so, so you are never
left wondering what you've forgotten. The last section is entirely about things
that change the book without you touching it.

---

## Where you edit

The book is a set of plain-text files in its repository on GitHub. It has two
copies of every file, on two **branches**: the **live** branch, which is what
readers see, and **`drafts`**, the holding area where changes wait until you
send them live. Every way of editing writes to `drafts` first, apart from a
change made straight on the live branch in GitHub.

There are four ways in. Use whichever suits the change.

| Where | Good for |
|---|---|
| **The author site** (`docs/the-author-site.md`) | Bringing in a Word chapter, linking citations and concept pages, the glossary, reader suggestions, accepting draft changes, and **Going live** |
| **The browser editor**, if the book has one (`docs/for-trusted-contributors.md`) | Small edits in a web page. It is the trusted contributors' door too |
| **GitHub's own editor** | A quick fix to one file: open the file on GitHub, press the pencil, and commit. Use the **Edit on GitHub** link on the drafts preview (below), which opens the file on `drafts` |
| **Obsidian**, if you already use it | Longer writing sessions on your own Mac. Your copy has to reach GitHub somehow, and nothing in the book sets that up: agree it with the technical contact and write it down in `docs/what-this-book-runs-on.md` |

**The drafts preview.** `drafts` is built as a website of its own, at
`https://drafts.<project>.pages.dev` (`<project>` is the book's Pages project,
the registry's `site.host.project`; the technical contact can give you the
address). It looks exactly like the live book, so it is where you check a change
before it goes live. It is public but hidden from search engines, it counts no
analytics, and its **Suggest an edit** form refuses every submission, because
the preview isn't the book's registered address.

---

## How the book is organised

Everything you write lives in one of the first four rows. The rest is machinery
that runs itself.

| Where | What it holds |
|---|---|
| `chapters/` | The book. One file per chapter: `chapter-01.md`, `chapter-02.md`, and so on, the one naming rule for every book on the platform. The author site names a chapter brought in from Word this way (`docs/word-to-markdown.md`). |
| `chapter-sources.json` | Which Word file became which chapter, so bringing the same Word file in again replaces the same chapter. **Written by the author site** (and by the platform when it makes a book from a manuscript); not published, and not for editing by hand. |
| `chapters/Definitions/` | The concept pages — one short, standalone page per idea, named for the idea itself (`Opportunity Cost.md`, `Natural Selection.md`). These are what a reader sees pop up when they hover a linked term inside a chapter. |
| `assets/` | Every image in the book, in one subfolder per chapter: `assets/chapter-05/`. |
| `glossary.md` | The list of terms with the chapter each was first used in. **Written by the author site**, not by hand: terms you approve there are spliced in alphabetically, and your own wording is never rewritten. See `docs/the-author-site.md` before reorganising it. |
| `index.md` | The front page. An ordinary page: edit it like a chapter. Its frontmatter lists the book's authors. |
| `templates/` | The source of the two files GitHub shows to visitors (`README.md`, `CONTRIBUTING.md`) and of the browser editor's settings. |
| `community/` | Only if the book runs the optional weekly jobs: the pages they write (contributors, project health). Don't edit them by hand; they get overwritten. A new book has none. |
| `textbook.config.json` | The book's platform name (`slug`), and nothing else. The title, maintainer, address and licence are in the platform registry — `docs/changing-settings.md` says how to change them. |
| `docs/` | These handover guides, including this one. |
| `scripts/`, `.github/`, `admin/`, `configure.mjs` | Machinery. Ignore entirely. |

**Only `index.md`, `chapters/`, `assets/`, `glossary.md` and `community/` reach
readers.** The platform's builder publishes those and nothing else, so nothing
you keep elsewhere in the repository appears on the site.

**File names are load-bearing.** Chapters are the word `chapter`, a dash, two
digits, `.md` — `chapter-04.md`, `chapter-12.md`; concept pages keep their prose
names, capitals and all. A page's web address is made from its folder and file
name, in lower case with spaces as dashes (`chapters/Definitions/Opportunity
Cost.md` is at `/chapters/definitions/opportunity-cost`), and chapters link to
each other by name. Renaming or moving a file changes its address, breaks links
to it, and strands every reader comment on it (comments are attached to the
address). If a page needs a new name, ask the technical contact rather than
renaming it yourself.

---

## Writing and editing a chapter

Whichever editor you use, nothing you type reaches a reader until it is on the
live branch (*Going live*, below).

**Paragraphs each sit on a single very long line.** That looks odd but it is
deliberate — it is what lets the change history show exactly which words moved
when a sentence is edited. Type your new sentences the same way, and don't press
Return in the middle of a paragraph to "tidy" the line lengths.

**Images.** Put them in the chapter's own folder under `assets/` and give them a
real name — `stratification-diagram.png`, not `Screenshot 2026-08-19 at
14.32.png`.

**Nothing you type is ever the only copy.** Every version of every file is kept
in the book's history. Deleting three paragraphs and wanting them back tomorrow
is a recoverable situation, not a lost one. For last week's text, or last
month's, see [`weekly-snapshots.md`](weekly-snapshots.md).

---

## The markdown you'll actually meet

The chapters are plain text with a handful of marks that mean something — five
kinds, each with one characteristic way of breaking.

**Headings — `#`.** One `#` for the chapter title, at the very top and used
exactly once: it becomes the page's title on the site, in search and in the
graph. Two `##` for sections, three `###` for subsections. The hashes need a
space after them and must be the first thing on the line. *Breaks when:* you
make a heading by bolding a line instead. It looks right and is invisible to the
page's table of contents and to the site's navigation.

**Bold and italic — `**bold**` and `*italic*`.** *Breaks when:* a stray asterisk
is left behind after an edit, which turns a run of the following text bold until
the next asterisk turns up.

**Concept links — `[[double square brackets]]`.** `[[Retroduction]]` links to
the concept page of that name and gives readers a hover preview. The text inside
the brackets must match the page's file name exactly, capitals included:
`[[retroduction]]` and `[[Retroductions]]` are broken links. To make the
sentence read differently from the page name, put the display text after a
vertical bar: `[[Retroduction|the retroductive move]]` — page name first,
what the reader sees second. Chapter-to-chapter links use the file name without
`.md`: `[[chapter-04|the light reactions]]`. *Breaks when:* the name inside the
brackets is retyped from memory rather than copied from the file name.

**Callouts — `> [!abstract]`.** The boxed panels, like the "Key concepts in this
chapter" box at the top of a chapter. The first line is `> [!abstract] Title`,
and **every line after it, blank-looking ones included, must start with `>`**.
The types in use are `abstract`, `tip` and `info`. *Breaks when:* you add a
paragraph inside the box and forget the `>` — the box ends early and the rest
spills out as ordinary text.

**Footnotes and citations.** Two different things live in the chapters:

- Footnotes converted from your Word documents appear as `[^1]` in the text with
  a matching `[^1]: the note text` at the bottom of the file. The number is just
  a label — the two halves have to match, and that is all.
- Linked references work differently. A citation in the text is a link like
  `[Author, 1979](#^ref-author-1979)`, and the matching reference at the bottom
  ends with `^ref-author-1979` — the author site writes these for you. The two
  strings must be identical. *Breaks when:* that marker is deleted while tidying
  the bibliography — the citation still looks like a link but lands nowhere.

**Blank lines separate paragraphs.** One is enough; more do nothing extra. A
heading, a list or a callout needs a blank line above it or it gets swallowed
into the paragraph before.

If you meet a mark you don't recognise, leave it alone and mention it to the
technical contact.

### Tags, authors and concept pages

Three optional things the platform reads from the pages themselves. They feed
the platform's front page (its key-word graph, recent changes, and browsing by
author and topic) once the book is listed there. Most are set in a short
**frontmatter** block at the very top of a file, between two `---` lines:

    ---
    tags: [ethics, method]
    authors: [A. Author, B. Author]
    ---

- **Tags:** `tags:` in the frontmatter, or an inline `#tag` in the text.
- **Authors:** `authors:` (or `author:`) in the frontmatter. The book's authors
  are the ones in `index.md`; failing that, the pages'.
- **Concept pages:** every page in `chapters/Definitions/` is one, and so is any
  page with `type: concept` in its frontmatter. `concept: false` makes a page not
  one.
- **Title:** `title:` in the frontmatter overrides the first `#` heading. Chapters
  don't need it.
- **Paragraph numbers:** `paragraphNumbers: false` turns them off for one page.

### Authors, editors and contributors

Every person whose work is in the book is credited, in one of three roles.

- **Authors** wrote the book or a chapter, and **editors** edited it. They are named
  in the frontmatter (`authors:` and `editors:`, in `index.md` for the whole book or
  in a chapter for that chapter, where they replace the book's), under each chapter's
  title ("By … · Edited by …"), and in every citation: a chapter is cited by its
  authors, with the book's editors as the book's; a book with editors and no authors
  of its own is cited as an edited volume, by its editors. Set them on the author
  site (Credits), or in the frontmatter:

      ---
      authors:
        - name: Brandon Sommer
          github: BrandonAndCaroline
      editors:
        - Caroline Laschkolnig
      ---

  Each entry is a name, or a name with a GitHub username.
- **Contributors** are readers whose work you accepted: an edit proposed with *Edit
  this page* that you merged, a note or a suggested edit you closed as completed, or
  an edit someone on the book's team made in the author site who isn't named as an
  author or editor. Who made a commit in the repository doesn't by itself make
  anyone a contributor.
  Something you decline (a pull request closed without merging, an issue closed as
  *not planned*) earns nothing. They are thanked at the foot of the pages they
  changed ("With contributions from …") and listed on `community/contributors.md`,
  which the weekly *Update contributors* job rebuilds with its ledger,
  `community/credits.json`. Contributors are never in a citation.

> **For the maintainer: ORCID is switched off.** The platform can show ORCID iDs
> (`orcid:` beside a name in the frontmatter) on bylines, the contributors page and
> in the citation metadata, but the registry's `platform.features.orcid` is `false`,
> so none is shown or emitted anywhere, and the author site doesn't ask for one.
> iDs already in the frontmatter are kept. Turning it on is that one registry
> setting; every book rebuilds with it.

**Corrections** go in `community/credit-overrides.yml` (start from
[`docs/credit-overrides.example.yml`](credit-overrides.example.yml)): `hide` someone who asked to be left off,
`rename` someone, `merge` two identities of one person, or `no-credit` an item that
shouldn't count. A `no-credit` label on the pull request or issue does the same for
one item. The file is never published, and a change to it shows on the pages at the
next publish and on the contributors page at the job's next run (it runs on that
change too).

### Citation details

Every page tells reference managers (Zotero, Mendeley, Google Scholar) what it is,
and its **⋯ → Cite** dialog and its downloads use the same details. The platform
fills them in from what it already knows: the title, the authors in `index.md`,
the date the page was first committed and the date the book was last published,
the first paragraph as a summary, the tags as key words, the licence. Set any of
them yourself in the frontmatter, in `index.md` for the whole book or in a page
for that page:

    ---
    authors:
      - Brandon Sommer
      - Caroline Laschkolnig
    summary: How ontology situates the choice of research methods.
    keywords: [critical realism, research methods]
    created: 2026-09-20
    published: 2026-10-08
    resource_type: chapter
    lang: en-GB
    ---

- **`summary:`** (or `description:`) replaces the first paragraph; it is cut at 300
  characters.
- **`keywords:`** are added to the tags.
- **`created:`** and **`published:`** replace the git dates, as `YYYY-MM-DD`.
- **`resource_type:`** is one of `book`, `chapter`, `paper`, `report`, `article`,
  `concept`. Leave it out: the front page is what the registry says the book is,
  concept pages are `concept`, everything else `chapter`.
- **`lang:`** a language tag (`en`, `en-GB`, `de`) where a page differs from the book.
- **`doi:`** only once a page has a DOI of its own.

The publisher (Confused for Now unless the registry says otherwise), the book's
language and DOI are registry fields: ask the platform owner.

### Downloads

Every page's **⋯ → Download…** offers the page as a PDF and an EPUB, and the
whole book as a PDF, an EPUB and an ODT (opens in Word and LibreOffice), made at
every publish from the same text, each with a front page that says how to cite
it. The files are at `/downloads/` on the book's site; a dateless address such as
`/downloads/<book>.pdf` always points at the latest. The PDF has the site's
paragraph numbers in its margin. If a file can't be made, the site still
publishes without it.

Leave out anything you don't need. A chapter with no frontmatter at all opens
straight on its `#` title, and that is normal.

---

## Adding a new chapter

1. **Create the file** in `chapters/`, named `chapter-05.md`. If the chapter
   started in Word, convert it instead — `docs/word-to-markdown.md`.
2. **Start it with its title as a heading:** `# Chapter 5: Photosynthesis`, with
   nothing above it but an optional frontmatter block.
3. **Put its images in `assets/chapter-05/`** — a fresh folder per chapter,
   always. Word names images `image1`, `image2` in every document, so chapters
   sharing a folder would overwrite each other's figures.
4. **Link it from the front page.** Open **`index.md`** and add a bullet under
   **Contents**, copying the shape of the one already there:

       - **[[chapter-05|Chapter 5 — Photosynthesis]]**
         One sentence saying what the chapter covers.

5. Check it on the drafts preview, then send it live (next section).

Before going live, check that the new chapter's line is in `index.md` too. If it
isn't there yet, send the chapter live anyway and tell the technical contact the
front page is waiting. That is the one routine step in this guide that isn't
yours to run.

---

## Going live

Getting a change onto the live branch is the only action that changes what
readers see. Everything else — typing, saving, images landing in folders — is
storage.

1. **Look at `drafts` first**, on the drafts preview.
2. On the author site, open **Going live** under **Waiting for you**. It shows
   how many changes are waiting, which pages they touch and who wrote them.
3. **Read that before confirming.** The drafts area is shared, so everything in
   it goes, whoever wrote it.
4. Tick the box and press **Publish to the live book**.

The site rebuilds itself from the live branch after every change to it, and
shows the change within a couple of minutes (15 minutes at worst). A change
committed straight to the live branch on GitHub goes live the same way, with no
review, which is why the other routes all go through `drafts`.

How the site looks, and the things each page does — the comment sidebar, the
row of links under the title, the graph — are the platform's, the same for
every book. Nothing in this repository controls them, and nothing needs sending
live for them to work.

---

## Checking the live site

Open the book's address (the registry's `site.domain`) and give it two minutes:

- The front page lists the new chapter, and the link opens it.
- The headings are there, nested the way you meant (the page's table of
  contents shows them).
- The images are all present, the right way up, in the right places.
- A concept link (`[[Opportunity Cost]]`) shows a preview on hover and opens
  the concept page on click.
- Under the chapter title there is a row reading **Edit on GitHub · View
  revision history · Suggest an edit**, a small badge saying either
  *"Annotate this page"* or *"N annotations"*, and a **¶ Numbers** button.
- Paragraph numbers ¶1, ¶2 … are in the margin. Clicking one copies a link to
  that paragraph. The numbers are counted afresh at every build, so adding a
  paragraph renumbers the ones after it.

If the page looks stale, force a fresh copy with **⌘ + Shift + R**.

[SCREENSHOT: a chapter on the live site, with the Edit on GitHub · View revision history · Suggest an edit row under the title]

### Reading the history

What readers saw is a **publish**, so the history counts publishes, not saves.
Every save you make in the drafts is folded into the publish that took it live,
and several publishes of a page on one day are one version of it.

History is read by looking at the page itself, as on the Wayback Machine:

- **⋯ → History** on a page opens that page as it is now, in history mode: a bar
  at the top says **Current version · last changed 11 Dec 2026** and who changed
  it, and what that change did is marked in the text, removed words struck in
  red, added words in green, with the ¶ numbers as always. **‹** steps back a
  version (**As it was on 30 Nov 2026**, down to **First published**) and
  **›** forward. Under the date, between **‹** and **›**, is the page's
  **timeline**: a line from its first publish to today with a dot for each
  version, placed by date and sized by how much changed (the same three sizes as
  the grid's shades). The version you're reading is the larger filled dot;
  months are labelled under the line and releases are ticks above it. Tap a dot
  to open that version, or drag along the line: the date shows above your finger
  and the version opens when you let go (on a keyboard, ← and → step through).
  Dots too close to tell apart become one dot with a count; tapping it zooms to
  that month (tap again for its days, **All** to zoom out). Scrolling down
  shrinks the bar to the date and **‹ ›**; scrolling up brings the rest back.
  **Next change ↓** jumps from one change to the next; long
  stretches nothing changed in fold to one line, **¶ 4–8 unchanged**, which opens
  on a tap. **Compare with…** picks another date and shows everything that changed
  between the two, with both dates marked on the timeline and the stretch
  between them shaded. **Back to today** leaves history mode; **Whole book** opens the
  book's grid.
- **The book's `/history` page** is one grid: the book's pages down the side, in
  Contents order (concept pages in one row that opens), months along the top, the
  newest on the right. A filled square is a month that page changed; the darker,
  the more it changed, measured against the book's own changes. Tap a square to
  read the page as it was at the end of that month. Releases (the yearly `v*`
  tags, see `releasing-versions.md`) are marked on their month. Above the grid,
  on the same months, the **book's timeline** has a dot for each day something was
  published, sized by how much changed that day. Tap one and that day's squares
  are outlined, with a line naming what was published (**Published 30 Nov 2026:
  Chapter 3, Glossary**), each name a link to that page as it was then. The
  address becomes `/history?day=2026-11-30`, which you can share.
- **An old version looks as the page did.** It is built the same way as the
  page, so tables, maths, code, callouts, footnotes and pictures appear as they
  were (a picture changed since shows as it was then). Links in it are live and
  go to the page as it is today, marked **↗ current**. A changed paragraph shows
  its words struck and added; a changed table, formula or code block is shown
  whole, the old one in red and then the new one in green.

Every one of these is a plain link or page, so it all works without JavaScript,
and every address can be shared. Suggestions, notes and what you declined aren't
in readers' history: they are yours, on the author site. A reader's **Follow your
suggestion** link opens the page as it was when the suggestion went live, at its
paragraph, or until then the suggestion's own page on GitHub.

Only real people are named. Bots, the platform's own housekeeping, generated
pages and anything named like "Claude" never are, and neither are the names
listed under `hide:` in `community/credit-overrides.yml` (the same list the
contributors page uses). Their changes still count; the bar just names nobody for them.

In the author site, **History** shows the same grid at the top, then what is
yours alone: what readers proposed, what is waiting to be published, what was
declined, and every saved change, which is where **Restore** is.

---

## When something looks wrong

| What you see | Almost always | What to do |
|---|---|---|
| The change isn't on the site | It is still on `drafts`, or the site hasn't rebuilt yet | Check the drafts preview; send it live; give it a few minutes. Then `docs/troubleshooting.md` |
| It's on the drafts preview but not live | It hasn't been sent live | **Going live** on the author site |
| A `[[link]]` shows as plain bracketed text | The name inside doesn't match a page exactly | Copy the name from the file itself |
| A callout box ends halfway | A line inside it lost its `>` | Put the `>` back on every line of the box |
| A section is missing from the page's contents | Its heading is bold text, not a `#` heading | Replace the bolding with the right number of hashes |
| A file you didn't touch has changed | One of the automatic jobs, or a contributor's edit | Nothing — see the next section |
| Anything else | Configuration | The technical contact. Say what you were doing and roughly when |

Nothing on this list is damage: the site is always rebuilt from the repository,
and every past version of every file is kept.

---

## What happens around you

The book is not only yours. Files will change that you didn't change. None of
it needs anything from you — this section exists so that a file with yesterday's
date on it never makes you wonder what you missed.

**Contributors' edits arrive as finished text.** Anyone can propose a change to
a chapter, and proposals are reviewed before they reach `drafts`. Deciding
whether a change is *right for the book* is yours; getting it into `drafts` is
not.

**The suggest-edit form files reader corrections.** Every page carries a
**Suggest an edit** button. A reader describes what's wrong — no account, no
login — and the suggestion goes into a review queue, not into the book. It
reaches you as a decision: fix it, or don't. Everything around that decision is
handled for you. `docs/moderating-comments.md` covers what to do with each one.

**Trusted contributors write in a browser editor.** A few people can edit
chapters in a web page. What they write goes into a holding area — no button in
that editor reaches the live site. You read their text and decide whether it
belongs in the book.

**Automated jobs may run every week, unattended.** A new book starts with
three: a Sunday snapshot of the book (see
[`weekly-snapshots.md`](weekly-snapshots.md)), a link check, and a Monday job
that brings the generated files up to date with the platform registry. If the
book later adds the optional jobs — an annotation backup, a contributors page, a
project health page — those write files on their own too. Nobody starts them and
nobody needs to check them weekly — the platform's
[`SCHEDULED-JOBS.md`](https://github.com/textbookproject2026-alt/textbook-registry/blob/main/docs/SCHEDULED-JOBS.md)
is there for whoever does look.

**The front page and the README rewrite themselves** whenever `templates/` is
edited, and on Monday mornings when the book's title, address, maintainer or
licence has changed in the platform registry. That is the mechanism described
under *Adding a new chapter*.

**The site rebuilds itself.** Every change to the live branch or to `drafts`
rebuilds that copy of the site, and so does a change the platform makes to the
book's registry entry or to the shared design. If a build fails, the previous
version of the site stays up.

**The author site writes to the book when you tell it to.** The **author site**
— where you link citations and concept pages, build the glossary, and bring
chapters in from Word — changes the chapter you are working on and adds to
`glossary.md` in the drafts area, always after showing you the whole change and
asking you to tick a box. It is also where reader suggestions and contributors'
draft changes arrive, under **Waiting for you**.
`docs/the-author-site.md` is its guide; `docs/word-to-markdown.md` covers the
Word half.

If a file changed and it wasn't you, it was one of these, and the right
response is to carry on writing.
