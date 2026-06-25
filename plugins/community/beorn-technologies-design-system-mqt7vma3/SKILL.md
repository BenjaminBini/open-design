# Beorn Technologies Design System

Reusable Open Design package for Beorn Technologies branded web prototypes, marketing pages, proposal decks, dashboards, and applied interface kits.

This is a Claude Design-style package guide: it explains the source-backed Product Overview/Product Context, primary UI surfaces, core capabilities, package contents, preview manifest, and reuse workflow.

## Product Overview

Beorn Technologies is a French digital engineering company based in Toulouse, Occitanie. Source evidence in `context/brand-handoff/beorn-technologies-design-system/project/README.md` describes Beorn as an ESN and digital engineering partner founded in 2007 with three complementary practices:

- Liferay DXP, Commerce, portals, migrations, and maintenance.
- LumApps intranet and digital workplace projects.
- Custom software development, integration, TMA, training, advisory, cloud, and IoT work.

The product and service system supports enterprise clients through digital transformation work, and offers implementation patterns for public marketing, service discovery, technical publishing, lead capture, and delivery workspace experiences.

The primary source-backed UI surfaces are:

- Corporate marketing website and service pages.
- Blog / article surfaces for technical content.
- Delivery, proposal, and internal enablement materials.
- Component primitives for forms, navigation, feedback, overlays, data, and editorial/deck modules.

The core capabilities evidenced by the source package are Liferay and LumApps service positioning, custom software delivery, technical blog/editorial publishing, lead/contact conversion, reusable React primitives, and composed marketing-site modules.

The package visual language is navy-led, cool-neutral, square-cornered, and uses the Beorn logo’s spectrum ring as a restrained signature accent.

## Product Context

The system is grounded in the uploaded Beorn handoff, not inferred from a URL alone. Use it for Beorn’s public brand surfaces, service sales flows, technical blog/editorial surfaces, proposal decks, and delivery workspaces tied to Liferay, LumApps, and bespoke software engagements.

## Source References

- `context/source-context.md` — setup intake contract and evidence inventory.
- `assets_Beorn-Technologies-Design-System-handoff.zip` — uploaded source handoff.
- `context/brand-handoff/beorn-technologies-design-system/project/` — extracted handoff package.
- `context/brand-handoff/beorn-technologies-design-system/project/colors_and_type.css` — source token file.
- `context/brand-handoff/beorn-technologies-design-system/project/components/` — source component implementation evidence.
- `context/brand-handoff/beorn-technologies-design-system/project/ui_kits/marketing-site/` — source-backed composed marketing kit.

No GitHub repositories or local code folders were linked in `context/source-context.md`, so no GitHub or local-code command snapshots are required for this package. The captured source evidence is the uploaded Beorn handoff.

## Package Contents

```text
.
├── DESIGN.md
├── README.md
├── SKILL.md
├── colors_and_type.css
├── assets/
│   ├── beorn-b-mark.png
│   ├── logo-beorn-tech-RVB.png
│   └── logo-beorn-tech-white.png
├── uploads/
│   ├── beorn-technologies.png
│   ├── logo-beorn(1).png
│   ├── logo-beorn-tech-RVB-523d9fc3.png
│   └── logo-beorn-tech-RVB.png
├── fonts/
│   └── README.md
├── preview/
├── components/
├── source_examples/
├── ui_kits/
│   ├── app/
│   └── marketing-site/
├── context/
└── _ds_manifest.json
```

`build/` is intentionally absent. The evidence contains uploaded logo assets but no captured runtime installer, tray, or build icon files under a `context/.../files/build/...` path. If future evidence captures those files, preserve them byte-for-byte in root `build/` and update this manifest.

## Reuse Workflow

1. Read `DESIGN.md` first. It is the canonical rule set for color, type, spacing, layout, components, motion, voice, and anti-patterns.
2. Include `colors_and_type.css` in generated HTML:

   ```html
   <link rel="stylesheet" href="colors_and_type.css">
   ```

3. Use preserved logos from `assets/` or `uploads/`; do not redraw or invent Beorn marks.
4. Review `preview/*.html` for compact visual cards before creating new artifacts.
5. Pull source-backed implementation examples from `components/`, `source_examples/`, `ui_kits/marketing-site/`, or `ui_kits/app/`.
6. Keep surfaces square-cornered, navy-led, cool-neutral, and restrained. Use the spectrum gradient at most once per screen.

## Design Tokens

The executable tokens live in `colors_and_type.css`.

Core tokens:

- `--beorn-navy: #10314F`
- `--beorn-navy-deep: #0A1F33`
- `--beorn-cyan: #0095B5`
- `--beorn-gradient` — spectrum ring gradient from cyan through orange.
- `--font-display: 'Schibsted Grotesk'`
- `--font-sans: 'Source Serif 4'`
- `--font-mono: 'DM Mono'`
- `--radius-*`: `0`
- `--shadow-*`: hard navy offset shadows.

The source package does not include font binaries. `colors_and_type.css` binds type through Google Fonts `@import`.

## Assets

Preserved source assets:

- `assets/beorn-b-mark.png` — square Beorn B mark.
- `assets/logo-beorn-tech-RVB.png` — full-color logo on light.
- `assets/logo-beorn-tech-white.png` — knocked-out logo for dark surfaces.
- `uploads/` — original uploaded logo variants from the handoff.

`preview/brand-assets.html` visibly references these files through real `<img>` tags.

## Source Examples

Representative source-backed examples were copied outside `context/` for easier reuse:

