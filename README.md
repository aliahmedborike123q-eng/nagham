# Nagham (نغم) — Free Music Streaming for Android

A Spotify-style music app that streams millions of free, legal tracks from the
[Audius](https://audius.co) open music catalog. No account, no subscription, no ads.

## Download

**[nagham-1.0.apk](https://drive.google.com/file/d/1AFLBrVIDF75eNQ60H5Nj8mbRsSCfKvBO/view?usp=sharing)** (~33 KB, Android 8.0+)

Install the APK, allow notifications (for playback controls), and press play.

## Features

- **Trending** charts and hot playlists, plus 18 genre channels (Lo-Fi, House, Techno, Hip-Hop/Rap, …)
- **Search** millions of songs, playlists and artists
- **Library**: favorites, custom playlists, recently played — saved on the device
- **Full player**: queue, shuffle, repeat (all/one), seek, add-to-playlist
- **Background playback** with lock-screen notification controls (play/pause/next/prev)
- **Arabic + English UI** with full RTL support
- Tiny footprint: the app is a ~33 KB native shell; music streams directly from Audius

## Tech

- Native Android WebView shell (Java, no dependencies) + foreground media-playback service
- Self-contained HTML/CSS/JS player UI bundled in app assets
- [Audius public API](https://docs.audius.org) — free, legal, decentralized music streaming
- Built and signed without Android Studio (aapt2 + ecj + d8 + apksigner)

## Screenshots

| Home | Player | Library |
|---|---|---|
| ![Home](home.png) | ![Player](player.png) | ![Library](library.png) |
