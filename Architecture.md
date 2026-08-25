# Architecture

This page documents the internal architecture of Livestream List for developers.

---

## Overview

Livestream List is a PySide6/Qt6 application built with Python. It uses an async/threaded architecture to keep the UI responsive while performing network operations.

```
┌─────────────────────────────────────────────────────────────────┐
│                         Application                              │
│                           (app.py)                               │
├─────────────────┬─────────────────┬─────────────────────────────┤
│   MainWindow    │  StreamMonitor  │         Settings            │
│  (main_window)  │    (monitor)    │        (settings)           │
├─────────────────┼─────────────────┼─────────────────────────────┤
│   UI Layer      │   Data Layer    │      Config Layer           │
│ - StreamRow     │ - API Clients   │ - settings.json             │
│ - Dialogs       │ - Channel state │ - channels.json             │
│ - ChatWindow    │ - Livestreams   │                             │
└─────────────────┴─────────────────┴─────────────────────────────┘
```

---

## Threading Model (Critical)

**Qt requires all UI updates to happen on the main thread.**

### The Problem

Network operations (API calls, WebSocket connections) are async/blocking and would freeze the UI if run on the main thread.

### The Solution: AsyncWorker

`AsyncWorker` is a `QThread` subclass that:
1. Creates a new event loop in the worker thread
2. Runs async operations (coroutines)
3. Emits Qt Signals when complete
4. Signals are received on the main thread for UI updates

```python
class AsyncWorker(QThread):
    finished = Signal(object)
    error = Signal(str)
    progress = Signal(str, str)  # message, detail

    def __init__(self, coro_func, monitor=None, parent=None):
        super().__init__(parent)
        self.coro_func = coro_func
        self.monitor = monitor

    def run(self):
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            # CRITICAL: Reset aiohttp sessions for this event loop
            if self.monitor:
                self.monitor.reset_all_sessions()
            result = loop.run_until_complete(self.coro_func())
            self.finished.emit(result)
            # Close sessions before closing loop
            if self.monitor:
                loop.run_until_complete(self.monitor.close_all_sessions())
        except Exception as e:
            self.error.emit(str(e))
        finally:
            if self.monitor:
                self.monitor.reset_all_sessions()
            loop.close()
```

### Key Rules

