# split-pdf

split-pdf reads a long PDF into a structured notes file saved next to it, built for implementation briefing and content creation.

---

## What was measured (November 2026): whole reads against small rounds

Tests used Claude Opus 5.5 and Claude Sonnet 5.5 on Gentzkow, Shapiro & Sinkinson (2014), the 42-page example paper from the upstream skill. Questions were fact questions with known answers, spread evenly across the first, middle and last parts of the text. Each result is one run.

| Test | Opus 5.5 | Sonnet 5.5 |
|---|---|---|
| Pages 1–20 read in one call, then 21 questions from memory | 21/21 | 21/21 |
| Pages 1–20 read as 4-page rounds with pauses, notes written; fresh agent answers from the notes only | 21/21 | 21/21 |
| All 42 pages read in three calls (≤20 pages each, about 63k tokens), then 30 questions from memory | 30/30 | 30/30 |
| All 42 pages as 12-page rounds with notes; fresh agent answers 30 questions from the notes only | 30/30 | 30/30 |

- **Cost.** Reading all 42 pages once used about 64k new cache tokens. The 12-page rounds with notes used 398k–1.2M. For 20 pages: about 66k read once with notes written once, against 163k–386k as rounds. The extra cost came with the extra turns and edits, not with the reading.
- **Accuracy.** Checking every number in the notes against the paper's text layer found no invented numbers. The numbers not in the text were values read off charts and values the model computed itself, which is why the precision rule marks both.
- **Model.** In an earlier 96-page test, a smaller model was less accurate and used about three times the tokens, which is why subagent readers should be Sonnet-class or better.
- **Resume.** An interrupted run resumed from its own status line with no notes lost.

## What was measured (December 2026): the chunk loop

Five single runs. Readers were subagents that had only `SKILL.md`; a second agent answered fact questions from the notes alone. Each row is one run, so read the scores as examples, not as rates.

| Run | Reader | Score from notes | New cache tokens (reader) |
|---|---|---|---|
| 42-page paper, chunks 40 + 2 | Sonnet 5.5 | 25/30 | about 100k |
| 42-page paper, chunks 21 + 21 | Opus 5.5 | 27/30 | about 101k |
| Pages 1–20 as an image-only scan | Sonnet 5.5 | 15/16 | about 63k |
| 42-page paper, stopped after chunk 1, then resumed | Sonnet 5.5 | 28/30 | 54k + 70k |
| 95-page report, three chapter chunks, one subagent each | Sonnet 5.5 | 28/30 | about 263k in total |

- **Cost.** A 42-page read with notes costs about 100k new cache tokens, against 398k–1.2M for the 12-page rounds measured in November.
- **Accuracy.** No invented number in any run. The misses on the paper were the same three footnote facts each time, which is why footnotes are now named in the extraction framework.
- **Resume.** The second reader started at page 22; the first block was unchanged byte for byte; no block was missing or repeated.
- **Scan.** The reader detected the scan and used one 20-page chunk. It marked only one number `(scanned — verify)`; the rule now says every number from a table or figure.
- **Page images.** Each Read call on PDF pages returned one image per page and a one-line text label, so every page read does land in the conversation as image data.

**Not measured:** the current version beyond one check run; repeat runs; a degraded real-world scan; documents over 95 pages; many PDFs in one session; an interrupt in the middle of a write; whether a pause catches errors.

---

## What the design takes from that

**Chunks of up to 40 pages.** Small rounds bought no accuracy at 42 pages and cost 6–20x the tokens. A chunk is two Read calls at the tool's 20-page limit, which is the largest step that was tested clean. Scanned PDFs use 20-page chunks because their pages are heavier and were not tested.

**Append-only notes.** Each chunk adds one block and one status-line edit. The 12-page rounds edited many sections of the file every round, and every edit is another turn. How much of the measured cost was the edit count was not isolated; this is the cheapest way to remove it. Appending also means a failed write can never damage earlier notes, and a subagent never needs to rewrite another's work.

**No pause by default.** The pause was never shown to catch an error, and each one costs a turn and the user's attention. One confirmation of type and plan up front covers the decision that is the user's to make. The pause is still there for anyone who asks.

**Summary and Key Takeaways last.** Chunk blocks record what each part of the document says. The synthesis is written once, from all of them, and points back into the blocks by page.

**One loop for every length.** A book is more chunks, not a different process. Over 80 pages the chunks follow chapters, because a chapter is the natural unit for notes, and each runs in a subagent, because 300 pages of page images do not fit in one context.

**Page tags on numbers and quotes only.** Those are the claims a reader spot-checks. Tagging every claim costs output on each one and adds little.

---

## The upstream skill's reasoning

The upstream skill, written for Opus 4.5 with a 200k window, read 4 pages at a time because a 40-page paper could exceed the input limit and kill the session, and because attention over a long document favoured the start and end. Neither appeared in the November 2026 tests up to 42 pages. The risk that remains is cumulative: many PDFs, long ones, or image-heavy ones in one session.

---

## Why inspection is text-only

`pdftotext` and `pdfinfo` (poppler) are used only to inspect the PDF: page count, text density (to warn about scanned PDFs), title-page text, and the table of contents. Inspection puts no page images into context, which lets the parent session plan the read before handing it to subagents. The reading itself uses the Read tool on the original PDF, because the text layer alone loses figures and garbles tables.

---

## Why a persistent extract and a status line

A deep read costs minutes and tens of thousands of tokens. `<basename>_text.md` is written next to the source PDF from the first chunk on. A complete extract loads directly at Step 2. An in-progress one means a read was interrupted, and the status line says which page to resume from.

---

## Why Subagents

Each PDF page read in a conversation stays there as image data; a 35-page paper adds roughly 10–20 MB. After a few papers, or one long one, that can hit API request size limits (the raw payload, not the token limit). In a subagent the images are discarded when the chunk is done, and the parent reads only the notes. This was not re-tested in November 2026.

---

## Limitations

- **Notes can repeat themselves** across chunk blocks when a document revisits a theme.
- **A dimension can be spread over several blocks.** Key Takeaways is the index; nothing merges the blocks.
- **Best for documents worth reading carefully.** For triage, read only pages 1–4 (usually the abstract and introduction).
