---
name: accessibility-review
description: Accessibility review of UI code against WCAG 2.2 AA covering semantic HTML, ARIA usage, keyboard navigation, focus management, color contrast, labels, alt text, forms, and dynamic content. Use when a change touches components, templates, markup, styles, or user-facing text, or when the user asks for an accessibility review.
---

# Accessibility Review

Review against WCAG 2.2 Level AA unless the project specifies otherwise. Check the markup and styles you can see. Note that some issues, such as actual contrast ratios and screen reader behavior, need runtime testing to confirm.

## Checklist

**Semantic structure**

- Are native elements used where possible (`button`, `a`, `nav`, `main`, `label`, `ul`) instead of `div` or `span` with click handlers?
- Is there one `h1` per page, with headings in logical order and not chosen for visual size?
- Are landmarks used so screen reader users can skip to main content and navigate sections?
- Are tables marked up with `th`, `scope`, and captions where needed?

**Keyboard and focus**

- Can every interactive element be reached and operated by keyboard alone?
- Is the focus order logical and matches the visual order?
- Is focus visible, and not removed with `outline: none` without a replacement?
- Are focus traps intentional and escapable (for example, in modals), with focus returned on close?
- Are there keyboard shortcuts that could conflict with assistive tech?

**Names, labels, and text alternatives**

- Do form inputs have associated labels, not placeholder-only labels?
- Do icon-only buttons and links have accessible names?
- Do images have meaningful `alt` text, or `alt=""` when decorative?
- Are link texts descriptive out of context, not "click here" or "read more" alone?
- Is the page language set, and are language changes marked up?

**ARIA**

- Is ARIA used only when native HTML can't do the job?
- Are ARIA roles, states, and properties valid and correctly applied (`aria-expanded`, `aria-controls`, `aria-describedby`, `aria-invalid`)?
- Do custom widgets follow the expected ARIA Authoring Practices pattern?
- Are there conflicting or redundant ARIA attributes?

**Forms and errors**

- Are errors identified in text and associated with their fields?
- Are required fields indicated in more than color alone?
- Are instructions available before the user has to make an error?

**Dynamic content**

- Are status messages, toasts, and async results announced with `role="status"`, `role="alert"`, or `aria-live` as appropriate?
- Are loading states communicated to assistive tech?
- Are modals, drawers, and menus announced and managed correctly?

**Visual design**

- Does text meet contrast minimums: 4.5:1 for normal text, 3:1 for large text and UI components?
- Is information conveyed by color alone?
- Does text resize to 200% and reflow at 320px width without horizontal scrolling?
- Do animations respect `prefers-reduced-motion`?
- Are touch targets at least 24×24 CSS pixels (WCAG 2.2 target size)?

**Media**

- Do videos have captions, and audio has transcripts where relevant?
- Do auto-playing media stop or pause, or offer controls?

## Severity guidance

- **Blocker**: content or functions unusable for some users, such as keyboard traps, missing form labels, or missing alt text on informative images.
- **Major**: WCAG AA failures with workarounds, such as weak contrast or missing live-region announcements.
- **Minor**: enhancements beyond AA, or clarity improvements in ARIA usage.

Cite the relevant WCAG success criterion (for example, 1.4.3 Contrast (Minimum) or 2.4.7 Focus Visible) for each finding.
