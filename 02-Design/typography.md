# Typography — Playfair Display + Inter

## 1. Font families

### Playfair Display
Use for:
- Page titles.
- Major editorial-style headings where a premium brand expression is appropriate.
- Occasional large introductory headings.

Do not use for:
- Table content.
- Form labels or inputs.
- Navigation.
- Buttons.
- Dense metrics or metadata.

### Inter
Use for all functional UI:
- Sidebar labels and navigation.
- Body text.
- Table headings and rows.
- Form labels, helper text, and validation.
- Buttons and menus.
- Metric values and labels.
- Notifications, tooltips, and metadata.

## 2. Type hierarchy

Suggested responsive scale (adjust to platform rendering while preserving hierarchy):

| Role | Family | Desktop guidance | Weight |
|---|---|---:|---|
| Page title | Playfair Display | 28–34px | 500–600 |
| Major section heading | Inter | 20–24px | 600 |
| Card heading | Inter | 16–18px | 600 |
| Body | Inter | 14–16px | 400 |
| Table content | Inter | 13–14px | 400–500 |
| Form label | Inter | 13–14px | 500–600 |
| Helper/metadata | Inter | 12–13px | 400 |
| Button | Inter | 13–15px | 500–600 |
| Metric value | Inter | 26–32px | 600 |

Use line-height around 1.4–1.6 for body copy, 1.2–1.35 for headings, and sufficient line spacing in dense tables.

## 3. Hierarchy rules

- Page title is the primary page anchor.
- Section headings should be clearly subordinate to the page title.
- Card headings should not compete with page headings.
- Metric values should be visually prominent but not larger than the page title.
- Use weight, spacing, and placement before adding colour.
- Avoid excessive uppercase labels or letter spacing.

## 4. Responsive type

- Reduce large page titles modestly on mobile.
- Keep body text comfortably readable; do not shrink text merely to fit more columns.
- Allow long customer names, product names, and labels to wrap or truncate with an accessible full value.
- Maintain readable line-height for Hindi and other supported scripts.
- Avoid fixed-height text containers that clip translated content.

## 5. Data and numeric typography

- Use tabular numerals for amounts, counts, dates, and time where supported.
- Align numeric table columns consistently.
- Format currency using configured business currency; do not assume a currency from a locale alone.
- Use Indian date format DD/MM/YYYY and 12-hour AM/PM time as the initial default.
- Respect configured business timezone, with IST as initial default.

## 6. Content style

- Use concise, action-oriented labels.
- Prefer plain language over internal technical terminology.
- Error messages should explain what happened and how to recover.
- Avoid vague button labels such as “Submit” when a specific action name is clearer.
- Translations must preserve meaning, not merely literal word order.
