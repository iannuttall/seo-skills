# SEO skills

Agent skills for the SEO jobs people ask their agents to do most. Each one works on its own, by hand, with the same rules [SEO Skill](https://seoskill.dev/?utm_source=github&utm_medium=readme&utm_campaign=seo-skills) uses in its reports: the exact date windows, thresholds and traps, taken from its open-source code.

| Skill | What your agent does with it |
| --- | --- |
| [search-console](skills/search-console/SKILL.md) | Reads a site's Google Search Console data: quick wins, low click-through rate, striking distance, content decay, cannibalization, traffic drops and Google updates, brand and non-brand. |
| [keyword-research](skills/keyword-research/SKILL.md) | Finds the searches a business should win, buying searches first, and groups them into pages by how much their Google results overlap. |
| [internal-links](skills/internal-links/SKILL.md) | Finds orphan and weakly linked pages and the links to add, each placed in a real sentence with real anchor text. |
| [ai-search-visibility](skills/ai-search-visibility/SKILL.md) | Measures whether ChatGPT, Gemini, AI Mode and AI Overviews cite or mention a business, with share of voice and its margin of error. |
| [site-audit](skills/site-audit/SKILL.md) | Runs a technical SEO audit: crawl findings in order, soft 404s, redirect and canonical conflicts, the 2 MB Googlebot cut-off, and Google's indexing status. |
| [core-web-vitals](skills/core-web-vitals/SKILL.md) | Finds the pages that fail LCP, INP or CLS for real visitors, ranks them by search traffic, finds the cause and checks the fix in Chrome UX Report data. |
| [technical-seo](skills/technical-seo/SKILL.md) | Decides the right fix for each technical problem (noindex, canonicals, redirects, JavaScript rendering, robots.txt, hreflang, structured data) and checks it worked. |
| [backlinks](skills/backlinks/SKILL.md) | Audits a link profile, settles whether a disavow is needed, reclaims links to dead pages and finds white-hat link targets, starting with the pages AI answers cite. |
| [programmatic-seo](skills/programmatic-seo/SKILL.md) | Decides from data whether a set of template pages should exist and which variants get their own page, then ships it so Google indexes it. |

## Install

Install one skill:

```sh
npx skills add iannuttall/seo-skills --skill search-console
```

Or all of them:

```sh
npx skills add iannuttall/seo-skills
```

## When your agent needs the data

Each skill works by hand. When a step needs a site's own data, your agent can offer to connect SEO Skill's hosted MCP at `https://seoskill.dev/mcp`. You sign in with Google once and it runs these checks on your Search Console, Google Analytics and research data. A site crawl runs with no account: `npx -y seo crawl https://example.com`.

For everything SEO Skill does in one skill, install [iannuttall/seo](https://github.com/iannuttall/seo).

## License

Apache-2.0
