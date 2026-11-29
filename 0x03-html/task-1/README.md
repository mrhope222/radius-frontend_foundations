# Task 1: Project Setup & Document Foundations

## Project Plan
- Chosen organisation: Entoto Community Library (a fictional neighbourhood reading and study space in Addis Ababa).
- Target visitors: Local students, neighbourhood readers, and families looking for study rooms, reading programs, weekly schedules, and membership registration.
- Four-page plan:
  - index.html (Home): Introduction to Entoto Community Library, reading room highlights, joining steps, links, and two local images.
  - about.html: Mission, history, program articles, study zone sections, and a related sidebar.
  - schedule.html: Weekly timetable table, figures, audio/video media, map iframe, quote, and code snippet.
  - register.html: Membership registration form with native HTML5 validation and a GET search form.

## Questions & Answers

### 1. Difference between a tag, an element, and an attribute
A tag is markup in angle brackets like <p> or </p>. An element is the full unit made of an opening tag, its content (when permitted), and a closing tag. An attribute is a name-value pair inside an opening tag, such as lang="en" or id="reading-rooms", that provides extra information.

### 2. Void elements used and why they have no closing tag
I used void elements such as <meta>, <hr>, and <img>. They cannot contain inner text or child elements, so HTML5 does not use a closing tag for them.

### 3. What rel="noopener" protects against
When a link uses target="_blank", rel="noopener" prevents the opened tab from accessing window.opener and redirecting or modifying the original page.

### 4. Differences between written HTML and the DevTools Elements panel
The HTML file shows the raw code you wrote, while the Elements panel shows the live DOM after browser parsing—which can insert implied elements like <tbody>, decode character entities, and normalize structure.
