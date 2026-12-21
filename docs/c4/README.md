# C4 diagrams for presentations

Presentation-ready versions of the C4 diagrams in [ARCHITECTURE.md](../../ARCHITECTURE.md),
for slides and customer-facing material. The Mermaid diagrams in ARCHITECTURE.md stay the
source of truth for developers; update these when the containers or external systems change.

| Level | Light | Dark | Source |
|---|---|---|---|
| 1 — System context | [svg](./my-holiday-c4-l1-context-light.svg) | [svg](./my-holiday-c4-l1-context-dark.svg) | [json](./my-holiday-c4-l1-context.json) |
| 2 — Containers | [svg](./my-holiday-c4-l2-containers-light.svg) | [svg](./my-holiday-c4-l2-containers-dark.svg) | [json](./my-holiday-c4-l2-containers.json) |

![C4 level 1 — system context](./my-holiday-c4-l1-context-light.svg)

![C4 level 2 — containers](./my-holiday-c4-l2-containers-light.svg)

## Re-rendering

Rendered locally (no network, no API key) with [svgdiagram](https://github.com/tonyzedginidze/svgdiagram) `0.1.0`.
Edit the JSON, then run from this folder:

```bash
P="#1168BD,#0F766E,#64748B"

npx -y svgdiagram-ai@0.1.0 render architecture-context-center-system-labeled-relations-logo-nodes \
  --parameters my-holiday-c4-l1-context.json --palette "$P" --out my-holiday-c4-l1-context-light.svg
npx -y svgdiagram-ai@0.1.0 render architecture-context-center-system-labeled-relations-logo-nodes \
  --parameters my-holiday-c4-l1-context.json --palette "$P" --appearance dark --out my-holiday-c4-l1-context-dark.svg

npx -y svgdiagram-ai@0.1.0 render architecture-nested-containers-routed-links-logo-nodes \
  --parameters my-holiday-c4-l2-containers.json --palette "$P" --out my-holiday-c4-l2-containers-light.svg
npx -y svgdiagram-ai@0.1.0 render architecture-nested-containers-routed-links-logo-nodes \
  --parameters my-holiday-c4-l2-containers.json --palette "$P" --appearance dark --out my-holiday-c4-l2-containers-dark.svg
```

Labels have length limits per template (about 24 characters for names, 28 for descriptions);
the renderer reports any field that does not fit.

The SVGs embed subsetted Inter glyphs. If an app such as PowerPoint substitutes the font,
export a PNG from a browser instead.
