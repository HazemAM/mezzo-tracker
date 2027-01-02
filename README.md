<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="assets/icons/dark@1x.png 1x, assets/icons/dark@2x.png 2x">
  <img
    src="assets/icons/@1x.png"
    srcset="assets/icons/@1x.png 1x, assets/icons/@2x.png 2x"
    alt="Mezzo icon"
    width="64"
    height="64">
</picture>

# Mezzo

Mezzo is a native music player app for self-hosted music servers.

Available on iPhone with CarPlay support. Works with Navidrome and other Subsonic-compatible servers.

> [!TIP]
> The app is in active development, and is currently available to test through TestFlight.
>
> 🔷 [**Join TestFlight to test Mezzo!**](https://testflight.apple.com/join/Ub8M3z6A)

## Videos

<table>
  <tr>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/4cee7cdf-7937-4129-a8e3-ec6c3f2c21d8">
        <img src="assets/videos/lyrics.jpg" width="200" alt="Synced Lyrics video preview">
      </a>
      <br>
      Synced Lyrics
    </td>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/cd7485cc-7e95-412a-a88c-12010e471122">
        <img src="assets/videos/animated-artworks.jpg" width="200" alt="Animated Artworks video preview">
      </a>
      <br>
      Animated Artworks
    </td>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/80af29a7-f69a-45f3-ab2a-33e170abc903">
        <img src="assets/videos/visualizer-instrumental.jpg" width="200" alt="Visualizer video preview">
      </a>
      <br>
      Visualizer
    </td>
  </tr>
  <!--
  <tr>
    <td align="center">
      <a href="https://github.com/user-attachments/assets/195926c6-b056-4780-8993-fb5cd2f888ad">
        <img src="assets/videos/offline-mode.jpg" width="200" alt="Offline Mode video preview">
      </a>
      <br>
      Offline Mode
    </td>
  </tr>
  -->
</table>

## Screenshots

### Dark Mode

<table>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/dark/album-flower-boy.png">
        <img src="assets/screenshots/dark/album-flower-boy.png" width="200" alt="Flower Boy album page in Dark Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/dark/artist-pearl-jam.png">
        <img src="assets/screenshots/dark/artist-pearl-jam.png" width="200" alt="Pearl Jam artist page with portrait and logo in Dark Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/dark/player-enough.png">
        <img src="assets/screenshots/dark/player-enough.png" width="200" alt="Enough in Now Playing with enlarged artwork in Dark Mode">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/dark/library.png">
        <img src="assets/screenshots/dark/library.png" width="200" alt="Library with Liquid Glass buttons and pinned albums and artists in Dark Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/dark/search-aw.png">
        <img src="assets/screenshots/dark/search-aw.png" width="200" alt="Universal Search for aw with the keyboard visible in Dark Mode">
      </a>
    </td>
  </tr>
</table>

### Light Mode

<table>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/light/album-flower-boy.png">
        <img src="assets/screenshots/light/album-flower-boy.png" width="200" alt="Flower Boy album page in Light Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/light/artist-pearl-jam.png">
        <img src="assets/screenshots/light/artist-pearl-jam.png" width="200" alt="Pearl Jam artist page with portrait and logo in Light Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/light/player-enough.png">
        <img src="assets/screenshots/light/player-enough.png" width="200" alt="Enough in Now Playing with enlarged artwork in Light Mode">
      </a>
    </td>
  </tr>
  <tr>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/light/library.png">
        <img src="assets/screenshots/light/library.png" width="200" alt="Library with Liquid Glass buttons and pinned albums and artists in Light Mode">
      </a>
    </td>
    <td align="center">
      <a href="https://raw.githubusercontent.com/HazemAM/mezzo-tracker/main/assets/screenshots/light/search-aw.png">
        <img src="assets/screenshots/light/search-aw.png" width="200" alt="Universal Search for aw with the keyboard visible in Light Mode">
      </a>
    </td>
  </tr>
</table>

## Current features

- **Lyrics: Full karaoke lyrics support**
  - Karaoke lyrics with syllable-level highlighting & visual effects
  - External sources support for songs without lyrics on your server
  - Interactive lyrics UI
  - Swipe down on the seek bar to jump between lyric lines
  - Lyrics are downloaded with their songs and remain available in Offline Mode, including karaoke lyrics when available
- **CarPlay**
  - Browse Home, your Library, and your pins on your car’s display
  - Library filters and sorting stay in sync between iPhone and CarPlay
  - Ask Siri to play music from the Search tab
  - Shuffle your library, downloads, or favorites from Home
  - Play or shuffle just your favorite songs from an album or playlist
  - Favorite songs, toggle Shuffle and Repeat, or start Song Radio from the player screen
  - Jump to upcoming songs in Queue, including Autoplay and Song Radio recommendations
  - Browse and play your downloads in Offline Mode
- **Animated artworks**
  - Animated covers for supported albums on album pages, in the player, and on the Lock Screen
  - No special server setup is needed, animated artworks don’t need to be stored on your server
  - To see animated artworks on the Lock Screen, tap the artwork to expand it
- **Visualizer**
  - Instrumental breaks appear as a live visualizer in synced lyrics
  - The visualizer is very accurate and responsive, allowing you to see hidden details in songs
  - The visualizer also appears when no lyrics are available for a song
  - The currently playing song also shows a live visualizer across the app
- **Themed pages**
  - Artwork-inspired themed pages for albums, playlists, artists and in the player screen
  - Different looks for Light and Dark modes
- **Audio quality**
  - Lossless and original-quality streaming
  - Separate quality and bitrate settings for Wi-Fi, mobile data, and downloads
  - Smart Transcoding setting chooses the best quality based on factors like available audio cache, your network, your desired bitrate, etc.
- **ReplayGain**
  - More consistent playback volume, with album adjustments for album playback and track adjustments for playlists and other contexts
  - Uses ReplayGain metadata from your music server
- **Similar music**
  - Autoplay: Keep playing similar music after your queue ends
  - Song Radio: Start a radio station from any song
  - Support for sonic similarity plugins, including [AudioMuse-AI](https://github.com/NeptuneHub/AudioMuse-AI-NV-plugin), to get better matching music similarity
- **Home**
  - Personalized shelves for recently played, recently added, frequently played, and random music
  - Quick access to favorite albums, songs, and artists
- **Listening history**
  - Open History from Home, Library, or Queue to browse past listens grouped by day
  - Swipe on a song in History to add it back to the Queue or favorite it
- **Search**
  - Universal search across your entire library, with a top result to jump to
  - Search only in parts of your library, or search directly in a playlist or album
  - Search is fully supported for downloaded songs, albums, artists, playlists, and genres in Offline Mode
  - Supports matching for stylized names, alternate names, and multi-language titles
- **Downloads**
  - Download individual songs, albums, and playlists, and follow their progress in place
  - Downloads are periodically refreshed, updating automatically on Wi-Fi
  - Choose a separate download quality in Settings
- **Offline Mode**
  - See only your downloads, with Offline Mode activating automatically when you’re offline
  - Turn it on manually from Home, Library, or Search when you want to minimize data usage
  - Badges everywhere across the app let you know when it’s active
  - Favorite/unfavorite songs, albums, and artists while offline, synced automatically when back online
  - Offline listens automatically sync when you’re back online, keeping the original time of each listen
- **Offline playback**
  - Lyrics are downloaded with their songs and remain available in Offline Mode, including karaoke lyrics when available
  - Albums remain fully browsable with their editorial notes and complete track lists, while unavailable songs appear dimmed
  - Every artist credited on a downloaded song or album remains browsable, including their biographies, Favorite Songs, Appears On and Similar Artists sections
- **Offline Library**
  - Browse and locally search downloaded songs, albums, artists, playlists, and genres
  - Filter your downloads by favorites, sort the results, and shuffle across your full downloaded collection
- **Siri & Shortcuts**
  - Lock Screen suggestions for recent listening sessions, including Favorites, Downloads, and Song Radio
  - Ask Siri to play songs, albums, playlists, artists, and genres, shuffle your library, or start Song Radio
  - Siri recognizes aliases for artist names, album titles, and song titles, both online and offline, for multi-language setups
  - “Shuffle Favorites” shortcut available through Siri, Shortcuts, and Spotlight
- **Artist pages**
  - Logos for supported artists with immersive portraits blending into the background
  - Albums organized by release type
  - Appears On section for albums where the artist is featured
  - Favorite Songs section and an optional Popular Songs section
  - Similar Artists section
- **Queue system**
  - Swipe on a song anywhere to add it to the queue, swipe in the queue to remove it
  - Reorder songs in the queue
- **Playlist management**
  - Add songs to one or multiple playlists, with duplicate song detection
  - Remove songs directly by swiping on them
- **Album editorial notes**
  - Available through compatible server plugins, including [Navidrome’s official Apple Music plugin](https://github.com/navidrome/apple-music-plugin)
  - Supports text formatting (e.g. bold, italic)
- **Library browsing**
  - Browse your library by albums, artists, songs, playlists, and genres, with multiple sort options
  - Filter by favorites, downloads, or both, then search or shuffle the results
- **Library pins**
  - Pin albums, artists, and playlists to your Library
  - Reorder pinned items by dragging and dropping
- **Storage management**
  - View breakdown of storage usage and clear cache from Settings
  - Browse downloaded music or remove all downloads
- **Dynamic Type**
  - Text and layouts adapt to your preferred text size in iOS
- **Scrobbling to server**
- **AirPlay 2 support**
- **Gapless playback**
- **Shuffle & repeat modes**
- **Dark & Light mode support across the app**

## Planned features

- [ ] Creating new playlists
- [ ] Spotlight integration
- [ ] Recommendations

- [x] CarPlay support
- [x] Listening history
- [x] Sync offline listens & favorites
- [x] Artist logos

<details>
<summary>Earlier completed features</summary>

- [x] Library pins
- [x] Artwork themes
- [x] Storage management
- [x] Visualizer
- [x] ReplayGain support
- [x] Siri support
- [x] Animated artworks
- [x] Downloading & Offline Mode
- [x] Filtering & sorting in library
- [x] Playlist management
- [x] Shuffle & repeat modes
- [x] Search

</details>

> [!TIP]
> Want to see what’s being added in every update? Visit [**Releases**](https://github.com/HazemAM/mezzo-tracker/releases).

## Long-term roadmap

- macOS app
- tvOS app
- Support for more music servers

## Issues & feedback

Found a bug, or have feedback or a feature request? Please [open an issue](https://github.com/HazemAM/mezzo-tracker/issues/new/choose).
