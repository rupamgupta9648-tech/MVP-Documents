# Design System — Terracotta × Beige

## 1. Design direction

**Modern Premium Workspace + Mocha Contrast.**

The interface should feel warm, elegant, minimal, and dependable. It should evoke a premium boutique business workspace without sacrificing operational density, speed, or clarity.

The design is not a generic corporate SaaS theme. It uses a warm neutral foundation, mocha navigation and text, and restrained terracotta accents.

## 2. Core brand palette

Use only the approved brand palette as the foundation:

- Warm Beige `#F5EBDD`
- Terracotta `#B85F3F`
- Mocha Brown `#51382E`
- Ivory White `#FAF7F2`
- Sand Beige `#E8D7C3`
- Muted Clay `#D49A79`
- Taupe `#80675A`
- Deep Terracotta `#964A30`

Semantic status colours may use carefully muted accessible tones for meaning (sage, golden beige, rose beige), but must remain visually subdued and must not compete with the brand palette.

## 3. Colour distribution

Target visual balance:
- 60% Warm Beige and Ivory backgrounds/surfaces.
- 30% Mocha, Sand Beige, and Taupe for depth, text, and supporting elements.
- 10% Terracotta and Muted Clay for highlights and actions.

Terracotta is an accent, not a default fill for every button or card.

## 4. Typography

- Display/page titles: Playfair Display.
- All other interface text: Inter.
- Inter is used for navigation, tables, forms, buttons, labels, metrics, metadata, and helper text.
- Maintain readable sizes and line heights; detailed rules are in `typography.md`.

## 5. Surface and elevation

- Main workspace: Warm Beige.
- Cards and primary panels: Ivory White.
- Borders/dividers: Sand Beige.
- Navigation: Mocha Brown.
- Shadows: subtle, warm, low-opacity shadows; avoid heavy black shadows.
- Cards: Soft Elevated Cards with slightly rounded corners and gentle separation.
- Inputs: rounded, clear borders, strong focus state.
- Buttons: pill-shaped/fully rounded where appropriate, understated beige surfaces and mocha text.
- Tables: compact professional rows with practical hit targets and subtle dividers.

## 6. Navigation

- Fixed expanded sidebar on desktop.
- Mocha Brown background.
- Filled icons.
- Expandable navigation groups; one group at a time.
- Slim Terracotta active indicator; ivory active label; no filled active background.
- Role-based visibility.
- Mobile uses a collapsible navigation drawer.

## 7. Component principles

- Use consistent spacing, border, radius, and state tokens.
- Components must have default, hover, focus, active, disabled, loading, success, and error states where relevant.
- Never rely on colour alone to communicate status.
- Tooltips for icon-only actions.
- Confirm destructive actions.
- Preserve unsaved data and warn before leaving.
- All actions must be functional and permission-aware.

## 8. Density and hierarchy

- Workspace and cards: Spacious; generous whitespace and fewer visible items.
- Tables: Compact Professional Tables; tighter row spacing to show more records while remaining readable.
- Dashboard: Balanced Overview Layout.
- Dashboard metrics: Detailed Metric Cards.
- Charts: detailed analytics with soft filled visual treatment, labels, axes, legends, tooltips, filters, and comparisons.
- Avoid decorative visual noise, excessive gradients, and unnecessary animation.

## 9. Motion

Motion should be restrained and purposeful:
- Short transitions for dropdowns, drawers, and panels.
- Respect reduced-motion preferences.
- Do not animate data changes in ways that obscure values.
- Avoid parallax, decorative looping motion, and motion that delays task completion.

## 10. Themes and language

- Light/dark theme switcher.
- Light theme uses approved warm beige/ivory/mocha identity.
- Dark theme uses deep mocha/charcoal surfaces, warm readable text, and restrained terracotta.
- Persist preference across sessions.
- Initial languages: English and Hindi; architecture should support more languages.
- All navigation, buttons, forms, notifications, messages, and validation errors must be translatable.
- Persist language preference per user.

## 11. Non-negotiable quality rules

- No fake data.
- No decorative/nonfunctional buttons.
- No inaccessible low-contrast text.
- No unapproved brand palette drift.
- No hidden permission bypass.
- No unsupported API claims.
- No future-only AI features in Version 1.
