# Palette's Journal - Critical UX/Accessibility Learnings

## 2025-05-14 - Accessible Form Inputs and Decorative Emojis
**Learning:** Placeholders are not a substitute for labels. Screen readers and users with cognitive disabilities rely on persistent labels. Additionally, decorative emojis can be noisy for screen reader users if not properly hidden, while meaningful emojis need explicit descriptions.
**Action:** Always provide explicit <label> elements for form inputs, even if placeholders are present. Wrap decorative emojis in <span aria-hidden="true"> and meaningful ones in <span role="img" aria-label="...">.
