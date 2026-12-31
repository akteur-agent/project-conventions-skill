# UX, accessibility, and localization

Read when building or changing user-facing interfaces or user-visible text.

## Usability and platform fit

- Follow the product's design system and platform conventions. Make interactions, status, errors, and destructive actions understandable and predictable.
- Support the viewports, input methods, and assistive technologies relevant to intended users. Preserve keyboard operation and visible focus where applicable.
- Provide clear labels, instructions, validation, and recovery paths. Do not rely on color, sound, motion, or hover alone to communicate essential information.
- Respect user preferences such as reduced motion and color scheme when applicable. Avoid motion or visual effects that interfere with comprehension or accessibility.

## Accessibility

- Set accessibility goals from user needs and applicable legal, platform, and procurement requirements. Use recognized standards such as WCAG as a target when appropriate; verify the required version for the project instead of assuming one universally.
- Combine automated checks with manual keyboard and assistive-technology testing. Automation catches only a subset of barriers.
- Test meaningful states: loading, empty, error, disabled, validation, dialogs, and dynamic updates, not only the happy path.

## Localization

- If multiple languages or locales are expected, plan for translated text and locale-specific dates, numbers, currencies, sorting, pluralization, text expansion, and right-to-left layout where relevant.
- Avoid concatenating translated fragments or embedding user-visible strings in places that make translation impractical when localization is in scope.
- Validate with representative locales and scripts, including longer translations and non-Latin text. Keep fallback language and missing-translation behavior clear.
