# Changelog

All notable changes to **GnomeGCal** will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [3.0.1] - 2026-12-22

### Fixed
- **Desktop Notifications (`notifications_enabled = true`)**: Pre-seed WebKitGTK notification permissions (`initialize_notification_permissions` and `query-permission-state`) for `https://calendar.google.com` and `https://tasks.google.com`, assign unique notification IDs (`tag`/`id`), and focus the GnomeGCal window when clicking a GNOME notification banner (`app.show-window`).
- **Phantom GNOME MPRIS Media Player Widget**: Disabled HTML5 media playback, `MediaSession`/`MediaPlayback`/`WebCodecsAudio` WebKit features, autoplay (`AutoplayPolicy::Deny`), muted the `WebView`, and added a safe DOM media guard so Google Calendar notification chimes no longer spawn a stuck `org.mpris.MediaPlayer2` player card in the GNOME notification shade.

### Changed
- **Documentation & Config Template**: Added a dedicated *Desktop Notifications* section in `README.md` covering Google Calendar setup, Deep Sleep interaction, and Wayland vs X11 minimize behavior, and clarified `notifications_enabled` and `cache_limit_mb` comments in `DEFAULT_CONFIG_TEMPLATE`.

## [3.0.0] - 2026-11-26

### Changed
- **Zero-Bloat Native D-Bus Tray**: Removed the 5,000+ line vendored `ksni` crate, `tokio`, and `zbus`; implemented `StatusNotifierItem` (with Wayland `ProvideXdgActivationToken` and automatic `StatusNotifierWatcher` reconnect) and `com.canonical.dbusmenu` directly on `gio::DBusConnection` in the single GLib main loop.
- **Real Deep Sleep & Lazy WebKit Startup**: Added `--hidden` silent autostart (`autostart = true` by default in `[general]`, syncing `~/.config/autostart/io.github.OleksiyM.GnomeGCal.desktop`) which skips WebKit initialization completely until first open. Deep Sleep now destroys the `WebView` widget completely when idle and restores your last active Calendar/Tasks URL on wake.
- **Untouched Google UI & Live Theme Switching**: Removed brittle Google header-hiding CSS rules so native search and Workspace switchers stay intact across Google updates; kept clean WebKit scrollbars, `color-scheme`, and live `matchMedia` listener dispatching so GNOME Dark/Light switches happen instantly without `reload()`.
- **Custom About Popup Card**: Replaced the basic About window with a compact, GnomeMeteo-inspired `adw::Dialog` card featuring the bundled app icon, version pill, non-blocking cached GitHub update check, and one-click update command copy.
- **Clearer Documentation & Strict CI**: Updated `README.md` for v3.0 architecture and enabled strict `cargo test --locked` enforcement in `.github/workflows/release.yml`.

### Added
- **CLI Controls**: Added `--hidden`, `--toggle` (for GNOME global shortcut binding), `-v`/`--version`, and `-h`/`--help`.
- **Automatic State & Cache Hygiene**: Silently persists window size, zoom level, and last open view in `~/.local/share/gnome-gcal/state.toml`; clears legacy third-party website data and caps `~/.cache/gnome-gcal/cache` (`cache_limit_mb = 150`) on cold start while preserving Google session cookies.
- **Optional Web Notifications**: Added `notifications_enabled = false` under `[general]` to optionally bridge Google Calendar notifications into native `gio::Notification`.
- **Offline & Crash Recovery**: Added a clean `adw::StatusPage` waiting screen via `gio::NetworkMonitor` that auto-reloads when Wi-Fi reconnects after laptop sleep, plus automatic recovery on unexpected `WebProcess` termination.
- **Unit Test Suite**: Added tests covering `config`, `state`, `url_policy`, `update`, and native D-Bus tray icon/GVariant serialization.

## [2.0.2] - 2026-11-11

### Changed
- **Default Window Width**: Restored original compact default window width (`width = 900`, `height = 820`) in `config.rs`, configuration template, and documentation after the removal of the 𝕏 feed tab.

## [2.0.1] - 2026-11-01

### Added
- **About Dialog**: Restored author's X profile link (`https://x.com/OleksiyML`) in the footer of the About dialog alongside GitHub and Releases.

## [2.0.0] - 2026-11-01

### Changed
- **Purity & Focus**: Refactored **GnomeGCal** back to its clean, solid foundation as a dedicated **Google Workspace Hub** (Google Calendar Agenda, Google Tasks, and Google Keep side panel).
- **Removed 𝕏 (Twitter) Integration**: Completely purged the secondary 𝕏 feed tab, complex tab-switching mechanisms, and media-decoding overhead, permanently eliminating WebKit GStreamer memory bloat and CPU overheating spikes on infinite media feeds.
- **Single Streamlined Window**: Header bar is now clean and distraction-free with a native Refresh button and direct About dialog.
- **Purged 𝕏 Storage & Cookies**: Retained only Google session cookies and local data; purged all residual third-party tracker cookies.

## [1.1.3] - 2026-11-01

