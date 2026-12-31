# Technical SEO audit: demo.example

2026-12-31 · 15 pages crawled, 11 indexable · full crawl · score **59/100**

The score tracks progress between runs of this tool. It is not a Google metric.

## Priorities

| Severity | Issue | Affected | Owner | Effort |
|---|---|---|---|---|
| critical | Site is served over HTTP | site-wide | DevOps | M |
| high | Sitemap lists URLs that redirect or fail | 1 of 5 | Dev | M |
| high | Canonical points to a URL that cannot be indexed | 1 of 11 | Dev | S |
| high | Internal links point to 404 or 410 pages | 1 of 14 | Content | S |
| high | Noindexed pages are listed in the sitemap | 1 of 14 | SEO | S |
| medium | Different pages share a title | 2 of 11 | SEO | M |
| medium | Indexable pages have no canonical | 1 of 14 | Dev | S |
| medium | JSON-LD does not parse | 1 of 14 | Dev | S |
| medium | Structured data lacks properties Google requires | 1 of 14 | Dev | S |
| medium | Redirect chains of two or more hops | 1 of 15 | Dev | S |
| low | Basic security headers are missing | site-wide | DevOps | S |
| low | Different pages share a meta description | 10 of 11 | Content | M |
| low | Open Graph title or image is missing | 10 of 11 | Dev | S |
| low | Indexable pages with only one internal link | 9 of 12 | SEO | M |
| low | Indexable pages are missing from the sitemap | 8 of 12 | Dev | S |
| low | Deep pages have no breadcrumb markup | 2 of 11 | Dev | S |
| low | Internal links go through redirects | 2 of 14 | Content | S |
| low | Temporary redirects (302, 303, 307) on internal URLs | 1 of 15 | Dev | S |

Effort: S = under a day, M = days, L = a project.

## Findings

### Site is served over HTTP

Security · critical · affected: site-wide

**Why it matters:** Browsers mark it Not secure. HTTPS is also a ranking and canonical signal.

**Fix:** Install a certificate and 301 all HTTP URLs to HTTPS.

**Verify:** The start URL ends on https://.

- http://demo.example/

### Sitemap lists URLs that redirect or fail

Sitemaps · high · affected: 1 of 5

**Why it matters:** Wastes crawling and teaches Google not to trust the file.

**Fix:** Generate the sitemap only from 200, canonical, indexable URLs.

**Verify:** A sample of sitemap URLs all return 200 without redirects.

- http://demo.example/clearance: HTTP 404

### Canonical points to a URL that cannot be indexed

Indexing · high · affected: 1 of 11

**Why it matters:** A canonical to a redirect, error, noindexed or blocked page is a contradictory signal, and Google may choose another URL.

**Fix:** Point the canonical at the final 200, indexable URL.

**Verify:** Canonical targets return 200 with a self-canonical.

- http://demo.example/boots: http://demo.example/shoes-all returns 404

### Internal links point to 404 or 410 pages

Architecture · high · affected: 1 of 14

**Why it matters:** Users hit dead ends, and link equity is wasted.

**Fix:** Update or remove the links. 301 the old URL if it has backlinks or traffic. Fix shared templates first.

**Verify:** Recrawl shows no internal 4xx.

- http://demo.example/clearance: 404; 1 pages link to it, e.g. http://demo.example/

### Noindexed pages are listed in the sitemap

Indexing · high · affected: 1 of 14

**Why it matters:** The sitemap says 'index this' and the page says 'do not'. One of them is wrong.

**Fix:** If the page should rank, remove noindex. Otherwise remove it from the sitemap.

**Verify:** No sitemap URL carries noindex.

- http://demo.example/sandals: meta robots

### Different pages share a title

Content signals · medium · affected: 2 of 11

**Why it matters:** Google cannot tell the pages apart, and they may compete for the same query.

**Fix:** Add the differentiating attribute (exam, city, year, page number) to the title template.

