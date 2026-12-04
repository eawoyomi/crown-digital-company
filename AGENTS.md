# Crown Digital repository instructions

## Owner-approved domain architecture

- https://crowndigital.company/ is the primary professional agency website for custom websites, apps, livestream production and memorial websites. Its repository is eawoyomi/Crown-Digital.
- https://crowndigital.solutions/ is the attention-catching billboard and lead-generation destination, including free website tools. Its repository is eawoyomi/crown-digital-company (the repository name is historical and does not determine its domain).
- Do not swap these domains, their Netlify project associations, production branches, DNS, aliases or primary domain settings. Do not redirect either whole site to the other. Any changes to domain routing or deployment configuration require explicit owner approval.
- Cross-domain navigation is intentional. The billboard should lead visitors to the agency or the business contact, not replace the agency.
- Official email: info@crowndigital.solutions. Do not introduce hello@crowndigital.company or unapproved contact addresses. The agency's approved geographic positioning is Carmel, Indiana; surrounding cities are service areas.
- Preserve the existing layouts, headline, visual identity and service structure unless the owner explicitly requests a redesign. Do not touch the DIY website builder unless separately authorized.
- Keep public pages indexable and their canonical, Open Graph URL, structured data, robots.txt and sitemap aligned to the correct domain. Do not put private/admin/customer pages in public sitemaps. Use server-side authentication and authorization for protected data; noindex and hidden links are not security.
- Before merging or deploying changes, check domain-specific metadata and redirect rules, verify the intended Netlify project and production branch, and confirm the published commit and domain after deployment. Never infer domain ownership from repository or project names.
- Preserve accessibility, including keyboard navigation, focus states, screen-reader labels and reduced-motion behavior. Do not claim accessibility or security compliance without testing.

## This repository

This is the billboard. Its public canonical origin is https://crowndigital.solutions/. Keep its home and tools routes on this origin; direct interested visitors to https://crowndigital.company/ or the official contact. Do not turn this site into the agency site.
