# Soundboard 🔊🎬

A sleek, mobile-friendly single-file sound and video board designed for instant touch playback on smartphones, tablets, and desktop browsers.

Published at: **[https://mbialas.github.io/soundboard/](https://mbialas.github.io/soundboard/)**

---

## 🎵 Clips Included (15 Total)

### Audio Clips
| # | Title | File | Length | Emoji | Theme |
|---|---|---|---|---|---|
| 1 | **Henry Awake** | `Henry Awake.m4a` | 1.9s | ☀️ | Orange |
| 2 | **Henry Open It** | `Henry Open It.m4a` | 2.0s | 🎁 | Teal |
| 3 | **Karaoke** | `Karaoke.m4a` | 3.3s | 🎤 | Teal |
| 4 | **Laughing** | `Laughing.m4a` | 5.5s | 😂 | Amber |
| 5 | **Love You** | `Love You.m4a` | 2.6s | ❤️ | Rose |
| 6 | **Love You Mommy** | `Love You Mommy.m4a` | 2.3s | 🥰 | Rose |
| 7 | **Mama's Name** | `Mama's Name.m4a` | 3.1s | 👩 | Purple |
| 8 | **Mummy Sleeping** | `Mummy Sleeping.m4a` | 2.9s | 😴 | Purple |
| 9 | **Okay** | `Okay.m4a` | 1.5s | 👌 | Blue |
| 10 | **Uh Oh** | `Uh Oh.m4a` | 1.8s | 😬 | Orange |
| 11 | **Watch This** | `Watch This.m4a` | 1.4s | 👀 | Blue |
| 12 | **Wolf Howl** | `Wolf Howl.m4a` | 4.4s | 🐺 | Indigo |

### Video Clips
| # | Title | File | Length | Emoji | Theme |
|---|---|---|---|---|---|
| 13 | **12 Days of Christmas** | `12 Days of Christmas.mp4` | 18.3s | 🎄 | Teal |
| 14 | **Keep your eye on the ball** | `Keep Your Eye on the Ball.mp4` | 6.0s | ⚽ | Amber |
| 15 | **Silly Running** | `Running.mp4` | 9.4s | 🏃 | Indigo |

---

## ✨ Features

- **Audio & Video Support**: Plays local `.m4a` audio files and `.mp4`, `.webm`, `.mov` video clips seamlessly.
- **Mobile Video Player**: Tapping a video card opens a sleek, backdrop-blurred mobile video player (`playsinline`, native controls, autoplay with sound).
- **Solo Playback**: Playing any audio or video automatically stops other running media. Tapping an active clip stops/closes it.
- **Loop Support**: Toggle individual clip looping indefinitely.
- **Instant Search**: Search through all audio and video clips in real time.
- **Keyboard Shortcuts**:
  - `Spacebar`: Stop all media and close video player.
  - `Escape`: Close video player.
  - `1` – `9`: Trigger the first 9 clips directly.
  - `/`: Focus search input.
- **Single-File Architecture**: Everything lives in [`index.html`](index.html) with zero build dependencies, no external CDNs, and offline readiness for local files.

---

## 🎬 Adding New Audio & Video Clips

1. Add your `.m4a`, `.mp3`, `.wav`, or `.mp4` file to the repository.
2. Open [`index.html`](index.html) and add an entry to the `SOUNDS` array in the `<script>` tag:
   ```javascript
   const SOUNDS = [
     // Local audio example:
     {
       id: "my-audio",
       title: "My Audio",
       file: "My Audio.m4a",
       icon: "🎉",
       color: "teal"
     },
     // Local video example:
     {
       id: "my-video",
       title: "My Video",
       file: "My Video.mp4",
       type: "video",
       icon: "🎬",
       color: "rose"
     }
   ];
   ```
3. Commit and push to `main` — GitHub Pages updates automatically.
