# DJ Mode Test

An experimental adaptation of the original DJ Mode extension for Orpheon.

This project aims to recreate part of the Spotify DJ experience by identifying the currently playing track, retrieving additional information, generating short DJ-style comments, and reading them aloud.

**Status:** Experimental — automatic voice playback is currently limited by Android WebView restrictions.

## Original Project & Credits

This project is based on the original **myspoti-dj-mode** extension created by **y1ad**.

Original repository:  
https://github.com/y1ad/myspoti-dj-mode

All credit for the original project, its concept, and its initial implementation goes to the original author.

This repository is an experimental adaptation and is not affiliated with or endorsed by Spotify or the original developer.

## Modifications and Features

The following changes and experiments were made:

- **Extension customization:** Created a separate test version with its own extension ID and name (`DJ Mode Test`).
- **Track detection:** Uses Orpheon's playback events to detect the currently playing track.
- **Deezer API integration:** Retrieves track information and searches for additional metadata, including album information and BPM.
- **DJ comments:** Generates short comments about the currently playing song and displays them in a dedicated DJ page.
- **Custom DJ interface:** Added a page to display comments and voice playback status.
- **Text-to-speech experimentation:** Integrated Google Translate's TTS endpoint to generate spoken comments.
- **Audio queue:** Implemented a queue to handle multiple voice messages sequentially.

## Known Issue: Android WebView Audio Restrictions

The main unresolved issue is related to automatic audio playback inside the extension's WebView.

### What works

- The extension detects track changes.
- Track information is retrieved successfully through Deezer.
- DJ comments are generated and displayed correctly.
- The voice playback works when initiated manually by pressing the **"Activate Voice"** button.
- A test audio message ("Hello DJ") can be played successfully after a manual button press.

### What does not work

When the extension attempts to play a new voice message automatically after a track change, the WebView blocks the audio playback.

This behavior persists even when:

- The DJ page remains open.
- Voice has already been activated manually.
- The audio playback was previously successful.
- New DJ comments are correctly received and displayed.

The problem appears to be related to WebView's user-gesture requirements for media playback.

### What we tried

- Using the browser's native Speech Synthesis API (unavailable in this WebView environment).
- Playing audio through `new Audio()` using Google Translate TTS.
- Implementing an audio queue.
- Activating voice manually before track changes.
- Attempting to trigger the activation button programmatically.
- Keeping the DJ page open while waiting for subsequent track changes.

Manual playback works, but automatic playback remains unreliable or gets blocked.

## Help Wanted

If you have experience with any of the following, your contribution would be greatly appreciated:

- Android WebView media playback policies.
- WebView audio autoplay restrictions.
- Orpheon extension API.
- Persistent audio elements and audio playback queues.
- User activation and media playback permissions.

**Is there a way to maintain an authorized audio playback session inside an Orpheon extension WebView, allowing subsequent audio messages to play automatically without requiring another physical user interaction?**

Any suggestions, solutions, or contributions are welcome!

## Disclaimer

This is an independent experimental project created for educational and development purposes. Spotify, Deezer, Google, Orpheon, and the original extension author are not responsible for this adaptation.
