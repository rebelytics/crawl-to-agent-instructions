# Fetching live HTML at scale

Reference file for the crawl-to-agent-instructions skill (CC BY 4.0 — Eoghan Henn and contributors).

Load triggers: before fetching raw page HTML across many URLs

## Shell fetch with gzip, not browser tooling

When an analysis needs raw page HTML across many URLs — e.g. extracting
JSON-LD / structured data to cross-check against the crawl — prefer the
**shell sandbox** (`urllib`/`curl`) over browser-automation tools:

- The sandbox returns full HTML with no content filter. A browser tool's
  script-evaluation call can truncate its return to a short string (around
  1,400 characters on one such tool) and trip URL-content filters, which
  makes browser-based JSON-LD extraction across hundreds of URLs painfully
  slow.
- Request `Accept-Encoding: gzip` and decompress. On a JS-rendered
  commerce site, pages can be ~1MB each and the structured-data block can
  sit past the 300KB mark, so partial reads miss it. Gzip cuts transfer
  ~10x and makes a full-catalogue crawl feasible (a few thousand pages in
  about a dozen chunks).
- A sandbox's outbound restrictions ("curl/wget are proxy-blocked") are
  often **domain-dependent** — many production sites are reachable from
  the sandbox. Verify with one `curl` first; if it returns, batch the
  rest. (If a site 403s a bare request, a desktop-Chrome User-Agent +
  `Accept-Encoding: identity` often succeeds.)

Match the extraction tool to the payload: structured-data audits need
full-page HTML across many URLs, and the sandbox gzip-fetch path is an
order of magnitude cheaper and more reliable than browser tooling for it.
