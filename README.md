# Mintlify Website Design

A static recreation of key sections from [Mintlify](https://www.mintlify.com/)’s marketing site, built with HTML and CSS.

---

## Sections recreated

1. **Hero**
   - Full-width background image with gradient overlay
   - Header with brand logo, nav links (Resources, Documentation, Customers, Blog, Pricing), and CTAs (Contact Sales, Start for free)
   - “NEW” badge and headline: “The Intelligent Knowledge Platform”
   - Subheading and glassmorphism pill (Email address input + “Start now” button)
   - Hero illustration / dark hero image

2. **Company logos**
   - Strip of customer / partner logos (e.g. Anthropic, Coinbase, HubSpot, etc.)

3. **Feature highlights**
   - Section title: “Built for the intelligence age”
   - Subheading about AI in the docs lifecycle
   - Feature cards:
     - **LLMS.TXT & MCP** – “Build for both people and AI” with supporting copy and image
     - **Agent** – “Self-updating knowledge management” with step indicators (checkmarks and loading spinner in a dotted circle)

4. **Call to action**
   - Headline: “Make documentation your winning advantage”
   - Supporting line and buttons: “Get started for free”, “Get a demo”
   - Two blocks: “Pricing on your terms” (Pricing details link) and “Start building” (Quick Start link)

5. **Footer**
   - Logo and social links (LinkedIn, X/Twitter, GitHub)
   - Link columns: Explore, Resources, Documentation, Company, Legal
   - “Backed by enterprise-grade security” with AICPA SOC II badge
   - Status (“All systems normal”) and copyright (© 2026 Mintlify, Inc.)

---

## Fonts and colors

### Fonts

| Use         | Font                            |
| ----------- | ------------------------------- |
| Body / UI   | **Inter**, sans-serif           |
| Code / mono | **monospace** (browser default) |

Inter is used globally via `font-family: 'Inter', sans-serif` on `body`. Ensure Inter is loaded (e.g. Google Fonts) if you rely on it.

### Colors (CSS variables)

Defined in `:root` in `style.css`:

| Variable                | Hex       | Use                                                  |
| ----------------------- | --------- | ---------------------------------------------------- |
| `--color-primary`       | `#18e299` | Primary green – CTAs, links, highlights, accents     |
| `--color-primary-light` | `#90ecc5` | Lighter mint – hover states, subtle backgrounds      |
| `--color-bg`            | `#08090b` | Dark background – main surface, hero, footer         |
| `--color-white`         | `#fff`    | White – buttons, light text on dark                  |
| `--color-green`         | `#0b8c5e` | Green – badges (e.g. “NEW”)                          |
| `--light-text-color`    | `#9e9e9e` | Muted gray – secondary text, borders, dotted circles |

Additional colors used in components (e.g. glass pill, footer) are derived from these or use `rgba(255, 255, 255, …)` for overlays and borders.

---

## Running the project

Open `index.html` in a browser. No build step required. Assets (images, logos) are expected in `./assets/`.

## Screenshots

![Alt text](assets/Screenshot%202026-02-07%20at%2019.51.49.png)
![Alt text](assets/Screenshot%202026-02-07%20at%2019.51.56.png)
![Alt text](assets/Screenshot%202026-02-07%20at%2019.52.03.png)
![Alt text](assets/Screenshot%202026-02-07%20at%2019.52.11.png)
