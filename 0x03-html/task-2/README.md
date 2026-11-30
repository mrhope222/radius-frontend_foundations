# Task 2: Complete Multi-Page Website & Native HTML5 Form Validation

## Summary of Pages Built
- about.html: Mission and history <article> sections, <figure> with reading-room.jpg, <dl> study zone list, <aside> quick links, <time>, <abbr>, and <address>.
- schedule.html: Accessible weekly timetable (<table>, <caption>, <thead>, <tbody>, <tfoot>, scope), <audio> and <video> with WebVTT <track>, <blockquote> with <cite>, <pre><code>, and lazy-loaded <iframe> map.
- register.html: GET book search form and POST membership application form using <fieldset>, <legend>, explicit <label for="..."> associations, native HTML5 constraints (required, type="email", pattern, minlength, min, max), radio buttons, checkboxes, <select>, and <textarea>.

## Questions & Answers

### 1. Why pair <label for="..."> with an input's id instead of relying only on placeholder?
An explicit <label for="..."> programmatically links the visible label to the form control so screen readers announce the field's purpose and clicking the label focuses the control. A placeholder disappears as soon as the user starts typing and is not a reliable accessible name.

### 2. How do method="get" and method="post" differ on <form>?
method="get" appends form inputs to the URL query string (e.g., ?q=history), making it suitable for bookmarkable, non-sensitive searches. method="post" sends form data in the HTTP request body rather than the URL, which is appropriate for submitting personal registration data.

### 3. Why use scope="col" and scope="row" in the schedule table?
scope="col" and scope="row" explicitly associate each <th> header cell with its column or row of <td> data cells, allowing assistive technologies to announce both the day and column category for every cell in the timetable.
