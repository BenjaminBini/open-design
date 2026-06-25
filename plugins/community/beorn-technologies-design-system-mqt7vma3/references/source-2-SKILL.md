---
name: beorn-technologies-design-system
description: Use this skill to generate Beorn Technologies branded web prototypes, marketing pages, proposal decks, dashboards, and reusable UI modules. Use when the user asks for Beorn, Liferay/LumApps service materials, French digital engineering consulting assets, or wants this Open Design package applied to a future artifact.
user-invocable: true
---

# Beorn Technologies Design System

This is a reusable Claude Design-style skill package. It includes the expected reusable sections for What is inside, Source context, When to use, How to use, and design-system highlights grounded in source evidence.

## What's inside

This package contains the reusable Open Design design system for Beorn Technologies:

- `README.md` — package guide, source context, contents, preview manifest, and reuse workflow.
- `DESIGN.md` — canonical visual, product, component, motion, voice, and anti-pattern rules.
- `colors_and_type.css` — executable CSS tokens for colors, typography, spacing, radius, shadow, buttons, and semantic text classes.
- `assets/` and `uploads/` — preserved logo and mark PNG files from the source handoff.
- `preview/` — focused Design System review cards for colors, typography, spacing, components, and brand assets.
- `components/` — source-backed React component primitives and their review cards.
- `ui_kits/marketing-site/` — source-backed marketing site kit from the captured handoff.
- `ui_kits/app/` — browser-runnable applied interface kit that composes modular React components.
- `source_examples/` — preserved representative component and marketing source examples.
- `context/` — provenance intake, including the uploaded Beorn handoff zip extraction.

No `build/` directory is included because the captured evidence did not contain build/runtime icon paths such as `context/.../files/build/...`. If future evidence includes those files, copy them byte-for-byte into a root `build/` directory.

## Source context

The package is based on `context/source-context.md` and the uploaded `assets_Beorn-Technologies-Design-System-handoff.zip`, extracted at:

`context/brand-handoff/beorn-technologies-design-system/project/`

The source identifies Beorn Technologies as a French ESN / digital engineering partner based in Toulouse. Beorn works across Liferay DXP and Commerce, LumApps intranet and digital workplace, custom software development, integration, maintenance, migration, training, and advisory.

Preserved evidence includes:

- Primary logo and mark PNG assets.
- `colors_and_type.css` token file.
- Component source and component cards.
- Marketing-site UI kit.
- Preview cards and design-system manifest.

## When to use

Use this skill for:

- Beorn Technologies marketing pages, landing pages, service pages, and blog/article surfaces.
- Client pitch or proposal decks in the Beorn visual language.
- Liferay, LumApps, portal, intranet, digital workplace, commerce, migration, TMA, and custom software delivery artifacts.
- Internal dashboards, delivery workspaces, or service evaluation prototypes for Beorn.
- Any future Open Design project that names this design system as its active visual direction.

## How to use

1. Read `README.md` for source context, package contents, and the preview manifest.
2. Read `DESIGN.md` for canonical rules before choosing layout, copy tone, or component behavior.
3. Include `colors_and_type.css` in every generated HTML artifact.
4. Inspect `preview/` to confirm the concrete look: brand assets, primary colors, light/dark themes, type specimens, spacing, shadows, buttons, and inputs.
5. Reuse assets from `assets/` or `uploads/`; do not redraw the logo or replace it with a placeholder.
6. Inspect `source_examples/` and `components/` when you need implementation patterns.
7. Use `ui_kits/marketing-site/` for public website compositions and `ui_kits/app/` for product/workspace compositions.
8. Keep generated artifacts square-cornered, navy-led, cool-neutral, and restrained with at most one spectrum-gradient moment per screen.

## Design System Highlights

These highlights are grounded in the uploaded Beorn handoff extracted under `context/brand-handoff/` and the root token file copied from that source package.

- **Color:** Beorn navy `#10314F` is the dominant brand color. Cyan `#0095B5` is the primary accent. The spectrum ring is reserved for one signature moment per screen.
- **Type:** Schibsted Grotesk for display and UI chrome, Source Serif 4 for body and long-form copy, DM Mono for eyebrows and technical metadata.
- **Shape:** all radii resolve to `0`; keep hard 90-degree corners across buttons, cards, inputs, tags, and modals.
- **Elevation:** use hard navy offset shadows, never soft generic shadows or neon glows.
- **Voice:** French B2B consulting tone, collective "nous", formal "vous", concrete service language, no emoji, no startup hype.
- **Product context:** Beorn is not Liferay-only; include LumApps and custom software development / maintenance when describing the business broadly.
