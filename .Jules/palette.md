## 2026-05-21 - [Form Accessibility: Explicit Labels vs aria-label]
**Learning:** While explicit <label> elements are preferred, they can be difficult to implement in legacy or minimal layouts without causing visual regressions or requiring custom CSS.
**Action:** Use `aria-label` as a non-visual fallback when explicit labels would disrupt the layout and adding a "visually-hidden" class is not feasible or fails due to environment constraints.

## 2026-05-21 - [Decorative Emojis]
**Learning:** Decorative emojis in headings can be noisy for screen reader users if they don't provide semantic value.
**Action:** Wrap decorative emojis in <span aria-hidden="true"> to prevent them from being announced by screen readers.

## 2026-05-21 - [Layout Integrity with Accessibility]
**Learning:** Accessibility improvements must never break the visual design. Micro-UX changes should be invisible to sighted users but impactful for assistive technology users.
**Action:** Prioritize non-structural attributes (like `aria-label` and `aria-hidden`) for micro-UX improvements to ensure zero visual impact on the existing design.
