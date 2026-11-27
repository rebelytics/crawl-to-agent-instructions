# Repeat cycles and cross-crawl deltas

Reference file for the crawl-to-agent-instructions skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: when a run repeats an earlier crawl's analysis or compares two crawls

## Ongoing QA Cadence

When the site is re-crawled on a fixed cadence, repeat this analysis
cycle on each crawl. Over time:

- The first crawl catches the bulk of issues
- Subsequent crawls track whether fixes were applied and catch regressions
- New issues from ongoing development are caught early
- The instruction format stays consistent so the dev agents can process
  it predictably

Each cycle produces a new set of instructions. The scope narrows
as issues are resolved — early cycles are heavy, later cycles are
lightweight "nothing new" confirmations.

## Cross-Crawl Delta Interpretation — establish scope before comparing

Before interpreting any cross-crawl comparison, establish and state each
crawl's scope (URLs crawled) up front — ask for it if the export doesn't
carry it. Absolute link/issue counts are only comparable against a fixed
denominator: a crawl that covered more URLs will show "more" of every
issue type even when per-page health improved, so a raw increase must
never be read as a regression until the scopes are known.

- **When scopes differ, report per-page rates** (links ÷ pages crawled)
  alongside the absolute counts, and lead the delta framing with the
  scope difference.
- **Composition changes and disappearance-of-a-bucket** (an issue type
  dropping to zero) are the robust signals across crawls of different
  sizes; absolute totals are scope-dependent.
