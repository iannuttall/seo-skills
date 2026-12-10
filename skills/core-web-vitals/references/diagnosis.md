# Finding the cause of a failing metric

Field data says which metric fails. These steps find why. Check each cause against the lab run or the page's HTML before you name it. A likely cause isn't a found cause.

## LCP

Find the LCP element first. Lighthouse names it in the `largest-contentful-paint-element` audit, and a browser trace shows it too. Then split the time into the four parts [web.dev describes](https://web.dev/articles/optimize-lcp):

| Part | What it covers | Usual cause when it's large | Fix |
|---|---|---|---|
| Time to first byte | Until the HTML starts arriving | Slow server rendering, no cache, redirects before the page, far-away origin | Cache the HTML at the CDN, remove redirects, speed up the server |
| Resource load delay | From the first byte until the LCP image starts loading | Image lazy-loaded, set as a CSS background, inserted by JavaScript, or found late | Put it in the HTML as an `<img>`, drop `loading="lazy"` on it, add `fetchpriority="high"`, or preload a CSS background |
| Resource load time | Downloading the image | Image too large for the screen, old format | Serve sizes with `srcset`, use AVIF or WebP, compress |
| Element render delay | From download until it paints | Render-blocking CSS or scripts, client-side rendering, a hiding A/B test or fade-in | Inline the CSS the first screen needs, defer scripts, render on the server, remove anti-flicker snippets |

When the LCP element is text, there's no resource to load: look at time to first byte, render-blocking CSS and web fonts.

A lazy-loaded LCP image is the most common single fault on templates with a hero image. Check the HTML for `loading="lazy"` on the first large image, or a framework image component that adds it by default.

## INP

INP is the slowest interaction in a visit, ignoring outliers. Lab page loads don't measure it. Total Blocking Time is a rough stand-in.

- Find long tasks (over 50 ms) on the main thread in a trace, and which scripts they belong to.
- Common sources: hydrating a large page, third-party tags, consent banners, chat widgets, analytics that run work on every click, and a DOM with many thousands of nodes.
- To reproduce, record a trace while clicking the page's main controls on a throttled phone profile: menus, filters, add to cart, accordions.
- Fixes: break long tasks up and yield to the browser between parts, defer or remove third-party scripts, show the visual response to a click before the heavy work, and shrink the DOM.

## CLS

- Find which elements moved and what pushed them. Lighthouse's `layout-shifts` audit lists them. The element that moved is often not the one that caused the shift.
- Images, video, iframes and ads without `width` and `height` or an `aspect-ratio`.
- Banners, cookie notices or promos inserted above content after it paints. Overlay them or reserve their space.
- Web fonts that change line length when they swap in. Use `size-adjust` on the fallback font, or preload the font.
- Animations that change `top`, `left`, `width` or `height`. Animate `transform` instead.
- Field CLS covers the whole visit, including scrolling. A lab load only sees shifts during loading, so a field CLS failure with a clean lab run usually comes from content that loads further down the page or after a click.

## When lab and field disagree

- Lab worse than field: normal. The lab simulates a slow phone on a slow network, and real visitors often have cached files.
- Field worse than lab: the problem is in something the lab run doesn't see. That could be visitors on slower devices or in other countries, logged-in or personalised pages, cookie banners the lab skips, third-party tags that load later, or interactions.
- Origin fails but every page you tested passes: the failing traffic is on pages you didn't test. Go back to Search Console's page list and test more templates.
