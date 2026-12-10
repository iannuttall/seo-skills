# Variant tests and page types

## Overlap worksheet

Search each variant in the same country, on the same device and on the same day. Write down the URLs of its top 10 organic results, with the full path. Leave out ads, AI Overviews, People Also Ask, video and image blocks. Work down the list in volume order, with the head term in it.

| # | Search | Volume (provider, date) | Top 10 URLs | Shared with cluster 1's first | Shared with cluster 2's first | Cluster | Own page? |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | crm for real estate | 2,400 | a, b, c, d, e, f, g, h, i, j | (first) | | 1 | yes |
| 2 | real estate crm | 1,900 | a, b, c, k, l, … | 3 | | 1 | no, same page as #1 |
| 3 | crm for dentists | 390 | m, n, o, p, … | 0 | (first) | 2 | yes, if it meets the data floor |
| 4 | dental practice crm | 170 | m, n, q, r, … | 0 | 2 | 2 | no: 2 shared, check again another day |

The rules, as SEO Skill's clustering code has them:

- A search joins the first cluster whose first search shares 3 or more of its top 10 pages.
- Compare with the cluster's first search only, never with other members.
- Fewer than 3 shared with every first search: start a new cluster.
- List clusters with the most searches first. Ties keep the order they were made.

A shortened URL such as `example.com › blog › …` can't be compared. Open the result to get its address, or count it as not compared and say how many you couldn't compare. When more than half the results can't be compared, the pull can't settle one page or several.

### Reading the whole set

Count how many variants started their own cluster.

- Nearly all of them in the head term's cluster: one page. Make a strong head page with a table or filter across the variants and a section for the ones people search most.
- Nearly all in their own clusters: one page per variant is supported by the results. It still needs demand and the data floor.
- A mix: pages for the variants that formed their own clusters, sections on the closest page for the rest.

Two wordings of the same variant ("crm for real estate" and "real estate crm") almost always land in one cluster. They are one page with one URL. Never make a page per wording.

## Page types

The floors below are examples to adapt. Write your own for each page type from the data you have, and agree it with the person before building. A URL that misses its floor is never built.

| Page type | Example floor | Overlap trap | Policy risk |
| --- | --- | --- | --- |
| Location ("{service} in {city}") | Real local facts per place: providers with prices, local rules, response times, reviews or results from that place, each with a source and a checked date | Small towns usually share their top 10 with the nearest city or the region | Doorway abuse names "pages targeted at specific regions or cities that funnel users to one page". A page per town with the same text and one phone number is that |
| Integration ("{product} {app} integration") | The integration exists and works today, with setup steps, the data that syncs in each direction, limits and real use cases | Small apps' searches often show the app's own docs and marketplace only, which another site can't beat | A page for an integration that doesn't exist misleads the reader |
| Alternatives and comparisons ("{competitor} alternative", "{a} vs {b}") | Current prices, features and limits for both products, checked on a date, and who each one suits | "{x} alternative" and "{x} alternatives" share results; one page. "{x} vs {y}" and "{y} vs {x}" share results; one page | Claims about a competitor must be true and dated |
| Persona or industry ("{category} for {industry}") | What changes for that industry: features they use, their workflow, customers from it, their numbers | Many industries share the generic category's top 10. Only the ones with their own results earn a page | Swapping the industry name in the same copy is the swapped-noun page Google's policy describes |
| Glossary ("what is {term}") | A definition with the business's own example, data or screenshot, linked to the product page it explains | Close terms and abbreviations share results | Definitions anyone could write are what Google's AI features guide calls commodity content |
| Directory ("{item name}") | Facts per item people can't get from one other source: combined sources, a score the site owns, photos, prices | Usually low, because people search each item by name. SEO Skill's site guide makes directories the exception to "hundreds, not thousands" | Copying one source's listings is scraping |
| Templates and examples ("{type} template") | A usable template or a real example per page, with notes on when to use it | Close types share results | A preview with no usable file leaves the searcher to search again |
| Conversions and calculators ("{x} to {y}") | A working tool with the answer at the top | Pairs often share results with the general converter | Low risk when the tool works. Text unique per page can be low and that's fine, because the number is the answer |

## Finding the winners in a competitor's folder

Read a competitor's ranked keywords with brand searches left out, grouped by first folder. For each programmatic folder, note pages with traffic, searches and the provider's traffic estimate, then the traffic per page. Read two pages of the folder to confirm it is one template. Keep the provider's metric name (DataForSEO's `etv`, Ahrefs' organic traffic) and compare folders within one provider only.

A folder where a handful of pages carry nearly all the traffic tells you which variants pay. Copy the choice of variants, never the pages.
