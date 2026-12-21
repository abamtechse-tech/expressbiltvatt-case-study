# Testing & Validation Results

**Release:** 1.0.183  
**Test date:** December 21, 2026  
**Website:** [expressbiltvatt.se](https://www.expressbiltvatt.se/)

## Performance

Google PageSpeed Insights recorded scores of 100 in Performance, Accessibility, Best Practices and SEO on both mobile and desktop, with Agentic Browsing scoring 3/3. No real-user field data (CrUX) was available in the recorded reports.

### Mobile

![PageSpeed Insights — Mobile](../results/screenshots/pagespeed-mobile.webp)

### Desktop

![PageSpeed Insights — Desktop](../results/screenshots/pagespeed-desktop.webp)

Independent Lighthouse measurements of the homepage:

| Measurement | Mobile | Desktop |
|---|---:|---:|
| Cold-cache performance (median) | 95 | 94 |
| Warm-cache performance | 100 | 100 |
| Cold-cache LCP (median) | 1.65 s | 0.39 s |

The reported cold-cache medians use three cold-browser-cache runs per device on the cloud delivery route. Each warm-cache score represents one run per device. The PageSpeed Insights screenshots come from separate sessions.

## Security

### Qualys SSL Labs — A+

All four tested IPv4 and IPv6 addresses received an A+ rating.

![SSL Labs](../results/screenshots/ssl-labs.webp)

### Security Headers — A+

All six evaluated security headers passed.

![Security Headers](../results/screenshots/security-headers.webp)

### Mozilla HTTP Observatory — A+ (110/100)

11 of 12 tests passed.

![HTTP Observatory](../results/screenshots/http-observatory.webp)

## Accessibility

### WAVE AIM Score — 9.8/10

Zero errors, zero contrast errors and eight alerts.

![WAVE](../results/screenshots/wave.webp)

### axe-core

38 automated scans across 19 pages at two viewport widths, with zero detected violations.

| Rule evaluation outcome | Count |
|---|---:|
| Pass | 779 |
| Violation | 0 |
| Incomplete (manual review required) | 38 |
| Inapplicable | 1,575 |
| **Total** | **2,392** |

These counts represent rule evaluations across all 38 scans, not distinct rules or elements. The 38 incomplete evaluations occurred in 36 scans and concern color contrast or video captions; they are not detected violations.

## Structured Data

### Google Rich Results Test

Crawling succeeded and two valid structured data items were detected: LocalBusiness with non-critical issues, and Organization.

![Google Rich Results](../results/screenshots/google-rich-results.webp)

### Schema Markup Validator

One LocalBusiness entity, zero errors and zero warnings.

![Schema Markup Validator](../results/screenshots/schema-markup-validator.webp)

## HTML Validation

Nu Html Checker evaluated 19 pages: zero HTML errors, one CSS validation error related to `image-set()`, and 258 informational messages.

---

Results represent recorded laboratory tests and automated checks, not guarantees of real-world performance, full accessibility compliance or complete security.

[Evidence checksums — SHA-256](../results/SHA256SUMS)
