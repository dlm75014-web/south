# DESIGN.md — Évasion éditoriale

## Overview
Design system for an original premium tailor-made travel website, inspired by the editorial qualities of the reference https://www.voyageursdumonde.fr/voyage-sur-mesure (examined 13 December 2026).
The reference uses cinematic full-bleed imagery, expressive serif typography, understated navigation, editorial photography and alternating text/image compositions. Translate these principles into a distinct brand identity. Do not copy its logo, wording, proprietary photos, exact page composition or visual signature.

## Colors
The following palette is a proposed adaptation, not extracted CSS. Use warm mineral neutrals, a restrained earthy accent and near-black ink.
- Primary / deep clay: #963E2D — primary CTA and selected controls; white text.
- Primary hover: #763024.
- Ink: #242321 — headings and body.
- Secondary text: #62605B.
- Canvas: #FAF8F3 — default page background.
- Surface: #EFEAE2 — editorial feature panels.
- White: #FFFFFF — text over adequately shaded photography and form surfaces.
- Border: #D8D1C7 — subtle dividers.
- Focus: #35685E — 2px visible outline.
- Error: #A12B28; Success: #35685E.
Use accent sparingly; photography should carry most of the color. Never use electric blue or purple gradients. Prefer solid surfaces.

## Typography
Observed: elegant high-contrast serif headlines, selective italic emphasis, neutral sans-serif for utility text. Actual fonts not verified. Proposed freely available pair:
- Display and headlines: Instrument Serif, regular and italic.
- Body and UI: DM Sans, regular 400, medium 500, semibold 600.
- Fallbacks: Georgia, serif; system-ui, sans-serif.
- Display: 76px / 1.02 desktop, 48px / 1.05 mobile; regular.
- H1: 64px / 1.08 desktop, 42px mobile.
- H2: 44px / 1.12 desktop, 34px mobile.
- H3: 30px / 1.15 desktop, 26px mobile.
- Editorial introduction: serif 25px / 1.35 desktop, 22px mobile.
- Body: 16px / 1.55.
- Navigation / CTA: 14px / 1.3, medium.
- Caption: 13px / 1.4.
Use italic for one meaningful phrase, not whole paragraphs. Use sentence case. No Inter, Roboto or Arial. Limit paragraphs to 65–75 characters per line.

## Layout
Proposed grid: 12 columns, max content 1360px, desktop margins 48px, gutters 24px; tablet 8 columns and 28px margins; mobile 4 columns and 20px margins.
Spacing scale: 4, 8, 12, 16, 24, 32, 48, 64, 80, 112px.
Section rhythm: 80–112px desktop; 56–72px mobile. Use whitespace rather than separators everywhere.
Alternate expansive photography, calm text-led sections, asymmetric image compositions and compact utility areas. Do not reproduce the original website's section order or exact mosaic. Give one visual priority per viewport.
Hero: 75–90vh desktop, min-height 520px; mobile 65–75vh with natural crop. Use original images or licensed video; left or center composition determined by subject position. Keep text away from faces and bright highlights.

## Components
- Header: own distinctive wordmark, compact primary navigation, one clear contact/conversion action. Transparent over hero if contrast permits; opaque warm canvas on scroll. Height 80px desktop / 64px mobile. Border 1px on scroll. Do not mimic original logo placement exactly.
- Immersive hero: full-bleed original cinematic image or subtle video, one concise headline, one supporting line and primary action. Optional search below copy. Use a localized dark scrim only where necessary; avoid heavy full-image gradients. Video requires pause and static poster for reduced motion.
- Primary CTA: deep clay fill, white label, 48px minimum height, 24px horizontal padding, radius 6px. Hover darkens. Secondary CTA: transparent with 1px contrasting border; text link with understated underline. Focus ring visible.
- Destination search: clearly labeled field, 52–56px high, white background, 1px border, 8px radius; search icon and explicit accessible name. Results and empty states must be useful.
- Editorial image tile: image dominant, 12px radius, no shadow; optional short serif title beneath or on a darkened image area. Use varied ratios, including 4:5 portrait and 3:2 landscape. Avoid identical card triplets.
- Trip feature: one substantial landscape image, destination/title, duration and a concise description, plus an action. Do not invent pricing or reviews. Cards use consistent metadata alignment.
- Editorial feature: warm surface with a large serif heading and an asymmetric photo/story pairing.
- Trust/value section: restrained list or text-led layout, authentic evidence only; avoid decorative icon grids.
- Footer: dark ink or mineral surface, clear link groups, real contact details and newsletter only if relevant. Stack groups or use accessible accordion on mobile.
- Form inputs: 48px minimum height, 1px border, persistent labels, explicit error messages. Disabled state uses reduced contrast but remains readable. Loading states preserve layout.
- Interaction: hover may subtly underline or scale imagery (max 1.03), 180–250ms ease-out. No decorative parallax or autoplay sound.

