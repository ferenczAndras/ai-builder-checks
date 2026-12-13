# The claims ledger, with an archived copy of every source

Anything that asserts a fact (a script, a post, an article, a deck) is written from a ledger: one row per claim, each
with its source. If a sentence has no row, it is opinion or framing, and it should read like one.

## One row per claim

| id | claim | source (publisher, title, link) | the exact words in the source | as of | confidence | archived copy |
|---|---|---|---|---|---|---|
| c1 | ... | ... | "..." | 2026-12 | high | where the saved copy is |

## The rules

- **One claim per row.** The quote is copied from the source, not paraphrased.
- **A number, a date, a direct quote or a named study** needs its exact words and its source. A number without an
  as-of date is not a claim.
- **Confidence:** high (a primary source, recent), medium (a reputable secondary source), low (needs a second source;
  never asserted until it has one).
- **"Unknown" is an allowed answer.** A claim the sources cannot support is dropped, not softened.
- **The writer tags each factual sentence with its row id.** The reviewer checks every tag, and every untagged sentence
  that states a fact.
- **A hook needs its row too.** An opening line that states a statistic, a count, a price or a result names its row. No
  row, no hook, however good it sounds.

## Keep an archived copy of every source

Pages change. A study gets a correction, a policy page is rewritten, a post is deleted after your piece goes out. The
claim stays in your piece; the page it stood on does not. So when a row goes in, save the page as it was that day and
write where the copy is.

- **The thorough way:** a self-hosted [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) (MIT). Point it at a link
  and it keeps the page as HTML, a PDF, a screenshot and a WARC file in plain folders you own. Note that it can also
  submit each link to a public archive by default: fine for public pages, switch it off for anything private.
- **The light way:** a Wayback Machine snapshot link, saved the same day.
- **Either way:** the row says where the copy is, and the copy's date matches the row's "as of".

## When you check a draft

1. Every factual sentence has a row id.
2. Every row has its quote, its date and its archived copy.
3. Nothing in the draft is stronger than its row: a "may" in the source stays a "may".
4. A missing source goes back to research; a stretched claim goes back to the writer, who cuts it rather than defends
   it.
