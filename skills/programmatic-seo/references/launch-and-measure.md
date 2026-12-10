# Launch and measure a page set

## Before launch

- [ ] Each page type has its own sitemap file, listed in a sitemap index and in robots.txt. At most 50,000 URLs or 50 MB uncompressed per file, per Google's [sitemap guide](https://developers.google.com/search/docs/crawling-indexing/sitemaps/build-sitemap). SEO Skill's site starter writes files of up to 5,000 URLs.
- [ ] Every sitemap URL returns 200, declares itself canonical and has no `noindex`. A variant that missed the data floor is not built, so it isn't in any sitemap.
- [ ] One URL form everywhere: the same host, trailing slash rule and lowercase path in links, canonicals and sitemaps.
- [ ] Each hub is a real page with its own data and links to its pages. Every page is within three clicks of the home page (SEO Skill's rule).
- [ ] Titles and descriptions are unique. `npx -y seo lint titles.txt --preset meta` on one title or description per line (start a line with `title:` or `description:` to say which).
- [ ] The free crawl is clean: `npx -y seo crawl --sitemap-url https://example.com/sitemap-locations.xml --health` for status and redirects, then a full crawl from the home page for duplicates, near-empty pages, orphans and deep pages.
- [ ] The unique text test has run on a fresh sample, and the person has read the lowest pages.
- [ ] Missing pages return a real 404, never a redirect to the home page.

After launch, submit the sitemap index in Search Console under Sitemaps.

## Read indexing per page type

Open Indexing, Pages in Search Console and filter by each type's sitemap. Write down, for each type, the URLs submitted, indexed and each reason not indexed, with the date. Use Google's reason word for word.

Then run URL Inspection on a sample of each type: indexed and not indexed pages side by side. Google allows 2,000 inspections a day per property.

| Reason | What it says | First check |
| --- | --- | --- |
| `Discovered - currently not indexed` | Found, not crawled yet. Google's [help](https://support.google.com/webmasters/answer/7440203) says it usually rescheduled the crawl because crawling "was expected to overload the site" | Server response time, and links from hubs and indexed pages to the waiting URLs |
| `Crawled - currently not indexed` | Crawled and left out. Google says this "doesn't necessarily indicate an issue" for a few pages | Across a template, compare the indexed pages with the rest: data per page and unique text share |
| `Duplicate, Google chose different canonical than user` | Google treats the page as a copy of another | Whether the variants differ enough to stand alone, or should merge |
| `URL is unknown to Google` | Google hasn't seen it | Whether it's in a submitted sitemap and linked from an indexed page |

When most pages of one type sit in `Crawled - currently not indexed`, adding more pages of that type won't help. Fix the template or the data first.

## Measure by folder

Pull Search Console rows for the page type only, by page, with final data.

In the UI: Performance, Search results, web search type, add a Page filter with Custom (regex), such as `^https://example\.com/integrations/[^/]+$`. Set a custom range of 28 days ending 4 days before today on Pacific time, and compare it with the 28 days before.

In the API (`searchanalytics.query`):

```json
{
  "startDate": "2026-11-09",
  "endDate": "2026-12-06",
  "type": "web",
  "dimensions": ["page"],
  "dimensionFilterGroups": [
    { "filters": [
      { "dimension": "page", "operator": "includingRegex",
        "expression": "^https://example\\.com/integrations/[^/]+$" }
    ] }
  ],
  "rowLimit": 25000,
  "dataState": "final"
}
```

Search Console uses RE2. It has no lookarounds such as `(?!...)` and no backreferences, and an expression it can't use returns no rows, which looks like a real zero. Exclude with a second pull instead.

Report for each page type: URLs in the sitemap, URLs indexed, URLs with any impressions in the window, clicks and impressions against the previous 28 days, and the top 10 pages by clicks. The share of indexed URLs with any impressions says more about a programmatic set than its total clicks do.

Add `query` as a second dimension to see which searches each page gets. Queries that land on a page other than the one built for them suggest two variants that should merge.

After a change to the template or data, compare 7, 28 and 56 days after the day it went live with the same number of days before, once final data covers them. Treat 7 days as an early warning and judge at 28.

## Improve, merge or noindex

SEO Skill's site guide judges a new site at six months. It sets no rule for one variant. The table below is this skill's heuristic, so label it that way to the person.

| The variant, after it's been indexed for three full 28-day windows of final data | Do this |
| --- | --- |
| Impressions, no clicks | Review its title and description against the queries it gets |
| No impressions, and the provider showed volume | Check the live results again. If its top 10 now overlaps a stronger page of yours by 3 or more, merge it there with a 301 |
| No impressions, and the provider showed zero or no data | Make it a section of its hub, with a 301 from the old URL |
| Not indexed (`Crawled - currently not indexed`) | Add data that meets the floor, or merge it. Don't resubmit it unchanged |
| People use it, but it has no search role (a filter page, a near copy) | `noindex`, out of the sitemap, still crawlable |

Never block a `noindex` page in robots.txt, because Google's [noindex guide](https://developers.google.com/search/docs/crawling-indexing/block-indexing) says a blocked crawler "will never see the `noindex` rule". Never redirect removed variants to the home page. Point a 301 at the one page that replaced it, or answer 404 or 410 when nothing did, and update the links and sitemap that still name it.
