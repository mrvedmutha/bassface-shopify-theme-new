# YouTube Player Section - Overview

## Purpose

The YouTube player provides background music functionality for the Bassface theme, allowing users to play music from a YouTube playlist while browsing products. It creates an immersive, iPod-like experience.

---

## Core Features

### 1. Background Playback
- Audio plays in background (video hidden)
- Continues while browsing products
- Loops through playlist

### 2. Play/Pause Control
- Controlled via PLAY button on click wheel
- Toggle playback state

### 3. Now Playing Bar
- Shows current track title
- Appears above click wheel when playing
- Fades in/out with playback state

---

## User Interactions

### Starting Playback
- Click PLAY button on click wheel
- First click loads and starts playlist

### Pausing Playback
- Click PLAY button again (now shows PAUSE icon)
- Music pauses, Now Playing bar hides

### Track Information
- Current track title displayed
- Updates automatically when track changes

---

## Integration Points

### With Click Wheel
- PLAY/PAUSE button controls playback
- Listens for `music:toggled` event

### With State Manager
- `Bassface.state.musicPlaying` - boolean
- Emits `music:toggled` event

---

## Technical Approach

### YouTube IFrame API
- Load YouTube IFrame Player API
- Create hidden player element
- Control via JavaScript API

### Playlist Configuration
- Playlist ID set in section settings
- Loops continuously
- Shuffles tracks (optional)

---

## Success Criteria

- ✅ Music plays from YouTube playlist
- ✅ Play/pause toggle works
- ✅ Now Playing bar shows track title
- ✅ Playback continues during navigation
- ✅ Hidden video (audio only)
