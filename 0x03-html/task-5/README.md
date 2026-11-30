# Task 5: Debugging Broken HTML & Accessibility Issues

## Common HTML & Accessibility Fixes Applied
- Document & Language Setup: Added <!DOCTYPE html>, <html lang="en">, <meta charset="UTF-8">, <meta name="viewport" content="width=device-width, initial-scale=1.0">, and a descriptive <title>.
- Landmark & Heading Structure: Replaced generic <div> wrappers used for layout structure with semantic <header>, <nav>, <main>, <section>, <article>, and <footer>, keeping a single <main> landmark and a logical heading hierarchy (<h1> -> <h2> -> <h3>).
- Images & Media: Added meaningful alt text on content <img> elements (and explicit width and height attributes), <track kind="captions"> on <video>, and a descriptive title attribute on <iframe>.
- Forms & Tables: Paired <label for="..."> elements with matching input id attributes, grouped related controls in <fieldset> with <legend>, used required and input types (email, tel, number) for native validation, and added scope attributes on table headers.

## Questions & Answers

### 1. Why can a page with unclosed or improperly nested HTML tags still appear to work in a browser?
Browsers use an error-recovery HTML parser that automatically closes or moves mismatched tags to build a DOM tree. However, that implicit recovery can misplace elements inside landmarks, break form or table associations, or cause screen readers to read content out of order.

### 2. How does fixing heading order and landmark elements (<header>, <nav>, <main>, <footer>) help assistive technologies?
Landmarks let screen-reader users jump directly to major regions of the page, while a clear <h1>–<h3> outline lets users scan the page structure and understand section hierarchy quickly.

### 3. Why should form inputs always have associated <label> elements rather than relying only on placeholder text?
A <label for="..."> gives every form control a persistent, programmatic accessible name and enlarges the clickable/tappable hit target, whereas placeholder text disappears when typing and is poorly supported as a label substitute.
