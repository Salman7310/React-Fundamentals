# Responsive Design

Responsive mobile UI adapts to screen size, orientation, safe areas, system text size, and platform conventions. Avoid designing around one simulator screenshot or hard-coded screen dimensions.

- Use Flexbox and percentage-based sizing where appropriate.
- Use `useWindowDimensions` when layout genuinely depends on current window width or height; it updates when dimensions change.
- Respect safe areas and keyboard insets with the appropriate platform or navigation utilities.
- Support larger accessibility font sizes and allow content to scroll when space is constrained.
- Test small phones, tablets, rotation, and long localized content.

**Exercise:** Create a two-column layout for a wide window and a single-column layout for a narrow window. Verify it after rotating the device.