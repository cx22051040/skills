---
name: interaction-design
description: Design and implement microinteractions, motion systems, transitions, loading states, gesture feedback, and polished UI state changes. Use when Codex needs to add interaction polish to a product UI, improve hover/focus/press behavior, create page or component transitions, design skeletons or progress indicators, build toast/notification feedback, or refine motion for usability and delight.
---

# Interaction Design

Design motion to communicate state, not decorate it. Prefer small, purposeful changes that improve feedback, orientation, continuity, and focus.

## Workflow

1. Identify the interaction goal before choosing an animation.
2. Reuse the product's existing design system, motion language, and component patterns.
3. Define states first: idle, hover, focus, pressed, loading, success, error, disabled, exit.
4. Pick the lightest implementation that fits the stack.
5. Respect accessibility and performance constraints before polishing further.

## Choose Motion Purpose

- `Feedback`: Confirm an action happened.
- `Orientation`: Show where something came from or went.
- `Focus`: Draw attention to a change that matters.
- `Continuity`: Preserve context during updates or navigation.

If the motion has no product purpose, remove it.

## Timing And Easing

Use a small shared timing scale:

- `100-150ms`: Hover, press, small feedback.
- `200-300ms`: Toggles, dropdowns, inline reveals.
- `300-500ms`: Modals, panels, route transitions.
- `500ms+`: Only for deliberate choreographed moments.

Default easing tokens:

```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in: cubic-bezier(0.55, 0, 1, 0.45);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
}
```

Use `ease-out` for entrances, `ease-in` for exits, `ease-in-out` for state changes, and spring-like motion sparingly for playful controls.

## Implementation Rules

- Prefer animating `transform` and `opacity`.
- Avoid animating `top`, `left`, `width`, and `height` unless the interaction truly requires layout animation.
- Keep animations interruptible. Never block input while motion is running.
- Preserve existing component APIs and visual language when working in an established codebase.
- Use CSS transitions for simple state changes and a motion library only when it materially improves sequencing, gestures, or layout transitions.

## Common Patterns

### Buttons And Controls

- Add a subtle hover response.
- Add a slightly stronger pressed response.
- Keep focus styles visible and distinct from hover.
- For destructive or high-stakes actions, favor clarity over playfulness.

Typical pattern:

```tsx
<motion.button
  whileHover={{ scale: 1.02 }}
  whileTap={{ scale: 0.98 }}
  transition={{ type: "spring", stiffness: 400, damping: 24 }}
/>
```

### Loading States

- Prefer skeletons when layout is known.
- Prefer progress indicators when completion can be estimated.
- Avoid spinners as the only feedback for long waits.
- Keep loading states visually related to the final content.

### State Changes

- Animate between meaningful states such as open/closed, checked/unchecked, saved/error.
- Move the part that changed instead of repainting the whole component.
- Pair motion with copy or icon changes when the new state may be ambiguous.

### Page And Panel Transitions

- Use short fades and small directional movement.
- Maintain spatial logic: entering content should not appear to come from a random direction.
- For route transitions, keep the outgoing and incoming layouts readable rather than flashy.

### Notifications And Feedback

- Toasts should enter quickly, remain readable, and leave unobtrusively.
- Success feedback can be slightly warmer or springier than error feedback.
- Do not let repeated notifications stack into visual chaos.

### Gestures

- Use gestures only when they improve speed or directness.
- Always provide a non-gesture fallback.
- Reveal thresholds with motion so dismiss, drag, or swipe actions feel predictable.

## Accessibility

Always support reduced motion. When `prefers-reduced-motion: reduce` is active:

- Remove non-essential movement.
- Shorten or eliminate transitions.
- Keep state changes clear through opacity, color, outline, copy, or layout.

Baseline CSS:

```css
@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
}
```

## Review Checklist

Before finishing, check:

- Is every animation tied to a user-understandable purpose?
- Does the interaction still work with reduced motion?
- Are hover, focus, pressed, disabled, loading, success, and error states covered where relevant?
- Does the motion feel consistent with nearby components?
- Does the change stay smooth on typical hardware?
- Does the UI remain readable and controllable during motion?
