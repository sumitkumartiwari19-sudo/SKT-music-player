<div align="center">

<img src="banner.svg" alt="SKT Music Player" width="100%">

<br>

![Version](https://img.shields.io/badge/version-v1.1.3-white?style=flat-square&labelColor=black)
![Platform](https://img.shields.io/badge/platform-Android-white?style=flat-square&labelColor=black&logo=android&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-Jetpack%20Compose-white?style=flat-square&labelColor=black&logo=kotlin&logoColor=white)
![Stars](https://img.shields.io/github/stars/sumitkumartiwari19-sudo/SKT-music-player?style=flat-square&color=white&labelColor=black)

<br>

[![Download APK](https://img.shields.io/badge/Download-APK-white?style=for-the-badge&labelColor=black&logo=android&logoColor=white)](https://github.com/sumitkumartiwari19-sudo/SKT-music-player/releases/latest)

<br>

[Features](#features) &nbsp;·&nbsp; [Screenshots](#screenshots) &nbsp;·&nbsp; [Lyrics](#lyrics) &nbsp;·&nbsp; [Install](#install) &nbsp;·&nbsp; [Built with](#built-with) &nbsp;·&nbsp; [Roadmap](#roadmap) &nbsp;·&nbsp; [Developer](#developer)

</div>

---

## About

SKT Music Player plays the music already on your phone. It is offline-first, fast, and built around album art: the player and the whole interface pick up their colours from the song that is playing.

---

## Features

| | |
|---|---|
| **All audio formats** | MP3, FLAC, WAV, AAC and more, powered by Media3 (ExoPlayer) |
| **Automatic library** | Finds your music on its own, no setup needed |
| **Smart lyrics** | Local `.lrc`, embedded ID3 tags, then online lookup |
| **Album-colour themes** | Gradients and accents pulled from the cover art |
| **Glass interface** | Frosted sheets, blur and smooth motion |
| **Gapless playback** | No silence between tracks |
| **Lock screen player** | A large full-screen player right on the lock screen |
| **Fast search** | Find any song by title, artist or album |
| **Favorites and queue** | Your favourites in one place, with a queue sheet |
| **Light and dark** | Both themes, equally polished |
| **In-app updates** | Checks GitHub Releases for new versions |

---

## Screenshots

### Android

<p>
<a href="Screenshots/player1.jpg"><img src="Screenshots/player1.jpg" alt="Now Playing" width="32%"></a>
<a href="Screenshots/lyric%20screen.jpg"><img src="Screenshots/lyric%20screen.jpg" alt="Word-Synced Lyrics" width="32%"></a>
<a href="Screenshots/home.jpg"><img src="Screenshots/home.jpg" alt="Home" width="32%"></a>
</p>

<p>
<a href="Screenshots/songs.jpg"><img src="Screenshots/songs.jpg" alt="Songs" width="32%"></a>
<a href="Screenshots/library.jpg"><img src="Screenshots/library.jpg" alt="Library" width="32%"></a>
<a href="Screenshots/next.jpg"><img src="Screenshots/next.jpg" alt="Up Next" width="32%"></a>
</p>

<details>
<summary><b>Player Styles</b></summary>
<br>

<p>
<a href="Screenshots/player2.jpg"><img src="Screenshots/player2.jpg" alt="Player" width="32%"></a>
<a href="Screenshots/playersetting1.jpg"><img src="Screenshots/playersetting1.jpg" alt="Player Layout 1" width="32%"></a>
<a href="Screenshots/playersetting2.jpg"><img src="Screenshots/playersetting2.jpg" alt="Player Layout 2" width="32%"></a>
</p>

</details>

<details>
<summary><b>Player Features &amp; Sheets</b></summary>
<br>

<p>
<a href="Screenshots/3dot.jpg"><img src="Screenshots/3dot.jpg" alt="Song Menu" width="32%"></a>
</p>

</details>

<details>
<summary><b>Account, About &amp; Settings</b></summary>
<br>

<p>
<a href="Screenshots/setting.jpg"><img src="Screenshots/setting.jpg" alt="Settings" width="32%"></a>
<a href="Screenshots/player%20interface.jpg"><img src="Screenshots/player%20interface.jpg" alt="Player Interface Settings" width="32%"></a>
<a href="Screenshots/lyrics.jpg"><img src="Screenshots/lyrics.jpg" alt="Lyrics Settings" width="32%"></a>
</p>

<p>
<a href="Screenshots/about.jpg"><img src="Screenshots/about.jpg" alt="About" width="32%"></a>
<a href="Screenshots/update.jpg"><img src="Screenshots/update.jpg" alt="Updates" width="32%"></a>
</p>

</details>

---

## Lyrics

Lyrics are looked up in this order: a local `.lrc` file, the song's embedded tags, then online. When word-synced lyrics exist, every word is highlighted as it is sung. Otherwise the player falls back to line by line.

<div align="center">
<img src="lyrics.svg" alt="Animated synced lyrics preview" width="720">
</div>

---

## Install

1. Download the latest APK from [Releases](https://github.com/sumitkumartiwari19-sudo/SKT-music-player/releases/latest).
2. Open it and tap **Install**. Allow installs from your browser or file manager if Android asks.
3. Grant audio permission and your library builds itself.

> **Updating?** Always install an APK signed with the same key as your current version, otherwise Android will refuse the update.

---

## Built with

| | |
|---|---|
| Language | Kotlin |
| UI | Jetpack Compose, Material 3 |
| Playback | Media3 (ExoPlayer) |
| Architecture | MVVM, Hilt |
| Backend | Firebase |
| Colours | AndroidX Palette |
| CI/CD | GitHub Actions |

---

## Roadmap

- [x] Album-colour themes
- [x] Local and online lyrics
- [x] Lock screen player
- [ ] Multiple player layouts
- [ ] Sleep timer
- [ ] Equalizer improvements
- [ ] Folder management
- [ ] Playlist import and export
- [ ] Material You support

---

## Feedback

Found a bug or have an idea? [Open an issue](https://github.com/sumitkumartiwari19-sudo/SKT-music-player/issues) and say what happened or what you would like to see.

---

## Lyrics sources

Online lyrics come from [lrclib.net](https://lrclib.net) and [lyrics.ovh](https://lyrics.ovh), fetched for personal display only. Lyrics belong to their artists and rights holders.

---

## Developer

**Sumit Kumar Tiwari**, Android and web developer.

[Portfolio](https://sumitkumartiwari.netlify.app/) &nbsp;·&nbsp; [Instagram](https://instagram.com/sumitkumartiwari19) &nbsp;·&nbsp; [GitHub](https://github.com/sumitkumartiwari19-sudo)

---

## Support

If you like the app, leave a star on this repository and share it with a friend.

<div align="center">
<br>
<sub>Made with care by Sumit Kumar Tiwari</sub>
</div>
