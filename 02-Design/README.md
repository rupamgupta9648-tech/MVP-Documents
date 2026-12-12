# Customer Enquiry Manager — UI/UX Design Package

**Folder:** `design/`  
**Package:** Customer Enquiry Manager — UI/UX  
**Document count:** 17 Markdown files  
**Design direction:** Modern Premium Workspace · Terracotta × Beige · Mocha Contrast  
**Status:** Consolidated Version 1 design specification

## 1. Package contents

| # | File | Purpose |
|---:|---|---|
| 01 | `README.md` | Documentation overview, navigation and governing rules |
| 02 | `design-brief.md` | Product purpose, audience, design goals and scope |
| 03 | `design-decisions.md` | Register of all approved user decisions and delegated defaults |
| 04 | `color-palette.md` | Terracotta, beige, mocha and supporting colour specifications |
| 05 | `typography.md` | Playfair Display and Inter typography system |
| 06 | `design-system.md` | Visual rules, foundations and design principles |
| 07 | `layout-and-spacing.md` | Page grids, spacing, surfaces and layout rules |
| 08 | `navigation-and-information-architecture.md` | Sidebar, header, navigation groups and page organisation |
| 09 | `components.md` | Buttons, cards, badges, forms, tables, icons and component behaviour |
| 10 | `dashboard-design.md` | Dashboard metrics, charts, follow-up overview and first-use dashboard |
| 11 | `page-layouts.md` | Enquiries, customers, follow-ups, inbox, orders, analytics, settings and administration |
| 12 | `forms-and-inputs.md` | Form structure, fields, validation, input behaviour and save flows |
| 13 | `wireframes.md` | Screen-by-screen structural wireframes |
| 14 | `responsive-design.md` | Desktop, tablet and mobile behaviour |
| 15 | `interaction-and-states.md` | Loading, empty, error, success, delete and unsaved states |
| 16 | `accessibility.md` | Contrast, readability, keyboard and accessible controls |
| 17 | `theme-and-localisation.md` | Light/dark themes, English/Hindi, date/time and localisation |

## 2. Source-of-truth and change-control rules

1. All user-approved decisions and product requirements recorded in this package are binding.
2. Assistant-selected defaults are limited to details that were not previously decided. They must never override an approved choice.
3. If documents overlap, `design-decisions.md` is the decision register; the specialised document explains how to implement that decision.
4. A future change must update the relevant specialist document and `design-decisions.md`. Do not silently change a selected option.
5. Requirements are not considered complete merely because a screen is drawn. UI, backend, database, validation, permissions, failure handling and tests must agree.
6. Real database values only. No fabricated metrics, sample activity presented as real, simulated integration state, or fake customer/enquiry/order records.
7. No decorative or nonfunctional controls. Every visible control must work, be permission-gated, or clearly explain why it is unavailable.
8. WhatsApp and Instagram messaging must use official supported APIs only. No scraping, unofficial automation or unsupported access to private messages.
9. API-dependent capabilities must be shown only when the relevant official API, account eligibility, permissions and approval support them.
10. The six roadmap features explicitly listed as future-only in `design-brief.md` must not be implemented in Version 1.

## 3. How to use the package

- **Product/design:** Read `design-brief.md`, `design-decisions.md`, `navigation-and-information-architecture.md`, `page-layouts.md` and `wireframes.md`.
- **Visual implementation:** Read `color-palette.md`, `typography.md`, `design-system.md`, `layout-and-spacing.md` and `components.md`.
- **Forms and workflows:** Read `forms-and-inputs.md`, `interaction-and-states.md` and the relevant page-layout section.
- **Responsive and inclusive implementation:** Read `responsive-design.md` and `accessibility.md`.
- **QA and acceptance:** Use the acceptance checklist and constraints in `design-decisions.md`, plus the workflow/state specifications in the specialist files.

## 4. Version 1 functional areas

The package covers dashboard, enquiry management, customer management and profiles, follow-ups, notifications, Unified Inbox, official WhatsApp and Instagram integrations, analytics, basic orders, team management, permissions, settings, import/export, audit/activity, backups, security, monitoring, maintenance, support and onboarding.

The detailed scope and exclusions are in `design-brief.md` and `design-decisions.md`.

## 5. Important implementation note

This package is a design and product-behaviour specification. It does not claim that Meta has approved an app, that a business account is eligible, or that any integration has already been implemented. External capabilities depend on API availability, permissions, app review, account configuration, version and platform policy.
