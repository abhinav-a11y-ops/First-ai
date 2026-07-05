## 2026-07-05 - [Accessibility Gaps in Forms and Decorative Elements]
**Learning:** Placeholder text is not a substitute for semantic <label> elements, as it disappears when the user starts typing and is not always correctly announced by screen readers. Additionally, decorative emojis can create "noise" for screen reader users if not explicitly hidden.
**Constraint Note:** Micro-UX improvements should focus on semantic HTML and accessibility attributes rather than structural redesigns or new CSS when working within strict UI boundaries.
**Action:** Always use <label> with the 'for' attribute for every form input, and wrap decorative emojis in <span aria-hidden="true">.