## Imagery and Iconography
Realistic editorial travel photography: natural light, human presence in context, textured landscapes, documentary framing, authentic cultural detail. Mix wide views with intimate details. Moderate saturation, natural skin tones, fine film-like grain if appropriate. Avoid stock-photo clichés, oversaturated skies, generic AI landscapes and staged luxury poses. Curate coherent crops per device. Use original or licensed assets, never the reference site's media.
Icons: simple 1.5px outline, 20–24px, used only for navigation or helpful actions. No emoji or decorative pictograms. Use meaningful alt text for content photography.

## Responsive
- Desktop >= 1024px: 12-column editorial grid, horizontal navigation, varied visual proportions.
- Tablet 768–1023px: 8 columns, simplify navigation and reduce headline sizes.
- Mobile < 768px: single-column reading order, generous 20px margin, menu button, full-width actions as appropriate; reorder imagery intentionally and preserve meaningful crop. No horizontal overflow.
- Maintain 44px minimum interactive targets, keyboard operation, logical headings, readable focus and WCAG AA contrast (4.5:1 normal text, 3:1 large text). Test contrast on actual photography; never rely on white text without checking. Support reduced motion.

## Design Tokens
```css
:root {
  --color-primary: #963E2D;
  --color-primary-hover: #763024;
  --color-text: #242321;
  --color-text-muted: #62605B;
  --color-background: #FAF8F3;
  --color-surface: #EFEAE2;
  --color-white: #FFFFFF;
  --color-border: #D8D1C7;
  --color-focus: #35685E;
  --color-error: #A12B28;
  --color-success: #35685E;
  --font-display: "Instrument Serif", Georgia, serif;
  --font-body: "DM Sans", system-ui, sans-serif;
  --radius-button: 6px;
  --radius-input: 8px;
  --radius-image: 12px;
  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
  --space-12: 48px;
  --space-16: 64px;
  --space-20: 80px;
  --space-28: 112px;
  --container-max: 1360px;
}
```

## Do's and Don'ts
- Do apply the design system to the supplied wireframe and preserve its information architecture and UX priorities.
- Do design an original brand with a magazine-like visual rhythm and high-quality imagery.
- Do use concise action-oriented content, strong hierarchy and carefully chosen photographic subjects.
- Don't copy the reference brand, logo, wording, photographs, exact layout or distinctive component arrangement.
- Don't use generic three-card grids, floating glass panels, oversized pill buttons everywhere, blurred drop shadows, blue/purple gradients, or artificial badges.
- Don't add filler copy, invented testimonials, unnecessary icons or decorative labels.
- Don't sacrifice usability for the sake of immersive visuals.

## Source and validation
Observed in the reference: full-screen video hero, overlay navigation that becomes light on scroll, large serif title, italic section accents, warm neutral editorial panel, terracotta-toned action, asymmetrical photo tiles, discreet utility typography. Values above are proposed for an original implementation rather than exact measured source properties. Mobile layouts and interaction states are recommendations, not verified observations.
Before delivery, inspect generated screens at 1440, 768 and 390px, check contrast and focus, and verify that the result is visually distinct from the reference.
