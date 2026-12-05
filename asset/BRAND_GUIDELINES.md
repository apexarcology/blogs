# Apex Arcology — Strict Brand Guidelines

Version: 1.0  
Date: December 5, 2026  
Scope: Brand assets, websites, dashboards, app launchers, documents, and social profiles.

## 1. Authority and interpretation

This document translates the supplied Apex Arcology brand board into enforceable rules.

- **MUST / MUST NOT** indicate mandatory requirements.
- **SHOULD / SHOULD NOT** indicate defaults; exceptions require a documented reason.
- **MAY** indicates an allowed option.
- The brand name, identity statement, palette, domain names, and visual motifs come from the supplied board.
- Numeric layout rules, font selections, interface states, and accessibility requirements below are implementation standards established by this guide. They are not measurements or specifications supplied by the original board.
- The generated GitHub avatar is a raster interpretation of the reference. It is not a verified vector master.
- When the guide is silent, use the closest existing compliant pattern. Do not introduce a new visual language.

## 2. Identity and voice

**Brand name:** Apex Arcology  
**Tagline:** AI workflows for a modern life

**Identity statement:** An AI workflow ecosystem that unifies creativity, infrastructure, legal, and finance into a cohesive, human-governed system.

- Prose MUST use `Apex Arcology`. All-capital lettering MAY appear in the designed wordmark and short visual labels.
- Product language MUST be clear, calm, precise, and human-centered.
- Copy MUST describe an action or concrete benefit. Avoid unsupported claims, exaggerated promises, and decorative technical jargon.
- AI actions requiring human approval MUST communicate the approval state explicitly.
- Interface text MUST use sentence case, except short category labels styled according to Section 5.
- The tagline MUST retain its wording. Visual all-capital treatment is permitted.

## 3. Color system

| Token | Name | Exact value | Required role |
| --- | --- | --- | --- |
| `--color-ivory` | Ivory | `#F8F9FA` | Primary text, logo, primary icon strokes |
| `--color-graphite` | Graphite | `#0B0E14` | Page and canvas background |
| `--color-slate` | Slate | `#1A2028` | Cards, panels, elevated surfaces |
| `--color-steel` | Steel | `#4B5563` | Decorative borders and non-text structure |
| `--color-accent` | Accent | `#F59E0B` | Primary actions, active indicators, selected emphasis |

- These five hex values MUST be used exactly for the base palette.
- Graphite and Slate MUST dominate large surfaces. Ivory MUST dominate readable foreground content.
- Accent SHOULD occupy no more than 10% of the visible interface area, excluding photography and illustrations.
- Accent MUST NOT be used as a large page background or as routine body text.
- Muted text MAY use Ivory at 72% opacity on Graphite or Slate, subject to contrast verification. Body text MUST NOT use Steel as its default foreground.
- Steel borders MAY be decorative. Boundaries required to identify controls MUST meet the non-text contrast requirement in Section 10; use Ivory at an appropriate opacity when needed.
- A selected state MUST combine color with a visible border, icon, label, or shape change.
- Domain-specific purple, teal, or brown casts MAY appear subtly inside launcher tiles, following the reference. They MUST NOT become additional global brand colors or replace the shared palette.
- Semantic status colors MAY be introduced only as documented interface tokens with verified contrast. They MUST NOT alter the logo or imply brand endorsement of a status.

```css
:root {
  --color-ivory: #F8F9FA;
  --color-graphite: #0B0E14;
  --color-slate: #1A2028;
  --color-steel: #4B5563;
  --color-accent: #F59E0B;
  --color-text-primary: var(--color-ivory);
  --color-text-muted: rgb(248 249 250 / 72%);
  --color-background: var(--color-graphite);
  --color-surface: var(--color-slate);
}
```

## 4. Logo and mark

The core symbol is an ivory, open-bottom apex above a thin amber planetary horizon. The apex has no crossbar. The favicon variant in the reference uses the apex alone.

### Allowed variants

1. **Primary lockup:** Apex and horizon above the Apex Arcology wordmark.
2. **Horizontal lockup:** Symbol beside the wordmark, using the supplied composition.
3. **App and avatar mark:** Apex and horizon on a dark square background.
4. **Favicon:** Apex alone, with sufficient contrast at 16–64 px.

### Mandatory constraints

- Logos MUST retain their original aspect ratio and internal proportions.
- Logos MUST NOT be stretched, skewed, rotated, outlined, or rebuilt using a standard text font.
- The apex MUST NOT gain a crossbar, enclosing triangle, or unrelated symbol.
- The horizon MUST remain a thin upward arch with restrained warm emphasis near its center.
- Existing raster assets MUST NOT be traced or regenerated and described as an exact original master.
- Logos MUST sit on Graphite, Slate, or sufficiently dark, visually quiet imagery.
- Clear space around a standalone mark MUST be at least 25% of the apex height, measured from the outermost visible symbol edge. Lockups MUST use at least the same proportion based on their apex height.
- No text, border, or neighboring icon may enter that clear space.
- The full wordmark SHOULD be displayed at least 180 CSS px wide. Below that, use the standalone mark.
- The horizon mark SHOULD be displayed at least 48 CSS px wide. At smaller sizes, use the apex-only favicon variant.
- Social avatars MUST keep the entire symbol and its clear space inside a centered circular crop. The background MUST fill the square.
- Avatar files MUST be square PNGs in sRGB. For an uploader requiring less than 1 MB, files MUST be smaller than 1,000,000 bytes.

### Available assets

- `apex-arcology-github-512.png`: 512 × 512 GitHub avatar; 236,152 bytes. Use for the upload with the under-1-MB requirement.
- `apex-arcology-github.png`: Larger generated raster source; 1,506,364 bytes. Do not use for that upload limit.

These assets are supplied alongside this guide. Neither is a vector master.

## 5. Typography

The reference specifies a clean, modern geometric sans serif without naming a font. The following is the implementation default:

- Interface and document typeface: **Inter**.
- Fallback stack: `Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.
- Code and technical identifiers: `ui-monospace, SFMono-Regular, Menlo, Consolas, monospace`.
- The wordmark MUST use the logo artwork; it MUST NOT be typeset with Inter.
- One primary text family MUST be used consistently per surface.

| Role | Size | Weight | Line height | Tracking |
| --- | --- | --- | --- | --- |
| Display | 48–64 px | 600 | 1.1 | -0.02em |
| Page heading | 32–40 px | 600 | 1.2 | -0.01em |
| Section heading | 24 px | 600 | 1.3 | 0 |
| Card heading | 18–20 px | 600 | 1.35 | 0 |
| Body | 16 px | 400 | 1.5 | 0 |
| Supporting text | 14 px | 400 | 1.5 | 0 |
| Category label | 12–14 px | 600 | 1.4 | 0.12em |

- Category labels MAY use capitals. Paragraphs, buttons, navigation, and long headings MUST NOT use widely spaced capitals.
- Text MUST remain readable at 200% zoom. Font sizes MUST NOT be reduced to make content fit.
- Body copy SHOULD remain between 45 and 75 characters per line on wide screens.

## 6. Layout, spacing, and surfaces

- Spacing MUST use the scale `4, 8, 12, 16, 24, 32, 48, 64, 96` px. Optical adjustments of up to 2 px are permitted for icon alignment.
- Page gutters MUST be at least 16 px on small screens, 24 px on medium screens, and 32 px on large screens.
- Standard content SHOULD use a centered maximum width of 1280 px. Data-heavy workspaces MAY exceed this with a documented reason.
