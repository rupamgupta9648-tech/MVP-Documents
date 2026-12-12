# Responsive Design

## 1. Principle

The product must be fully responsive and adaptive. Desktop is the primary high-productivity workspace, but tablet and mobile must support meaningful end-to-end work rather than merely displaying a scaled-down desktop page.

## 2. Desktop

- Fixed, always-expanded sidebar.
- Full top header.
- Spacious workspace and cards.
- Compact professional tables.
- Three-column Unified Inbox.
- Right-side enquiry detail panel at 550–650px.
- Two-column form sections where appropriate.
- Full calendar and team workload views.

## 3. Tablet

- Sidebar may use a compact navigation presentation appropriate to available width, while retaining clear navigation labels through an accessible menu/drawer when needed.
- Header controls remain accessible; global search may reduce to an icon/expanded field if space requires, without removing the search capability.
- Cards reflow into fewer columns.
- Tables may horizontally scroll or switch to structured record rows.
- Enquiry detail panel uses available width.
- Inbox may show conversation list and chat as primary panes, with customer details opened as a secondary panel or view.
- Forms use one or two columns based on actual width.

## 4. Mobile

- Navigation becomes a collapsible drawer.
- Main content uses a single-column layout.
- Cards stack vertically.
- Forms stack all fields vertically and use full-width controls.
- Enquiry detail opens as a full-screen view, not a narrow side panel.
- Add Customer remains a centred/modal-style focused flow adapted to mobile viewport (full-screen sheet/page if needed).
- Tables use responsive row cards or controlled horizontal scrolling; do not hide essential fields without an accessible details route.
- Inbox uses sequential views: conversation list, selected conversation, customer details.
- Calendar supports touch interactions and an accessible non-drag alternative.
- Primary actions remain reachable without excessive scrolling.

## 5. Responsive navigation

- Desktop sidebar remains fixed and expanded; group expansion is independent.
- Tablet can use a compact/drawer adaptation if width requires it.
- Mobile uses a collapsible drawer.
- Active page and expanded group state must remain clear.
- Drawer closes after navigation and supports Escape/backdrop close.
- Focus is managed when opening and closing the drawer.

## 6. Responsive forms

- Desktop: one/two columns by section.
- Tablet: adapt based on content width.
- Mobile: one column.
- Keep labels above fields.
- Use correct input types and mobile keyboards.
- Avoid side-by-side controls that become too narrow.
- Product item rows may become stacked item cards on mobile.
- Save actions should remain accessible, preferably in a sticky bottom action area when appropriate.

## 7. Responsive tables

- Preserve essential information.
- Options: horizontal scrolling with sticky key column, stacked record cards, or a compact table with a details route.
- Do not silently remove actions or key status information.
- Keep action targets large enough for touch.
- Bulk selection and action menus must remain usable.

## 8. Responsive detail panels

- Enquiry desktop: 550–650px right panel.
- Enquiry tablet: adaptive width based on available viewport.
- Enquiry mobile: full-screen detail view.
- Closing behaviour: X, outside click where a backdrop exists, and Escape; unsaved-change protection.
- Avoid nested scrolling where possible.

## 9. Responsive Unified Inbox

- Desktop: three columns.
- Tablet: conversation list + chat, with customer details in a drawer/tab.
- Mobile: list -> conversation -> customer context as separate navigable screens.
- Preserve unread state, assignment, labels, response timer, and message history.
- Composer remains accessible when the mobile keyboard is open.

## 10. Responsive charts

- Reflow charts to full width.
- Maintain readable labels and tooltips.
- Allow horizontal scrolling only where meaningful.
- Provide textual summaries or data tables as alternatives to visual-only charts.

## 11. Touch and keyboard

- Provide touch targets of approximately 44×44 CSS px where practical.
- Do not require hover to reveal critical controls.
- Provide keyboard alternatives for drag-and-drop.
- Support focus visibility and logical focus order.
- Avoid gestures as the only way to perform an action.

## 12. Testing matrix

Test at minimum:
- Wide desktop.
- Standard laptop.
- Tablet portrait and landscape.
- Narrow mobile.
- Large mobile.
- Browser zoom at 200%.
- Long names, long product labels, large tables, and Hindi translations.
- Mobile keyboard open in forms and inbox.
- Reduced-motion preference.
