---
name: split-pdf
description: >
  Reads a long PDF into a structured notes file saved next to it, built for
  implementation briefing and content creation. Use for a PDF over ~15 pages
  when the user wants a thorough read, notes to keep, or a briefing to build
  on: academic papers, technical and analyst reports, whitepapers, books, at a
  URL or file path. Reads in chunks of up to 40 pages and saves notes after
  each chunk, so a long read can be resumed and later sessions reuse the notes
  without re-reading. Do NOT use for a quick question about a PDF or for
  documents under ~15 pages: read those directly.
compatibility: Claude Code only. Requires Bash (pdftotext, pdfinfo from poppler), Read, Write, WebSearch, WebFetch, Agent
allowed-tools: Bash(pdftotext*), Bash(pdfinfo*), Bash(ls*), Bash(mkdir*), Bash(mv*), Read, Write, Edit, WebSearch, WebFetch, Agent
metadata:
  version: 2.2.3
  attribution: Based on https://github.com/scunning1975/MixtapeTools/tree/main/skills/split-pdf
---

# Split-PDF: Deep-Read Any Document

**Read a chunk, append its notes to disk, move on.** A chunk is up to 40 pages: two Read calls of at most 20 pages each (the Read tool's limit). Each chunk adds one block to the notes file and nothing already written is edited, so an interruption costs at most one chunk. The same loop handles a 20-page paper and a 400-page book.

---

## Step 1: Acquire the PDF

**Local file path provided:**
- Verify the file exists
- Put it in its own folder (below), then proceed to Step 2

**URL or search query provided:**
- Use WebSearch to locate the paper if only a title or query is given
- Use WebFetch or `curl`/`wget` to download the PDF straight to `<basename>/<basename>.pdf` in the working directory
- Proceed to Step 2

**If the user provides neither a path nor enough detail to find the paper:**
Ask before proceeding. Do not guess.

**Put the PDF in its own folder.** Every document lives in a folder named after the PDF's basename, holding the PDF and its extract:

```
<parent>/<basename>/<basename>.pdf
<parent>/<basename>/<basename>_text.md
```

- **Already inside a folder named `<basename>`:** leave it where it is.
- **Otherwise:** create `<basename>/` next to the PDF and move the PDF into it. If a `<basename>_text.md` from an earlier read sits next to the PDF, move it in too. Tell the user the new path.
- **If `<basename>/` already holds a different `<basename>.pdf`:** stop and ask. Never overwrite.

**Always preserve the original PDF.** Never delete or overwrite it: it is the user's file and may be their only copy. Moving it into its own folder is the only change allowed.

---

## Step 2: Check for an Existing Extract

Look for `<basename>_text.md` next to the PDF and read only its first 10 lines (the `**Status:**` line is there).

- **`complete`** (or no status line, from an older version of this skill): tell the user it was found and offer to load it, skipping all remaining steps.
- **`in progress — pages 1–N of M`**: a previous read was interrupted. Offer to resume at page N+1 or start over; when running non-interactively, resume. Before you resume, read the whole notes file, so that the new blocks do not repeat it. If the file has no `<!-- next chunk goes above this line -->` marker it came from an older version and cannot be appended to: offer to start over only.
- **Starting over:** rename the old extract to `<basename>_text.old.md` with `mv`. Never delete it: it is the only record of the earlier read.
- **Not found:** continue to Step 3.

---

## Step 3: Inspect, Type, and Plan

Inspect with text tools only — no page images. Run each separately, substituting the literal path:

```bash
pdfinfo "<path>"                          # page count; errors on encrypted/corrupt files
pdftotext -f 1 -l 8 "<path>" - | wc -c    # text density sample
pdftotext -f 1 -l 2 "<path>" -            # title-page text
```

- **If `pdfinfo` errors or isn't installed:** stop and tell the user (`brew install poppler`). Do not guess.
- **If chars ÷ min(pages, 8) < 500:** the PDF is scanned or image-based. Tell the user and use 20-page chunks (one Read call each).
- **Use the title-page text** to pick the document type and fill the bibliographic metadata block.

| Type | Characteristics |
|------|----------------|
| **Academic / technical paper** | Formal methodology, equations, experiments, citations |
| **Analyst report** | Market data, vendor comparisons, recommendations (Gartner, Forrester, etc.) |
| **Whitepaper / technical doc** | Vendor or org-authored, solution-oriented, may include architecture or specs |
| **Strategic / thought leadership** | Conceptual, argumentative, frameworks without formal methodology |

If the type is ambiguous, make a call and say so. A book takes the type that fits its content.

**Plan the chunks.**

- **Up to 80 pages:** equal chunks of up to 40 pages. A 42-page paper is two chunks of 21, not 40 and 2.
- **Over 80 pages:** read the table of contents as text (`pdftotext -f 1 -l 15 "<path>" -`) and start chunks at chapter or appendix boundaries, filling each chunk as far as 40 pages allows; split a longer chapter at 40. Printed page numbers are usually not PDF page numbers, and front matter and appendices often have their own numbering (iv, A-1), so one offset does not place them all: find the PDF page where each chunk starts by reading candidate pages as text (`pdftotext -f N -l N "<path>" -`) until the heading appears. No usable table of contents: fixed 40-page chunks. Propose skipping the index, and say so.

**Confirm once.** Tell the user the page count, the document type, and the chunk plan, and wait for a go-ahead or corrections. This is the only stop. If running non-interactively (e.g. `claude -p`), don't stop at all.

---

## Step 4: Read and Append, Chunk by Chunk

Once, before the first chunk, use the Read tool to load `references/extraction-framework.md` from this skill's base directory (shown at session start in the system-reminder as "Base directory for this skill: ..."). It defines the precision rule, the dimensions to capture by document type, and the notes template.

For each chunk:

1. **Read** its pages from the original PDF with the Read tool's `pages` parameter, at most 20 pages per call. A chunk of more than 20 pages takes two calls: `pages="1-20"`, then `pages="21-40"`; a 21-page chunk is `pages="1-20"`, then `pages="21"`.
2. **Append one block** to `<basename>_text.md`: a `## Pages a–b` heading, the dimensions this chunk has material for, and a Reading Log entry.
   - First chunk: create the file with the Write tool (header with the status line `in progress — pages 1–b of M`, empty Summary and Key Takeaways, first block, marker line).
   - Later chunks: one Edit that replaces the marker line with the new block followed by the marker line. Never rewrite the file or edit an earlier block. Use the Edit tool for this, not a shell command or a script: a script that rewrites the file can lose the earlier blocks.
3. **Later chunks: update the status line** with one Edit: `in progress — pages 1–b of M`.
4. Tell the user in one line what was read, then **go straight on to the next chunk**.

**Pauses are opt-in.** If the user asked to review as you go, stop after each chunk, show its Reading Log entry, and wait.

**Scanned PDFs:** numbers read off a scanned page are less reliable. Mark every number that you take from a table or a figure `(scanned — verify)`, not only the ones that look doubtful.

By the last chunk the notes should hold enough specific detail that an engineer could act on them and a content creator could pull hooks and angles straight from the page.

---

## Step 5: Finish

1. If the reading ran in subagents, Read `<basename>_text.md` now.
2. One Edit fills in **Summary** and **Key Takeaways** at the top, written from the chunk blocks. If a later Reading Log entry corrects an earlier block (says that a statement in it is wrong; an open question that later pages answer is not a correction), list each correction under Key Takeaways with the page it applies to. The earlier block stays as written, so the correction must be where a reader sees it first.
3. One Edit sets the status line to `complete — all M pages read` (or `complete — pages read: <ranges>` if parts were skipped by agreement).

Tell the user: "Extract saved to `<basename>_text.md` alongside the source PDF. Future reads of this document load the extract directly without re-reading."

---

## Subagents: Long Documents and Other Skills

Every PDF page read lands in the conversation as image data. Keep it out of the parent session when any of these is true:

- the document is over 80 pages
- another skill called split-pdf partway through its own work
- this session has already read other PDFs

Then the parent runs Steps 1–3 itself (text only), and hands each chunk, one at a time and in order, to a fresh `Agent` subagent (Sonnet-class or better) with the prompt below. The parent does not pause between chunks unless the user asked to review as you go. After the last chunk the parent runs Step 5.

```text
Read one chunk of a PDF and append structured notes for it.

PDF:        <path> (<M> pages) — read only pages <a>–<b>, at most 20 pages per Read call
Doc type:   <type>
Page map:   <PDF page where each chapter or appendix in this chunk starts, from the plan>
Framework:  <skill base dir>/references/extraction-framework.md (read it first)
Output:     <notes path>
            First chunk: create it from the framework's template.
            Otherwise: read it first (it is the notes so far; do not repeat them), then replace the
            marker line with your "## Pages <a>–<b>" block followed by the marker line. Never rewrite
            the file or edit an earlier block. Use the Edit tool, not a shell command or a script.
Then set the status line to "in progress — pages 1–<b> of <M>".
Leave Summary and Key Takeaways empty. Report your Reading Log entry.
```

---

## When NOT to Use

- Documents under ~15 pages: read directly with the Read tool using `pages="1-15"`
- Triage only: read pages 1–4 for abstract and introduction, then ask whether to continue

---

## Quick Reference

| Step | Action |
|------|--------|
| Acquire | Download or locate file; move it into `<basename>/` if it isn't already; never delete or overwrite it |
| Check | `<basename>_text.md` status: complete → reuse; in progress → resume or restart |
| Inspect | `pdfinfo` + `pdftotext` (text only): page count, scanned warning, document type |
| Plan | Chunks of ≤40 pages, on chapter boundaries over 80 pages; confirm once |
| Read | ≤20 pages per Read call; one appended block + status edit per chunk; no pause unless asked |
| Subagent | Over 80 pages, called by another skill, or other PDFs already read: one subagent per chunk |
| Finish | Summary + Key Takeaways; status → complete |
