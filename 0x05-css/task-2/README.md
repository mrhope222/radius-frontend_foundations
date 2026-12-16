# Task 2: Colors, Typography and Styling Architecture

## Stylesheet Architecture
- css/tokens.css: Stores global design tokens (colors, spacing, border radius) inside :root.
- css/base.css: Defines element resets, base typography, and page-level defaults.
- css/components.css: Styles reusable UI components using BEM naming (.hero, .card, .schedule, .button).

## Cascade and Specificity Notes
- tokens.css is loaded first so custom properties are available to both base.css and components.css.
- components.css is loaded after base.css so component-level overrides (such as .card shadow and border radius) take precedence over base styles at equal specificity.