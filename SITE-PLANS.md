# Pirate Radio — Site Plans

This file tracks ideas and future work for Pirate Radio. These are plans, not features that are already built.

## Fire TV app (planned)

Create a dedicated Android APK for Amazon Fire TV that brings the Pirate Radio station to the television.

### Goals
- Keep the existing website as the station's main home and preserve its current design and player.
- Build a separate TV-friendly interface rather than simply shrinking the website onto a television.
- Use the existing hosted audio files and playlist so new transmissions added to the site can appear in the TV app without separately uploading them.
- Make the app usable with a Fire TV remote from the couch.

### Planned TV experience
- Full-screen Pirate Radio branding.
- Large, readable playback controls.
- Remote-friendly navigation and focus states.
- Play/pause, previous/next, shuffle, and playlist selection.
- Display the current transmission title and playback progress.
- Retrieve the latest playlist from the website.

### Technical direction
- Package the TV experience as an Android APK compatible with Fire TV.
- A hosted web-based player inside an Android app may be a suitable lightweight approach, provided remote navigation, audio playback, and Fire TV compatibility are tested.
- Host the APK through the Pirate Radio GitHub repository or a GitHub Release, then provide an installation route for Fire TV (for example, Downloader).
- Test on the user's Fire TV Cube before considering the app finished.

### Status
**Idea approved; not built yet.** Keep this as a future project. Do not change the existing website/player just to prepare for the TV app unless a specific technical need is identified.

## Possible recurring transmissions

### The 69 Second Review
A loose, irreverent review of absolutely anything: movies, TV shows, recipes, books, music, products, experiences, or whatever catches our attention. Aim for 69 seconds, but don't treat the time limit as a rule. Reviews can run long when there's more to say. The joke is that we call it a 69-second review and almost never actually stick to 69 seconds. The rating scale is measured in 69s, not stars.