### Fixed
- **𝕏 Feed CPU & Memory Leak on Video Autoplay**:
  - Enforced `media_playback_requires_user_gesture(true)` in WebKit Settings to prevent 𝕏 feed videos and GIFs from auto-playing simultaneously during scroll (eliminating 1.5+ GB memory bloat and loud laptop fan spikes).
  - Disabled background `webaudio` engine allocation on post streams.
  - Enforced `HardwareAccelerationPolicy::Always` to eliminate software video decoding fallback.
  - Injected CSS `content-visibility: auto` on feed articles and cell containers to aggressively recycle rendering and decoding buffers for off-screen items.

## [1.1.2] - 2026-11-01

### Added
- **Configurable & Modern User-Agent**: Added `user_agent` option under `[window]` in `config.toml`, defaulting to modern Linux Chrome 156 (`Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/156.0.0.0 Safari/537.36`). Allows seamless customization without recompiling and prevents outdated browser warnings from Google and 𝕏.

## [1.1.1] - 2026-11-01

### Fixed
- **System Tray Reconnection**: Implemented automatic retry loop in `ksni` StatusNotifierItem registration when GNOME Shell or `appindicatorsupport` reloads (e.g. during screen lock, system sleep, or extension restarts). Added `watcher_online` / `watcher_offline` lifecycle hooks in `GCalTray` to ensure the tray icon is never dropped or silently terminated.

### Changed
- **Automated Release Notes**: Integrated commit-based "What’s New" release notes generator and compare diff links into `.github/workflows/release.yml`.

## [1.1.0] - 2026-10-25

### Added
- **𝕏 (Twitter) Feed Tab (`https://x.com/home`)**: Integrated a second workspace tab with shared persistent SQLite cookie session (`cookies.sqlite`) and hardware memory pressure ceiling (`MemoryPressureSettings`).
- **Lazy Loading & Dual Zero-RAM Deep Sleep**: The `𝕏` WebView is only initialized when first opened (0 MB overhead if unused). When minimized to the tray, Deep Sleep terminates both Calendar and `𝕏` WebKit processes down to 0 MB RAM and restores only the active tab on wake.
- **HeaderBar Tab Switcher & Shortcuts**: Added a linked `[ 📅 Calendar | 𝕏 ]` switcher in the header bar with `Alt+1` / `Alt+2` tab shortcuts and `Ctrl++` / `Ctrl+-` / `Ctrl+0` zoom controls.
- **Dynamic Tray Icon & Expanded Tray Menu**: System tray icon dynamically switches between the Cairo-rendered date badge (Calendar) and a crisp vector `𝕏` glyph (`𝕏` tab), with direct `Open Calendar`, `Open 𝕏`, and `Minimize to tray` actions.
- **𝕏 Theme Sync & Auto-Following**: Automatically syncs GNOME Dark/Light mode with `x.com` (`night_mode` cookie + `prefers-color-scheme`) and optionally switches the home timeline to the **Following** tab (`x_auto_following = true`).
- **Configurable Tab Toggles**: Added `enable_calendar` and `enable_x` flags in `config.toml` to disable either tab (disables its header button and tray menu item, falling back to Calendar if both are set to `false`).

### Fixed
- **Wayland Focus & Window Activation from Tray**: Implemented `ProvideXdgActivationToken` in the vendored `ksni` StatusNotifierItem interface and wired it to GTK4's `set_startup_id`, eliminating GNOME Shell's `"GnomeGCal is ready"` notification and ensuring the window always focuses cleanly.
- **HeaderBar Minimize Button**: Clicking the window's minimize button (`[ _ ]`) now cleanly hides the window to the system tray instead of leaving it stuck minimized in the dock.

## [1.0.0] - 2026-10-20

### Added
- Initial stable release of **GnomeGCal**.
- Full Google Calendar, Google Tasks, and Google Keep workspace client inside a native GNOME Libadwaita window.
- System tray integration (AppIndicator / StatusNotifierItem) with dynamic Cairo-rendered calendar icon showing current day of month.
- Automatic midnight tray icon update.
- Two memory management modes:
  - **Mode A (Fast & Ready)**: WebKit hardware memory pressure ceiling (`MemoryPressureSettings`) capped to 256 MB.
  - **Mode B (Deep Sleep)**: Automatically terminates idle WebKit processes when hidden in system tray longer than `sleep_timeout_minutes` (drops RAM to 0 MB for WebProcess).
- Clean selective CSS injection: hides Google branding, apps launcher, and search bar in Agenda view while keeping burger menu, date navigation, and right companion side panel.
- Safe external link navigation: calendar and auth URLs load inside the widget; external links (GDrive, Gemini, etc.) open in the user's default browser.
- Native Adwaita dark mode theme consistency.
- Automatic session and cookie persistence via SQLite (`cookies.sqlite`).
- Native Libadwaita About dialog with update checking via GitHub Releases API.
- Zero-sudo `install.sh` and `uninstall.sh` with provenance verification.
