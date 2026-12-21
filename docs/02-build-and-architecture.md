# Build System & Architecture

**Express Biltvätt — Production v1.0.183**

[Live Website](https://www.expressbiltvatt.se/)

## System Architecture

| Layer | Implementation |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Build-time processing | Node.js 20.19+ within 20.x or 22.9+, Python 3, npm |
| Content storage | Version-controlled HTML and JSON |
| Production hosting | Cloudflare Pages |
| Content delivery | Cloudflare CDN |
| Booking | TimeCenter |
| Analytics | Cloudflare Web Analytics |
| Version control | Git |

The reviewed local environment uses Node.js 22.23.2, npm 10.9.8 and Python 3.13.5.

**Reviewed Source & Content → Static Build → Validation → Production Stage → Cloudflare Pages**

![System architecture](../assets/diagrams/system-architecture.svg)

## Source Structure

| Directory | Contents |
|---|---|
| `src/pages/` | Homepage template |
| `src/styles/` | Seven ordered CSS modules and build manifest |
| `src/css/` | Page-specific stylesheets |
| `src/js/` | Six interactive frontend components |
| `src/static/` | Media, icons and static resources |
| `content/` | Pricing, service mappings, FAQs and review records |
| `scripts/` | Build generators and validation tools |
| `tests/` | Automated regression tests |
| `public/` | Generated website |

## Content & Data Architecture

| Source file | Output |
|---|---|
| `index.html` (Source template) | Homepage |
| `pricing-section.html` | Pricing and booking interface |
| `service-navigation.json` | Mapping between services and pricing packages |
| `service-faqs.json` + Service Content | 15 service pages |
| `google-reviews-snapshot.json` | Customer reviews |

Pricing and booking destinations originate from the same maintained content source.

Service routing is validated against existing pricing categories, packages and service modes during the build.

![Content and data flow](../assets/diagrams/content-data-flow.svg)

## Build Pipeline

| Stage | Operation |
|---|---|
| Dependency installation | `npm ci` |
| Static preparation | `npm run build:static` |
| Content generation | `npm run build:pages` |
| Service routing | Service navigation generator |
| Homepage optimization | Homepage style generator |
| Validation | Automated tests and production checks |
| Release preparation | Reviewed Cloudflare Pages stage |

Additional generated outputs: `sitemap.xml`, `llms.txt` and LocalBusiness JSON-LD.

![Build and release pipeline](../assets/diagrams/build-pipeline.svg)

## Cloud Architecture & Integrations

| Component | Integration |
|---|---|
| Cloudflare Pages | Approved static production artifacts |
| Cloudflare CDN | Edge delivery and resource caching |
| TimeCenter | Validated service and vehicle booking destinations |
| Cloudflare Web Analytics | Client-side traffic measurement |
| Google Maps | External location and review links |
| Instagram | External work gallery videos |

Customer review records are processed during the build and included in the generated homepage.

## Environment Separation

| Development | Production |
|---|---|
| Isolated development resources | Dedicated production resources |
| Experiments and validation | Reviewed release artifacts |
| Development configuration | Approved production configuration |

Promotion is controlled and requires explicit approval.

The custom booking system is under development as a future extension.

## Architecture Engineering Solutions

| Challenge | Implemented solution |
|---|---|
| Duplicated service and pricing content | Shared build-time content sources |
| CSS cascade regressions | Ordered module manifest |
| Inconsistent pricing and booking destinations | Validated service-to-package mapping |
| Stale generated files | Complete static source regeneration |
| Interrupted static preparation | Staging and rollback protection |
| Dependency version drift | Locked dependencies and clean installation |
| Development artifacts entering production | Separate, reviewed production staging |
