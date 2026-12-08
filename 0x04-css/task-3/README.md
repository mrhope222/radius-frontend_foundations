# Task 3: Typography and Styling Architecture

- **Why a token is named --color-primary and not --blue:** Semantic names describe a token's role in the design rather than a specific hue, allowing you to update the theme palette without renaming variables across your stylesheets.
- Why you style with classes and not IDs: Classes are reusable across multiple elements and keep CSS specificity low and predictable, whereas IDs have high specificity that makes styles difficult to override and maintain.
