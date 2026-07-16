## 2026-07-16 - Accessible Forms in Unstyled Environments
**Learning:** In minimalist environments lacking a CSS framework or stylesheet, semantic accessibility (like `<label>` elements) can break layouts if not handled carefully. Placeholders are insufficient for accessibility as they disappear upon input.
**Action:** Use `<label>` elements with the `for` attribute and stack them with `<br>` tags to ensure a readable, accessible, and functional layout when CSS is absent or minimal.

## 2026-07-16 - Meaningful Emojis and Screen Readers
**Learning:** Emojis used to convey sentiment (like ❤️ for "love") are often ignored or misread by screen readers if not properly marked up.
**Action:** Wrap meaningful emojis in a `<span>` with `role="img"` and a descriptive `aria-label` to ensure the sentiment is communicated to all users.
