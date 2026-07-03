# tdp-testproject

## Stack
- **Framework:** Next.js 16 (App Router, Turbopack)
- **Styling:** Tailwind CSS v4 + shadcn/ui
- **Language:** TypeScript
- **React:** 19

## Getting Started

```bash
npm install
npm run dev
```

## Project Structure
```
src/
├── app/          # Routes and layouts (App Router)
├── components/
│   └── ui/       # shadcn/ui components
└── lib/          # Utilities (e.g. cn() helper)
```

## Scripts
- `npm run dev` — Start dev server (Turbopack)
- `npm run build` — Production build
- `npm run start` — Start production server
- `npm run lint` — Run ESLint

## Design Rules
- Use Tailwind utility classes only, no custom CSS files
- Components go in `src/components/`
- shadcn/ui components live in `src/components/ui/`
- Keep components small and composable

## Behavior
- Always show me the plan before writing code
- Don't install packages without asking
- Prefer editing existing files over creating new ones
