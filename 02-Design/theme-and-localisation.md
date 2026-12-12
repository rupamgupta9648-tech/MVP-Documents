# Theme and Localisation

## 1. Theme selection

Provide a Light/Dark theme switcher. Persist the user's preference across sessions.

### Light theme — approved default identity

Use the approved Terracotta × Beige palette:
- Warm Beige `#F5EBDD` workspace background.
- Ivory White `#FAF7F2` cards/surfaces.
- Mocha Brown `#51382E` navigation and strong text.
- Terracotta `#B85F3F` primary accent and active indicator.
- Supporting Sand Beige, Muted Clay, Taupe and Deep Terracotta as specified in `color-palette.md`.

### Dark theme

Use deep mocha/charcoal surfaces, warm readable text and restrained Terracotta accents. Dark theme must preserve the same information hierarchy, semantic status meanings, component affordances and contrast requirements as light theme. Do not simply invert every colour. Create tested semantic tokens for surfaces, text, borders, focus and status colours.

## 2. Theme behaviour

- Theme switch is available through the application preferences/settings.
- Preference is stored per user and persists across sessions.
- A theme change must apply consistently to navigation, header, cards, tables, charts, forms, modals, dropdowns, tooltips, notifications and empty/error states.
- Charts must use theme-aware axes, gridlines, labels and tooltips while preserving the approved Terracotta emphasis.
- Theme changes must not alter data, filters, permissions or workflow state.

## 3. Language support

Initial supported languages:
- English
- Hindi

Architecture must be ready to add further languages later. The user's language preference persists per user.

All user-facing interface text must be translatable, including:
- Navigation labels and page titles.
- Buttons, actions and tooltips.
- Forms, field labels and helper text.
- Validation messages and errors.
- Notifications and reminders.
- Empty/loading/success/error messages.
- Status and priority labels.
- Settings, onboarding, help/support content and system messages.

Do not hard-code user-facing strings in a way that prevents translation. Keep translation keys stable and provide complete English/Hindi coverage for shipped V1 screens.

## 4. Localisation and date/time

Approved date/time conventions:
- Date: DD/MM/YYYY.
- Time: 12-hour clock with AM/PM.
- Business timezone: configurable; IST is the initial default.

Requirements:
- Store timestamps consistently (prefer UTC in persistence) and render them in the configured business timezone.
- Respect the user's configured business timezone for reminders, due dates, reporting and follow-up calculations.
- Distinguish date-only values from timestamps.
- Avoid ambiguous date parsing; use explicit locale-aware date controls.
- Daylight-saving changes must be handled for timezones that observe them.
- Date range filters must apply consistently across dashboard and analytics.
- Show timezone context where it materially affects deadlines or scheduled work.

## 5. Indian context

- Initial default country code for customer phone fields is +91.
- International phone numbers remain supported through a country selector and country-specific validation.
- PIN Code is included in the customer form as an optional field.
- English and Hindi are the initial interface languages; do not assume all customer-entered content is in the interface language.

## 6. Translation and layout resilience

- Allow labels and buttons to expand for translated text.
- Avoid fixed widths that clip Hindi glyphs or longer translations.
- Use fonts with adequate Devanagari coverage for Hindi while retaining the approved Inter/Playfair Display pairing where glyph coverage supports it; use a compatible fallback for missing glyphs.
- Do not break the approved hierarchy: Playfair Display for page titles where supported; Inter for other UI; suitable fallback fonts for script coverage.
- Check mixed-script content, phone numbers, currency, dates and user-entered text.
- Do not reverse the whole layout solely because Hindi is selected; language changes are not an RTL requirement.

## 7. Accessibility across themes and languages

- Meet contrast requirements in both themes.
- Focus indicators, disabled states and error messages remain visible.
- Statuses must use text/icon as well as colour.
- Screen readers must receive translated labels and announcements.
- Test keyboard order, truncation, line wrapping and modal sizing in English and Hindi.

## 8. Acceptance checks

- [ ] Light theme matches the approved palette and distribution.
- [ ] Dark theme uses deep mocha/charcoal, warm text and restrained Terracotta.
- [ ] Theme preference persists per user.
- [ ] English and Hindi are available initially.
- [ ] Language preference persists per user.
- [ ] All interface strings, validation and notifications are translatable.
- [ ] Dates use DD/MM/YYYY and times use 12-hour AM/PM.
- [ ] IST is initial timezone; business timezone is configurable.
- [ ] Phone input defaults to +91 while supporting international numbers.
- [ ] Hindi glyphs, mixed-language text and longer translations render without clipping.
