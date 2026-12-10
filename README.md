# Eight Months Down, Forever to Go — V8.1

A seven-chapter, mobile-first anniversary storybook for Joel and Libina. Static HTML, CSS and JavaScript; GitHub Pages hosting; optional shared Firestore bucket list. No build command or package installation required.

## Deploy V8.1

If V8.0 is already deployed, extract the **V8.1 Update Only** archive and upload its contents to the repository root, replacing the existing files. Leave `assets/`, `assets-v7/` and `assets-v8/` untouched. The complete archive is a standalone backup and contains all files. If upgrading from an older release, use the complete archive or apply the intermediate updates first. Keep a copy of the prior working release.

After GitHub Pages finishes publishing, open the site in a new tab or refresh. Test on the actual phone before sharing. Do not delete existing Firestore collections. The V8.1 rules and bucket-list code are identical to V8.0; if the previously agreed rules are already published, no change is needed. Otherwise publish `firestore.rules` in Firebase Console (uploading it to GitHub does not publish Firebase rules).

## Features

- 107 page states (0–106), sequential swipe/Next/Back navigation, chapter menu, saved reading position, interactive letters and hearts, original photographs, videos and personal messages.
- Continuous chapter-based music, adjustable volume and mute preference, foreground video/audio interruption, automatic resume and final fade. User interaction is necessary to unlock audio on many browsers. A browser or operating system may restrict volume or background playback.
- Separate chapter ambience, branded opening/loading screen, cinematic closing, reduced-motion settings, keyboard-accessible enlargement for story photographs, bounded adjacent-page photo preloading and a responsive desktop book layout.
- Shared dreams with optional compressed photographs and descriptions, author, completion dates, search, category and completion filters, country/state trackers, offline queue, sync indicator and JSON backup export (not an automatic import/restore).
- Engagement countdown: 31 December 2026, 11 AM IST; wedding countdown: 3 January 2027, 11 AM IST. After the event the timer shows elapsed time. The December 10 anniversary statistics remain an intentional historical snapshot.

## V8.1 refinements

Expanded unwanted contractions in authored narration; retained exact original chat excerpts and proposal speech, the approved final letter and Manglish. Reduced repeated Chapter II captions and duplicated proposal/final-chapter narration without changing story milestones. Retained the 13 approved Vavey-to-Vava substitutions; other original occurrences are retained, as are the V8 social metadata and legacy-data aliases. Improved chapter backgrounds, compact-page typography, photo enlargement and adjacent-page preload. Fixed video-modal cleanup and a potential delayed-play race in the music system. The three asset folders, Firestore rules and bucket-list code are unchanged from V8.0.

## Validation and limitations

See `V8.1_QA.txt` for the measured results. All 107 states traversed at 320×568, 390×650, 412×800 and 1440×900 in an isolated Chromium document preview with image thumbnails and reduced motion; no page errors or section-bound failures observed. Next/Back traversal, sample synthetic swipe, resume from cover with simulated storage, countdown transition, sample enlargement, actual audio track transitions and a short video interruption were exercised. Two Chapter VI pages require a little scroll at 320×568; the shared list scrolls intentionally. This is not a deployed-site test or an exhaustive visual screenshot review. Direct browser navigation was blocked. Actual Firebase network writes, durable local/IndexedDB persistence after reload, full-resolution layout, physical touch gestures, default-motion closing animation, WhatsApp preview and phone audio policies remain to be verified. No live data was accessed or changed during this build.

## Production checklist

1. Open the deployed book on the intended phone. Check opening music, Next/Back, swipe, chapter selection, enlarged images and final closing.
2. Test dance/proposal playback and the proposal song; verify that background audio returns after closing or pausing.
3. Open the shared bucket list on two devices. Add a harmless test dream with a small image, edit it, complete it and confirm that each change syncs. Delete only the test dream. Check offline recovery and refresh. Export a JSON backup before important changes.
4. Check the WhatsApp preview after deployment. Cached previews may take time to update.

## Privacy and maintenance

The agreed Firestore configuration intentionally permits unauthenticated reads and writes to the specified collections. It is not private or abuse-resistant. GitHub Pages exposes static assets publicly; a noindex instruction is not access control. Do not store confidential information, and publish photos, original conversations, videos and music only with appropriate consent and rights. Keep an offline backup of this website and periodically export the bucket list. Concurrent edits are last-write-wins. Uploaded photos are compressed to at most 1,200 pixels and bounded to 700,000 encoded characters; no Firebase Storage billing configuration is used.
