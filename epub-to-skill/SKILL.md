---
name: epub-to-skill
description: Convert an EPUB book into an agent skill — a clean Markdown corpus (one file per chapter) plus only the referenced images, plus a SKILL.md that tells the agent how to find and cite the source. Use when asked to turn a book/EPUB into a skill, or to extract an EPUB to Markdown for retrieval.
---

# EPUB → Agent Skill

Repeatable workflow for turning any EPUB into a Markdown corpus an agent can read and cite.

End state:

```
<book-slug>/
  SKILL.md          # how the agent uses the corpus (Step 7)
  text/             # one .md per chapter, 000_index.md = TOC
  images/           # only the images the book actually references
```

## Prerequisites

- `unzip` — extract the archive
- `pandoc` — HTML → Markdown (headings, lists, tables, figures, links)
- `python3` — script the renames, link rewrites, and verification

## Step 1 — Extract the EPUB

An EPUB is a ZIP of XHTML + CSS + images plus manifests.

```bash
unzip "book.epub" -d "book - extracted"
```

What matters inside:

- `**/*.html` / `*.xhtml` — content, often one file per chapter
- `images/` (or similar) — figures and cover
- `content.opf` — manifest + `<spine>` (every file, its metadata, reading order)
- `toc.ncx` (EPUB 2) or `nav.xhtml` (EPUB 3) — TOC with human chapter titles
- `META-INF/container.xml`, `mimetype` — packaging; ignore

Read the TOC and the `<spine>` **first**: together they give reading order and human titles, which drive everything downstream.

> **Watch for Calibre split files.** Calibre EPUBs often split one chapter across `partNNNN_split_000.html` and `partNNNN_split_001.html`. The `_001` fragments have no title and are usually unreferenced — they just continue the previous file. Merge each fragment back into its parent so you end with one file per chapter.

## Step 2 — Establish a clean naming scheme

Map every content file to `NNN_chapter-name.html` using spine order + TOC titles:

- Zero-pad the prefix (`001_`, `002_`…) so files sort correctly.
- Slugify titles: lowercase, spaces → hyphens, drop punctuation.
- Reserve `000_index` for the contents page.
- Keep the book's own chapter numbers inside the name where they exist (`009_1-how-we-got-here`, `027_16-...-naming`).

Build the old→new map in a script — you reuse it for merging, renaming, and link rewriting.

## Step 3 — Merge splits, rename, fix links (still HTML)

1. **Merge** each `_split_001`'s `<body>` inner content into its `_split_000` parent, delete the fragment.
2. **Rename** every file to `NNN_slug.html`; move a root-level cover page into the content folder and fix its image path.
3. **Rewrite internal links** (`href`/`src`) old → new everywhere, including `content.opf` and `toc.ncx`; drop manifest/spine entries for merged fragments.

> **Gotcha:** links with anchors (`href="part0002.html#abc"`) won't match a naive `href="part0002.html"` replace. Match the filename as a substring (anchor-agnostic), and process the longest names first so `part0002` doesn't eat `part0020`.

**Verify before moving on:** walk every file, strip `#anchor`, confirm each non-external `href`/`src` resolves to an existing file. Target zero broken references.

## Step 4 — Convert HTML → Markdown with pandoc

```bash
pandoc -f html -t gfm-raw_html --wrap=none input.html -o output.md
```

- `gfm` keeps tables, lists, images.
- `-raw_html` (the `-` suffix) **drops leftover `<div>`/`<span>` styling wrappers** instead of emitting raw HTML — this is what strips unnecessary markup.
- `--wrap=none` avoids hard wraps mid-sentence.

> **Critical pandoc gotcha:** pandoc treats an element with the exact class `class="title"` (or `class="subtitle"`) as document-title *metadata* and **removes it from the body** — silently deleting chapter headings. Neutralize those exact classes first (e.g. rename to `class="ttl"`) so `<h1>`/`<h2>` survive as real Markdown headings. Classes merely containing "title" (`title-page-title`) are fine.

Post-process each `.md`:

