# StreamTube & StreamTube+ Releases

Official Android APK releases for **StreamTube** and **StreamTube+** — fast, ad-free, AMOLED pitch-black YouTube clients built for distraction-free learning and personalized viewing.

Both apps use separate package IDs and can be installed **side-by-side** on the same Android device without overwriting each other.

---

## Editions

| Edition | App Name | Package ID | Best For |
| :--- | :--- | :--- | :--- |
| **SSC Study Edition** (`ssc`) | **StreamTube** | `com.streaming.tube` | Focused SSC & competitive exam study (`All SSC`, `GK & GS`, `Parmar SSC`, `Maths`, `English`, `Reasoning`, `Current Affairs`, `PYQ & Mocks`, `Strategy`) + **Study Hub** |
| **Personalized Edition** (`personal`) | **StreamTube+** *(by Aashu Gupta)* | `com.streaming.tube.personal` | Normal & personalized YouTube feed (`All`, `Music`, `Gaming`, `Tech & Science`, `Entertainment`, `Podcasts`, `Comedy`, `News`, `Sports`) that adapts to your watch history, searches, and bookmarks + topic-based **Up Next** |

---

## Latest Release — v2.0.5 (Build 48)

- **Download StreamTube (SSC):** [StreamTube-2.0.5.apk](https://github.com/ashishkr1611/StreamTube-releases/releases/download/v2.0.5/StreamTube-2.0.5.apk)
- **Download StreamTube+ (Personalized):** [StreamTube+-2.0.5.apk](https://github.com/ashishkr1611/StreamTube-releases/releases/download/v2.0.5/StreamTube%2B-2.0.5.apk)
- **All Releases:** [GitHub Releases](https://github.com/ashishkr1611/StreamTube-releases/releases)

---

## All Features

### Theme & UI
- **AMOLED Pitch-Black Theme (`#000000`):** Pure black background with subtle `#222222` outline borders for crisp contrast and lower battery usage on OLED/AMOLED displays.
- **Responsive Layouts:** Adaptive UI for both phones and landscape tablets.
- **Distinct Branding:** **StreamTube+** features a dedicated header signature (`by Aashu Gupta`) and distinct icon border so both apps are easy to tell apart.

### Feed & Discovery
- **Personalized Home Feed (StreamTube+):** Starts with India trending videos on a fresh install and automatically tailors recommendations from your watch history, recent searches, and saved bookmarks.
- **Continue Watching Strip:** Horizontal row at the top of the Home screen showing partially watched videos with live progress bars and timestamps for instant resume.
- **Search & Autocomplete:** Fast YouTube search with recent query history and live suggestions (Shorts filtered out for distraction-free browsing).
- **Channel Pages:** Browse creator videos, playlists, channel details, and subscribe locally.

### Video Player & Playback Controls
- **Ad-Free Playback:** Clean YouTube playback without pre-roll/mid-roll ads or in-player endscreen clutter.
- **Picture-in-Picture (PiP):** Automatically floats into PiP only when a video is actively playing (never floats when paused, ended, or idle).
- **Audio-Only & Background Playback:** Listen with the screen off or in the background via a foreground media service (`PlaybackForegroundService`) with lock-screen & notification controls.
- **In-Player Settings:**
  - **Video Quality** selector (with adaptive ABR & stall recovery)
  - **Playback Speed** selector + **Hold screen for 2x speed**
  - **Captions (CC)** toggle
  - **Sleep Timer** (`15`, `30`, `45`, `60` mins)
  - **Loop** & **Zoom-to-Fill**
- **Gesture Controls:** Swipe up/down for brightness & volume in fullscreen, and double-tap left/right to seek `5s`.
- **Smart Resume:** Automatically remembers your exact playback position and shows a quick `"Restart"` pill.

### Playlists & Library
- **Import YouTube Playlists:** Tap `+` in **Library -> Playlists** and paste any YouTube playlist link or ID to import all videos in exact sequence.
- **Dedicated Playlist Queue (`Play All`):** Playing from a playlist opens **Playlist Queue** (with an **Exit Playlist** button) and plays only videos from that playlist in order without jumping to unrelated videos.
- **Sort & Search Inside Playlists:**
  - Sort playlist videos (`Playlist Order`, `Reverse Order`, `Oldest First`, `Newest First`, `Title A-Z`, `Title Z-A`, `Shortest First`, `Longest First`) and sort saved playlists in Library.
  - **Search in playlist...** bar inside playlist view to filter large playlists (40–100+ videos) in real time.
- **Watch History & Bookmarks:** Track watch time, resume history items, and save favorite videos.

### Automatic In-App Updates
- **Launch & Background Checks (`WorkManager`):** Checks `update.json` / GitHub Releases on launch and every **12 hours** in the background when connected to the internet.
- **System Notification & Dialog:** Posts an **`App Updates`** notification when a new version is published and opens an in-app update dialog (`New Update Available`).
- **One-Tap Self-Install:** Tap **Update Now** (or **Library -> Check for Updates**) to download the matching APK inside the app with a live progress bar, verify its **SHA-256** checksum, and launch the Android Package Installer directly.

---

## Versioning & Source

- Versioning follows the custom **`MAJOR.MINOR.FEATURE`** (`X.Y.Z`) policy.
- Source code repository: [ashishkr1611/StreamTube](https://github.com/ashishkr1611/StreamTube)
