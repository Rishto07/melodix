# Building Melodix

## Prerequisites

- **Android Studio** Ladybug or later (or IntelliJ IDEA with KMP plugin)
- **JDK 21+** (recommended: Eclipse Temurin 21)
- **Git** with LFS support
- **Gradle 8.12+** (wrapper included)
- **Android SDK** (compileSdk 37 / Android V)
- **VLC native libraries** (for desktop builds)

## Quick Start

### 1. Clone with submodules

```bash
git clone --recurse-submodules <repo-url>
cd Melodix
```

If you already cloned without submodules:
```bash
git submodule update --init --recursive
```

### 2. Set up local.properties

```bash
echo "sdk.dir=/path/to/Android/sdk" > local.properties
```

For Sentry (Full build only, optional):
```bash
echo "SENTRY_DSN=your_dsn" >> local.properties
echo "SENTRY_AUTH_TOKEN=your_token" >> local.properties
```

### 3. Build Android APK

```bash
# Debug build
./gradlew :androidApp:assembleDebug

# Release build (FOSS variant)
./gradlew :androidApp:assembleFossRelease

# Release build (Full variant with Sentry)
./gradlew :androidApp:assembleFullRelease
```

### 4. Run Desktop App

```bash
# Install VLC natives first (one-time)
./gradlew :composeApp:vlcSetup

# Run desktop app
./gradlew :desktopApp:run
```

## Build Variants

| Variant | Type | Features |
|---------|------|----------|
| `fossDebug` | Debug | No tracking, debug symbols |
| `fossRelease` | Release | No tracking, ProGuard optimized |
| `fullDebug` | Debug | Sentry + Google Cast enabled |
| `fullRelease` | Release | Sentry + Cast, ProGuard optimized |

## Desktop Packaging

```bash
# Linux AppImage (requires VLC natives + Conveyor CLI)
./gradlew :desktopApp:buildLinuxAppImage

# macOS (requires macOS host)
./gradlew :desktopApp:buildMacZipAmd64   # Intel
./gradlew :desktopApp:buildMacZipAarch64 # Apple Silicon

# Windows MSIX
./gradlew :desktopApp:buildWindowsMsix
```

## Notes

- The `core/` directory is a git submodule — do not modify it directly
- VLC natives are pre-built and committed under `vlc-natives/` for CI
- Desktop builds require VLC 3.0.x native libraries
- Configuration cache is enabled by default; use `--no-configuration-cache` if you encounter issues
