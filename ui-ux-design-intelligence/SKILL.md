---
name: ui-ux-design-intelligence
description: UI/UX design intelligence for web and mobile product work across React, Next.js, Vue, Svelte, SwiftUI, React Native, Flutter, Tailwind, shadcn/ui, and HTML/CSS. Use when Codex needs to plan, build, create, design, implement, review, fix, improve, optimize, enhance, refactor, or check UI/UX code for websites, landing pages, dashboards, admin panels, e-commerce, SaaS, portfolios, blogs, and mobile apps, especially when the work depends on style direction, color systems, accessibility, animation, layout, typography, font pairing, spacing, interaction states, shadows, gradients, component quality, or design-system alignment.
---

# UI/UX Design Intelligence

Use this skill to turn a vague UI request into a specific direction, then carry that direction through code and review. Default to deliberate design choices, measurable UX improvements, and stack-aware implementation details instead of generic component rearrangement.

## Operating Model

Start every substantial task by locking five decisions:

- product type
- primary style and one supporting style
- color palette
- typography pairing
- stack constraints

If the user does not provide them, infer them from the product goal and state the assumptions while working.

## Core Workflow

### 1. Frame the job

Identify:

- action: plan, build, create, design, implement, review, fix, improve, optimize, enhance, refactor, or check
- surface: website, landing page, dashboard, admin panel, e-commerce, SaaS, portfolio, blog, or mobile app
- scope: page, flow, feature, or element
- stack: one of the 10 supported stacks

### 2. Build a design brief before touching code

Write a short internal brief with:

- product type
- audience and primary task
- visual thesis
- UX priority
- component scope
- state requirements

Use [references/product-types.md](references/product-types.md), [references/style-catalog.md](references/style-catalog.md), [references/color-palettes.md](references/color-palettes.md), and [references/typography.md](references/typography.md) to make those choices concrete.

### 3. Choose implementation rules for the stack

Read [references/stack-playbooks.md](references/stack-playbooks.md) before editing UI code. Apply the conventions for the active stack rather than forcing a cross-framework pattern.

### 4. Design the interaction layer

For each screen or component, define:

- default state
- hover or pressed state where relevant
- focus-visible state
- loading state
- empty state
- success and error states
- responsive behavior

Use [references/ux-guidelines.md](references/ux-guidelines.md) for accessibility, hierarchy, motion, layout, and state rules.

### 5. Implement with component discipline

For buttons, modals, navbars, sidebars, cards, tables, forms, and charts:

- make the primary action obvious
- reduce visual noise before adding decoration
- keep spacing and radii systematic
- ensure keyboard and screen-reader behavior is not broken
- check mobile and desktop behavior

Use [references/chart-types.md](references/chart-types.md) when a visualization is involved.

### 6. Review with a design-and-code lens

When reviewing or checking UI/UX code, prioritize:

1. accessibility failures
2. state and interaction bugs
3. layout and responsiveness regressions
4. hierarchy and readability problems
5. design-system inconsistency
6. unnecessary complexity

If the user asks for a review, lead with findings, not praise.

## Style Selection Rules

- Use one dominant style and at most one secondary style.
- Do not mix glassmorphism, neumorphism, brutalism, claymorphism, and skeuomorphism without an explicit reason.
- Prefer restrained combinations:
  - minimalism + editorial
  - bento grid + gradient mesh
  - dark mode + cyberpunk
  - flat design + data-dense enterprise
- Use brutalism, maximalism, or skeuomorphism only when the brand can support a louder identity.
- For dashboards and admin panels, default to clarity first and decoration second.

## Component Rules

### Button

- Distinguish primary, secondary, tertiary, destructive, and disabled states clearly.
- Do not rely on color alone to signal emphasis or danger.

### Modal

- Give the modal one decision or one focused workflow.
- Preserve escape, overlay dismiss behavior where appropriate, and initial focus management.

### Navbar

- Keep top-level navigation scannable in one pass.
- On mobile, reduce choice count and preserve a clear route back to home or the primary workspace.

### Sidebar

- Group destinations by task, not by arbitrary labels.
- Keep active state and collapsed behavior obvious.

### Card

- Use cards only when grouping or interaction benefits from a container.
- Avoid card soup on landing pages and dashboards.

### Table

- Prioritize scan lines, alignment, sorting, and empty/loading states.
- Use tables for comparison and operations, not for decorative layout.

### Form

- Keep labels persistent.
- Align validation with field intent and show errors near the source.

### Chart

- Choose the chart from the question being answered, not from aesthetics.
- Add titles, labels, units, legends, and no-data states when needed.

## shadcn/ui MCP

When shadcn/ui MCP is available:

- search for existing primitives before building a custom component
- use examples to validate API shape, composition patterns, and accessibility expectations
- adapt the example to the product style instead of copying it verbatim
- preserve the local design system if the repository already has one

Do not let shadcn/ui examples override the chosen art direction or product constraints.

## Reference Map

- [references/stack-playbooks.md](references/stack-playbooks.md): stack-specific implementation rules for 10 stacks
- [references/style-catalog.md](references/style-catalog.md): 55 visual styles with fit, risks, and best use cases
- [references/color-palettes.md](references/color-palettes.md): 161 named palettes
- [references/typography.md](references/typography.md): 57 font pairings
- [references/product-types.md](references/product-types.md): 161 product types and the UI priorities they imply
- [references/ux-guidelines.md](references/ux-guidelines.md): 99 concise UX rules
- [references/chart-types.md](references/chart-types.md): 25 chart types and selection heuristics

## Output Expectations

When applying this skill, produce work that leaves behind:

- a clear visual direction
- explicit UX reasoning
- stack-appropriate code changes
- accessible interaction states
- a concise explanation of what improved and why
