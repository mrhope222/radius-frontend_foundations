# Task 4: W3C HTML Validation & Accessibility / Lighthouse Audit

## Validation & Audit Summary for Entoto Community Library
- Pages Audited: index.html, about.html, schedule.html, and register.html under 0x03-html/website/.
- Semantic Structure: Single <main> landmark per page, logical heading hierarchy (<h1> for site title, <h2> for page title, <h3> for sub-sections), and <nav aria-label="Primary Navigation"> with aria-current="page" on the active link.
- Forms & Tables: Explicit <label for="..."> elements paired with input ids, <fieldset> and <legend> groups on register.html, and <th scope="col"> / <th scope="row"> headers on the schedule.html timetable.
- Media & Accessibility: Non-empty alt text on content images (library-books.jpg, reading-room.jpg), WebVTT captions (media/captions.vtt) on <video>, descriptive title on <iframe>, and lang="en" on <html>.

## Questions & Answers

### 1. Why run the W3C Markup Validator even if a page renders fine in a browser?
Browsers silently recover from unclosed tags, misplaced elements, or invalid attributes, which can break screen-reader navigation or cause inconsistent rendering across browsers. W3C validation catches structural HTML errors early.

### 2. What do Accessibility and Best Practices checks in Lighthouse help catch?
They flag missing alt attributes, unlabelled form controls or buttons, poor heading order, missing lang attributes, and unsafe external links or missing media dimensions that affect usability and performance.

### 3. Why keep HTML separate from CSS and JavaScript during foundational markup audits?
Testing semantic HTML structure, landmark roles, keyboard tab order, and native form validation without styling or scripts ensures the underlying document is meaningful and usable on its own.
