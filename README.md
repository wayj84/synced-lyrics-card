# Synced Lyrics Card (v1.1.0)

A lightweight Home Assistant Lovelace custom card bundle that displays synchronised lyrics from [LRCLIB](https://lrclib.net/) (`synced-lyrics-card`) alongside an optional companion track & artist metadata card (`song-info-card`) for any `media_player` entity.

The card automatically reads the currently playing track’s title, artist, album, duration, and playback position. It fetches synced LRC lyrics, keeps the active line aligned and centred with playback (including across container resizes), caches songs locally for faster repeat loading, and lets you tap any lyric line to seek or adjust timing on the fly.

> This is a frontend-only custom card. It does not require Music Assistant, a Home Assistant integration, an API key, or any backend configuration.

---

## What's New in v1.1.0

- **Hover-only controls**: Media controls, progress bar, volume slider, sync slider, status badge, and retry/refresh buttons stay hidden until hover, focus, or tap.
- **Collapsible visual editor**: Settings are organised into collapsible sections in the Home Assistant UI editor.
- **ResizeObserver re-centering**: Scrolling lyrics automatically re-centre when the card or dashboard resizes.
- **Tap-to-seek (`tap_to_seek`)**: Tap any synced lyric line to seek playback directly to that timestamp.
- **6 layouts**: Added `static` layout with multi-column support (`lyrics_columns`), alongside `focus`, `karaoke`, `compact`, `two_line`, and `minimal`.
- **Additional refinements**: Full `show_previous` and `show_upcoming` line hiding, dedicated instrumental track state, and text shadow support on plain/static lyrics.
- **Companion `song-info-card`**: Included in the same JS file for MusicBrainz track/release metadata, credits, tags, Genius search links, and Wikipedia artist biographies.

---

## Features

- Displays synchronised LRCLIB lyrics for any Home Assistant media player
- Works well with the native Spotify integration
- Uses `media_position` and `media_position_updated_at` for smooth playback tracking between Home Assistant updates
- LRCLIB exact-track lookup with search fallback and manual retry/refresh buttons
- Local browser cache (up to 50 tracks / 30 days) for fast repeat loading
- **Six display layouts**: `focus`, `karaoke`, `compact`, `two_line`, `minimal`, and `static`
- Multi-column support (`lyrics_columns`) for `static` and plain lyrics
- **Tap-to-seek** (`tap_to_seek`) on synced lyric lines
- **Hover-only overlay controls**: previous/play-pause/next, volume slider, progress bar, sync offset slider (0.01s precision), and status badge
- Track header (`combined`, `split`, `split_reverse`) and optional track intro screen before the first lyric
- Album artwork background mode with blur, opacity, adaptive contrast, and auto light/dark text colour
- Collapsible native Home Assistant visual configuration editor
- Includes **`song-info-card`** for MusicBrainz & Wikipedia track/artist details
- No API key required

---

## Screenshots

![Screenshot of Synced Lyrics Card](Screenshot1.png)
![Screenshot of Synced Lyrics Card](Screenshot2.png)
![Screenshot of Synced Lyrics Card](Screenshot3.png)

---

## Installation

### HACS

1. Open **HACS** in Home Assistant.
2. Select **Frontend**.
3. Select the three-dot menu in the top-right corner.
4. Choose **Custom repositories**.
5. Add this repository URL (`https://github.com/wayj84/synced-lyrics-card`).
6. Select **Dashboard** as the category.
7. Install **Synced Lyrics Card**.
8. Reload your Home Assistant dashboard.

After installation, add **Synced Lyrics Card** or **Song Info Card** through the dashboard card picker or use the YAML examples below.

### Manual installation

1. Download `synced-lyrics-card.js` from the latest release.
2. Copy the file to:

   ```text
   /config/www/synced-lyrics-card.js
   ```

3. In Home Assistant, go to:

   **Settings → Dashboards → ⋮ → Resources**

4. Add a resource:

   ```text
   URL: /local/synced-lyrics-card.js
   Type: JavaScript Module
   ```

5. Hard-refresh your browser (`Ctrl + Shift + R`).

---

## Basic Configuration

```yaml
type: custom:synced-lyrics-card
entity: media_player.spotify_w
```

Replace `media_player.spotify_w` with the `media_player` entity you use for playback.

The selected player should expose `media_title` and `media_artist`. For synchronised playback, `media_duration`, `media_position`, and `media_position_updated_at` should also be available.

---

## Full Configuration Example

```yaml
type: custom:synced-lyrics-card
entity: media_player.spotify_w

layout: focus
alignment: center
card_height: 560px
lyrics_columns: 1
plain_lyrics_auto_scroll: true
tap_to_seek: true

font_family: Montserrat, sans-serif
font_size: 42
font_weight: 700
inactive_opacity: 0.32
active_scale: 1.16
show_previous: true
show_upcoming: true

show_track_info: true
header_layout: combined
header_alignment: inherit
header_font_size: 13
show_intro: true
intro_duration: 4
intro_font_size: 48

background_mode: artwork
background_opacity: 1
artwork_blur: 12
artwork_opacity: 1
artwork_overlay_opacity: 0.35
text_color_mode: auto
contrast_mode: adaptive
backdrop_blur: 8
backdrop_opacity: 0.18
text_shadow: true
text_shadow_strength: 0.75

show_media_controls: true
media_icon_style: standard
media_controls_size: 30
show_progress_bar: true
progress_bar_height: 5
progress_bar_color: var(--primary-color)
show_sync_slider: true
sync_offset: 0
```

---

## Configuration Options (`synced-lyrics-card`)

### Player & Layout

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `entity` | string | **Required** | The `media_player` entity used for playback metadata and position |
| `layout` | string | `focus` | Display layout: `focus`, `karaoke`, `compact`, `two_line`, `minimal`, or `static` |
| `card_height` | string | `560px` | CSS height for the card (e.g. `420px`, `65vh`, `100%`) |
| `lyrics_columns` | number | `1` | Number of columns (`1`–`6`) for `static` and plain lyrics |
| `plain_lyrics_auto_scroll` | boolean | `true` | Auto-scroll plain lyrics based on playback progress |
| `tap_to_seek` | boolean | `true` | Tap a synced lyric line to seek playback to that line's timestamp |

### Lyrics Typography

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `alignment` | string | `center` | Text alignment: `left`, `center`, or `right` |
| `font_family` | string | `system-ui` | CSS font family or font stack |
| `font_size` | number | `42` | Lyric font size in pixels |
| `font_weight` | number | `700` | Font weight (`100`–`900`) |
| `inactive_opacity` | number | `0.32` | Opacity of inactive lyric lines (`0`–`1`) |
| `active_scale` | number | `1.16` | Scale multiplier for the active lyric line |
| `show_previous` | boolean | `true` | Show previous lyric lines |
| `show_upcoming` | boolean | `true` | Show upcoming lyric lines |

### Track Header & Intro

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `show_track_info` | boolean | `true` | Show the current track title and artist header |
| `header_layout` | string | `combined` | Header arrangement: `combined`, `split`, or `split_reverse` |
| `header_alignment` | string | `inherit` | Header alignment: `inherit`, `left`, `center`, or `right` |
| `header_font_size` | number | `13` | Header font size in pixels (`8`–`48`) |
| `show_intro` | boolean | `true` | Show track title and artist intro before the first lyric |
| `intro_duration` | number | `4` | Minimum intro duration in seconds |
| `intro_font_size` | number | `48` | Intro title font size in pixels |

### Background & Contrast

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `background_mode` | string | `theme` | Background source: `theme`, `artwork`, or `transparent` |
| `background_opacity` | number | `1` | Theme background opacity (`0`–`1`) |
| `artwork_blur` | number | `12` | Album artwork blur in pixels |
| `artwork_opacity` | number | `1` | Album artwork opacity (`0`–`1`) |
| `artwork_overlay_opacity` | number | `0.35` | Dark overlay opacity over artwork when `contrast_mode` is `off` |
| `text_color_mode` | string | `auto` | Text colour mode: `auto`, `theme`, `light`, or `dark` |
| `contrast_mode` | string | `adaptive` | Contrast overlay mode: `adaptive` or `off` |
| `backdrop_blur` | number | `8` | Adaptive contrast backdrop blur in pixels |
| `backdrop_opacity` | number | `0.18` | Adaptive contrast overlay opacity (`0`–`0.8`) |
| `text_shadow` | boolean | `true` | Enable drop shadows on lyrics and header text |
| `text_shadow_strength` | number | `0.75` | Text shadow strength (`0`–`1`) |

### Hover Controls & Sync

Controls are hidden by default and appear on hover, focus, or tap on the card.

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `show_media_controls` | boolean | `true` | Show previous, play/pause, next, volume, and refresh controls on hover/tap |
| `media_icon_style` | string | `standard` | Icon style: `standard`, `filled`, or `minimal` |
| `media_controls_size` | number | `30` | Control button size in pixels (`24`–`64`) |
| `show_progress_bar` | boolean | `true` | Show playback progress bar inside the hover control panel |
| `progress_bar_height` | number | `5` | Progress bar height in pixels (`2`–`16`) |
| `progress_bar_color` | string | `var(--primary-color)` | CSS colour for the progress bar fill |
| `show_sync_slider` | boolean | `true` | Show the live sync offset slider and status badge on hover/tap |
| `sync_offset` | number | `0` | Starting sync offset in seconds (`-10` to `10`, 0.01s steps) |

---

## Layouts (6)

1. **`focus`** (default): Previous and upcoming lyrics scroll smoothly around a centred active line.
2. **`karaoke`**: A more spacious scrolling lyric-sheet layout with extra line padding.
3. **`compact`**: Shows only the active lyric line. Ideal for small cards or overlays.
4. **`two_line`**: Shows the active lyric line and the next line.
5. **`minimal`**: Shows only the current active line with minimal visual distraction.
6. **`static`**: Displays full non-synced lyrics (plain lyrics or joined synced lines) with optional multi-column layout via `lyrics_columns`.

---

## Companion Card: `song-info-card`

`synced-lyrics-card.js` also registers `custom:song-info-card`, a companion card that fetches track, release, and credit metadata from MusicBrainz alongside an artist biography and image from Wikipedia, plus direct links to MusicBrainz and Genius search.

### Example

```yaml
type: custom:song-info-card
entity: media_player.spotify_w
show_artist_bio: true
show_artist_image: true
show_release_info: true
show_credits: true
show_tags: true
show_genius: true
background_mode: artwork
text_color_mode: light
```

### Options (`song-info-card`)

| Option | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `entity` | string | **Required** | The `media_player` entity |
| `show_artist_bio` | boolean | `true` | Show Wikipedia artist biography |
| `show_artist_image` | boolean | `true` | Show Wikipedia artist thumbnail |
| `show_artist_facts` | boolean | `true` | Show Wikipedia title and artist MusicBrainz ID |
| `show_track_info` | boolean | `true` | Show duration and associated work |
| `show_release_info` | boolean | `true` | Show album, first release date, country, status, and type |
| `show_credits` | boolean | `true` | Show recording/work artist relations |
| `show_tags` | boolean | `true` | Show genres and tags |
| `show_identifiers` | boolean | `false` | Show ISRC and recording MBID |
| `show_external_links` | boolean | `true` | Show MusicBrainz, Genius search, and relation links |
| `show_genius` | boolean | `true` | Show Genius search panel |
| `alignment` | string | `left` | Text alignment: `left`, `center`, or `right` |
| `font_family` | string | `system-ui` | CSS font family |
| `title_font_size` | number | `24` | Title font size in pixels |
| `body_font_size` | number | `14` | Body font size in pixels |
| `font_weight` | number | `700` | Title font weight |
| `text_color_mode` | string | `theme` | `theme`, `light`, `dark`, or `custom` |
| `text_color` | string | `#ffffff` | Custom CSS/hex colour when `text_color_mode` is `custom` |
| `background_mode` | string | `theme` | `theme`, `artwork`, or `transparent` |
| `background_opacity` | number | `1` | Theme background opacity (`0`–`1`) |
| `artwork_blur` | number | `12` | Artwork blur in pixels |
| `artwork_opacity` | number | `1` | Artwork opacity (`0`–`1`) |
| `artwork_overlay_opacity` | number | `0.45` | Artwork dark overlay opacity (`0`–`0.9`) |

---

## Sync Adjustment

Lyric timing can vary between releases, albums, remasters, and LRCLIB submissions. Use `sync_offset` (or the hover sync slider) to adjust timing in 0.01-second increments:

- Positive values (e.g. `0.50`) advance lyrics so they appear earlier.
- Negative values (e.g. `-0.25`) delay lyrics so they appear later.

Per-entity live adjustments made with the hover slider are saved in browser `localStorage`.

---

## Troubleshooting

- **The card says “Select a track to display lyrics”**: Ensure the selected `media_player` is playing and exposes `media_title` and `media_artist`.
- **Lyrics do not load**: Verify title/artist metadata, check whether the track exists in LRCLIB, or click **Retry lookup** / the hover **↻** refresh button.
- **The card does not update after installing a new version**: Reload the dashboard resource, hard-refresh (`Ctrl + Shift + R`), or append a version query string such as `/local/synced-lyrics-card.js?v=1.1.0`.

---

## Privacy & Attribution

- `synced-lyrics-card` sends current track metadata (title, artist, album, duration) to [LRCLIB](https://lrclib.net/) and caches lyrics locally in browser `localStorage`.
- `song-info-card` queries MusicBrainz, Wikidata, and Wikipedia public APIs.
- This project is not affiliated with Home Assistant, Spotify, LRCLIB, MusicBrainz, Wikipedia, or Genius.

---

## Support

If you find a bug or have a feature request, please open a GitHub issue.

---

## License

[GPL-3.0 License](LICENSE). See `LICENSE` for details.
