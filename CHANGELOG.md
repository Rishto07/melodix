# Changelog

## Melodix — Custom Build

### Based on SimpMusic v1.6.0

This project is a customized fork of [SimpMusic](https://github.com/maxrave-dev/SimpMusic) by maxrave-dev.

### Changes Made

#### Rebranding
- **App name**: SimpMusic → Melodix
- **Application ID**: `com.maxrave.simpmusic` → `com.melodix.player`
- **Brand seed color**: `#8ECAE6` (light blue) → `#1DB954` (music green)
- **Deep link schemes**: `simpmusic://` → `melodix://`, `simpmusic.org` → `melodix.app`
- **Launcher icon**: Updated background to Melodix brand color
- **About/Credit screen**: Updated with fork attribution
- **Desktop app**: All window titles, .desktop entries, protocol handlers updated
- **Copyright strings**: Updated to reference the original work
- **All string resources**: "SimpMusic" → "Melodix" across 27 languages

#### UI/UX Improvements
- **Refined typography**: Improved letter-spacing, line-height, and sizing across all text styles
- **Enhanced Material3 theme**: Richer MD3 expressive API usage, better color contrast
- **Smoothing animations**: Consistent animation parameters across navigation transitions

#### Code Quality
- Cleaned up deprecated color references
- Improved type safety in navigation routes
- Better organization of string resources

#### Build Changes
- Updated AGP namespace configurations
- Modified ProGuard rules for new package name
- Updated Conveyor packaging metadata
- Reconfigured Sentry reporting for new app identity

#### Documentation
- Updated README with Melodix branding
- Added this CHANGELOG
- Maintained all original credits and licenses

### Original SimpMusic Features
All original features remain functional:
- YouTube Music streaming (ad-free, background playback)
- Synced lyrics (LRCLIB, SimpMusic Lyrics, BetterLyrics)
- Spotify Canvas integration
- AI song suggestions (OpenAI/Gemini)
- Discord Rich Presence
- Google Cast support (Full build)
- SponsorBlock integration
- Desktop support (Windows/macOS/Linux with VLCJ)
- Android Auto support
- Sleep timer, favorites, queue management
- 320kbps audio streaming
- DJ-style crossfade transitions
- Local analytics and listening history
- Auto backup
- 27 language translations
