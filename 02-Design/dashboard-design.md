# Dashboard Design

## 1. Purpose and layout

The dashboard is the business overview and operational starting point. Use the approved **Balanced Overview Layout**: business metrics, follow-up overview, analytics and recent activity should have balanced prominence. Do not let decorative charts displace urgent operational work.

The workspace uses Warm Beige `#F5EBDD`; cards use Ivory White `#FAF7F2`, subtle Sand Beige borders and very light warm shadows. Keep the overall page spacious and clean.

## 2. Business metric cards

Use the approved **Detailed Metric Cards**. Each card contains:
- Metric number/value.
- Filled icon.
- Clear label.
- Concise supporting detail or comparison where meaningful.
- Clickable behaviour when the metric has a relevant filtered destination.

Dashboard metrics:
1. Total enquiries.
2. New enquiries.
3. Interested enquiries.
4. Pending follow-ups.
5. Follow-ups due today.
6. Overdue follow-ups.
7. Customers.
8. Confirmed orders.
9. Revenue.

Values must be computed from real persisted database records and the active date/filter context. Never seed the dashboard with fake sample metrics. Revenue is based on eligible orders and must avoid double counting.

## 3. Date range and consistency

- Provide a custom date-range selector.
- The selected range applies consistently to relevant metrics, charts and reports.
- Clearly distinguish current-period values from comparison-period values.
- Use the configured business timezone when interpreting dates and deadlines.
- Do not imply that all-time counts are date-filtered if the metric is intentionally lifetime-based; label the scope.

## 4. Charts and analytics visuals

Use the approved combination of detailed analytics and soft filled visuals:
- Axes, labels, legends, tooltips, filters and comparisons.
- Gentle filled areas and rounded bars.
- Warm Terracotta accents, restrained within the approved 10% highlight allocation.
- Readable data labels and clear units.
- Responsive chart sizing; avoid clipping labels or legends.
- Empty chart state when there is no underlying data, with a helpful next step rather than invented points.

Dashboard analytics include enquiry trends, revenue trends, conversion/funnel view and relevant platform/product performance. Only show breakdowns supported by recorded data.

## 5. Follow-up overview

Use **Four Status Summary Cards + Detailed Preview**.

Four summary cards:
- Pending
- Due Today
- Overdue
- Completed

The detailed preview includes:
- Customer
- Task category
- Deadline
- Priority
- Current status

Use the approved priority levels Urgent, High, Normal and Low. Follow-up scheduling time and completion deadline are separate concepts; show the correct deadline field. Never mark a follow-up completed automatically.

## 6. Recent activity

Show a chronological recent-activity view with meaningful actor/action/time/record context where available. Activity Centre is an operational activity feed; it is distinct from the formal Audit Trail, which records old/new values and sensitive changes.

## 7. First-time dashboard

When a business has no records:
- Show real zero/empty values.
- Do not display seeded or fabricated charts, customers, enquiries, orders or activity.
- Provide contextual suggested next steps:
  - Add First Enquiry
  - Connect WhatsApp
  - Create First Follow-up
  - Add First Customer
- This is a guided dashboard, not a checklist/progress tracker or interactive product tour.

## 8. Click behaviour

- Clickable metric cards navigate to the relevant filtered view.
- Follow-up preview items open the relevant follow-up detail/action surface.
- Chart interactions may filter or expose detail only where implemented and understandable.
- Avoid making non-actionable decorative areas appear clickable.

## 9. Dashboard loading, empty and error states

- Skeletons for metric cards, charts, follow-up previews and activity lists.
- Small spinners for local actions.
- Empty states explain why no records appear and offer a relevant action.
- Component-level errors appear inline with Retry; unaffected dashboard areas remain usable.
- Never replace a failed data request with fabricated values.

## 10. Acceptance checks

- [ ] All metrics are database-backed and correctly scoped.
- [ ] Revenue calculations avoid double counting and follow order eligibility rules.
- [ ] Date range is applied consistently and business timezone is respected.
- [ ] Four follow-up status cards and the detailed preview are present.
- [ ] Priority and deadline are accurate.
- [ ] Charts include readable axes/labels/legends/tooltips where applicable.
- [ ] Empty states contain no fabricated data.
- [ ] Metric links lead to relevant filtered views.
- [ ] Loading and component-level error states are implemented.
