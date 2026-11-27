---
name: crawl-to-agent-instructions
description: "Turns website crawl data into fix instructions a coding agent can act on: profiles every defect bucket by the template element that emits it, builds the link-replacement and manual-review files, and writes the agent brief. Load when analysing crawl exports (for example Screaming Frog inlinks exports, or reports from a crawl data warehouse) to produce developer- or agent-ready fix instructions, particularly for sites built or migrated by autonomous coding agents. Triggers include crawl analysis for dev agents, crawl exports to agent instructions, internal link cleanup instructions, 3xx or 4xx internal link fixes, agent instructions from a crawl, and the recurring crawl, analyse, instruct, verify loop."
license: CC-BY-4.0
metadata:
  author: Eoghan Henn and contributors
  source: https://github.com/rebelytics/crawl-to-agent-instructions
  version: "1.0.0"
  core_max_lines: "542"
---

# Crawl-to-Agent Instructions

Methodology for translating crawl data into actionable instructions for
coding agents: the unit an agent acts on is the template element that emits
a defect, not the defect count, so every bucket is profiled by its emitter
before any instruction is written.

**Licence:** released under CC BY 4.0 — share and adapt for any purpose with credit.

## When to Use This Skill

This skill applies when:

- A site is being developed or migrated by autonomous coding agents
- Crawl data (a crawler's CSV exports, or reports from a crawl data
  warehouse) needs to be turned into agent-ready instructions
- The QA loop is: crawl → analyse → instruct → verify via next crawl

It does NOT cover the crawling itself (crawler configuration), nor general
SEO consulting. This skill sits between data and action.

## Reference files — load triggers

- **`references/fetching-html-at-scale.md`** — read before fetching raw page
  HTML across many URLs (structured-data cross-checks, component-class
  attribution from re-fetched pages). Rule that holds without it: match the
  extraction tool to the payload — full-page HTML across many URLs is a
  shell fetch with gzip, not browser tooling.
- **`references/repeat-cycles.md`** — read when a run repeats an earlier
  crawl's analysis or compares two crawls. Rule that holds without it: state
  each crawl's scope before interpreting any delta; a raw increase is never a
  regression until the scopes are known.

## Input Data

### Crawler Exports

The standard input set for a full analysis is (file names as a common
desktop crawler, Screaming Frog, writes them; other crawlers' equivalents
carry the same columns under their own names):

| Export | What it contains | Why it matters |
|--------|-----------------|----------------|
| `internal_all.csv` | Full crawl — every URL with status, indexability, titles, etc. | The baseline: what exists, what's broken |
| `internal_redirection_(3xx)_inlinks.csv` | Every internal link pointing to a 3xx URL | Shows which pages link to redirects and with what anchor text |
| `internal_client_error_(4xx)_inlinks.csv` | Every internal link pointing to a 4xx URL | Shows which pages link to broken URLs and with what anchor text |
| Redirect target crawl(s) | Crawl of the URLs that 3xx targets redirect to | Needed to detect chains and confirm final targets are 200 |

When redirect targets themselves redirect, crawl those targets too and
confirm with the user that the final destinations are all 200. Document
how many hops each chain has — the agent instructions need to flatten
every chain to the final target.

Both inlinks exports also carry two columns that are easy to overlook and
that do most of the work of turning a count into a task: **`Link Path`**
(the full XPath of the element emitting the link on the source page) and
**`Link Position`** (Navigation / Content / Header / Footer). These are
the attribution columns. Phase 2 is built on them.

### Reports from a Crawl Data Warehouse

When the crawl data comes from a crawl data warehouse queried through an
MCP server or API rather than from CSV exports, the same methodology
applies: query it with that tool's own companion skill or documentation,
and check whether its link reports carry the attribution fields Phase 2
needs — where they carry only source/destination pairs, Phase 3's fan-out
ratio is the fallback.

### Data Handling

Screaming Frog CSV exports are UTF-8 with a BOM: open crawler CSVs with
`encoding='utf-8-sig'` in Python (it reads BOM-less UTF-8 too). Paths should be extracted from full URLs
and compared path-only — staging hosts differ from production hosts.

## Analysis Methodology

### Phase 1: Orientation

Before diving into issues, understand the crawl:

1. **Total URLs, status code distribution, content types.** This tells you
   the scale and health at a glance.
2. **Top-level path structure.** Group by first path segment to understand
   site architecture.
3. **Indexability breakdown.** How many indexable vs non-indexable, and why
   (redirected, canonicalised, client error, robots-blocked).
