# SEO & GEO Engineering

**Express Biltvätt — Production v1.0.183**

[Live Website](https://www.expressbiltvatt.se/)

## Search Visibility Architecture

| Component | Implementation |
|---|---|
| Public sitemap | 18 canonical URLs |
| Service coverage | 15 dedicated service pages |
| Local SEO | Service-specific content focused on Värnamo, Sweden |
| Page metadata | Individual titles and descriptions |
| Canonical URLs | Consistent official-domain references |
| Content structure | Semantic headings and service-specific FAQs |
| Internal linking | Connected service, pricing and contact pages |
| Social metadata | Open Graph |
| Language | Swedish (`sv`) |

## Search URL Continuity

Maintaining established service URLs and crawlable canonical pages is a core architectural requirement.

- Retention of established service URLs.
- Permanent HTTP 301 redirects for retired routes.
- Consistent canonical URLs across generated pages.
- Preservation of service-specific content and internal links.
- Indexing restrictions limited to non-canonical hosting domains.

## Structured Data

| Schema type | Coverage |
|---|---|
| LocalBusiness | Homepage |
| Service | 15 service pages |
| ContactPage | Contact page |

Structured data describes actual business information, services and contact details, without invented ratings or unsupported business claims.

## Generative Engine Optimization (GEO)

| Component | Implementation |
|---|---|
| `llms.txt` | Structured guide to business information and canonical pages |
| `robots.txt` | Crawler access policy |
| Content-Signal | Search and AI-input permitted; AI-training declined |
| GPTBot | Crawling disallowed |
| Semantic content | Dedicated service descriptions and FAQs |
| Data consistency | Shared content sources across public pages |

The AI discovery guide uses the same canonical routes as the sitemap.

Crawler directives express content-use preferences and do not guarantee compliance, inclusion or visibility in AI-generated answers.

![SEO and GEO architecture](../assets/diagrams/seo-geo-architecture.svg)

## Technical Verification

| Validation | Result |
|---|---|
| Page titles | 18/18 present |
| Meta descriptions | 18/18 present |
| Canonical URL consistency | 18/18 matched |
| Single H1 heading | 18/18 passed |
| Swedish language declaration | 18/18 present |
| Open Graph titles | 18/18 present |

These checks verify technical readiness, not actual search rankings or indexing status. Changes in search rankings before and after the release were not measured.
