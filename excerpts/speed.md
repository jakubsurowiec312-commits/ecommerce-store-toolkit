# The first 6 store speed fixes, in the order they actually pay off

Most slow stores aren't on bad hosting. They're on eleven oversized images, four apps nobody removed, and a font family loaded in five weights.

Before you touch anything: run PageSpeed Insights on **mobile**, screenshot the LCP number and the total load time. That screenshot is your baseline. Change one thing at a time, or you'll never know what worked.

The first six, in order of payoff per hour:

1. **Hero image.** Resize to the width it actually displays at (usually ≤1600px), convert to WebP, and **do not lazy-load it** — it's probably your LCP element, and lazy-loading it makes the number worse.
2. **Product grid images.** 800–1000px wide, WebP, lazy-load everything below the first visible row. This alone often moves a 4s store to 2.5s.
3. **Delete unused apps properly.** Disabling isn't removing — a disabled app's script frequently stays in the theme. Check the rendered HTML for its script tag.
4. **Defer third-party scripts.** Chat widgets, review widgets, heatmaps. They're usually 1–2 seconds of blocking JS competing with your own render.
5. **Cut a font.** One family, two weights maximum. Self-host what remains; the Google Fonts request chain costs more than people expect.
6. **Find the removed-but-not-really sections.** Old announcement bars, hidden hero sliders, leftover collection grids. They still load, they're just invisible.

Re-measure after those six, then decide whether the rest is worth your evening.

The full checklist is 62 fixes ordered the same way, with a before/after log so you can attribute each change, and separate notes for Shopify, WooCommerce and BigCommerce: **[Store Speed Checklist](https://payhip.com/b/bzH0k)**. Items 1–48 need no code at all.
