# Websites

Read for web-specific user-facing behavior. Hosting and deployment are covered in [deployment-and-hosting.md](../operations/deployment-and-hosting.md); user data and telemetry are covered in [data-and-privacy.md](data-and-privacy.md).

## Content and discoverability

- Provide accurate page titles, descriptions, canonical URLs, and share metadata where useful.
- Add sitemap and crawler directives only when appropriate for the site's visibility and privacy. Ensure private or staging content is not accidentally indexed.
- Keep navigation and important content understandable and usable with the selected rendering strategy. Progressive enhancement is valuable where feasible but not a universal requirement for every application.

## Web performance

- Measure user-perceived performance under representative network, device, and content conditions. Use Core Web Vitals or other user-relevant metrics where appropriate.
- Set budgets only when measurement is repeatable and the target reflects product needs. Avoid noisy score gates or optimizations that reduce essential functionality or accessibility.
- Optimize expensive assets, scripts, rendering, and caching based on measured bottlenecks.

## Analytics and consent

- Decide explicitly whether analytics are necessary. Minimize collection, disclose purpose and destination, and apply consent or controls required by policy and law.
- Ensure analytics, cookies, pixels, and third-party assets match the site's published data practices.
- Do not equate analytics with operational telemetry; decide and document each purpose separately.
