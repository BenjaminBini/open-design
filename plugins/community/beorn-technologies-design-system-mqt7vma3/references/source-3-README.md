# Beorn App UI Kit

Applied interface kit for Beorn Technologies service and delivery workflows.

## Structure

```text
ui_kits/app/
├── README.md
├── index.html
└── components/
    ├── App.jsx
    ├── Sidebar.jsx
    ├── ServicesList.jsx
    ├── Workspace.jsx
    ├── InsightCard.jsx
    └── ContactComposer.jsx
```

## Usage

Open `ui_kits/app/index.html` in the Open Design preview. The entry file loads:

- React 18
- ReactDOM 18
- Babel standalone
- `../../colors_and_type.css`
- Each component file under `components/`

Each component exposes itself on `window.ComponentName`, and `App.jsx` composes the full interface.

## Source Basis

This kit is derived from the captured Beorn system evidence:

- Business context from `context/brand-handoff/beorn-technologies-design-system/project/README.md`.
- Tokens from `colors_and_type.css`.
- Component language from `components/Button`, `Input`, `Tabs`, `Table`, `Modal`, and marketing blocks.
- Product surfaces from the source marketing kit: services, blog, contact, and delivery materials.

The source evidence does not include a chat/workspace product shell, so this app kit models a Beorn delivery cockpit: service selection, project workspace, technical notes, and contact/composer actions.

## Design Notes

- Keep navy as the primary brand color and cyan as the active state.
- Use the spectrum gradient only once, as a top rule or status accent.
- Preserve square corners and hard navy shadows.
- Use French B2B consulting voice: "nous", "vous", concrete service language.
- Do not replace real logo files with drawn placeholders.