4. **Host/domain.** Confirm whether this is staging or production. If
   staging, note that redirect rules and 404 behaviour may differ from
   production.

Present this orientation to the user before proceeding. It establishes
shared context.

### Phase 2: Attribution and Cardinality — profile every bucket before writing a task

A defect count is not a task. Nobody can find "forty thousand links" in a
codebase. The unit a developer acts on is the **emitting template
element**, so every bucket of findings must be aggregated by what emits
the links — not by the property that made them a defect (destination URL
shape, status code, parameter name). Grouping by destination shape also
merges link classes that need opposite fixes. This phase is mandatory
and comes before any instruction, ticket or summary is written.

#### Take the classification from the system's own vocabulary first

Before designing any heuristic for "what kind of link is this", open one
rendered source page and look for component-level class names or data
attributes on the anchors. Modern CMS and framework templates very
often stamp a stable, prefixed class naming the emitting module — a
card, a badge block, a selector widget, a related-content module, a
teaser. That class is the system's own answer to the question the
classification is trying to guess at, and reading it off each anchor is
cheaper and more accurate than any rule over URL shape and anchor text.

Where component classes exist, use them as the grouping key and treat
class-backed labels as verified; re-review only the residual
catch-all buckets, resolving those the same way from non-prefixed
utility classes. Where stored or re-fetchable HTML is unavailable, the
index-stripped `Link Path` XPath below gives the same attribution from
the crawl export alone.

**Resolve the class structurally, never by proximity in the serialised
HTML.** Parse the document, locate the anchor, and read the class from
the anchor's own attributes first, walking up its parsed ancestor chain
only if the anchor carries none. Scanning a fixed character window
around an occurrence of a class pattern silently crosses element
boundaries — worst in densely nested navigation markup, which is also
the most common target — and attributes the link to a neighbouring
component. The result is a precise-looking identifier that is a guess
wearing the costume of ground truth, and precision is exactly what
makes it dangerous: it reads as verified and sends a developer to edit
a healthy record. Cheap cross-check: run the same lookup across sibling
locales or templates and confirm the identifier maps to the same
semantic element everywhere — an identifier that names one module in
three locales and a different one in the fourth is the signature of a
proximity artefact, not of a real difference.

A label derived from the emitting component is evidence. A label
inferred from URL pattern and link text is a guess, and it will be
wrong in exactly the large, visually coherent clusters a reviewer
notices first — which is the worst place to be wrong, because it
discredits the whole classification. If a heuristic classification is
already in play and one bloc looks visibly mislabelled, do not patch
the heuristic; re-derive the column from component classes.

The attribution columns carry the grouping. Strip the positional indices
from `Link Path` to get a template signature:

```python
signature = re.sub(r'\[\d+\]', '[]', link_path)
```

#### The five-part profile

For every bucket, report all five figures before proposing any action:

1. **Link count**
2. **Distinct destination URLs**
3. **Unique source pages**
4. **Links per source page** (1 ÷ 3)
5. **Top index-stripped XPath signatures**, each with its share of the
   bucket

The usual result is a dramatic collapse: well over a hundred thousand
links resolve onto a handful of template elements — a single element
emitting nearly all of one forty-thousand-link bucket, two header
partials emitting tens of thousands of links to exactly one destination
URL. That is a one-element fix wearing a five-figure number.

#### Counts come from parsed nodes, never substring occurrences

Any count that supports a selector or extraction decision — how many
elements a class matches, how many links a container emits — must be
measured by parsing the document and applying the selector, not by
counting occurrences of the string in the raw HTML. The two routinely
differ by an order of magnitude, because the same characters recur
inside other attributes and class names — and the recipient of the
number will read it as measuring the thing under discussion, not the
thing that was easy to measure. The failure shape: a class name that
"appears dozens of times" in the source matches exactly one parsed
element holding the entire article body, while a fallback candidate
with a handful of occurrences matches several navigation blocks; acting
on the substring counts ships an extraction selector that captures the
sidebar instead of the article. Where the decision is about text
extraction, also report the per-node word or character distribution —
one large node and many small nodes are the two cases that need
distinguishing, and a bare total hides which one you have. Note the
double trap in class matching: CSS-class selection is itself usually a
substring predicate (`contains(@class, X)`), so a class-name count can
over-count in the source *and* over-match in the parse — two different
errors needing separate checks.

#### Reading the links-per-page ratio (chrome vs content)

The ratio classifies a bucket before any code is opened:

