## 2026-07-07 - [Accessible Form Inputs and Decorative Emojis]
**Learning:** Form inputs without visible <label> tags must have an `aria-label` to provide an accessible name for screen readers, as placeholders are not a substitute for labels. Additionally, decorative emojis should be wrapped in `<span aria-hidden="true">` to prevent them from being announced by screen readers, which can disrupt the flow of content.
**Action:** Always check for missing labels in forms and ensure decorative visual elements are hidden from assistive technologies.