1. **Always pass `parent=self`** when creating AsyncWorker to prevent garbage collection crashes
2. **Use Qt Signals** for all cross-thread communication (they're thread-safe)
3. **Call `monitor.reset_all_sessions()`** before/after async operations in threads (aiohttp sessions are tied to event loops)

---

## Data Flow

```
User Action
    │
    ▼
MainWindow
    │
    ├──────────────────────────────────────┐
    │                                      │
    ▼                                      ▼
AsyncWorker (QThread)              Qt Signal handlers
    │                                      │
    ▼                                      ▼
StreamMonitor                        UI Updates
    │                              (main thread)
    ▼
API Clients
    │
    ▼
Platform APIs
(Twitch/YouTube/Kick)
```

### Refresh Flow Example

1. User clicks Refresh
2. `MainWindow` creates `AsyncWorker` with refresh coroutine
3. Worker thread calls `StreamMonitor.refresh_all()`
4. `StreamMonitor` calls each API client
5. API clients make HTTP requests
6. Results collected and emitted via `finished` signal
7. `MainWindow` receives signal on main thread
8. UI is updated with new data

---

## Key Components

### Application (`app.py`)

- Entry point, creates `QApplication`
- Initializes `StreamMonitor` and `Settings`
- Creates `MainWindow`
- Manages application lifecycle

### StreamMonitor (`core/monitor.py`)

- Central data store for channels and livestreams
- Owns API client instances
- Orchestrates refresh operations
- Maintains channel state (favorites, notifications)

### MainWindow (`gui/main_window.py`)

- Primary UI window
- Contains `StreamRow` widgets for each channel
- Handles all user interactions
- Spawns dialogs for settings, adding channels, etc.

### Settings (`core/settings.py`)

- Loads/saves settings from JSON
- Provides typed access to configuration
- Handles defaults for missing values

### ChatManager (`chat/manager.py`)

- Orchestrates chat connections
- Manages emote loading
- Routes messages to UI via signals
- Handles connection lifecycle

---

## Signal-Based Communication

Qt Signals are used extensively:

### AsyncWorker Signals

| Signal | Signature | Purpose |
|--------|-----------|---------|
| `finished` | `Signal(object)` | Async operation complete, carries result |
| `error` | `Signal(str)` | Async operation failed, carries error message |
| `progress` | `Signal(str, str)` | Progress update (message, detail) |

### BaseChatConnection Signals

| Signal | Signature | Purpose |
|--------|-----------|---------|
| `messages_received` | `Signal(list)` | Batch of ChatMessage objects received |
| `moderation_event` | `Signal(object)` | Timeout/ban/message deletion event |
| `connected` | `Signal()` | Connection established |
| `disconnected` | `Signal()` | Connection lost |
| `error` | `Signal(str)` | Connection error message |

### ChatManager Signals

| Signal | Signature | Purpose |
|--------|-----------|---------|
| `chat_opened` | `Signal(str, object)` | New chat tab should open (channel_key, Livestream) |
| `chat_closed` | `Signal(str)` | Chat should close (channel_key) |
| `messages_received` | `Signal(str, list)` | Messages for a channel (channel_key, messages) |
| `moderation_received` | `Signal(str, object)` | Moderation event (channel_key, ModerationEvent) |
| `emote_cache_updated` | `Signal()` | Emote pixmaps updated, widgets should repaint |
| `emote_map_updated` | `Signal(str)` | Emote name map updated (channel_key or "" for all) |
| `auth_state_changed` | `Signal(bool)` | Authentication state changed |
| `chat_connected` | `Signal(str)` | Connection established (channel_key) |
| `chat_error` | `Signal(str, str)` | Connection error (channel_key, error_message) |
| `socials_fetched` | `Signal(str, dict)` | Channel socials loaded (channel_key, links) |
| `whisper_received` | `Signal(str, object)` | Whisper/DM received (platform, ChatMessage) |

---

## Session Handling

aiohttp sessions are tied to the event loop they're created on. This causes issues when running async operations in worker threads.

### The Pattern

```python
# Before running in thread — reset so new sessions are created on this loop
monitor.reset_all_sessions()

# Run async operation
result = loop.run_until_complete(coro())

# After completion — close sessions properly, then reset
loop.run_until_complete(monitor.close_all_sessions())
monitor.reset_all_sessions()
```

`StreamMonitor.reset_all_sessions()` sets `_session = None` on all API clients. `close_all_sessions()` gracefully closes any open aiohttp sessions. This ensures each thread creates fresh sessions on its own event loop.

---

## Key Files

| File | Purpose |
|------|---------|
| `gui/app.py` | QApplication, AsyncWorker, entry point |
| `gui/main_window.py` | MainWindow, StreamRow, dialogs |
| `gui/tray.py` | System tray icon |
| `gui/kwin_placement.py` | Window position persistence via KWin scripting (KDE Wayland) |
| `gui/chat/chat_window.py` | Chat window with tabs |
| `gui/chat/chat_widget.py` | Single channel chat |
| `gui/chat/message_delegate.py` | Message rendering |
| `chat/manager.py` | Chat orchestration |
| `chat/connections/*.py` | Platform-specific connections |
| `gui/chat/emote_picker.py` | Emote picker popup with animated emotes |
| `gui/dialogs/theme_editor.py` | Theme customization editor |
| `core/theme_data.py` | Theme serialization and import/export |
| `chat/emotes/cache.py` | Two-tier emote cache (memory LRU + disk) |
| `chat/emotes/image.py` | ImageSet/ImageRef emote image management |
| `core/monitor.py` | Channel/stream state |
| `core/settings.py` | Configuration |
| `core/models.py` | Data classes |
| `chat/whisper_store.py` | Whisper conversation persistence |
| `gui/chat/spell_completer.py` | Spellcheck correction popup |
| `gui/chat/mention_completer.py` | @mention autocomplete |
| `chat/spellcheck/checker.py` | Spellcheck engine + autocorrect confidence logic |
| `gui/chat/message_model.py` | Chat message list model with deferred trim |
| `api/*.py` | Platform API clients (Twitch, YouTube, Kick, Chaturbate) |

---

## Window Placement (KDE Wayland)

Wayland does not let a client read or set its own absolute position:
`QWidget.pos()` returns `(0, 0)` and `move()` is ignored by the compositor.
Qt alone therefore cannot restore a window to where it was closed. On KDE the
app drives KWin's scripting interface over D-Bus instead
(`gui/kwin_placement.py`).

```
Startup                                    Runtime
-------                                    -------
register_window(role, title, saved)        user drags the window
  |                                          |
  v                                          v
validate against QGuiApplication.screens() KWin script fires
  |                                        interactiveMoveResizeFinished
  v                                          |
generate kwin-placement.js                   v
  |                                        callDBus -> app's D-Bus object
  v                                          |
loadScript + start via org.kde.KWin          v
  |                                        PlacementRegistry caches position
  v                                          |
script hooks workspace.windowAdded,          v
matches by PID, applies position           closeEvent saves the cached value
```

**Design points:**

- **Matched by PID, not window class.** `resourceClass` differs between native
  and Flatpak builds; the PID is exact and cannot collide with another app.
- **Position from KWin, size from Qt.** `frameGeometry` includes the titlebar
  while `resize()` takes the client area, so mixing the two grows the window a
  little on every launch. `KWinPlacement.position()` returns position only.
- **Off-screen geometry is dropped, not corrected.** If the titlebar would not
  land on any connected screen, no placement is emitted at all and KWin applies
  its normal policy. The window is never recentered against the user's wishes.
- **Degrades to a no-op.** Every method checks whether KWin is on the session
  bus first, so non-KDE desktops, X11 and Windows keep their prior behavior.
- **Geometry helpers are Qt-free**, so they unit-test without a QApplication
  (`tests/test_kwin_placement.py`).

Flatpak builds need `--talk-name=org.kde.KWin` and
`--own-name=app.livestreamlist.Placement.*` in the manifest.

---

## Error Handling

### API Errors

API clients use retry logic with exponential backoff for transient failures.

### Thread Errors

`AsyncWorker.error` signal carries error messages to the main thread for display.

### Chat Connection Errors

Connection classes emit status signals that the UI uses to show reconnection state.

---

## See Also

- [[API-Clients]] - Platform API details
- [[Chat-System]] - Chat architecture
- [[Contributing]] - Development setup