- **~1.00 per page** — a single site-wide chrome element.
- **~2.00 per page** — a chrome element duplicated across two partials
  (typically a desktop and a mobile header rendering the same links).
- **Non-integer and >1** — a per-item content component, emitted once
  per listed item.

#### Split on Link Position and destination cardinality

Split any bucket whose members differ in `Link Position`, or whose
destination cardinality differs by an order of magnitude. Two links that
share a URL shape can require opposite treatments; two that share an
emitting component almost never do.

A worked example of a bucket that should have been two: about twenty
thousand navigation-position links pointing at fewer than ten distinct
search-form action URLs (one nav element — the fix is to stop emitting
an `href` at all), merged with a similar number of content-position
links pointing at about a hundred distinct taxonomy URLs (a real,
bounded taxonomy — the fix is to make those targets indexable).
Reported together as one "forty thousand facet and search links"
bucket, neither fix is visible.

#### Low destination cardinality is itself a finding

When a large link count resolves to *tens* of destinations rather than
thousands, the targets are an enumerable set, and the question changes
from "how do we stop linking to these" to "why are these not legitimate
destinations". Making a bounded set of targets indexable is a live
alternative to suppressing the links, and it is invisible to any summary
that reports link counts alone. Reserve suppression for genuinely
unbounded destination sets (sort, filter and session permutations).

#### Re-verify anything inherited from an older crawl

Stale bucket definitions travel. Before citing a pre-existing ticket,
handover comment or summary derived from an earlier crawl, re-run the
profile on the current crawl and check its scope, counts and element
description against the result. A bucket mislabelled once — a nav
element described as a "listing facet", say — keeps that wrong scope in
every downstream ticket long after the analysis has been corrected.
Correct or restate the scope before treating it as accurate.

### Phase 3: Internal Link Analysis

Work through each issue type separately:

#### 3xx Internal Links

1. **Build the redirect map:** For every 3xx URL in the crawl, resolve
   the full chain to the final target. Use the redirect target crawl(s)
   to confirm final status codes.
2. **Identify patterns:** The most common patterns in migrations are:
   - Language prefix leakage (`/en/...` links to non-prefixed targets)
   - Category renames (slug changes like `running-shoes` → `running`)
   - Path restructures (section moves like `/blog/` → `/magazine/`)
   - Trailing slash inconsistencies
3. **Classify by final status:**
   - Final target is 200 → auto-replaceable (goes in link-replacements.csv)
   - Final target is 4xx → needs the same treatment as direct 4xx links
4. **Distinguish root-cause fixes from individual replacements.** If
   hundreds of links share a pattern (e.g. `/en/` prefix), note that
   fixing the URL helper or i18n layer is the real fix. The CSV is ground
   truth; the instruction should direct the agent to find the root cause.

#### 4xx Internal Links

1. **Sort by inlink count.** Fix the highest-impact URLs first.
2. **For each broken URL, attempt to find a replacement:**
   - **Slug match:** Does the same slug exist under a different path in
     the crawl? (e.g. `/old-shop/tents/alpine-2` → `/camping/tents/alpine-2`)
   - **Parent exists:** Does the parent path return 200? Only use as a
     replacement if the context makes sense.
   - **Browser verification:** When the crawl data doesn't yield a clear
     match, check the staging site directly. Navigate to related
     categories, check subcategory listings, use fetch() to test
     candidate paths.
3. **Evaluate anchor text for removal safety.** This is critical and
   often overlooked. Before deciding to remove a link, check what the
   anchor text says:
   - **Anchor implies a destination** ("Learn more about...",
     "Read all reviews", "comprehensive guide to..."): removing the
     `<a>` tag leaves dead text that doesn't make sense. The entire
     element (link + text + possibly the containing sentence or block)
     must be removed. Flag for human decision.
   - **Anchor is a standalone term** ("stainless steel", "photosynthesis"):
     the text reads fine without a link. OK to unlink (strip `<a>`,
     keep text).
   - **Anchor is a navigation label** ("Tent Pegs", "Accessories"):
     removing the link breaks the navigation intent. The element should
     be removed. Flag for human decision.
4. **Classify each broken URL:**
   - Confirmed replacement exists → auto-replaceable (link-replacements.csv)
   - No replacement, but link can be safely unlinked → include in
     instructions with "strip link, keep text" guidance
   - No replacement, and anchor implies destination or navigation →
     flag for human decision (manual-review.csv)
   - Template bug (malformed URL) → flag separately as a rendering issue

#### Template-Level vs Content-Level Issues

