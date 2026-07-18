# Responsive HTML Email Template

![Responsive HTML Email Template Preview](./images/hand-coded-email-showcase.jpg)

A hand-coded HTML email template built to handle complex rendering differences across modern and legacy email clients. It demonstrates advanced techniques for responsive layouts, dark mode, Outlook compatibility, interactive content, and graceful fallbacks.

The project has been tested across more than 30 email environments, including Outlook for Windows, Gmail, Apple Mail, Yahoo Mail, and major European webmail platforms.

---

## Technical Highlights

### 1. Dark Mode Compatibility

- **Dark Mode support** using `color-scheme`, `@media (prefers-color-scheme: dark)`, and `[data-ogsc]` selectors for Apple Mail, iOS Mail, Gmail, and Outlook.com.
- **Outlook.com background overrides** implemented through isolated `[data-ogsb]` rules to avoid parser conflicts.
- **Gmail iOS color-inversion** using the `mix-blend-mode` technique with `u + .body .keep-white` selectors to preserve text contrast.
- **Outlook for Windows text-color fallback** using the MSO gradient technique inside `<!--[if gte mso 16]>` conditional comments.

### 2. Outlook for Windows Optimization

- **96/120 DPI rendering support** through `<o:PixelsPerInch>96</o:PixelsPerInch>`, modulo-4 structural dimensions, and carefully controlled spacing.
- **Typography stabilization** using `<w:DontUseAdvancedTypographyReadingMail/>` to disable Word-specific kerning, ligatures, and contextual alternates that can cause text overflow.
- **Consistent line-height rendering** with isolated text blocks and `mso-line-height-rule: exactly` to prevent excessive row height in older Outlook versions.
- **CTA buttons** built with table-based markup, block-level links, and `mso-padding-alt`, avoiding unnecessary VML while maintaining reliable dimensions and click areas.

### 3. Responsive Layout

- **Hybrid column layouts** using inline-block `<th>` elements for fluid mobile stacking and MSO ghost tables for fixed desktop rendering in Outlook.
- **Reliable zero-width gutters** created with `&zwnj;` and `font-size: 0`, preventing spacer cells from collapsing in legacy rendering engines.
- **Desktop-to-mobile image swapping** using layered visibility controls, including `mso-hide: all`, zero dimensions, and MSO conditionals.

### 4. Interactive Content with Safe Fallbacks

- **CSS-only image carousel** built with hidden radio inputs and sibling selectors.
- Interactive behavior is limited to capable WebKit-based clients using `-webkit-min-device-pixel-ratio: 0`.
- In unsupported environments, the template serves a stable static fallback through targeted selectors such as `#MessageViewBody`, `body[data-outlook-cycle]`, and `body[yahoo]`.
- The fallback-first approach ensures that unsupported clients receive usable content without broken controls or duplicated assets.

### 5. Client-Specific Rendering Fixes

- **T-Online.de conditional-comment handling** using the `<!--[if !mso]><! -->` syntax to prevent MSO fallback content from being incorrectly displayed.
- **Outlook-safe conditional markup** isolates Word-specific code without affecting standards-based email clients.
- **Defensive visibility rules** combine `display`, dimensions, font size, line height, and `mso-hide` properties to improve consistency across legacy clients.

### 6. Typography and Web-Font Strategy

- **Conditional web-font loading** uses a `<link>` element outside MSO rendering paths, allowing supported clients to load Roboto without triggering Outlook's Times New Roman fallback behavior.
- **Outlook protection** hides the external font reference behind a non-MSO conditional wrapper.
- **Resilient font stack** uses:

  ```css
  font-family: 'Roboto', system-ui, -apple-system, 'Segoe UI', sans-serif;
  ```

  Clients without web-font support fallback to native system UI fonts before using a generic sans-serif family.

---

## Tested Email Clients

Testing was performed with Litmus and Email on Acid across a broad client matrix.

- **Desktop:** Outlook 2013, 2016, 2019, 2021, and Microsoft 365 on Windows; Outlook for Mac; Apple Mail; Thunderbird
- **Mobile:** iOS Mail; Gmail for Android and iOS; Outlook Mobile; Samsung Mail; Yahoo Mail
- **Global webmail:** Gmail, Outlook.com, Yahoo Mail, AOL Mail, Proton Mail
- **European webmail:** GMX, WEB.DE, T-Online, freenet, Orange, SFR, Free, and La Poste
- **Display conditions:** 96 DPI, 120 DPI / 125% Windows scaling, Light Mode, and Dark Mode

---

## Purpose

Created as a portfolio showcase, this email demonstrates advanced HTML email development skills and practical expertise in solving complex cross-client rendering issues.
