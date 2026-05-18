# UI Primitives (shadcn-style)

This project includes lightweight, Tailwind-based UI primitives inspired by shadcn/ui.

Files:
- `components/ThemeProvider.tsx` — theme context and dark-mode persistence (default: dark)
- `components/ui/button.tsx` — `Button` primitive (variants: `primary`, `ghost`)
- `components/ui/input.tsx` — `Input` primitive
- `components/ui/card.tsx` — `Card` wrapper
- `components/ui/toggle.tsx` — small toggle switch
- `components/ui/index.ts` — re-exports

Usage example:

```tsx
import { Button, Input } from '../components/ui';

<Button variant="primary">Get Started</Button>
<Input placeholder="Work email" />
```

Next steps:
- Optionally add `class-variance-authority` or `tailwind-variants` for richer variant APIs.
- Integrate `shadcn/ui` primitives if you want Radix-based accessible components.

Shadcn CLI
----------------
This repo includes helper npm scripts to run the shadcn-ui CLI locally. The CLI will scaffold Radix-based components and Tailwind-friendly templates.

Initialize the shadcn workflow locally (this will create `components/ui` templates):

```bash
npm run shadcn:init
```

Add a component (example: button, input, dialog):

```bash
npm run shadcn:add -- button
npm run shadcn:add -- dialog
```

Note: The CLI may prompt for paths or options; run interactively in your terminal.
