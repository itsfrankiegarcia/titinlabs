# titinlabs.com (archived)

A static copy of the titinlabs.com storefront, kept as a portfolio piece after the store closed. It has 54 pages: the home page, coaching and store collections, product pages, team bios, articles, the podcast and athlete pages, the FAQ and policies.

I designed and built the original site on Shopify: custom theme sections written in Liquid, HTML, CSS and JavaScript in VS Code, version control in Git and GitHub, graphics in Adobe, and on-page SEO.

## What changed for the archive

- Shopify's checkout, analytics and tracking scripts are removed. The site's own animations are kept, including the hexagon pulses, the typewriter taglines, the hero crosshair and article card, the trust-strip marquee and the footer effects.
- Every image, stylesheet and font is stored in `assets/`, so the pages load nothing from Shopify.
- Links between pages work. Store-only links and buttons (cart, checkout, account, search, sign-up forms) and the social media links show a short "archived copy" notice instead.
- Pages are served from `/titinlabs/`. To host the archive at a different path, rebuild it with that path.
- The home page shows the December 2026 redesign (red accent). The other pages are from the earlier green design, and its files stay in `assets/` while the redesign's files are in `assets/v2/`.
