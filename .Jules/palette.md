## 2025-05-14 - Semantic Form Accessibility in Unstyled Environments
**Learning:** In projects where custom CSS is prohibited or absent, standard semantic HTML tags (like `<label>`) and basic line breaks (`<br>`) are essential for providing a usable and accessible form structure without breaking layout.
**Action:** Prioritize visible `<label>` elements with `for`/`id` associations over `aria-label` for better cognitive accessibility, even if it requires minimal HTML-only layout adjustments.

## 2025-05-14 - Context-Aware Emoji Accessibility
**Learning:** Emojis require different ARIA patterns based on their purpose: `aria-hidden="true"` for purely decorative icons to reduce screen reader noise, and `role="img"` with `aria-label` for emojis that convey meaning or sentiment.
**Action:** Audit all UI emojis to determine if they are decorative or informative, and apply the appropriate ARIA pattern.
