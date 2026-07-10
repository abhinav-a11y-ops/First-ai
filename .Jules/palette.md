## 2026-07-10 - Enhancing Form Accessibility and Emoji Semantics
**Learning:** In minimal HTML environments without a full CSS framework, providing explicit <label> elements and stacking them with <br> significantly improves usability. Additionally, distinguishing between decorative and semantic emojis with ARIA ensures a better screen reader experience.
**Action:** Always use <label> with 'for' attributes for form inputs, and wrap semantic emojis in <span role="img" aria-label="..."> while hiding decorative ones.
