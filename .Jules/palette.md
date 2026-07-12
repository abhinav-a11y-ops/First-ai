## 2026-02-12 - Form and Emoji Accessibility

**Learning:** In unstyled or minimal CSS environments, visible <label> elements are critical for both UX and accessibility. Using <br> tags to stack them is a pragmatic way to ensure readability. For emojis, it's important to distinguish between decorative ones (which should be hidden from screen readers) and those that convey sentiment or meaning (which should use role='img' and aria-label).

**Action:** Always provide explicit <label> elements for form inputs. Use aria-hidden='true' for decorative icons/emojis and role='img' with aria-label for meaningful emojis.
