# YouTube Player Section - Implementation Guide

## File Structure

```
sections/youtube-player.liquid
```

---

## Section Schema

```liquid
{% schema %}
{
  "name": "YouTube Player",
  "settings": [
    {
      "type": "text",
      "id": "playlist_id",
      "label": "YouTube Playlist ID",
      "info": "The playlist ID from YouTube URL (e.g., PLxxxxxx)"
    },
    {
      "type": "checkbox",
      "id": "shuffle",
      "label": "Shuffle Playlist",
      "default": true
    }
  ],
  "presets": [{ "name": "YouTube Player" }]
}
{% endschema %}
```

---

## Liquid Markup

```liquid
<div class="youtube-player" data-youtube-player>
  <div id="youtube-iframe" data-playlist-id="{{ section.settings.playlist_id }}"></div>

  <div class="youtube-player__now-playing" data-now-playing aria-live="polite">
    <div class="youtube-player__icon">
      {% render 'icon', name: 'play' %}
    </div>
    <span class="youtube-player__text">
      {{ 'ipod.now_playing' | t }}: <span data-track-title></span>
    </span>
  </div>
</div>
```

---

## CSS

```liquid
{% stylesheet %}
.youtube-player {
  position: fixed;
  bottom: 272px;
  left: 50%;
  transform: translateX(-50%);
  z-index: 200;
}

#youtube-iframe {
  position: absolute;
  width: 1px;
  height: 1px;
  opacity: 0;
  pointer-events: none;
}

.youtube-player__now-playing {
  display: flex;
  align-items: center;
  gap: 8px;
  background: #1A1A1A;
  color: #F3F2EC;
  padding: 8px 16px;
  border-radius: 8px;
  font-size: 12px;
  opacity: 0;
  transform: translateY(10px);
  transition: opacity 300ms, transform 300ms;
}

.youtube-player__now-playing.is-visible {
  opacity: 1;
  transform: translateY(0);
}

.youtube-player__icon {
  width: 16px;
  height: 16px;
}

@media (min-width: 834px) {
  .youtube-player { bottom: 312px; }
  .youtube-player__now-playing { font-size: 14px; }
}

@media (min-width: 1440px) {
  .youtube-player { bottom: 288px; }
}
{% endstylesheet %}
```

---

## JavaScript

```liquid
{% javascript %}
const tag = document.createElement('script');
tag.src = 'https://www.youtube.com/iframe_api';
document.head.appendChild(tag);

let player;

window.onYouTubeIframeAPIReady = function() {
  const playlistId = document.getElementById('youtube-iframe').dataset.playlistId;
  if (!playlistId) return;

  player = new YT.Player('youtube-iframe', {
    height: '0',
    width: '0',
    playerVars: {
      listType: 'playlist',
      list: playlistId,
      autoplay: 0,
      loop: 1
    },
    events: {
      onReady: onPlayerReady,
      onStateChange: onPlayerStateChange
    }
  });
};

function onPlayerReady() {
  Bassface.on('music:toggled', ({ playing }) => {
    playing ? player.playVideo() : player.pauseVideo();
  });
}

function onPlayerStateChange(event) {
  const nowPlaying = document.querySelector('[data-now-playing]');
  const trackTitle = document.querySelector('[data-track-title]');

  if (event.data === YT.PlayerState.PLAYING) {
    nowPlaying.classList.add('is-visible');
    trackTitle.textContent = player.getVideoData().title;
  } else {
    nowPlaying.classList.remove('is-visible');
  }
}
{% endjavascript %}
```

---

## Testing Checklist

- [ ] YouTube API loads
- [ ] Play button starts music
- [ ] Pause button stops music
- [ ] Now Playing bar shows track
- [ ] Playlist loops

---

## Success Criteria

- ✅ Background music plays
- ✅ Play/pause toggle works
- ✅ Track title displays
- ✅ Smooth animations
