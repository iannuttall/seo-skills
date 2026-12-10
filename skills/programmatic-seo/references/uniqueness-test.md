# The unique text test

A swapped-noun page reads as new to the person who made it, because the city or app name changes in every sentence. Mask the name and it is the same page. This test does that, then measures how much of each page no other page in the sample has.

It is a heuristic for finding template pages that only swap nouns. Google publishes no uniqueness number, and SEO Skill's crawl only flags pages whose whole main content is identical (with at least 20 words). Use the test to choose which pages to read, never as a pass mark.

## The method

1. Pick the sample: the pages with the most data, the least data and the strangest data for each page type, plus 20 at random. Fetch their rendered HTML, or read the files your build writes.
2. Keep the main content only: inside `<main>`, `<article>` or `role="main"`, otherwise the body without `<nav>`, `<header>`, `<footer>`, scripts and styles. Navigation and footers are the same on every page by design.
3. Lowercase the words. Replace each word from the page's own slug ("leeds" on `/plumber-leeds`) with `<name>`. That masks the swapped noun.
4. Break each page into 5-word phrases (shingles), overlapping by one word each step.
5. For each page, the unique share is the phrases that appear on no other sampled page, divided by all its phrases.
6. Sort the pages from lowest share to highest and read the bottom ones first.

Run it on two masks when the pages are full of numbers. Masking digits as `<n>` too shows whether the only difference between pages is the numbers. Pages that differ only in numbers can still be useful (a price table for each city), so read them before judging.

## A script

Save it outside the folder that holds the pages, and run it with `python3 -I` so nothing in that folder can load as code:

```python
import re, sys
from collections import Counter
from html.parser import HTMLParser
from pathlib import Path

SKIP = {"script", "style", "nav", "header", "footer", "noscript", "svg", "form"}

class Text(HTMLParser):
    def __init__(self):
        super().__init__()
        self.skip, self.main, self.body, self.inmain = 0, 0, [], []
    def handle_starttag(self, tag, attrs):
        if tag in SKIP: self.skip += 1
        if tag in ("main", "article") or dict(attrs).get("role") == "main": self.main += 1
    def handle_endtag(self, tag):
        if tag in SKIP and self.skip: self.skip -= 1
        if tag in ("main", "article") and self.main: self.main -= 1
    def handle_data(self, data):
        if not self.skip: (self.inmain if self.main else self.body).append(data)

def words(path, mask_numbers):
    p = Text(); p.feed(path.read_text(errors="ignore"))
    text = " ".join(p.inmain or p.body).lower()
    slug = set(re.findall(r"[a-z0-9]+", path.stem.lower()))
    out = []
    for w in re.findall(r"[a-z0-9]+(?:['.][a-z0-9]+)*", text):
        if w in slug: w = "<name>"
        elif mask_numbers and any(c.isdigit() for c in w): w = "<n>"
        out.append(w)
    return out

def shingles(ws, n=5):
    return {" ".join(ws[i:i + n]) for i in range(max(0, len(ws) - n + 1))}

mask = "--numbers" in sys.argv
files = sorted(Path(a) for a in sys.argv[1:] if not a.startswith("--"))
pages = {f: shingles(words(f, mask)) for f in files}
seen = Counter(s for sh in pages.values() for s in sh)
share = lambda sh: sum(seen[s] == 1 for s in sh) / max(1, len(sh))
print("page\tphrases\tunique_share")
for f, sh in sorted(pages.items(), key=lambda kv: (share(kv[1]), str(kv[0]))):
    print(f"{f.name}\t{len(sh)}\t{share(sh):.0%}")
```

```sh
python3 -I uniq.py pages/*.html
python3 -I uniq.py pages/*.html --numbers
```

Name each saved file after its URL slug, so step 3 can mask the right words. On four sample pages, three "plumber in {city}" pages with the same copy scored 0% each, and one with the city's water hardness, local call-out times and quotes scored 63%.

## Reading it

- 0% on a page means every 5-word phrase also appears on another sampled page once its name is masked. That is a swapped-noun page. Fix the template or the data for every page of that type, then rerun.
- A low share on a page with little text and a working tool can be fine. A low share on a page of prose almost never is.
- As this skill's own review line, not a rule from Google or SEO Skill's code, read every page under 30% before shipping. Move the line for your page type once you've read a few.
- A high share proves only that the words differ. Read the page and ask whether it answers the search with facts the searcher can't get from the next result. Words can differ and still say nothing.
- The sample decides the score. Twenty pages can't show that page 4,000 is unique. Rerun with a fresh random sample after each change to the template or data.
