# Task 3: Media, Embeds & Accessibility Verification

## Media & Embed Checklist for Entoto Community Library
- **Images (index.html & about.html)**: Descriptive alt text on images/library-books.jpg and images/reading-room.jpg inside <figure> with <figcaption>, plus explicit width and height attributes to prevent layout shift.
- **Audio (schedule.html)**: <audio controls preload="metadata"> referencing media/ambient-walk.ogg (type="audio/ogg") with a fallback message for unsupported browsers.
- **Video & Captions (schedule.html)**: <video controls preload="metadata" poster="images/reading-room.jpg"> referencing media/intro-clip.webm (type="video/webm") paired with <track kind="captions" src="media/captions.vtt" srclang="en" label="English captions" default>.
- **Embedded Map (schedule.html)**: <iframe> embedding OpenStreetMap for the Entoto area in Addis Ababa with a descriptive title attribute and loading="lazy".

## Questions & Answers

### 1. Why include <track kind="captions"> on <video> even when a poster image is set?
A poster image only displays before playback begins. Captions (<track kind="captions">) make spoken dialogue and important sound cues accessible during playback for deaf or hard-of-hearing users and for learners studying in quiet or sound-muted environments.

### 2. Why is a descriptive title attribute required on an <iframe>?
Screen readers use the title attribute to identify what the embedded frame contains (such as a map of the library location) before a user decides to enter or skip the frame.

### 3. Why set preload="metadata" instead of preload="auto" on <audio> and <video>?
preload="metadata" lets the browser fetch basic information (like duration and dimensions) without downloading the entire media file upfront, saving bandwidth and keeping page loads fast on slower connections.
