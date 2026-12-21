# Frontend Engineering

**Express Biltvätt — Production v1.0.183**

[Live Website](https://www.expressbiltvatt.se/)

## Website Overview

| Component | Implementation |
|---|---:|
| Public pages | 18 |
| Dedicated service pages | 15 |
| Pricing card instances | 20 |
| Distinct package headings | 16 |
| Work gallery projects | 4 |
| Customer reviews (static snapshot) | 113 |

## Interface Design

- Responsive hero with image and video presentation.
- Categorized desktop navigation and dedicated mobile menu.
- Interactive service carousel.
- Real-work gallery with video previews.
- Customer review section.
- Unified pricing and booking interface.

![Desktop homepage](../assets/screenshots/homepage-desktop.webp)

<img src="../assets/screenshots/homepage-mobile.webp" alt="Mobile homepage" width="340">

![Service navigation](../assets/screenshots/service-navigation.webp)

## Responsive Service Carousel

| Viewport | Visible service cards |
|---|---:|
| Up to 640px | 1 |
| 641–980px | 2 |
| Above 980px | 4 |

Interaction features: touch gestures, pointer dragging, navigation arrows, pagination dots and automatic rotation.

Automatic rotation pauses during pointer and keyboard interaction and respects reduced-motion preferences.

![Service carousel](../assets/screenshots/services-carousel.webp)

![Responsive service carousel diagram](../assets/diagrams/responsive-carousel.svg)

## Service-to-Booking Navigation

Each service has a dedicated page and a mapped destination within the pricing interface.

**Service → Service details → Matching pricing category → Package → Vehicle selection → TimeCenter**

Deep links such as `/priser?service=biltvatt` automatically activate the corresponding pricing category, package and service mode.

The booking action is determined by the selected service and vehicle type. Services without a supported booking route use a contact action.

![Service details page](../assets/screenshots/service-page.webp)

<img src="../assets/screenshots/booking-selection.webp" alt="Vehicle selection and booking action" width="340">

![Service-to-booking flow](../assets/diagrams/service-to-booking-flow.svg)

## Pricing Interface

Five service categories:

- Washing and interior cleaning
- Detailing, polishing and paint protection
- Special treatments and additional services
- Large vehicles and boats
- Tyre services and storage

The interface includes package comparisons, service-mode selection, vehicle-specific options and contextual booking actions. Four package headings have separate narrow-screen and wide-screen card layouts, yielding 20 card instances across 16 distinct package headings.

![Desktop pricing interface](../assets/screenshots/pricing-desktop.webp)

<img src="../assets/screenshots/pricing-mobile.webp" alt="Mobile pricing interface" width="340">

## Interactive Media and Reviews

| Component | Implementation |
|---|---|
| Hero media | Responsive image sources, deferred video and playback controls |
| Work gallery | Responsive cards, scroll snapping and external video previews |
| Service images | Viewport-aware and interaction-triggered loading |
| Customer reviews | Static snapshot of 113 records; five initially rendered, with further cards rendered on demand in batches of five |

![Work gallery](../assets/screenshots/work-gallery.webp)

All 113 review records are included in the initial HTML response. The remaining 108 are stored as inert JSON and rendered on demand, without requesting additional reviews from Google.

## Frontend Engineering Solutions

| Challenge | Implemented solution |
|---|---|
| Different pricing and booking combinations | Explicit service-to-package mapping |
| Incorrect or unsupported booking destinations | Validated booking routes and contact fallback |
| Offscreen carousel cards during keyboard navigation | Automatic focused-card positioning |
| Unnecessary initial media loading | Viewport-aware resource activation |
| Large initial review DOM | On-demand review rendering |
