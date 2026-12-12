# Layout and Spacing

## 1. Application shell

### Desktop
- Fixed, always-expanded left sidebar.
- Main workspace occupies remaining width.
- Top header sits above page content.
- Workspace background is Warm Beige.
- Cards and panels use Ivory White surfaces.
- No breadcrumbs.

### Sidebar navigation structure

1. Dashboard
2. Customer Management
   - All Enquiries
   - Add Enquiry
   - Customers
3. Communication
   - Unified Inbox
   - Follow-ups
4. Business Management
   - Orders
   - Analytics
5. Administration
   - Team Management
   - Integrations
   - Settings

The sidebar remains expanded; navigation groups can expand/collapse. Only one group is expanded at a time. Role-based visibility applies.

## 2. Header

- Page title on left.
- Global search always visible.
- Notification bell.
- User profile avatar.
- No extra description or global quick-action button.
- Profile avatar opens a compact dropdown: Profile, Account Settings, Logout.
- Notification bell opens a compact dropdown with recent notifications, priority/time, quick actions, and View All.
- Global search displays categorized suggestions while typing; Enter opens the dedicated full search results page with advanced filters.

## 3. Workspace grid

Use a flexible 12-column conceptual grid on wide desktop layouts. Cards may span columns based on importance and data density. Avoid rigid equal-card grids when content requires hierarchy.

- Dashboard: balanced metrics, follow-up overview, analytics, and recent activity.
- Enquiries/customers: summary cards, toolbar, then practical table.
- Analytics: summary cards, charts, funnel, performance, report tables.
- Inbox: three-column layout.
- Follow-ups: view switcher and scheduling workspace.

## 4. Spacing scale

Use a consistent 4px base spacing rhythm. Suggested tokens:

| Token | Value | Common use |
|---|---:|---|
| 1 | 4px | Icon/text micro-gap |
| 2 | 8px | Compact inline spacing |
| 3 | 12px | Dense control spacing |
| 4 | 16px | Standard component spacing |
| 5 | 20px | Card internal grouping |
| 6 | 24px | Section spacing |
| 8 | 32px | Major section separation |
| 10 | 40px | Page-level separation |
| 12 | 48px | Large layout separation |

Use generous whitespace in cards and forms, but do not let spacing make high-volume tables inefficient.

## 5. Density

- Workspace and cards: Spacious.
- Tables: Compact Professional Tables.
- Table row height should remain comfortable for scanning and touch/keyboard use.
- Do not compress form controls to fit more fields.
- Use two columns for suitable desktop form sections; stack on mobile.

## 6. Surfaces and corners

- Soft Elevated Cards: Ivory surface, subtle warm shadow, gentle border.
- Fully Rounded visual language: curved card/panel corners, pill-shaped buttons, rounded inputs and badges.
- Keep table rows and dense data structures practical; avoid excessive pill containers around every cell.
- Panels and modals should have clear separation from the page behind them.

## 7. Tables

- Compact headings and rows.
- Subtle Sand Beige dividers.
- Clear alignment and stable column widths.
- Action icons in final column with tooltips.
- Provide horizontal scroll or responsive alternate presentation rather than unreadably narrow columns.
- Infinite scrolling for enquiries; backend pagination remains required.
- Provide loading and end-of-list feedback.

## 8. Forms

- Section-based forms for complex workflows.
- Use one or two columns where appropriate.
- Labels above controls.
- Required fields clearly indicated.
- Group related validation messages near fields.
- Keep primary save actions visible and consistent.
- On mobile, stack fields vertically and use full-width controls.

## 9. Overlays and panels

- Enquiry detail panel: 550–650px on desktop.
- Right-side panel remains scrollable and leaves part of the enquiry table visible.
- Mobile detail view is full-screen.
- Add Customer: centred modal with single-column form.
- Success and delete confirmations: centred modal.
- Drawers and dropdowns must remain within viewport and avoid obscuring critical controls.

## 10. Charts

- Use gentle filled areas and rounded bars.
- Terracotta accents used sparingly.
- Include axes, labels, legends, tooltips, filters, and comparisons.
- Do not omit labels to create a cleaner appearance.
- Empty chart states should explain that data is not yet available.

## 11. Responsive layout

Detailed breakpoint and adaptation rules are in `responsive-design.md`. Use content-driven breakpoints and test actual page behaviour rather than relying on device labels alone.
