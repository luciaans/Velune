<div align="center">

<img src="docs/logo.png" alt="Velune" width="128" />

# Velune

**A free, open-source Spotify Web Player client for Android, Android TV, and Wear OS.**

No ads added by the app, no tracking, and a free Spotify account is enough —<br>
with Classic & Immersive looks, synced lyrics, offline extensions, and local playback.

[![License: GPL-3.0](https://img.shields.io/badge/License-GPL--3.0-A855F7?style=for-the-badge)](LICENSE)
[![Android 10+](https://img.shields.io/badge/Android-10%2B-1F1F23?style=for-the-badge&logo=android&logoColor=A855F7)](base/)
[![Kotlin](https://img.shields.io/badge/Kotlin-Compose-1F1F23?style=for-the-badge&logo=kotlin&logoColor=A855F7)](base/app/)

</div>

---

## How it works

You sign in on Spotify's own login page, so the app never sees your password. Behind the scenes, Spotify's official Web Player plays the music in a hidden view, using your phone's DRM. Velune draws its own native screens on top and controls it.

Because playback goes through Spotify's own player, your plays are reported to Spotify just like in a browser. They count for the artists, in your listening history and in your Wrapped.

## Features

**Listening**
- Home, Search, Browse, New releases, Your Library (with folders), and artist, album, playlist and profile pages
- Shuffle, Smart Shuffle, repeat modes, crossfade, sleep timer and a drag-to-reorder queue
- Podcasts and audiobooks with their own player (speed, ±15 s skip, mark as played)
- Spotify Connect, Jam, Bluetooth, lock screen, notification, home-screen widget and Android Auto
- 10-band equalizer, playback speed and "Stats for nerds" for downloaded, local and extension songs

**Lyrics**
- Synced lyrics, word by word or line by line, with translation
- Song meanings from Genius

**Playlists**
- Create, edit, sort, and make playlists public, private or collaborative
- Add songs from an in-playlist search with suggestions
- Share anything as a link or a scannable Spotify Code

**Offline and local**
- Offline downloads through a download-source extension you install (encrypted on your phone)
- Downloaded playlists stay in sync with Spotify
- Plays your own local audio files

**Extensions**
- Sandboxed community scripts: extra lyrics sources, audio and download sources, Home sections and tools
- Before installing, you see every permission an extension asks for and why
- [User guide](docs/extensions/GUIDE.md) · [API for authors](docs/extensions/API.md)

**And more**
- Two looks: Classic and Immersive, switched in Settings → Display
- A private listening recap that stays on your phone
- Optional Live Radio from the [Radio Browser](https://www.radio-browser.info) directory
- 69 languages, data saver, battery saver, AMOLED black and accent colours

## Privacy

- **Spotify** receives your plays, as with any Spotify client.
- **Lyrics sites, Genius and Google Translate** are queried for lyrics, song meanings and translations.
- **Extensions** contact only the hosts they list, shown to you before you install them.
- **Live Radio**, if you turn it on, queries Radio Browser and each station's own server.

## Building from source

The Android project is in [`base/`](base). You need JDK 17+ and the Android SDK (compileSdk 37).

```bash
cd base
./gradlew assembleDebug                      # debug build
./gradlew assembleRelease -Pabis=arm64-v8a   # optimized 64-bit release build
./gradlew testDebugUnitTest                  # unit tests
```

The APK ends up in `base/app/build/outputs/apk/debug/` or `base/app/build/outputs/apk/release/`.

### Project layout

| Module | What it does |
|---|---|
| `:api` | Plain Kotlin models and interfaces the UI talks to |
| `:api-spotify` | That API implemented on Spotify's Web Player |
| `:host-cdp` | The bridge that drives the hidden Web Player |
| `:api-web`, `:api-ytmusic` | Optional account providers (hidden pages, YouTube Music) |
| `:catalog` | Search and item pages from public metadata providers (Deezer, iTunes, MusicBrainz) |
| `:host-android` | Playback service, media session, notification, Android Auto browsing |
| `:engine`, `:engine-android` | The native playback core |
| `:extensions`, `:extensions-cli` | The sandbox third-party scripts run in, and its desktop runner |
| `:automix`, `:pass`, `:wear` | AutoMix, moving settings to another device, Wear OS |
| `:app` | The Compose UI, in its Classic and Immersive looks |

## Credits

- Based on [Melzo](https://github.com/prakha194/Melzo) by Prashant, under GPL-3.0.
- Originally based on [Myspoti](https://github.com/kota-zo/myspoti) and its contributors, under GPL-3.0.
- **BitChord.** The Immersive look and the equalizer come from [BitChord](https://github.com/kushagrasinghx/BitChord) by kushagrasinghx and contributors (GPL-3.0-or-later).

Full notices: [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Disclaimer

Velune is not affiliated with Spotify or with any streaming service or content provider. You sign in with your own account and use the app at your own risk. The maintainer is not liable for any misuse of the app or of the extensions installed in it. If you can, support the artists you listen to by subscribing or buying their music.

## License

GPL-3.0. If you reuse this code you must credit Melzo and Velune, keep the licence notices, and publish your complete source under GPL-3.0. Closed-source or uncredited copies are violations of the licence.
