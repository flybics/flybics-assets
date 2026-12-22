# flybics-assets

Central store for FLYBICS marketing and brand assets. Public, CDN-served via jsDelivr.

**jsDelivr base:** `https://cdn.jsdelivr.net/gh/flybics/flybics-assets@main/<path>`
(`@main` is cached ~12h; append `?v=N` to force a refresh.)

## Brand (`brand/`) — current logo

| File | Use |
| --- | --- |
| `flybics-logo.png` | Full color lockup (mark + wordmark), 800×446, light backgrounds |
| `flybics-logo-light.webp` | Lockup for light backgrounds |
| `flybics-logo-dark.webp` | Lockup for dark backgrounds |
| `flybics-logo-anim.gif` | Animated lockup, dark background, 300×206 |
| `flybics-mark.png` | Mark only (infinity/circuit), no wordmark |
| `flybics-mark.webp` | Mark only, webp |
| `favicon.svg` | Favicon / small mark |
| `flybics-og.png` | Open Graph / social share card |
| `icon-64.png`, `icon-180.png`, `icon-512.png` | App / touch icons |
| `fonts/space-grotesk-latin.woff2` | Heading font |
| `fonts/dm-sans-latin.woff2` | Body font |

**Brand colors:** navy `#0A1F3A` · logo gradient teal `#30A09E` → blue `#3B83B7`.
**Fonts:** Space Grotesk (headings) · DM Sans (body).

## Email signature (`email-signature/`)

| File | Use |
| --- | --- |
| `signature.html` | Current company signature (new logo + gradient social icons) |
| `icon-linkedin.png` | LinkedIn, teal→blue gradient, 96×96 |
| `icon-facebook.png` | Facebook, teal→blue gradient, 96×96 |
| `icon-instagram.png` | Instagram, teal→blue gradient, 96×96 |

The production signature loads images from `https://flybics.com`; these are the source copies.

## Partners (`partners/`)

- `odoo-learning-partner.png` — Odoo Learning Partner badge.

## Collateral (`collateral/`)

- `Odoo-Readiness-Checklist.pdf` — Odoo readiness lead magnet.

## Legacy (repo root) — previous hexagon brand, kept for existing links

These remain at the repo root so older jsDelivr URLs keep resolving. Do not delete.

- `flybics-logo-anim.gif` — old animated hexagon logo badge.
- `flybics-social-linkedin.gif`, `flybics-social-x.gif`, `flybics-social-instagram.gif` — old social icons.
