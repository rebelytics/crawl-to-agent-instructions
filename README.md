# crawl-to-agent-instructions

Open-source skill that **turns website crawl data into fix instructions a coding agent can act on**: it profiles every defect bucket by the template element that emits it, builds the link-replacement and manual-review files, and writes the agent brief. The unit an agent acts on is the template element that emits a defect, not the defect count, so every bucket is profiled by its emitter before any instruction is written. Load it into any MCP-capable AI agent (Claude, Cursor, Codex, n8n, etc.).

Part of the [Open Skill Library](https://github.com/rebelytics/one-skill-to-rule-them-all/blob/main/OPEN-SKILL-LIBRARY.md), the open-source agent skills maintained with Task Observer.

## When it triggers

When analysing crawl exports (for example Screaming Frog inlinks exports, or reports from a crawl data warehouse) to produce developer- or agent-ready fix instructions, particularly for sites built or migrated by autonomous coding agents. Triggers include crawl analysis for dev agents, crawl exports to agent instructions, internal link cleanup instructions, 3xx or 4xx internal link fixes, agent instructions from a crawl, and the recurring crawl, analyse, instruct, verify loop.

## What this repo contains

- `SKILL.md` — when to use the skill, the input data (crawler exports, crawl data warehouse reports, data handling), the analysis methodology (orientation; attribution and cardinality — the five-part profile, parsed-node counts, the links-per-page ratio, the Link Position split; internal link analysis for 3xx and 4xx links, template-level vs content-level; additional findings), the output format (`INSTRUCTIONS.md`, `link-replacements.csv`, `manual-review.csv`, the email draft), the anti-patterns, and the pointer list for the reference files.
- `references/fetching-html-at-scale.md` — fetching raw page HTML across many URLs for structured-data cross-checks and component-class attribution: match the extraction tool to the payload.
- `references/repeat-cycles.md` — repeating an earlier crawl's analysis or comparing two crawls: state each crawl's scope before interpreting any delta.
- `LICENSE` — CC BY 4.0.

## Install

Install the whole skill directory — `SKILL.md` and `references/` must travel together — into your MCP-capable agent's skills directory, following the client-specific path, and restart the client.

## Contributing

Open an issue or a PR at [github.com/rebelytics/crawl-to-agent-instructions](https://github.com/rebelytics/crawl-to-agent-instructions).

## Credits

- Original author: [Eoghan Henn](https://www.rebelytics.com) / [LinkedIn](https://www.linkedin.com/in/eoghanhenn)

## License

CC BY 4.0 — the licence text is in [LICENSE](./LICENSE): the full legal code, unmodified, as Creative Commons publishes it; the [human-readable summary](https://creativecommons.org/licenses/by/4.0/) says what it allows. Use it, fork it, adapt it, monetise it. Keep the attribution.

Copyright (c) 2026 Eoghan Henn / rebelytics.com
