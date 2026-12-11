# Schema / Structured Data — 45/100

- **[Medium] Minimal schema: no address, logo, email, founder, WebSite or Service** — The JSON-LD only has name, url, telephone, image, priceRange, areaServed, hours and sameAs pointing to a personal LinkedIn profile. It doesn't link Instagram or describe the services.
  - Fix: Replace it with fixes/01-organization-schema.jsonld and add 02-service-schema.jsonld to each service.