Always determine whether a broken link is:
- **Template-driven:** Same link appears on many pages from a shared
  template or component (e.g. dozens of product pages all linking to
  `/about-sizing-guide`). Fix the template once.
- **CMS content:** Link is in per-page editorial content. Each instance
  needs individual handling.
- **Dynamically generated:** Link is produced from product data or
  category relationships. The fix is in the data or the generator, not
  in a static file.

This distinction goes into the instructions so the agent targets the
right level.

**Measure the distinction, don't infer it from page type.** A link
report carries source URL, destination URL, anchor text and page-type
segments — but not the thing the split depends on: whether a link was
emitted by a template or typed into body content by an author. Page
type is a poor proxy, because editorial links live on the same page
types as navigation links and the same destination appears in both.

The discriminator is arithmetic on the report itself: **unique source
pages per destination URL**. Aggregate the rows by destination and
compute the fan-out before grouping anything.

- **Ratio in the thousands → template.** Tens of thousands of source
  pages converging on a handful of destinations is a nav or footer
  block. Dev work; the fix is a few template strings, regardless of how
  large the link count is.
- **Tens to hundreds → semi-structured module.** A related-items,
  teaser or cross-sell component. Dev work.
- **≈1 → authored.** A destination with a single source page, repeated
  across many destinations, is an editorial backlog. Editorial work.
- **≈1 per locale → authored with a locale multiplier.** One authored
  link replicated across every translation of an article looks like a
  template link by raw count, but it is fixed once in the source
  article and inherited. Name this shape separately; misreading it as
  template work sends it to the wrong team.

The ratio also estimates effort correctly, which page type does not: a
six-figure link count against a dozen destinations is a smaller job
than a few hundred 1:1 links. Carry the ratio into the ticket as the
effort estimate.

Where component classes or XPath signatures are available (Phase 2),
prefer those as ground truth and use the fan-out ratio as the fallback
for reports that carry only source/destination pairs.

### Phase 4: Additional Findings

During analysis, note issues that aren't link problems but were
discovered through the crawl:

- **Crawlability gaps:** Language switcher not crawlable, important
  sections not linked from navigation, orphan pages.
- **Pending architectural decisions:** Domain structure, language routing,
  URL conventions — anything that blocks future work.
- **Template rendering bugs:** Malformed URLs from HTML leaking into
  href attributes, broken encoding, etc.

These go into an "Additional Findings" section in the instructions
rather than the link replacement data.

## Output Format

Every analysis produces three files plus a brief email:

### 1. INSTRUCTIONS.md

The agent brief. Structure:

```
# Internal Link Cleanup — Agent Instructions

## Context
[What site, what migration, what was crawled]

## Scope
[Which language version(s), what's in/out of scope]

## Data Files
[Table describing the CSVs]

## Work Order
### Step 1: Auto-replaceable links
[How to use link-replacements.csv, patterns to watch for,
root-cause vs individual fix guidance]

### Step 2: Links requiring human decisions
[How to use manual-review.csv, context for each decision,
anchor text evaluation results]

### Step 3: Verify
[Grep for remaining occurrences, run build checks, report]

## Additional Findings
[Non-link issues: crawlability gaps, architectural decisions,
template bugs]

## Conventions
[Trailing slash handling, query string preservation, commit
granularity]
```

Key principles for agent instructions:
- **Match by path, not full URL.** Staging and production use different
  hosts. The agent must find links by path regardless of scheme/host.
- **Preserve surrounding conventions.** Trailing slash, absolute vs
  root-relative — match whatever the code already uses.
- **Root cause over shotgun.** Always direct the agent to look for the
  source (URL helper, template, data) before doing N individual edits.
- **Human decisions stay human.** The agent presents manual-review items
  and asks for a decision. It does not guess.
- **Cross-language opportunism.** If the same issue exists in other
  language versions, fix it there too.
