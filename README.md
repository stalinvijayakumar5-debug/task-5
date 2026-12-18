# T5 – Offline-first storage, notifications and background synchronization

AI-Powered Student Productivity App · App Development internship at Megsyra Solution

**Task:** Offline-first storage, notifications and background synchronization  
**Outcome:** Resilient app experience

This repository builds on the previous task: it contains everything from T1–T4 plus the files listed below.

## Files for this task

- js/notifications.js – browser notification permission, reminder preferences, IndexedDB reminder schedule, sounds
- sw.js – service worker: checks due reminders and shows notifications, also when the app is in the background
- manifest.json + assets/images – installable PWA metadata and icons
- js/storage.js – registers the service worker

## Run

`node server.js` then open http://localhost:3000

Student: register on the landing page, then log in. Mentor: choose the Mentor role (demo mentor login is on the landing page).

## Notes

The AI assistant pages belong to T6. Background delivery depends on browser/OS support and permissions, so test on each target device. Passwords are only base64 encoded (demo-level).
