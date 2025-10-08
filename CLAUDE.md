# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Tech Stack

- **Astro 5.13+** - SSR-enabled web framework with Node adapter (server mode, port 3000)
- **React 19** - For interactive components only
- **TypeScript 5** - Strict mode enabled
- **Tailwind 4** - Via Vite plugin, with Shadcn/ui components
- **Supabase** - Backend services (authentication, database)

## Development Commands

```bash
# Development
npm run dev          # Start dev server on port 3000
npm run build        # Build for production
npm run preview      # Preview production build

# Code Quality
npm run lint         # Run ESLint
npm run lint:fix     # Auto-fix ESLint issues
npm run format       # Format with Prettier
```

Node version: v22.14.0 (see `.nvmrc`)

## Architecture Overview

### Rendering Strategy

- **Server-side rendering** enabled by default (`output: "server"` in astro.config.mjs)
- API routes require `export const prerender = false`
- Hybrid rendering available - mark specific pages as prerendered when needed

### Component Strategy

- **Astro components** (`.astro`) - Use for static content and layouts
- **React components** (`.tsx`) - Only when interactivity is required
- **Never use** `"use client"` or other Next.js directives

### Directory Structure

```
src/
├── layouts/           # Astro layouts
├── pages/             # Astro pages (routes)
│   └── api/           # API endpoints
├── middleware/
│   └── index.ts       # Astro middleware
├── components/
│   ├── ui/            # Shadcn/ui components
│   └── hooks/         # Custom React hooks
├── lib/
│   └── services/      # Business logic (extract from API routes)
├── db/                # Supabase clients and types
├── types.ts           # Shared types (Entities, DTOs)
├── assets/            # Internal static assets
└── styles/
    └── global.css     # Tailwind base styles
```

### Path Aliases

TypeScript configured with `@/*` -> `./src/*` for imports:
```ts
import { Button } from "@/components/ui/button"
import { cn } from "@/lib/utils"
```

## API Endpoints (Astro)

### Handler Format
```ts
// src/pages/api/example.ts
export const prerender = false

export async function GET(context) { }
export async function POST(context) { }
```

- Use **uppercase** handler names (GET, POST, etc.)
- Always set `prerender = false` for API routes
- Validate input with **Zod schemas**
- Extract business logic to `src/lib/services`
- Access Supabase via `context.locals.supabase` (not direct import)

### Environment Variables
- Access via `import.meta.env.VARIABLE_NAME`
- Cookie management: `Astro.cookies` (server-side)

## Supabase Integration

- Import `SupabaseClient` type from `src/db/supabase.client.ts` (not from `@supabase/supabase-js`)
- In Astro routes: Use `context.locals.supabase` instead of importing client directly
- Validate all backend data exchanges with Zod schemas

## Error Handling Pattern

```ts
// Handle errors and edge cases at the beginning
if (!input) return errorResponse
if (invalid) return errorResponse

// Happy path at the end
return successResponse
```

- Use **early returns** for error conditions
- Avoid unnecessary `else` statements
- Use **guard clauses** for preconditions
- Consider custom error types for consistency

## React Guidelines

- **Functional components** with hooks only
- Extract logic to custom hooks in `src/components/hooks`
- Use `React.memo()` for expensive components with stable props
- Use `React.lazy()` + `Suspense` for code-splitting
- Use `useCallback` for event handlers passed to children
- Use `useMemo` for expensive calculations
- Use `useId()` for accessibility attribute IDs
- Consider `useOptimistic` for optimistic UI updates
- Use `useTransition` for non-urgent state updates

## Tailwind CSS

- Use `@layer` directive for organizing styles (components, utilities, base)
- Arbitrary values: `w-[123px]` for one-off designs
- Dark mode: `dark:` variant
- Responsive: `sm:`, `md:`, `lg:`, etc.
- State variants: `hover:`, `focus-visible:`, `active:`
- Access theme values in CSS: `theme()` function
- Global styles: `src/styles/global.css`

## Shadcn/ui

- Configuration: `components.json`
- Style: "new-york"
- Base color: neutral
- CSS variables enabled
- Icon library: lucide-react

## Accessibility (ARIA)

- Use semantic HTML first, ARIA only when necessary
- ARIA landmarks for page regions (main, navigation, search)
- `aria-expanded` + `aria-controls` for expandable content
- `aria-live` regions for dynamic updates
- `aria-hidden` for decorative content
- `aria-label`/`aria-labelledby` for unlabeled elements
- `aria-describedby` for form input descriptions
- `aria-current` for current item in navigation/process
- Avoid redundant ARIA on native HTML elements

## Linting & Formatting

- ESLint with TypeScript, React, Astro, and accessibility plugins
- React Compiler plugin enabled (`react-compiler/react-compiler: error`)
- Prettier for formatting
- Husky + lint-staged for pre-commit hooks
- Auto-fix on commit for `.ts`, `.tsx`, `.astro` files
