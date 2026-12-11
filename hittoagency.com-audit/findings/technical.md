# Technical SEO — 72/100

- **[High] Founder bio exists in the server HTML but disappears after JavaScript loads** — The 'Who is behind the agency' section (10+ years, PepsiCo, McDonald's, MediaMarkt...) is in the raw HTML of /about-us and /es/about-us, but after Framer hydration it is not in the DOM at any breakpoint (checked with Chromium at 1366px, 900px and Pixel 7). Visitors never see it and the server and rendered versions don't match.
  - Fix: Check in Framer that the section is not hidden on any breakpoint/variant and republish.
- **[Medium] English locale tagged as en-AU for a Spain-based business** — The English version declares hreflang en-AU (and the sitemap is called sitemap_en-AU.xml), but the business is in Altea and serves the Costa Blanca, with British spelling ('Optimise'). en-AU tells Google the page is meant for Australia.
  - Fix: In Framer → Localization, change the English locale to generic 'en' (or en-GB). Keep x-default.
- **[Info] The HTTP → HTTPS redirect could not be checked** — The environment's proxy only supports HTTPS, so http:// redirects were not checked.
  - Fix: Check manually that http://hittoagency.com goes to https://www.
