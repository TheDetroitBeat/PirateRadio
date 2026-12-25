# Pirate Radio

A tiny, static audio station hosted with GitHub Pages.

## Add a recording

1. Upload your audio file into the `audio/` folder (MP3 is the safest choice for broad browser support).
2. Edit `audio/playlist.json` and add an entry for it:

```json
{
  "tracks": [
    { "title": "First transmission", "src": "audio/first-transmission.mp3" }
  ]
}
```

3. Commit the changes. The site will show the recording in its playlist.

The player supports individual track selection, shuffle, and automatic playback of the next track when one ends. Browsers generally require a listener to press play before audio can begin.

## Publish

In the repository's GitHub settings, open **Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The site will publish at:

`https://thedetroitbeat.github.io/PirateRadio/`

No build step is required.
