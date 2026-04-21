# Stack Playbooks

Use these rules before editing UI code.

## React

- Prefer composition over giant prop-driven components.
- Keep presentational components small and predictable.
- Use semantic HTML first, then layer behavior.
- Co-locate state with the interaction that owns it.
- Use CSS variables for theme tokens when the codebase supports them.
- Preserve keyboard and focus behavior during refactors.

## Next.js

- Decide early which parts belong in server components and which need client interactivity.
- Keep above-the-fold content fast and stable during hydration.
- Avoid pushing basic layout work into heavy client bundles.
- Use route-level loading and error states deliberately.
- Treat image, font, and metadata choices as part of UX quality.

## Vue

- Use computed state for derived UI decisions instead of duplicating values.
- Keep template structure readable and avoid deeply nested conditionals.
- Prefer slots for reusable layout patterns.
- Make transitions purposeful and consistent.
- Keep component naming aligned with the design system.

## Svelte

- Lean on simple reactive declarations for UI state.
- Avoid over-abstracting components before patterns repeat.
- Keep transitions lightweight and tied to meaning.
- Use stores for shared UI state only when local state is not enough.
- Let markup stay clean and expressive.

## SwiftUI

- Use native layout, typography, spacing, and platform affordances before inventing custom chrome.
- Respect Dynamic Type, safe areas, and platform navigation behavior.
- Design for touch targets, not cursor assumptions.
- Treat motion and hierarchy as part of the iOS feel.
- Check light mode, dark mode, and larger text sizes.

## React Native

- Design around touch, gesture, and scroll ergonomics.
- Keep density reasonable on small screens.
- Avoid web-only assumptions such as hover-dependent actions.
- Use platform-aware spacing and navigation behavior.
- Test empty, offline, loading, and permission states.

## Flutter

- Treat Material or Cupertino choices as a product decision, not a default accident.
- Keep theme tokens centralized.
- Use layout widgets systematically instead of deep nesting without intent.
- Preserve 60fps by keeping heavy effects restrained.
- Verify typography scale and spacing across device sizes.

## Tailwind

- Use tokens and utility composition to express a design system, not random class piles.
- Extract repeating patterns into components when the intent is repeated.
- Keep spacing, radius, and shadow scales consistent.
- Use arbitrary values sparingly and only when design intent demands it.
- Prefer readable class ordering when touching existing code.

## shadcn/ui

- Start from primitives and compose the product-specific behavior around them.
- Keep variant naming purposeful and minimal.
- Override styling through tokens and class composition instead of rewriting everything.
- Preserve accessibility behavior from the primitive unless the product requires stronger constraints.
- Search MCP examples before inventing uncommon patterns.

## HTML/CSS

- Start with semantic structure and progressive enhancement.
- Use CSS custom properties for colors, spacing, type, radius, and shadows.
- Build responsive layout with clear breakpoints and fluid behavior.
- Avoid div-heavy markup when semantic elements communicate structure better.
- Keep motion, hover, and focus states explicit in CSS.
