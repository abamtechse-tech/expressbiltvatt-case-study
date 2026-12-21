# Express Biltvätt — Engineering Case Study

A documentation-only engineering case study of a production automotive care website for Express Biltvätt in Värnamo, Sweden. The application source code remains private.

**Production release:** 1.0.183  
**Live website:** [www.expressbiltvatt.se](https://www.expressbiltvatt.se/)

![Express Biltvätt — Desktop homepage](assets/screenshots/homepage-desktop.webp)

## Project Overview

The website combines service presentation, interactive pricing, vehicle-specific booking navigation, customer reviews and multimedia content within a responsive static architecture.

| Component | Implementation |
|---|---:|
| Public pages | 18 |
| Dedicated service pages | 15 |
| Pricing card instances | 20 |
| Distinct package headings | 16 |
| Work gallery projects | 4 |
| Customer reviews (static snapshot) | 113 |

## Mobile Experience

<img src="assets/screenshots/homepage-mobile.webp" alt="Mobile homepage" width="250"> <img src="assets/screenshots/pricing-mobile.webp" alt="Mobile pricing" width="250"> <img src="assets/screenshots/booking-selection.webp" alt="Vehicle selection and booking" width="250">

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, Vanilla JavaScript |
| Build system | Node.js, Python, npm |
| Content | HTML and JSON |
| Hosting | Cloudflare Pages |
| Content delivery | Cloudflare CDN |
| Booking | TimeCenter |
| Analytics | Cloudflare Web Analytics |
| Version control | Git |

## System Architecture

![System architecture](assets/diagrams/system-architecture.svg)

The architecture separates source content, build-time generation, automated validation and production deployment. Shared content sources maintain consistency between service pages, pricing and booking destinations.

## Engineering Highlights

- Responsive service carousel with touch and keyboard interaction.
- Validated navigation between services, pricing packages and booking destinations.
- Deferred media loading and incremental review rendering.
- Automated content generation and regression testing.
- Browser security controls and controlled production releases.
- Retention of established service URLs and permanent redirects for retired routes.
- Structured data and generative engine optimization (GEO).

## Testing & Validation

Recorded results from December 21, 2026.

| Test | Result |
|---|---|
| Google PageSpeed Insights — Mobile | 100 / 100 / 100 / 100 |
| Google PageSpeed Insights — Desktop | 100 / 100 / 100 / 100 |
| Lighthouse — Cold-cache median (three runs per device) | Mobile 95 / Desktop 94 |
| Lighthouse — Warm-cache (one run per device) | Mobile 100 / Desktop 100 |
| Qualys SSL Labs | A+ |
| Security Headers | A+ |
| Mozilla HTTP Observatory | A+ (110/100) |
| WAVE AIM Score | 9.8/10 |
| axe-core | 779 passed evaluations, zero detected violations |
| Google Rich Results | 2 valid items |
| Schema Markup Validator | Zero errors, zero warnings |
| Nu Html Checker | Zero HTML errors, one CSS validation error |

PageSpeed Insights scores represent Performance, Accessibility, Best Practices and SEO.

These recorded laboratory tests and automated checks do not guarantee real-world performance, full accessibility compliance or complete security. Detailed results, limitations and original test screenshots are available in the testing documentation.

## Engineering Documentation

| Document | Scope |
|---|---|
| [01 — Frontend Engineering](docs/01-frontend.md) | Interface, responsive design, pricing and booking navigation |
| [02 — Build System & Architecture](docs/02-build-and-architecture.md) | Architecture, content processing, build pipeline and integrations |
| [03 — Security Engineering](docs/03-security.md) | Browser protection, build security and release controls |
| [04 — SEO & GEO Engineering](docs/04-seo-and-geo.md) | Search visibility, structured data and AI discovery |
| [05 — Testing & Validation Results](docs/05-test-results.md) | Performance, security, accessibility and validation evidence |

## Repository Scope

This repository contains engineering documentation, architecture diagrams, website screenshots and selected test evidence.

The application source code, credentials, private business data and sensitive operational configurations are not included.

## Authorship & Copyright

Engineering case study by **Abamtech**.

© 2026 Abamtech. All rights reserved.

Third-party trademarks, brands and materials remain the property of their respective owners.
