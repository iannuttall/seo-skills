# Technical SEO fixes by problem

Each row is a check SEO Skill's crawler runs, with its severity. **Fix** means the evidence shows a fault. **Review** means it's only wrong if the person didn't mean it, so ask before you change anything. Numbers marked heuristic are SEO Skill's rules, not Google's.

## Indexability: which signal to use

| Problem | Severity | Right fix | Common wrong fix | Google's page |
|---|---|---|---|---|
| Page removed on purpose | none on its own | Leave the 404 or 410. Remove internal links and sitemap entries | Redirect to the home page (a soft 404). Block it in robots.txt, so the 404 is never seen | [HTTP errors](https://developers.google.com/search/docs/crawling-indexing/http-network-errors#4xx-client-errors) |
| Page removed by mistake | high (client error) | Restore it | Leave a 404 that your own links still point at | same |
| Internal link to a 404, 410, 5xx or failed URL | high | Update the link to the working URL, restore the page, or add one direct 301 | Leave the link and add a redirect chain | [Crawlable links](https://developers.google.com/search/docs/crawling-indexing/links-crawlable) |
| Made-up URLs return 2xx or 3xx (soft 404) | high | Return 404 or 410 for unknown paths. Redirect only a specific retired URL to its closest replacement | Catch-all route that renders "not found" with a 200. Sending every unknown path to one page | [Soft 404](https://developers.google.com/search/docs/crawling-indexing/troubleshoot-crawling-errors#soft-404-errors) |
| `noindex` in robots meta | medium, review | Remove it if the page should rank. A `googlebot` meta counts for Google | Remove it with JavaScript after load (Google skips rendering when the initial HTML says noindex) | [Block indexing](https://developers.google.com/search/docs/crawling-indexing/block-indexing) |
| `X-Robots-Tag: noindex` | medium, review | Remove it at the server, CDN or framework. Preview deployments often add it | Look only at the HTML, where it never shows | [Robots meta and X-Robots-Tag](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) |
| Blocked by robots.txt | medium, review | Allow important public pages. Keep blocks for paths that should never be crawled | Block a page to remove it from Google | [robots.txt intro](https://developers.google.com/search/docs/crawling-indexing/robots/intro) |
| `noindex` plus a robots.txt block | n/a | Remove the robots.txt rule so Google can read the noindex | Keep both | [Block indexing](https://developers.google.com/search/docs/crawling-indexing/block-indexing) |
| Nofollow on the page | low, review | Remove it unless the page should be isolated from link discovery | | [Robots meta](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag) |
| Sign-in page answers 200 | medium, review | Answer 401 or 403 and keep it out of the sitemap | Index a login form | [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics#use-meaningful-http-status-codes) |
| Server error (5xx) | high | Fix the app, host or CDN. Return 503 only for planned maintenance | Serve 200 error pages | [HTTP errors](https://developers.google.com/search/docs/crawling-indexing/http-network-errors) |

## Canonicals and duplicate URLs

| Problem | Severity | Right fix | Common wrong fix |
|---|---|---|---|
| Canonical invalid | high | One absolute http or https URL | A relative path, a placeholder or an empty value from a template |
| HTML and `Link` header disagree | high | Make every declaration name one URL, or remove one source | Fix the HTML and leave a header set at the CDN |
| Canonical outside `<head>` | medium | Move it into the head. Google accepts an HTML canonical only there | Add a second one in the head and leave the first |
| Canonical streamed into the body (Next.js App Router) | medium, review | Set `htmlLimitedBots` to match Googlebot when the canonical must be in the head. It can slow the first byte | Hand-write a second canonical. Trust URL Inspection's live test, whose user agent gets the head version |
| Canonical points somewhere else | medium, review | Self-canonical if this URL should rank. Otherwise point links and the sitemap at the target too | Leave links and sitemap on the non-canonical URL |
| Canonical chain | medium | Point straight at the final URL | Leave A to B to C |
| Canonical declared twice | low, review | Keep one method, or identical targets | |
| Canonical relative | low, review | Full https URL | |
| No canonical | low, review | Add self-canonicals as part of a deliberate plan for variants | Add one everywhere just to clear the warning |
| Same main content on several URLs | medium | Redirect or canonicalise to one, or make each page different | `noindex` on all of them |
| Duplicate titles or descriptions | medium | Rewrite per page. Count a group only when two or more pages are self-canonical or have no canonical | Count pages already canonicalised to another member |
| www and bare domain both serve 2xx | medium | 301 or 308 every path to one host, at the host, CDN or DNS provider | A canonical alone, with both hosts still serving |
| Page on http, or mixed content | medium | Serve https, permanently redirect http, load every resource over https | |

Google's rules: [consolidate duplicate URLs](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls), and [don't name different URLs with different methods](https://developers.google.com/search/docs/crawling-indexing/consolidate-duplicate-urls#best-practices). A canonical is a hint that Google weighs against redirects, links and the sitemap.

## Redirects and migrations

| Problem | Severity | Right fix | Common wrong fix |
|---|---|---|---|
| Redirect target's canonical names the old URL | high | Pick one URL. Make the redirect (301 or 308), canonical, links and sitemap all name it | Fix one page while a site-wide trailing-slash rule keeps the loop |
| Redirect chain (more than one hop) | medium | Edit the oldest rule to point straight at the final URL. Update links and sitemap | Add another rule on top |
| One direct redirect | low, review | Fine when the old URL must keep working. Update your own links, canonicals and sitemap to the final URL | Remove a redirect that old backlinks still use |
| Temporary redirect (302, 307) for a permanent move | fix (index check) | 301 or 308 | Leave the 302, so Google may keep the old URL |
| Many old URLs sent to the home page | check (index check) | Map each to its closest page; 404 or 410 for dropped content | One rule for everything, which Google may treat as a soft 404 |

Google follows up to 10 hops and advises going straight to the final URL. Keep redirects at least a year ([site moves](https://developers.google.com/search/docs/crawling-indexing/site-move-with-url-changes), [redirects](https://developers.google.com/search/docs/crawling-indexing/301-redirects)). For a migration: change one thing at a time, list every old URL with clicks before launch, trace the map with `npx -y seo redirect-trace --map redirects.csv`, remove staging `noindex` and `Disallow: /` on launch day, leave the old domain's robots.txt open, submit the new sitemap and keep the old one for a while, and use Change of Address only for a domain move. The [migration checklist](https://seoskill.dev/tools/seo-migration-checklist) has the full list and a map checker.

## Rendering and page size

| Problem | Severity | Right fix | Common wrong fix |
|---|---|---|---|
| Content needs JavaScript (raw under 200 characters, rendered 500 or more and 3 times larger; heuristic) | medium, review | Server-render or pre-render main content, title, canonical, robots meta and links | Assume every crawler and agent runs JavaScript |
| Crawl could reach only the start page | high | Put plain `<a href>` links in the initial HTML and publish a sitemap. Rerun with `--rendering on` | Buttons, `onclick` routing or `#/route` fragments as navigation |
| Near-empty main content (under 10 words; heuristic) | low, review | Check the body is in the server HTML. Leave deliberately minimal pages | Pad the page with words |
| HTML over 2,097,152 bytes | low; high when the first `<h1>` or `<main>` starts after the cut or in its last 10%, or over half the visible words are past it (word split heuristic) | Trim inline CSS, inline SVG and JSON before the content. Load styles and scripts as files | Measure rendered HTML, which isn't what Googlebot fetches |
| HTML over 4 KB sent uncompressed | low | Turn on gzip or brotli | |

Google: [JavaScript SEO basics](https://developers.google.com/search/docs/crawling-indexing/javascript/javascript-seo-basics), [Googlebot's 2 MB limit](https://developers.google.com/search/docs/crawling-indexing/googlebot).

## Snippets and AI features

| Problem | Severity | Right fix | Common wrong fix |
|---|---|---|---|
| `nosnippet` or `max-snippet:0` (meta or header) | medium, review | Remove it if the page should appear in AI Overviews and AI Mode. Use `data-nosnippet` on one element to hide part | Leave a site-wide `nosnippet` someone added to hide one box |

Google's [AI features](https://developers.google.com/search/docs/appearance/ai-features) only link pages that can show in Search with a snippet. [`data-nosnippet`](https://developers.google.com/search/docs/crawling-indexing/robots-meta-tag#data-nosnippet-attr).

## Sitemaps

| Problem | Severity | Right fix |
|---|---|---|
| `<loc>` on another host or `localhost` | high | Build with the production base URL, same scheme and host as the live site |
| Sitemap URL redirects, answers 401 or 403, or isn't indexed | fix (index check) | List only final, canonical, indexable 200 URLs |
| robots.txt has no `Sitemap:` line, or is HTML | medium (HTML) | Serve plain text with a `Sitemap:` line |

Limits: 50,000 URLs and 50 MB uncompressed per file. Google ignores `changefreq` and `priority`. [Build a sitemap](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap).

## Hreflang

| Problem | Severity | Right fix |
|---|---|---|
| Malformed value | low | `x-default`, or 2-letter language, optional 4-letter script, optional 2-letter region (`en-GB`, `zh-Hant`) |
| Same value repeated | low | One entry per code. If they point to different URLs, pick the right one |
| No self-reference | low | Add an entry for this page's final URL. `x-default` doesn't replace it |
| Alternate doesn't link back | medium | Give every page the same full set, generated from one source. Judge only alternates you fetched |
| No `x-default` in a set of two or more | low, review | Add one pointing at a picker or main version, if there is a right default |
| Hreflang to a redirecting, noindex or canonicalised URL | fix | List only final, indexable, self-canonical URLs |
| Cross-locale canonical | fix | Each locale self-canonical |

[Localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions). HTML tags, HTTP headers and sitemap entries are equivalent for Google. Use the one your team can keep accurate.

## Structured data

| Problem | Severity | Right fix | Common wrong fix |
|---|---|---|---|
| Invalid JSON-LD | medium | Fix quotes, commas, braces and server-inserted values | |
| Required rich-result properties missing | medium | Add them only if the page visibly shows them; otherwise drop the type | Invent values to pass validation |
| No structured data | low, review | Add a type only where it describes the page | Add Organization everywhere to clear the warning. Copy site-wide markup onto unrelated pages |
| FAQPage markup | none | Keep it if you like; Google no longer shows FAQ rich results | Add FAQPage for rich results |

What SEO Skill checks in JSON-LD: Product needs `name` and one of `review` (with a named author and a rating), `aggregateRating` (with a rating value and a positive integer count) or `offers` (with a price, or a low price and currency); BreadcrumbList needs at least two `ListItem`s with positive integer `position`, a `name` and an `item` URL (the last may omit `item`); Article, BlogPosting and NewsArticle have no required properties. Microdata and RDFa types are detected but not assessed. Passing these checks isn't eligibility: Google's [Rich Results Test](https://search.google.com/test/rich-results) is the final word, and [the policies](https://developers.google.com/search/docs/appearance/structured-data/sd-policies) require markup to match visible content.

## Pagination, facets and crawl budget

| Problem | Right fix | Common wrong fix |
|---|---|---|
| Paginated series | Unique URL per page, self-canonical per page, `<a href>` to the next page | Canonical page 2+ to page 1. Page numbers in `#` fragments. Relying on `rel="next"` and `rel="prev"`, which Google no longer uses |
| Infinite scroll or "load more" | Back it with paginated URLs linked by `<a href>` | Content only reachable by scrolling or clicking |
| Filter and sort URLs you don't need indexed | robots.txt `Disallow` on the parameters, or filters in URL fragments | `noindex` (still crawled) or canonical and nofollow alone (less effective over time) |
| Filter URLs you do want indexed | `&` separators, fixed filter order, no duplicate filters, 404 when a combination has no results | Redirect empty results to a shared "not found" page |
| Crawl budget | Only for about 1 million+ pages, or 10,000+ changing daily, or many Discovered, currently not indexed URLs: consolidate duplicates, fix soft 404s, 404 or 410 removed pages, keep sitemaps current, support 304 | `noindex` to save crawling. Using robots.txt to shift budget temporarily |

Google: [pagination](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading), [faceted navigation](https://developers.google.com/search/docs/crawling-indexing/crawling-managing-faceted-navigation), [crawl budget](https://developers.google.com/search/docs/crawling-indexing/large-site-managing-crawl-budget).

## Links and structure

| Problem | Severity | Right fix |
|---|---|---|
| More than three clicks from the home page (SEO Skill's number; Google gives none) | low | Link it from a page within two clicks, in a sentence where it helps readers |
| No internal links found (orphan) | low, review | Link it from a related page, or remove it if it shouldn't exist |
| Page with any clicks, 100+ impressions or 25+ sessions and at most one internal link | low | Add internal links from relevant pages |
