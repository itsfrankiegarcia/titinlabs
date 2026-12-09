# titinlabs.com (archived)

A static copy of the titinlabs.com storefront, kept as a portfolio piece after the store closed. It has 52 pages: the home page, coaching and store collections, product pages, team bios, articles, athlete and company pages, the FAQ and policies. It shows the December 2026 redesign, with the accent colour changed from red (#ff3b3b) to gold (#F5A600).

I designed and built the original site on Shopify: custom theme sections written in Liquid, HTML, CSS and JavaScript in VS Code, version control in Git and GitHub, graphics in Adobe, and on-page SEO.

## What changed for the archive

- Shopify's checkout, analytics and tracking scripts are removed. The site's own animations are kept, including the hexagon pulses, the typewriter taglines, the hero crosshair and article card, the trust-strip marquee and the footer effects.
- Every image, stylesheet and font is stored in `assets/`, so the pages load nothing from Shopify.
- Links between pages work. Store-only links and buttons (cart, checkout, account, search, sign-up forms), the social media links and the athlete application form show a short "archived copy" notice instead. Article citations are plain text.
- Pages are served from `/titinlabs/`. To host the archive at a different path, rebuild it with that path.
