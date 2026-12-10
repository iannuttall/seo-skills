# Link audit rules, disavow file and outreach drafts

The exact rules SEO Skill uses, for when you do the work by hand.

## Anchors that look like link selling

SEO Skill marks an anchor as likely spam when it matches this pattern, case-insensitive. It's a word list, so call the result a heuristic, never a verdict on the site behind it. These links still count toward totals, but the site didn't earn them.

```
t\.me/|telegram|\btg @|backlinks?\b|black-?links?|link indexing|traffic boost|seo links|seo[ _]?cartel|aged domains|hacked sites|niche edits?|casino|betting|porn|viagra
```

An anchor with no text is usually an image link. Read its `alt` text, which Google [uses as anchor text](https://developers.google.com/search/docs/crawling-indexing/links-crawlable#anchor-text-placement) for image links.

## Hosts that list links rather than choose them

Leave these out of a link gap and say which ones you left out:

- URL shorteners: bit.ly, tinyurl.com, t.co, ow.ly, buff.ly, is.gd, cutt.ly, rebrand.ly, shorturl.at, rb.gy, lnkd.in.
- Subdomains of free app hosts: web.app, firebaseapp.com, pages.dev.
- Domains whose name (with dots and hyphens removed) contains: subdomain, whois, login, signin, coupon, promo, voucher, discount, sitelike, similarsite, sitesimilar, siteprice, sitevalue, siteworth, websiteworth, hypestat, statshow, websiteoutlook, siteinfo, domaininfo, domainstat, domaintools, ipaddress, dnslookup, linkdirectory, webdirectory.

## What kind of page a link sits on

Guess from the URL and title, checking in this order so the first match wins (a casino page that calls itself a review is spam):

| Kind | Matches |
|---|---|
| spam | casino, slots, betting, poker, porn, escort, payday, viagra, cbd, pbn, "backlinks for sale", "buy backlinks", "guest post service", or a URL shortener |
| app_store | App Store, Google Play, Chrome Web Store, Microsoft Store, npm, PyPI, Homebrew, Setapp |
| github_list | an "awesome" list |
| github | other GitHub or GitLab pages |
| video | YouTube, Vimeo, Loom |
| social | LinkedIn, X, Facebook, Instagram, TikTok, Threads, Bluesky |
| forum | Reddit, Hacker News, Quora, Stack Exchange, Discourse, community or forum URLs |
| podcast | podcast, episode |
| listicle | best, top N, N best, alternatives, vs, versus, compare, comparison, roundup |
| directory | Product Hunt, AlternativeTo, SaaSHub, G2, Capterra, directory, /tools/, /apps/, /products/ |
| review | review, hands-on |
| article | anything else |

Read them in this order: listicle, review, article, awesome list, directory, podcast, video, forum, social, GitHub, app store. Leave spam out.

## What to do with each page AI answers cite

| Page | Next step |
|---|---|
| Listicle, review, article or awesome list that leaves you out | Pitch the editor with one topical reason. For an article, only where the product fits. |
| A page that already mentions you | Keep it accurate, and send the editor an update when your facts change |
| Directory or app store | Check your listing is there and complete, then ask happy customers for reviews |
| Forum or social thread | Answer where you can genuinely help, as a real person who says who they work for, linking a page that answers the question |
| Video | Make a short video that answers the question |
| Podcast | Offer someone from the business as a guest on the topic |
| A competitor's own page or list, or another product's home page | Don't pitch it. Make your own page answer the question |
| Other GitHub pages | Add the site only where the repository invites it |
| Spam | Leave it |

## A disavow file, only when Google's conditions are met

Build one only when there's a considerable number of spammy, artificial or low-quality links **and** a manual action for unnatural links, or one is likely. Ask for removal first. Then, per [Google's guide](https://support.google.com/webmasters/answer/2648487):

- One URL or `domain:example.org` per line. You can't disavow a subpath such as `example.org/en/`.
- A `.txt` file in UTF-8 or 7-bit ASCII, at most 100,000 lines and 2 MB. Lines starting with `#` are comments.
- One list per property. A new upload replaces the old one, so keep the full list. Upload a list for each of `http` and `https` if both are properties.
- Only a property owner can upload, and the tool doesn't support Domain properties.
- Disavowed links still show in the Links report. It can take a few weeks to take effect.

```
# Paid links from a 2024 vendor, removal requested 2026-11-02, no reply
domain:spam.example.org
https://blog.example.net/2024/sponsored-roundup
```

## Outreach drafts

Each one names the page and the paragraph and says what its readers get. No payment, link back, guest post or anchor text request. The person reads and approves each one, and sends it from their own account.

### A page AI answers cite that names competitors but not you

```
Subject: Your "<page title>" list

Hi <name>,

Your <page title> lists <competitor A> and <competitor B> under "<section>". <Product> does <the one thing the page lacks>, which the section doesn't cover yet: <URL of your page on it>.

If it's useful for your readers, I can send pricing and a free account so you can judge it yourself.

<sender>
```

### An out-of-date fact

```
Subject: "<page title>": <fact> has changed

Hi <name>,

In "<quoted sentence>", <the fact> is now <the new fact>, as of <date>. The current details are here: <URL>.

<sender>
```

### An unlinked mention

```
Subject: Thanks for mentioning <brand>

Hi <name>,

Thanks for including <brand> in "<page title>". Could you link the mention to <URL>? It's the page on <what the reader gets there>.

<sender>
```

### A dead link

```
Subject: Broken link in "<page title>"

Hi <name>,

The link to <what it pointed to> in "<quoted sentence>" now returns a 404. Our <page name> covers the same thing: <URL>. Either way, you may want to swap it.

<sender>
```

A free account for the editor to judge the product is fine with no conditions attached, and the editor discloses it if they write about you.