**Verify:** Titles are unique among indexable pages.

- http://demo.example/blog/care-tips: "Shoe Tips" also on http://demo.example/blog/running (2 pages)
- http://demo.example/blog/running: "Shoe Tips" also on http://demo.example/blog/care-tips (2 pages)

### Indexable pages have no canonical

Indexing · medium · affected: 1 of 14

**Why it matters:** Google picks a canonical itself, which goes wrong most often with parameters and duplicate paths.

**Fix:** Add one absolute self-referencing canonical in the server-rendered &lt;head>.

**Verify:** Each page has exactly one canonical in raw HTML.

- http://demo.example/size-guide

### JSON-LD does not parse

Structured data · medium · affected: 1 of 14

**Why it matters:** Google ignores the entire block.

**Fix:** Escape quotes and line breaks; build it with a JSON encoder rather than string templates.

**Verify:** Rich Results Test reads the block.

- http://demo.example/trail-shoe: Illegal trailing comma before end of object: line 1 column 39 (char 38)

### Structured data lacks properties Google requires

Structured data · medium · affected: 1 of 14

**Why it matters:** The page is not eligible for that rich result.

**Fix:** Add the missing property, using data visible on the page.

**Verify:** Rich Results Test shows it as valid.

- http://demo.example/city-shoe: Product: missing name, offers or review or aggregateRating

### Redirect chains of two or more hops

Architecture · medium · affected: 1 of 15

**Why it matters:** Each hop costs time. Googlebot gives up after 10.

**Fix:** Point the first URL straight at the final one.

**Verify:** One hop at most.

- http://demo.example/old-sale: http://demo.example/old-sale > http://demo.example/sale-2 > http://demo.example/shoes

### Basic security headers are missing

Security · low · affected: site-wide

**Why it matters:** Not a ranking factor. They reduce the risk of the hacks that do destroy rankings.

**Fix:** Add nosniff and a referrer policy, restrict framing, and introduce CSP in report-only mode first.

**Verify:** Headers are present on the start page.

- http://demo.example/: missing: nosniff, referrer policy, CSP, frame protection

### Different pages share a meta description

Content signals · low · affected: 10 of 11

**Why it matters:** Google usually ignores boilerplate descriptions.

**Fix:** Make priority pages unique; leave the rest blank.

**Verify:** No duplicates among priority pages.

**Where:** `/*` (7), `/blog/*` (2), `/` (1)

- http://demo.example/: "About this page" also on http://demo.example/about (10 pages)
- http://demo.example/about: "About this page" also on http://demo.example/ (10 pages)
- http://demo.example/blog/care-tips: "About this page" also on http://demo.example/ (10 pages)
- http://demo.example/blog/running: "About this page" also on http://demo.example/ (10 pages)
- http://demo.example/city-shoe: "About this page" also on http://demo.example/ (10 pages)

### Open Graph title or image is missing

Social · low · affected: 10 of 11

**Why it matters:** Shared links look bare on WhatsApp, Facebook, LinkedIn and Telegram, so fewer people click.

**Fix:** Add og:title, og:image (1200 x 630, absolute URL) and og:url.

**Verify:** Facebook Sharing Debugger shows the card.

**Where:** `/*` (7), `/blog/*` (2), `/` (1)

- http://demo.example/: no og:title or og:image
- http://demo.example/shoes: no og:title or og:image
- http://demo.example/trail-shoe: no og:title or og:image
- http://demo.example/city-shoe: no og:title or og:image
- http://demo.example/size-guide: no og:title or og:image

### Indexable pages with only one internal link

Architecture · low · affected: 9 of 12

**Why it matters:** Close to orphaned: weak importance signal, and one edit removes them from the link graph.

**Fix:** Link priority pages from related pages and hubs.

**Verify:** At least three contextual links to priority pages.

**Where:** `/*` (7), `/blog/*` (2)

