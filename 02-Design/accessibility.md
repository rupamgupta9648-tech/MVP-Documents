# Accessibility

## 1. Standard

Target WCAG 2.2 AA for core workflows. Accessibility is a product requirement, not a visual polish step.

## 2. Colour and contrast

- Normal text contrast target: at least 4.5:1.
- Large text contrast target: at least 3:1.
- Meaningful component boundaries and graphical indicators: at least 3:1 where required.
- Test actual palette combinations; do not assume the brand palette automatically passes.
- Never communicate status, priority, error, or selection by colour alone.

## 3. Keyboard access

All interactive elements must be keyboard operable:
- Sidebar groups.
- Dropdowns and menus.
- Search suggestions.
- Filters.
- Tables and row actions.
- Modals and panels.
- Calendar controls.
- Inbox controls and composer.
- Drag-and-drop alternatives.

Use logical tab order and visible focus. Escape closes overlays where appropriate. When a modal/drawer opens, move focus into it; on close, return focus to the invoking control.

## 4. Focus states

- Provide a visible focus indicator with sufficient contrast.
- Do not remove browser focus outlines without a stronger replacement.
- Focus must not be obscured by sticky headers, footers, panels, or notifications.
- Maintain focus when dynamic content updates.

## 5. Semantics and screen readers

- Use semantic headings in hierarchical order.
- Use labels for every form control.
- Associate help text and validation messages programmatically.
- Use accessible names for icon-only buttons.
- Announce asynchronous success/error states appropriately.
- Use table semantics for data tables and clear row/column headers.
- Use live regions sparingly for notifications and dynamic updates.
- Provide text alternatives or summaries for charts.

## 6. Forms and validation

- Required fields must be identified in text, not colour alone.
- Error messages should identify the field and explain correction.
- Do not clear valid user input after validation errors.
- Phone country selector must be keyboard and screen-reader accessible.
- Dynamic product rows and follow-up sections must announce changes.
- Ensure translated labels and messages remain associated with controls.

## 7. Motion

- Respect `prefers-reduced-motion`.
- Avoid flashing, rapid movement, and unnecessary animation.
- Provide immediate state feedback without requiring motion.
- Drag-and-drop must have keyboard-accessible alternatives.

## 8. Tables and responsive content

- Maintain readable text and clear headers.
- Ensure horizontal scrolling is discoverable.
- Provide accessible row actions and full values for truncated content.
- Mobile card alternatives must preserve record relationships and labels.

## 9. Notifications and time-sensitive information

- Do not rely only on transient browser notifications.
- Keep in-app notification history.
- Avoid excessive or repetitive announcements.
- Show due/overdue state with text and time/date, not colour alone.

## 10. Language and localisation

- Initial languages: English and Hindi.
- Support translated navigation, buttons, forms, notifications, messages, and validation errors.
- Avoid fixed-height text areas that clip translated content.
- Support longer labels and text expansion.
- Use configured business timezone and the specified date/time format.
