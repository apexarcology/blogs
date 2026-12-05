# Apex Arcology — Agent Style Rules

Use this file as implementation instructions for designers, developers, and coding agents. `BRAND_GUIDELINES.md` is the authoritative specification. This checklist summarizes it and MUST NOT override it.

## Required workflow

1. Read `BRAND_GUIDELINES.md` before creating or changing a branded surface.
2. Reuse existing compliant assets and components before creating new ones.
3. Implement base colors through shared tokens. Do not scatter approximate hex values through component code.
4. Apply the typography, spacing, radii, and icon rules from the guide consistently.
5. Inspect the final rendered result at both narrow and wide viewport sizes.
6. Verify text contrast, keyboard focus, clipping, and required export properties.
7. Report any unverified checks honestly. Do not claim full compliance without verification.

## Non-negotiable visual rules

- Use Graphite `#0B0E14` for the page background and Slate `#1A2028` for surfaces.
- Use Ivory `#F8F9FA` for primary text and icon strokes.
- Use Steel `#4B5563` for decorative structure, subject to the guide's contrast rules.
- Use Accent `#F59E0B` sparingly for actions and meaningful emphasis.
- Use Inter for normal text and logo artwork for the wordmark.
- Preserve the open-bottom, crossbar-free apex and its thin amber horizon.
- Keep logos proportional and clear of surrounding content.
- Use consistent outline icons; never substitute emoji for product icons.
- Use the guide's spacing scale and corner-radius rules.
- Keep product copy concise, concrete, and in sentence case.
- Provide accessible focus states and meaningful control labels.
- Do not add decorative effects or new global brand colors without a documented exception.

## Delivery checklist

- [ ] Brand name and domain labels match the guide.
- [ ] Palette and shared tokens match exact values.
- [ ] Logo variant, proportions, minimum size, and clear space are correct.
- [ ] Typography, spacing, alignment, and icon strokes are consistent.
- [ ] Interface states and keyboard focus are visible.
- [ ] Contrast meets the thresholds on the actual rendered background.
- [ ] Layout works at 320 CSS px and text remains usable at 200% zoom.
- [ ] Final files meet destination dimensions, format, and byte limit.
- [ ] Any deviation or unverified check is documented explicitly.

For the existing GitHub avatar upload, select `apex-arcology-github-512.png`. Its measured size is 236,152 bytes, below the 1,000,000-byte limit.