- http://demo.example/shoes
- http://demo.example/trail-shoe
- http://demo.example/city-shoe
- http://demo.example/size-guide
- http://demo.example/about

### Indexable pages are missing from the sitemap

Sitemaps · low · affected: 8 of 12

**Why it matters:** They can still be found through links, but you lose lastmod and index reporting for them.

**Fix:** Generate the sitemap from all indexable pages.

**Verify:** Every indexable page is listed.

**Where:** `/*` (6), `/blog/*` (2)

- http://demo.example/shoes
- http://demo.example/city-shoe
- http://demo.example/size-guide
- http://demo.example/about
- http://demo.example/contact

### Deep pages have no breadcrumb markup

Structured data · low · affected: 2 of 11

**Why it matters:** Breadcrumbs show hierarchy in results and add useful internal links.

**Fix:** Add visible breadcrumbs with BreadcrumbList.

**Verify:** Rich Results Test detects Breadcrumbs.

- http://demo.example/blog/care-tips
- http://demo.example/blog/running

### Internal links go through redirects

Architecture · low · affected: 2 of 14

**Why it matters:** Adds latency and crawl requests. Google passes signals through 301s, so this is hygiene.

**Fix:** Link straight to the final URL, starting with navigation and footer.

**Verify:** Internal links return 200 directly.

- http://demo.example/old-sale: to http://demo.example/shoes; linked from http://demo.example/
- http://demo.example/winter: to http://demo.example/boots; linked from http://demo.example/

### Temporary redirects (302, 303, 307) on internal URLs

Architecture · low · affected: 1 of 15

**Why it matters:** A temporary redirect is a weaker signal that the target should replace the old URL.

**Fix:** If the move is permanent, use 301 or 308. Leave genuine temporary ones, such as login or geo.

**Verify:** Permanent moves return 301 or 308.

- http://demo.example/winter: 302 to http://demo.example/boots

## Category scores

| Category | Score |
|---|---|
| Crawling | 100 |
| Indexing | 86 |
| Architecture | 88 |
| Sitemaps | 91 |
| Rendering | 100 |
| Performance | 100 |
| Content signals | 95 |
| Structured data | 94 |
| International | 100 |
| Security | 58 |
| Trust | 100 |
| Social | 98 |
| Accessibility | 100 |

## Page types

| Template | Pages | Indexable | Median words | Median TTFB |
|---|---|---|---|---|
| `/*` | 12 | 8 | 161 | 0.00 s |
| `/blog/*` | 2 | 2 | 162 | 0.00 s |
| `/` | 1 | 1 | 176 | 0.00 s |

## Crawler access to the start page (robots.txt)

| Crawler | Used for | Allowed |
|---|---|---|
| Googlebot | Google Search, AI Overviews, AI Mode | yes |
| Google-Extended | Gemini training and grounding control; no effect on Search | yes |
| Bingbot | Bing and Copilot | yes |
| OAI-SearchBot | ChatGPT search results | yes |
| ChatGPT-User | ChatGPT user-triggered fetches | yes |
| GPTBot | OpenAI model training | yes |
| Claude-SearchBot | Claude search results | yes |
| Claude-User | Claude user-triggered fetches | yes |
| ClaudeBot | Anthropic model training | yes |
| PerplexityBot | Perplexity results | yes |
| Applebot-Extended | Apple model training | yes |
| CCBot | Common Crawl | yes |

## Not covered by this crawl

| Area | Where to get it |
|---|---|
| Real-user Core Web Vitals (LCP, INP, CLS) | CrawlKernel speed check, or Search Console > Core Web Vitals |
| Index status, manual actions, Google-selected canonicals | Search Console |
| What Googlebot actually crawls | CrawlKernel log check with server or CDN logs |
| Content after JavaScript runs | CrawlKernel rendering check |
| Backlinks and redirects for lost link equity | Search Console links report, Ahrefs or similar |
