# UX Guidelines

Ninety-nine concise rules. Use them during planning, implementation, and review.

## Hierarchy

1. Make the primary action unmistakable within three seconds.
2. Use size, contrast, and position before extra decoration.
3. Keep one dominant message or task per section.
4. Reduce simultaneous emphasis to avoid split attention.
5. Put summary before detail on dense surfaces.
6. Let headings describe purpose, not mood alone.
7. Group related controls by task outcome.
8. Preserve a predictable reading path on desktop and mobile.
9. Treat whitespace as structure, not leftover space.

## Layout

10. Align to a clear grid even when the composition feels expressive.
11. Use consistent spacing intervals across a screen.
12. Keep line length readable for body copy.
13. Avoid centering large bodies of instructional text.
14. Let containers communicate grouping only when grouping matters.
15. Use sticky regions only when they improve orientation or speed.
16. Prevent layout shift during loading and hydration.
17. Design breakpoint behavior, not just breakpoint resizing.
18. Keep thumb-reachable actions low on mobile when frequency is high.

## Navigation

19. Make current location obvious at all times.
20. Keep global navigation labels short and concrete.
21. Do not bury primary destinations under marketing language.
22. Reveal depth progressively instead of showing every choice immediately.
23. Preserve an easy way back to the main workspace.
24. Use breadcrumbs only when hierarchy is real and useful.
25. Collapse rarely used destinations before core tasks.
26. Keep navigation interaction patterns consistent across screens.
27. Distinguish navigation from actions visually and semantically.

## Forms

28. Keep labels visible; placeholders are not labels.
29. Ask only for information required at that moment.
30. Match field order to user mental models, not backend schemas.
31. Show inline validation near the field that needs correction.
32. Use helper text to prevent errors, not to narrate the obvious.
33. Mark optional fields explicitly when the rest are required.
34. Preserve entered values when validation fails.
35. Group long forms into meaningful sections.
36. Make submit state, progress, and success feedback explicit.

## Tables And Data

37. Use tables for comparison and operations, not for decorative layout.
38. Align numeric data for quick scanning.
39. Keep column labels short and unambiguous.
40. Provide sorting, filtering, or search when the dataset is large enough.
41. Make row actions discoverable without overwhelming the table.
42. Keep empty states useful by explaining what to do next.
43. Preserve header context on long scrolls when it improves orientation.
44. Use truncation carefully and provide a way to inspect full content.
45. Distinguish selected, hovered, and focused rows clearly.

## States

46. Design loading, empty, success, and error states from the start.
47. Use skeletons only when layout preview helps.
48. Prefer specific error guidance over generic failure text.
49. Confirm destructive actions with proportional friction.
50. Reflect system status honestly; never fake completion.
51. Make disabled controls explainable when possible.
52. Avoid spinner-only waits for long operations.
53. Preserve user context after an action completes.
54. Let transient feedback disappear only after it is readable.

## Accessibility

55. Keep focus-visible states obvious and keyboard reachable.
56. Do not rely on color alone to convey meaning.
57. Hit minimum touch target sizes on mobile and tablet.
58. Maintain text contrast even over gradients or imagery.
59. Respect reduced-motion preferences for nonessential animation.
60. Use semantic elements before ARIA patches.
61. Keep form controls and dialogs screen-reader understandable.
62. Ensure zoom and large text do not break core flows.
63. Write link and button labels that still make sense out of context.

## Motion

64. Use motion to support hierarchy, continuity, or feedback.
65. Keep entrance animation short and purposeful.
66. Avoid animating too many properties at once.
67. Reserve large motion for major context changes.
68. Use shared-axis or spatial transitions when navigation changes views.
69. Make hover motion subtle and informative.
70. Avoid parallax or blur that harms readability.
71. Let animation timing reinforce importance.
72. Prefer smooth interruption over locked animation sequences.

## Typography

73. Use a type scale with visible relationships between levels.
74. Keep body text readable before making it stylish.
75. Use weight contrast intentionally, not everywhere.
76. Keep all-caps short and purposeful.
77. Tighten or loosen tracking only when the font demands it.
78. Give numeric data tabular or aligned treatment when needed.
79. Preserve clear contrast between labels, values, and supporting text.
80. Avoid too many font families on one screen.
81. Let typography carry hierarchy before adding borders and fills.

## Color And Surface

82. Assign semantic meaning to color tokens, not one-off hex choices.
83. Keep accent colors rare enough to stay meaningful.
84. Use background and surface contrast to organize density.
85. Do not layer gradients, shadows, and borders without purpose.
86. Match shadow softness to the product tone.
87. Use gradient direction and intensity consistently.
88. Keep dark surfaces separated through luminance, not only hue.
89. Calibrate neutrals carefully; they shape the whole interface.
90. Check color combinations in both default and interactive states.

## Content And Feedback

91. Write UI copy to orient, reassure, and prompt action.
92. Replace vague adjectives with concrete outcomes.
93. Make CTA labels action-specific when possible.
94. Keep empty-state copy short and next-step oriented.
95. Explain metrics with units, ranges, or freshness when needed.
96. Avoid repeating the same message in headline, body, and button.
97. Let microcopy reduce risk at key decisions.
98. Prefer sentence case for product interfaces unless the brand requires otherwise.
99. Remove any element that does not aid comprehension, trust, or action.
