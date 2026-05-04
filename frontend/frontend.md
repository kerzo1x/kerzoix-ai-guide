---
alwaysApply: true
---

# FRONTEND_STANDARD.md

## 1. Technical Stack & Execution
- **Stack**: Vue 3 (Composition API with `<script setup>`), Vite, TypeScript, Pinia, Axios, Tailwind CSS.
- **Runtime**: Bun only. **NEVER** use `npm`, `yarn`, or `pnpm`.
- **Execution**: **NEVER** run `bun run build` during development. Use `bun dev`.

## 2. Architecture & Taxonomy
Follow the domain-driven structure strictly:
- **`src/pages/`**: Routable views. **Primary orchestration lives here**: loading and mutating data for the route, wiring user actions, and coordinating child components. Keep page-level flow explicit in `*.vue` rather than hiding it in composables.
- **`src/{domain}/`**: Domain-specific assets (types, local UI, HTTP helpers for that domain).
    - `components/`: Components used only inside this domain.
    - `composables/`: **Helpers only** (derived state, formatting, debouncing, small reusable hooks). Not the main home for screen flow or domain rules—that stays on the page unless a helper is genuinely reused.
    - `types/`: TypeScript types for the domain.
    - **API requests**: Put typed request functions next to the domain (e.g. `src/{domain}/api.ts`) using the shared Axios instance from `src/api/`. **Call them from `src/pages/`** (or from a domain component when the action is strictly local). If multiple domains share one endpoint, a thin module under `src/api/` is acceptable.
- **`src/composables/`**: App-wide helpers with **no single domain owner** (browser utilities, generic Vue patterns). Keep this folder small.
- **`src/components/`**: Shared non-route components that are not atomic UI (e.g. `dashboard/HeaderMain.vue`).
- **`src/layouts/`**: Global page wrappers (e.g., `DashboardLayout.vue`).
- **`src/components/ui/`**: Global, reusable atomic UI elements (Buttons, Inputs, Modals).
- **`src/api/`**: Axios instance, interceptors, and only **cross-cutting** HTTP helpers that are not owned by one domain.

## 3. Engineering Principles (KISS & DRY)
- **Simplicity First**: Choose the most direct solution. Avoid complex abstractions or "future-proof" interfaces (YAGNI).
- **No Legacy-style Code**: If logic or markup is repeated more than twice, refactor it into a single reusable component or composable immediately.
- **Component Mononyms**: Filenames should be singular (e.g., `card.vue`), but the exported PascalCase name must include the path context (e.g., `ProductCard`).

## 4. Styling & Tailwind Strategy
- **Utility-First**: Write 99% of styles using Tailwind classes directly in the template.
- **CSS Extraction Policy**: Move styles to `src/assets/styles/main.css` **ONLY** for:
    - Highly repetitive elements (e.g., `.btn-primary`).
    - Global resets and CSS variables.
- **Variables**: Always use CSS variables from `variables.css` for colors, spacing, and branding. Reference them via Tailwind config or `var(--name)`.
- **SFC Styles**: The `<style>` block in `.vue` files is a last resort. Use it only for complex animations or 3rd-party overrides.

## 5. API & Error Handling
- **Centralized Axios**: All requests must use the instance in `src/api/index.ts`.
- **Global Interceptors**: Handle 401 (Unauthorized), 403 (Forbidden), and 500 (Server Error) globally via Axios interceptors.
- **No Manual Try/Catch**: Avoid wrapping every API call in `try/catch` for technical errors. Let the global handler trigger notifications (e.g., Toasts).

## 6. Component Guidelines
- **Props/Emits**: Use compiler macros: `defineProps<{...}>()` and `defineEmits<{...}>()`.
- **Templates**: Keep templates clean. If a div has too many Tailwind classes, ensure they are ordered logically (Layout -> Box Model -> Typography -> Effects).
