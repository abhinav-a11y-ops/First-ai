## 2026-07-13 - Accessible Forms in Unstyled Environments
**Learning:** In repositories without accessible CSS frameworks or where custom CSS is prohibited, semantic HTML remains the primary tool for UX. Visible <label> elements with explicit 'for' attributes are superior to placeholders for both accessibility and cognitive load.
**Action:** Always prefer visible <label> elements over ARIA-only labels when space permits, and use pragmatic HTML-only layout (like <br>) if custom CSS is restricted.

## 2026-07-13 - Contextual Emoji Accessibility
**Learning:** Emojis require different ARIA treatments based on context. Decorative emojis in headers (e.g., in Feature Cards) should be hidden via aria-hidden="true" to reduce screen reader noise. Emojis that convey sentiment (e.g., 'Made with ❤️') must have role="img" and an aria-label to ensure the full message is received.
**Action:** Audit all emojis for their communicative intent and apply the appropriate ARIA pattern (hidden vs. labeled).
