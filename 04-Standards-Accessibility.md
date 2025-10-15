# Accessibility (WCAG/RGAA)

GeneWeb serves HTML pages via gwd. Even without UI modernization, we ensure minimum accessibility for content and documentation.

## Principles
- Perceivable: clear headings, text alternatives, sufficient contrast.
- Operable: keyboard navigation; focus visible.
- Understandable: consistent navigation and labels.
- Robust: valid HTML, semantic elements.

## Practical Checklist (legacy-friendly)
- Headings: use h1/h2/h3 hierarchy on templates.
- Links: descriptive text (avoid "click here"); underline links in body text.
- Images: add alt text where images appear; if decorative, empty alt.
- Tables: `<th>` for headers, scope attributes where possible.
- Forms (if enabled): labels bound to inputs; error messages adjacent to fields.
- Contrast: ensure body text contrast meets WCAG AA; avoid color-only cues.
- Keyboard: tab order logical; visible focus styles.
- Language: set page language attribute where the template supports it.

## Documentation Accessibility
- Provide text alternatives for diagrams (ASCII fallback).
- Avoid color-only meaning in docs; use icons or labels.
- Keep paragraphs short, use lists for steps.
- Ensure code blocks have copyable plain text.

## Testing
- Manual checks on key templates (home, person page, search).
- Basic automated checks (e.g., html-validate or pa11y) on rendered pages in CI (optional).
- Record issues as `type:bug (accessibility)`; fix non-intrusively.