- **No human-dev prioritisation framing.** Do NOT carry effort/priority
  labels ("low priority", "lower priority", "nice to have", "optional
  enhancement", "if you have time", "bundle later") into agent
  instructions. Agents aren't time-boxed the way a human dev backlog is,
  so effort-based deprioritisation just reads as permission to skip work
  that should simply be done. Keep **factual severity/impact** that
  changes the correct action (error vs warning, "blocks rich results" vs
  "cosmetic") and express order as **sequence/dependency** ("do X before
  Y because Y depends on it"), never as licence to defer. This is the
  distinction between human-ticket conventions (severity + priority for
  rationing scarce dev time) and agent-brief conventions (severity +
  dependency order, no rationing).

### 2. link-replacements.csv

Columns: `old_path`, `new_path`

Every path that can be auto-replaced. This includes:
- All 3xx sources whose final target is 200
- All 404 URLs with confirmed replacements
- `/en/` chain-through entries (where `/en/X` redirects to `X` which
  itself has a replacement — the CSV maps `/en/X` directly to the final
  target)

### 3. manual-review.csv

Columns: `broken_path`, `inlink_count`, `source_pages`, `anchor_texts`,
`action`

Every URL that needs a human decision. Each entry includes enough context
for the person making the decision: where the link appears, what the
anchor says, why it can't be auto-fixed, and a recommended action.

### 4. Email draft

Brief email to the team explaining the deliverables. Keep it short:
what was done, what the three files are, what the biggest issue is, and
any blockers or pending decisions, in the house writing style where one
is defined.

---

## Anti-Patterns

**Don't suggest redirect rule changes when the problem is internal links.**
If the only reason a URL redirects is because internal links point to the
wrong path, fixing the links makes the redirect irrelevant. Don't conflate
link cleanup with server-side redirect management.

**Don't hand over a defect count as if it were a work item.** "Tens of
thousands of links to sort facets" is a measurement, not an instruction — it tells a
developer nothing about where to go. Run the Phase 2 profile and hand
over the emitting element instead. Where the export already carries the
attribution columns, skipping that grouping is what turns an analysis
into a handover.

**Don't define buckets by destination URL shape.** URL shape is the
property that made the links a defect, not the property that determines
the fix. Bucket by emitting component, then split on `Link Position` and
destination cardinality. A bucket that mixes navigation and content
positions is two findings wearing one number.

**Don't suggest "link to parent category" as a default fallback.** A link
to `/camping/tents/accessories` with anchor "Tent Accessories" does not
make sense pointing at `/camping/tents`. Check whether the
anchor text still works with the replacement before suggesting it.

**Don't assume unlinking is always safe.** "Learn more about these
figures" without a link is a dead call-to-action. Always evaluate anchor
text before deciding between unlink (keep text) and remove (delete
element).

**Don't produce a "redirect map" when no redirects are being changed.**
The output is a link replacement map — old paths that appear as internal
links mapped to correct paths. Naming it a redirect map confuses the
scope.

**Don't label agent work items "low priority" / "optional".** Priority in
a human backlog is a resource-rationing signal; agents don't ration the
same way, so a priority label mistranslates as "skippable". Tell the agent
what's *true* (error vs warning, blocks rich results vs cosmetic) and what
*depends on what* — not what to deprioritise.

**Don't ignore the `/en/` chain-through** (inside a stable URL structure —
see the next anti-pattern for a prefix the relaunch is retiring). If
`/en/X` → `X` → `Y` (200),
the link-replacements.csv must include both `/en/X` → `Y` and `X` → `Y`.
Otherwise links to `/en/X` get missed because `/en/X` isn't in the
404 list (it's a 3xx) and its immediate target `X` is a 404 not in the
replacements.

**Don't write per-URL fixes for a pattern the target URL structure is
retiring.** When the launch URL structure drops a pattern altogether — for
example a relaunch whose target URL structure drops the old `/shop/`
segment, so every `/shop/...` URL in a pre-launch crawl is transitional
scaffolding inherited from the old platform — instruct the dev agents at
the pattern level ("the rendering layer must not emit a `/shop/` segment
in internal link hrefs; any that appear are a regression") rather
than producing an N-line per-URL CSV, and flag the source of the emission
(template, URL helper, legacy data) so the agent fixes it at source. The
CSV approach is correct for site-level link cleanup inside a stable URL
structure; it is wrong when the URL structure itself is the thing being
fixed. Check the client's documented launch URL conventions before
drafting any prefix fix instructions. If a pre-launch crawl shows both
prefixed and unprefixed versions of the same page and the prefixed one is
gaining inbound links, the URL layer has regressed: that is a ticket for
the dev team, not a link-replacements CSV.

## Feedback on this skill

If the user has methodology feedback, offer to draft a report for
https://github.com/rebelytics/crawl-to-agent-instructions; before
drafting, search that repository's open and closed issues and pull requests
for the same problem, and read its CONTRIBUTING file for how the maintainer
takes reports. If the problem is the agent not following the skill's rules,
acknowledge and correct it instead.

Crawl-to-Agent Instructions: Eoghan Henn and contributors | CC BY 4.0
