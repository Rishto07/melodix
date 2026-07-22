# Architecture Overview

Melodix (based on SimpMusic) follows **Clean Architecture + MVVM** using **Compose Multiplatform**.

## Module Dependency Graph

```
┌─────────────────────────────────────────────┐
│  Presentation (composeApp)                   │
│  - UI (Compose Screens, Components)         │
│  - ViewModels (StateFlow-based)             │
│  - Navigation (Type-safe Compose Navigation)│
├─────────────────────────────────────────────┤
│  Domain (core/domain - git submodule)        │
│  - Use Cases                                │
│  - Repository Interfaces                    │
│  - Domain Models                            │
│  - DataStoreManager                         │
│  - MediaPlayerHandler                       │
├─────────────────────────────────────────────┤
│  Data (core/data - git submodule)            │
│  - Repository Implementations               │
│  - Room Database (Local)                    │
│  - Data Sources (Ktor Remote)               │
│  - Data Mappers                             │
├─────────────────────────────────────────────┤
│  Services (core/service/*)                   │
│  - kotlinYtmusicScraper (YouTube Music API) │
│  - spotify (Canvas, Lyrics)                 │
│  - aiService (OpenAI/Gemini)                │
│  - lyricsService (LRCLIB, BetterLyrics)     │
│  - kizzy (Discord RPC)                      │
│  - ktorExt (Ktor utilities)                 │
├─────────────────────────────────────────────┤
│  Media (core/media/*)                        │
│  - media3 (ExoPlayer + Crossfade, Cast)     │
│  - media3-ui (Android UI components)        │
│  - media-jvm (VLCJ for Desktop)             │
│  - media-jvm-ui (Desktop UI components)     │
├─────────────────────────────────────────────┤
│  Platform Modules                            │
│  - androidApp (Android entry point)         │
│  - desktopApp (Desktop entry + packaging)   │
│  - cast/cast-empty (Google Cast gated)      │
│  - crashlytics/empty (Sentry gated)         │
└─────────────────────────────────────────────┘
```

## Data Flow

```
User Action → Composable → ViewModel (StateFlow)
    → UseCase → Repository Interface
        → DataSource (Remote/Local)
            → API/DB Response
        ← Domain Model
    ← UI State (StateFlow)
← Compose UI renders
```

## Key Design Decisions

- **Single Activity** (Android): `MainActivity` hosts all Compose UI
- **Koin DI**: Module-level dependency injection, no Hilt
- **Type-safe Navigation**: Kotlin Serialization for route objects
- **State Management**: `StateFlow` in ViewModels, `collectAsStateWithLifecycle()` in UI
- **Media Playback**: Media3 ExoPlayer on Android, VLCJ on Desktop
- **Theming**: Material3 Expressive API with dynamic color (TonalSpot palette)
- **Image Loading**: Coil 3 with KMPalette for color extraction
- **Async**: Kotlin Coroutines + Flow throughout
- **Paging**: Paging 3 Compose for scrollable content

## Platform Abstractions

Uses `expect/actual` pattern for:
- Platform detection (Android/Desktop/iOS)
- File system access
- System UI (status bars, orientation)
- Media player views
- Color scheme (wallpaper dynamic color)
- URL opening, clipboard