- Strip HTML comments (e.g. `<!-- merged fragment -->`): `re.sub(r'<!--.*?-->', '', md, flags=re.S)`
- Fold decorative element-number lines into the following heading (`2` + `# Grand Slam Offers` → `# 2. Grand Slam Offers`).
- Rewrite internal links `.html` → `.md`, dropping anchors: `re.sub(r'\.html(#[^)\s]*)?', '.md', md)`
- Collapse runs of 3+ blank lines to 2.

Write `000_index.md` **by hand** — auto-converting a styled HTML TOC picks up cosmetic artifacts (stray dashes, numbers glued to titles).

## Step 5 — Strip the folder to essentials

- **Keep:** all `.md`, plus images the book actually references (including cover).
- **Delete:** every `.html`/`.xhtml`, `toc.ncx`, `content.opf`, all `.css`, `mimetype`, `META-INF/`, embedded `fonts/`, OS cruft (`.DS_Store`).
- **Prune unused images:** scan HTML/Markdown for referenced image filenames, delete anything on disk nothing points to.

Deletion may be blocked by default — if `rm` fails with "Operation not permitted", ask for delete permission on the folder rather than assuming it's impossible.

## Step 6 — Final verification

Programmatically confirm across every `.md`:

- Every `![alt](path)` resolves to a file on disk.
- Every internal `[text](file.md)` resolves.
- No raw HTML tags remain (`<div>`, `<span>`, `<p>`, `<h1>`…).
- No leftover `.html` links.
- No orphan images on disk.

Zero misses on all counts.

## Step 7 — Write the SKILL.md

The corpus is useless without instructions for finding and citing inside it. The skill file's job: point at the index, force source-grounded answers, force precise citations.

Gather three things from the finished corpus before writing:

1. Book title + author (from `002_title-page.md`).
2. The chapter list from `text/000_index.md` — collapse it into a **chapter map** grouped by section, with numeric ranges for runs of chapters (`text/022`–`027`) and full filenames only for the load-bearing ones.
3. One **real** citation to use as the example — grep an actual key concept and take its true `file.md:line`. Never invent the example citation.

Then copy `skill-template.md` (next to this file) to `<corpus>/SKILL.md`, fill every `{{PLACEHOLDER}}`, and delete the trailing FILL RULES comment block. The template's own comment block spells out what each placeholder takes.

Do not rewrite the template's "How to answer" or "Style" sections — they're the load-bearing part. Only drop a line when the corpus genuinely differs (no images → drop item 5).

Package the folder (`SKILL.md` + `text/` + `images/`) as the skill.

## Step 8 — Confirm the skill name

The book slug is a fine default but a bad invocation name — the user types this. Ask, don't guess.

Call `AskUserQuestion` with the book slug as the first option (labelled "(Recommended)"), plus 2–3 shorter alternatives derived from what the book is *for* (`negotiator`, `offers`) rather than its title. Keep the question to one.

Apply the answer to **both** places, or the skill won't load under the name the user picked:

1. Rename the corpus folder to the chosen name.
2. Set `name:` in `<corpus>/SKILL.md` to the same value.

Constraints: lowercase kebab-case, no spaces. If the user's answer isn't, slugify it and say so. `description:` keeps the book title + author regardless — that's the retrieval surface.

## Reusable checklist

1. Unzip; read `toc.ncx`/`nav.xhtml` + `content.opf` spine for order and titles.
2. Merge Calibre `_split_` fragments → one file per chapter.
3. Rename to `NNN_slug.html`; `000_index` for contents.
4. Rewrite all internal links (anchor-agnostic, longest-first); verify zero broken.
5. `pandoc -f html -t gfm-raw_html --wrap=none` — after neutralizing `class="title"`.
6. Post-process Markdown; hand-write the index.
7. Delete non-essential files; prune unused images.
8. Verify links/images/markup.
9. Write `SKILL.md` (index pointer + citation rules + chapter map + real example citation); package.
10. `AskUserQuestion` for the skill name (book slug = default); rename the folder **and** `name:` to match.
