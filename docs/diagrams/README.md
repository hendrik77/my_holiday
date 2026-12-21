# Diagrams for presentations and docs

Light and dark SVGs explaining how My Holiday works. The C4 architecture diagrams are in
[docs/c4/](../c4/README.md). Each diagram has a JSON source next to it; edit the JSON and
re-render when the behaviour it describes changes.

| Diagram | Shows | Based on | Template |
|---|---|---|---|
| [Day counting](./my-holiday-day-counting-light.svg) ([dark](./my-holiday-day-counting-dark.svg)) | How each day of a booking is counted: 0, 0.5 or 1 | `countVacationWorkDays()` in `src/utils/calendar.ts` | `flowchart-top-down-diamonds-side-branches` |
| [Balance](./my-holiday-balance-light.svg) ([dark](./my-holiday-balance-dark.svg)) | Allowance minus § 17 reductions minus booked days (example numbers) | `computeRemainingDays()` in `src/utils/entitlement.ts` | `chart-isometric-waterfall-floating-blocks` |
| [Secure setup](./my-holiday-secure-setup-light.svg) ([dark](./my-holiday-secure-setup-dark.svg)) | Recommended deployment beyond localhost | SECURITY.md, ADR-0004, ADR-0005 | `architecture-trust-zones-ordered-panels-guard-labels-logo-nodes` |
| [Save flow](./my-holiday-save-flow-light.svg) ([dark](./my-holiday-save-flow-dark.svg)) | What happens when a vacation is saved | [Request Flow](../../ARCHITECTURE.md#request-flow) | `architecture-request-path-numbered-hops-labeled-links-logo-nodes` |
| [Roadmap](./my-holiday-roadmap-light.svg) ([dark](./my-holiday-roadmap-dark.svg)) | The five roadmap pillars | VISION.md | `hub-five-petal-radial` |

![How a vacation day is counted](./my-holiday-day-counting-light.svg)

![From allowance to days left](./my-holiday-balance-light.svg)

![Running My Holiday beyond localhost](./my-holiday-secure-setup-light.svg)

![What happens when you save a vacation](./my-holiday-save-flow-light.svg)

![Where My Holiday is going](./my-holiday-roadmap-light.svg)

## Re-rendering

Rendered locally (no network, no API key) with [svgdiagram](https://github.com/tonyzedginidze/svgdiagram) `0.1.0`.
From this folder, with the diagram's name and template from the table:

```bash
NAME=my-holiday-day-counting
TEMPLATE=flowchart-top-down-diamonds-side-branches
P="#1168BD,#0F766E,#64748B"

npx -y svgdiagram-ai@0.1.0 render "$TEMPLATE" --parameters "$NAME.json" --palette "$P" --out "$NAME-light.svg"
npx -y svgdiagram-ai@0.1.0 render "$TEMPLATE" --parameters "$NAME.json" --palette "$P" --appearance dark --out "$NAME-dark.svg"
```

The flowchart template continues its main path along each decision's first edge, so keep
the "No" edge first.
