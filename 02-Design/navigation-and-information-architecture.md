# Navigation and Information Architecture

## 1. Navigation principles

- Use the approved fixed, always-expanded Mocha Brown desktop sidebar.
- Keep navigation predictable, role-aware and grouped by user tasks.
- The sidebar itself does not collapse on desktop. Only its navigation groups expand/collapse.
- Opening a different group automatically collapses the previously expanded group (one group at a time).
- Do not show breadcrumbs. Use a clear page title in the header.
- Hide pages/actions the signed-in role cannot access; backend permissions remain authoritative.

## 2. Approved sidebar structure

```text
Dashboard

Customer Management
  - Enquiries
      - All Enquiries
      - Add Enquiry
  - Customers

Communication
  - Unified Inbox
  - Follow-ups

Business Management
  - Orders
  - Analytics

Administration
  - Team Management
  - Integrations
  - Settings
```

This is the exact selected grouping. Do not add, remove, rename or regroup top-level areas without a product decision.

## 3. Sidebar behaviour and appearance

- Fixed desktop sidebar, always expanded, with visible filled icons and text labels.
- Background: Mocha Brown `#51382E`.
- Active page: slim Terracotta `#B85F3F` indicator beside the item, Ivory label and subtle Terracotta icon treatment; no filled active background.
- Group headings and child items must remain legible against the mocha surface.
- Submenu groups expand/collapse; only one group may be open at a time.
- Role-based visibility follows custom role permissions.
- On tablet, use the approved compact adaptive navigation treatment.
- On mobile, use a collapsible navigation drawer. This responsive drawer does not change the desktop fixed-sidebar decision.

## 4. Top header

Approved minimal header:
- Current page title on the left.
- Global search, notification bell and user-profile control on the right.
- No extra page description and no universal quick-action button.
- Global search is always visible in the top header.
- No breadcrumbs.

### Global search interaction

1. Typing opens quick categorised suggestions across enquiries, customers, orders and follow-ups.
2. Selecting a suggestion opens the relevant record/page.
3. Pressing Enter opens a dedicated full search results page.
4. Full results support advanced filters/categories across enquiries, customers, orders and follow-ups.
5. Search permissions must be enforced; do not reveal inaccessible records.

### Notification bell

- Opens a compact dropdown panel below the bell.
- Show recent notifications with priority and time.
- Include supported quick actions such as mark as read.
- `View All` opens the full notification history.
- The bell dropdown is not a substitute for the full notification history page.

### User profile menu

- Avatar opens a compact dropdown with `Profile`, `Account Settings` and `Logout`.
- `Profile` opens the dedicated Profile page.
- Profile page includes profile information, personal details, account preferences and security.

## 5. Page map

| Page/area | Primary entry |
|---|---|
| Dashboard | Sidebar top-level item |
| All Enquiries | Customer Management → Enquiries |
| Add Enquiry | Enquiries page action and submenu |
| Customers | Customer Management |
| Customer Profile | Select customer name in customer table |
| Unified Inbox | Communication |
| Follow-ups | Communication |
| Orders | Business Management |
| Analytics | Business Management |
| Team Management | Administration |
| Integrations | Administration |
| Settings | Administration |
| Profile | User avatar menu |
| Account Settings | User avatar menu |
| Full Search Results | Press Enter from global search |
| Notification History | View All from notification dropdown |

## 6. Record navigation rules

- Clicking a customer name opens the dedicated Customer Profile page. Other customer-table row areas are not implicitly clickable.
- In the enquiry table, only the View icon opens the right-side detail panel. Other row areas do nothing; Edit and Delete are independent actions.
- Enquiry editing opens a dedicated Edit Page, not the detail side panel.
- Customer profile tabs show their own simple tables.
- Deep links and global-search results must respect access permissions and preserve record identity.

## 7. Administration and permissions

Custom role-based permissions are configurable by an Admin across pages, actions, records and settings. Team Management has a simple team table with name, email, role, account status and actions (View, Edit, Change Role, Deactivate), plus Add Member. Custom role creation and permission configuration are managed separately.

## 8. Navigation acceptance checks

- [ ] Sidebar group names and order match the approved structure.
- [ ] Desktop sidebar remains fixed and expanded.
- [ ] Only one submenu group can be expanded at a time.
- [ ] Active indicator follows the approved minimal style.
- [ ] Header contains only page title, global search, notification bell and profile.
- [ ] No breadcrumbs or universal quick-action button are added.
- [ ] Search suggestions and Enter-to-results behaviour both work.
- [ ] Profile and notification menus open in the approved compact dropdown form.
- [ ] Navigation visibility and destination access respect role permissions.
- [ ] Tablet/mobile navigation adapts without changing desktop behaviour.
