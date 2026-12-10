# robots.txt, AI crawlers and agent files

These are the bots and files SEO Skill's crawl checks, and how to fix each finding. None of them changes Google rankings: Google says [Search doesn't use llms.txt or Markdown files](https://developers.google.com/search/docs/fundamentals/ai-optimization-guide#mythbusting), AI features included. They decide how easily ChatGPT, Claude, Perplexity and other agents can read and quote the site.

## AI bots grouped by purpose

| Purpose | User agents | What a block does |
|---|---|---|
| Search and answers | OAI-SearchBot, ChatGPT-User, Claude-SearchBot, Claude-User, PerplexityBot, Perplexity-User, DuckAssistBot, MistralAI-User, Meta-ExternalFetcher, Applebot, Bingbot | Keeps the site out of that engine's answers and citations. SEO Skill reports it as medium, review. |
| Training | GPTBot, ClaudeBot, Google-Extended, Applebot-Extended, Meta-ExternalAgent, CCBot, Bytespider, cohere-ai | Opts out of model training. The person's call, never a fault. |
| Other | Amazonbot, Diffbot | Listed for information. |

OpenAI, Anthropic and Apple use separate tokens for search and training, so blocking GPTBot, ClaudeBot or Applebot-Extended keeps the site in their search answers. Google-Extended doesn't affect Google Search. Blocking Googlebot removes the page from Google Search, which includes AI Overviews and AI Mode. User-triggered fetchers (ChatGPT-User, Perplexity-User) may not follow robots.txt, so a block there is a request, not a guarantee.

The common wrong fix is one `User-agent: *` / `Disallow: /` meant to stop training, which also removes the site from every AI answer engine. Write one group per training bot instead:

```
User-agent: GPTBot
Disallow: /

User-agent: ClaudeBot
Disallow: /

User-agent: *
Allow: /

Sitemap: https://example.com/sitemap.xml
```

Check it per bot with the [robots.txt validator](https://seoskill.dev/tools/robots-txt-validator), live or as a pasted draft. A specific user-agent group replaces the `*` group for that bot (they aren't combined), the longest matching rule wins, and `Allow` wins a tie, per [Google's robots.txt spec](https://developers.google.com/crawling/docs/robots-txt/robots-txt-spec).

## How robots.txt answers are read

| robots.txt returns | Treat it as |
|---|---|
| 200 plain text | The rules in the file |
| 200 HTML | No valid rules. Fix: serve a plain text file and check the catch-all route doesn't answer first (medium, fix) |
| 404 or most other 4xx | No restrictions |
| 401 or 403 | Access blocked to this crawler. No restrictions for Google, but report what you saw |
| 429, 5xx, timeout, DNS failure | Unknown. A cached copy may still apply, so never call the file absent |

## llms.txt

`/llms.txt` is optional (low, review). When it's there, it should be plain text with a one-line summary and sections of links to the main pages, ideally their Markdown copies. SEO Skill checks the first 20 same-site links and reports any that don't load (low, fix). An HTML page at `/llms.txt` counts as no file.

## Markdown copies

A Markdown copy gives agents the page text without layout or scripts. Serve it two ways:

- `<link rel="alternate" type="text/markdown" href="https://example.com/page.md">` in the page head.
- The same content for a request with `Accept: text/markdown`, with `Vary: Accept` on the response.

| Finding | Severity | Fix |
|---|---|---|
| No Markdown copy (neither method works) | low, review | Add both, if agents are expected to read the site |
| Some public pages link a copy and this one doesn't | low, fix | Add the alternate link to this page's template |
| Markdown copy returns an error or HTML | medium, fix | Make the URL return `text/markdown`, or fix the link |
| A page that needs a sign-in links a copy | medium, fix | Remove the link, the `Link` header and the copy for signed-in routes |

`noindex` doesn't make a page private. Public noindex pages such as privacy and terms can keep their Markdown copy. Only pages behind a sign-in (401, 403 or a login form) should have none.

## Agent files under `/.well-known/`

The crawl looks for these, each optional: `/.well-known/agent-skills/index.json`, `/.well-known/mcp/server-card.json`, `/.well-known/mcp.json`, `/.well-known/api-catalog`, `/openapi.json`, `/.well-known/oauth-protected-resource`, `/.well-known/oauth-authorization-server` and `/.well-known/http-message-signatures-directory`. It also reads `Content-Signal` lines in robots.txt and the relations named in a `Link` response header (such as `sitemap` or `describedby`). Report what exists. A missing file here is never a fault.

## Check many sites at once

To compare robots.txt, home pages and llms.txt across competitors, the free CLI reads up to 1,000 sites a run:

```sh
npx -y seo crawl --mode sites --urls example.com,example.org
```

A site that timed out or served a challenge page says so, so an unreachable file is never counted as missing.
