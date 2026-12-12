# Colour Palette — Terracotta × Beige

## 1. Approved palette

| Token | Hex | Primary role |
|---|---|---|
| Warm Beige | `#F5EBDD` | Main workspace background |
| Terracotta | `#B85F3F` | Primary accent, active indicator, selected emphasis |
| Mocha Brown | `#51382E` | Sidebar, strong headings, primary text |
| Ivory White | `#FAF7F2` | Cards, panels, form surfaces |
| Sand Beige | `#E8D7C3` | Borders, subtle button surfaces, secondary surfaces |
| Muted Clay | `#D49A79` | Secondary accent, chart highlights |
| Taupe | `#80675A` | Supporting text and muted interface elements |
| Deep Terracotta | `#964A30` | Darker accent/hover or high-emphasis terracotta use |

## 2. Colour roles

### Backgrounds
- App workspace: Warm Beige `#F5EBDD`.
- Cards and main panels: Ivory White `#FAF7F2`.
- Sidebar: Mocha Brown `#51382E`.
- Secondary surface: Sand Beige `#E8D7C3` at restrained usage.

### Text
- Primary text: Mocha Brown `#51382E`.
- Secondary text: Taupe `#80675A`.
- Text on dark sidebar: Ivory White `#FAF7F2`.
- Accent text: use Deep Terracotta or Mocha depending on contrast; do not use pale Muted Clay for small text.

### Borders and dividers
- Default border: Sand Beige `#E8D7C3`.
- Use thin, subtle dividers in tables and panels.
- Do not use borders as the only focus indicator.

### Actions
- Main accent action: Terracotta `#B85F3F` with a tested high-contrast label.
- Secondary action: Sand Beige surface with Mocha text.
- Quiet/tertiary action: transparent or Ivory surface with Mocha text.
- Destructive action: semantic destructive styling with clear label and confirmation; do not rely only on red colour.

## 3. Approved distribution

Target 60–30–10:
- 60% Warm Beige and Ivory White.
- 30% Mocha Brown, Sand Beige, Taupe.
- 10% Terracotta and Muted Clay.

This is a visual guideline, not a rigid pixel quota. Operational clarity and contrast take priority.

## 4. Enquiry status badges

Use soft, muted badge backgrounds with readable text and optional icon/label:

| Status | Visual treatment |
|---|---|
| New Enquiry | Sand Beige |
| Interested | Soft Clay |
| Follow-up Needed | Muted Golden Beige |
| Order Confirmed | Soft Sage Green |
| Not Interested | Muted Rose Beige |

Status colours are semantic and subdued. Always include the status text; never communicate status through colour alone.

## 5. Follow-up priority

Use text labels and consistent visual markers:
- Urgent
- High
- Normal
- Low

Use stronger emphasis for Urgent and High, but avoid turning the entire interface into warning colours. Pair colour with label/icon and accessible contrast.

## 6. System feedback colours

Success, warning, error, and informational states may use restrained semantic colours. They must harmonise with the warm palette and pass contrast checks. Do not introduce saturated decorative colours.

## 7. Contrast and accessibility

- Verify text/background combinations against WCAG 2.2 AA targets: 4.5:1 for normal text and 3:1 for large text.
- Interactive component boundaries and meaningful graphical elements should meet 3:1 contrast against adjacent colours where required.
- Do not assume every approved brand colour pair passes contrast. Test actual foreground/background pairs.
- Use darker text on pale backgrounds; avoid small ivory text on Muted Clay or Terracotta without contrast verification.
- Provide visible focus indicators independent of hover.
- Include text labels/icons for statuses, errors, and priorities.

## 8. Do not

- Replace the approved palette with generic blue/purple SaaS colours.
- Use Terracotta as a large background everywhere.
- Use gradients that obscure the warm neutral identity.
- Use low-contrast taupe for essential small text.
- Add arbitrary colours for decoration.
