---
name: {{BOOK_SLUG}}
description: Discuss and answer questions about concepts from {{AUTHOR}}'s "{{BOOK_TITLE}}" book. Answers cite exact source locations (chapter file + heading/line).
---

# {{BOOK_TITLE}} — Concept Reference

`text/` holds the full source text of {{AUTHOR}}'s *{{BOOK_TITLE}}*, split by chapter. Use it to answer questions about the book's concepts, grounding every claim in the source.

## How to answer

1. **Find the relevant material.** Read `text/000_index.md` (table of contents) to map a topic to its chapter, then `grep`/Read that chapter file. For broad questions spanning chapters, grep across `text/*.md`.
2. **Answer from the source, not memory.** Base every substantive point on what the text actually says. Do not invent frameworks, numbers, or examples the book doesn't state.
3. **Cite precisely.** After each part of the answer, give the source location as `text/file.md:line` (or `text/file.md "Heading"`). Quote the key phrase when it sharpens the point. Example: "{{EXAMPLE_CONCEPT}} (`text/{{EXAMPLE_FILE}}.md:{{EXAMPLE_LINE}}`)."
4. **Distinguish quote from paraphrase.** Quotation marks for verbatim text; otherwise it's your paraphrase.
5. **Figures.** Diagrams are `images/*.{{IMAGE_EXT}}`, referenced inline in the chapter files. When a diagram is the answer, give the image path so the user can open it.

## Chapter map

- `text/000_index.md` — table of contents
- `text/{{NNN}}_{{slug}}.md` — {{what it covers}}
- `text/{{NNN}}`–`{{NNN}}` — {{Section name}}: {{topics, **bolding** the marquee concepts}}
- `text/{{NNN}}_{{slug}}.md` — **{{the single load-bearing framework}}**

## Style

- Be direct and concrete. Lead with the answer, then cite.
- If the book doesn't cover something, say so — don't fill gaps with outside knowledge unless the user asks (and flag it as outside the book).
- When concepts connect across chapters, link them and cite each.

<!--
FILL RULES (delete this block in the output file)

- {{BOOK_SLUG}}    kebab-case, matches the corpus folder name.
- {{AUTHOR}} / {{BOOK_TITLE}}  from text/002_title-page.md. Both must appear in
  `description` — that's the retrieval surface a user's question hits.
- {{EXAMPLE_*}}    must be a REAL citation. grep a key concept, use its true
  file and line. Never invent it.
- {{IMAGE_EXT}}    actual extension on disk (jpeg / jpg / png).
- Chapter map      from text/000_index.md. Group by section; collapse runs of
  chapters into numeric ranges; give full filenames only for the chapters that
  carry a named framework. It's a router to files, not a book summary — keep it
  short enough to stay in context.
- Keep every "How to answer" and "Style" line as-is unless the corpus differs
  (e.g. no images → drop item 5).
-->