- `source_examples/components/Button.jsx`
- `source_examples/components/Input.jsx`
- `source_examples/components/Tabs.jsx`
- `source_examples/components/Modal.jsx`
- `source_examples/components/Table.jsx`
- `source_examples/ui_kits/marketing-site/Header.jsx`
- `source_examples/ui_kits/marketing-site/Hero.jsx`
- `source_examples/ui_kits/marketing-site/ServiceCard.jsx`

These are substantive implementation examples copied from the extracted source package, not filename-only stubs.

## UI Kits

### `ui_kits/marketing-site/`

Source-backed React kit for Beorn’s public marketing surface. It includes `Header`, `Hero`, `ServiceCard`, `StatsStrip`, `BlogCard`, `TestimonialQuote`, `CtaBanner`, `Footer`, and a browser-runnable `index.html`.

### `ui_kits/app/`

Applied interface kit for Beorn service and delivery workflows. It is browser-runnable and composes modular JSX files:

- `components/Sidebar.jsx`
- `components/ServicesList.jsx`
- `components/Workspace.jsx`
- `components/InsightCard.jsx`
- `components/ContactComposer.jsx`
- `components/App.jsx`

The app kit loads `../../colors_and_type.css`, React, ReactDOM, and Babel standalone, then mounts `App` into `#root`.

## Preview Manifest

Every generated `preview/*.html` card is listed here. Keep this section synchronized with the actual files.

| Path | Inspect | Demonstrates |
| --- | --- | --- |
| `preview/brand-assets.html` | Preserved logo and mark files loaded with real image tags. | `assets/beorn-b-mark.png`, `assets/logo-beorn-tech-RVB.png`, `assets/logo-beorn-tech-white.png`, source asset preservation. |
| `preview/brand-icons.html` | Lucide substitution guidance and stroke icon treatment. | Icon style, technical UI icon behavior. |
| `preview/brand-logo-onDark.html` | Knocked-out logo on navy. | `assets/logo-beorn-tech-white.png`, dark brand surface. |
| `preview/brand-logo-primary.html` | Full-color logo on light. | `assets/logo-beorn-tech-RVB.png`, primary brand mark. |
| `preview/brand-pattern.html` | Spectrum ring motif usage. | Gradient accent restraint and decorative pattern behavior. |
| `preview/colors-brand-core.html` | Navy brand color and core neutral roles. | `--beorn-navy`, deep navy, cool neutrals. |
| `preview/colors-gradient.html` | Signature gradient treatment. | `--beorn-gradient`, gradient-text utility. |
| `preview/colors-neutrals.html` | Cool neutral scale. | `--neutral-0` through `--neutral-900`. |
| `preview/colors-primary.html` | Primary action and accent swatches. | Navy, cyan, semantic action roles. |
| `preview/colors-semantic.html` | Success, warning, danger, info roles. | Semantic color tokens. |
| `preview/colors-spectrum.html` | Logo-derived spectrum ring palette. | Cyan, blue, indigo, violet, magenta, coral, orange. |
| `preview/colors-theme-dark.html` | Dark Beorn surface. | Navy canvas, white logo, cyan accents, dark panels. |
| `preview/colors-theme-light.html` | Light Beorn surface. | White and cool-neutral surfaces, navy text, accent rule. |
| `preview/components-badges.html` | Tinted topic and status labels. | Badge and tag color behavior. |
| `preview/components-buttons.html` | Button variants and interaction language. | `.b-btn`, hard shadow, primary/accent/ghost variants. |
| `preview/components-cards.html` | Standard and featured cards. | White panels, 1px border, hard shadow, gradient top bar. |
| `preview/components-forms.html` | Existing source-backed form preview. | Input/select/focus/hint behavior from package cards. |
| `preview/components-inputs.html` | Focused input and composer states. | Label-first fields, cyan focus, squared controls. |
| `preview/components-navbar.html` | Header and CTA composition. | Logo, sticky nav, navy CTA. |
| `preview/spacing-radii.html` | Radius tokens. | All radii resolve to 0. |
| `preview/spacing-radius.html` | Focused radius card. | Square card, button, field, and badge examples. |
| `preview/spacing-scale.html` | Source 4px spacing scale card. | Token bars from 4px to 96px. |
| `preview/spacing-shadows.html` | Hard navy offset shadows. | `--shadow-xs` through `--shadow-xl`. |
| `preview/spacing-tokens.html` | Focused spacing token ladder. | 4px base grid and section/card spacing guidance. |
| `preview/type-body.html` | Body text specimens. | Source Serif 4 body and lead text. |
| `preview/type-display.html` | Display specimen. | Schibsted Grotesk 800, tight tracking, navy. |
| `preview/type-headings.html` | Heading hierarchy. | H1-H4 scale and weights. |
| `preview/type-mono-eyebrow.html` | Mono and eyebrow style. | DM Mono, uppercase tracking. |
| `preview/typography-specimens.html` | Combined type specimen. | Display/body/mono pairing in one review card. |

## Package Audit Notes

- GitHub evidence: none linked in `context/source-context.md`.
- Local code evidence: none linked in `context/source-context.md`.
- Brand evidence: uploaded Beorn handoff zip extracted under `context/brand-handoff/`.
- Runtime build assets: none captured, so no root `build/` directory is created.
- Fonts: no font binaries captured; token file uses Google Fonts imports.

## Voice Rules

Write in a professional French B2B consulting voice. Use collective "nous" and formal "vous" for French surfaces. Do not use emoji. Do not describe Beorn as only a Liferay agency; include LumApps and custom software work when describing the broader company.

## Provenance

Formalized by Open Design from candidate 73e1a9cb-7c7e-4656-adc3-9dd380d4cb73.
