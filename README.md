# KG To Learn

An offline-first educational web app for young children: Arabic letters (with and without
diacritics), English a-z, numbers 1-50 in both languages, animals by letter, a video library,
bedtime stories, 50 Arabic and 50 English game levels, and a placement test.

- Opens in a browser on a tablet or phone and can be added to the home screen.
- Works offline after the first load (a service worker caches the app shell).
- No accounts, no sign-in, no ads, no analytics, no tracking, no personal data. Progress stays in
  the browser's local storage on the device.
- Parent settings open with a 1.5 second press and hold, never a login or PIN.

The site is a static build: `index.html` is self-contained (fonts, styles, code and audio inlined),
plus a web app manifest, two icons and a service worker.

Published with GitHub Pages.
