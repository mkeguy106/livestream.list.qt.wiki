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
│ - Stream list   │ - API Clients   │ - settings.json             │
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
    finished = Signal(object)   # the operation is done (the thread is still running)
    error = Signal(str)
    progress = Signal(str, str)  # message, detail

    def __init__(self, coro_func, monitor=None, parent=None):
        super().__init__(parent)
        self.coro_func = coro_func
        self.monitor = monitor

    def on_thread_finished(self, callback):
        """Call callback(worker) once run() has returned."""

    def run(self):
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            # Forget this thread's aiohttp sessions; new ones belong to this loop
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
2. **Use Qt Signals** for all cross-thread communication (they're thread-safe). Never call `QTimer.singleShot` from a background thread.
3. **Call `monitor.reset_all_sessions()`** before/after async operations in threads (aiohttp sessions are tied to event loops). Only hand the monitor to an AsyncWorker that actually makes HTTP calls.
4. **`AsyncWorker.finished(object)` is not `QThread.finished`.** It shadows it and fires when the *operation* is done, while the thread is still running. To act once the thread has really ended (delete the worker, start the next one), use `worker.on_thread_finished(callback)`.
5. **Never parent a short-lived fetch thread to a widget that can be closed while it runs.** Destroying a running `QThread` aborts the process (`QThread: Destroyed while thread is still running`, exit code 134). Chat widgets run such fetches through `BackgroundCalls` (`gui/chat/link_preview.py`): daemon threads that nothing owns, with results delivered by signal and dropped once the owner is gone. The console and hover-preview readers follow the same rule.
6. **Anything the app owns that is still a `QThread` at quit must be stopped and waited for.** `ChatManager.disconnect_all()` does this for every thread parented to the manager, against one shared deadline.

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
2. `Application` creates an `AsyncWorker` with the refresh coroutine
3. Worker thread calls `StreamMonitor.refresh()`
4. `StreamMonitor` queries every platform's API client concurrently
5. Each platform's results are applied as soon as that platform answers, so a slow platform delays only itself
6. The worker's `finished` signal reports the refresh as done, together with what could not be checked
7. `MainWindow` receives signals on the main thread
8. UI is updated with new data, and the status bar names any platform that could not be updated

**Deadlines.** Each platform has a generous deadline (`platform_deadline()` in `core/monitor.py`: 120s, or 0.5s per channel if that is larger) as a backstop against hangs. In the API clients, after three operations in a row have used up their retries, later ones get a single attempt until something succeeds.

**Failed polls.** An API client that could not ask returns a `Livestream` with `error_message` set, never a bare `live=False`. The monitor keeps a live channel's state through a failed poll and shows it offline only after `FAILED_POLL_OFFLINE_THRESHOLD` (3) failures in a row. A broadcast that is still running when polls recover does not fire the "online" event again.

**Status lookups are not gated on login.** The monitor asks `client.ready_for_status()`, which Twitch always answers `True` (its live check uses unauthenticated GraphQL). Do not gate status lookups on `is_authorized()`.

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
- Shows channels in a virtualized `QListView` (`StreamListModel` + `StreamRowDelegate` in `gui/stream_list/`)
- Handles all user interactions
- Spawns dialogs for settings, adding channels, etc.
- `ask()` and `tell()` are the message-box helpers: plain text, buttons named after their action, Escape as cancel

### Settings (`core/settings.py`)

- Loads/saves settings from JSON
- Provides typed access to configuration
- Handles defaults for missing values
- `Settings.load()` never raises: an unreadable file is set aside as `settings.json.corrupt-<time>` and defaults are used
- `apply_imported_settings()` is the only way an import file reaches the live settings (see Persistence below)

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
| `chat_disconnected` | `Signal(str)` | Connection lost (channel_key) |
| `chat_reconnecting` | `Signal(str, float)` | Next attempt scheduled (channel_key, delay in seconds) |
| `chat_reconnect_failed` | `Signal(str)` | No further attempts will be made (channel_key) |
| `chat_error` | `Signal(str, str)` | Connection or send error (channel_key, error_message) |
| `socials_fetched` | `Signal(str, dict)` | Channel socials loaded (channel_key, links) |
| `whisper_received` | `Signal(str, object)` | Whisper/DM received (platform, ChatMessage) |

---

## Session Handling

aiohttp sessions are tied to the event loop they're created on, and the API clients are shared by every worker thread, each running its own loop.

Each API client therefore keeps **one session per event loop** (`api/base.py`). The `session` property returns the session of the running loop, creating it on first use, so one worker can never be handed another worker's session.

### The Pattern

```python
# Before running in thread — forget this thread's sessions
monitor.reset_all_sessions()

# Run async operation
result = loop.run_until_complete(coro())

# After completion — close this loop's sessions properly, then reset
loop.run_until_complete(monitor.close_all_sessions())
monitor.reset_all_sessions()
```

`StreamMonitor.reset_all_sessions()` and `close_all_sessions()` only touch the sessions of the calling thread / running loop. A worker that is in the middle of a request on another thread keeps its session.

---

## Untrusted Text and URLs

Chat text, display names, stream titles, bios, emote names, social links and page titles are written by strangers. Qt labels and tooltips auto-detect rich text, so `setText(title)` or `setToolTip(name)` with such a value renders its markup: `<img src="file:///dev/zero">` makes Qt read that file until memory runs out, and `<a href>` forges links. Three small modules make every such place do the same safe thing:

| Module | Use |
|--------|-----|
| `core/urls.py` | `is_web_url()` accepts only http(s). `open_url()` refuses anything else and always launches the browser off the GUI thread. Use it instead of `webbrowser.open` and instead of `setOpenExternalLinks(True)`. |
| `gui/safe_text.py` | `escape()`, `plain_tooltip()` (tooltips have no `setTextFormat`; this wraps escaped text in `<qt>` so it shows literally), `safe_link()` (an `<a>` only for http(s) URLs) and `set_plain_text()`. |
| `core/text_offsets.py` | Python offsets are code points, Qt offsets (`cursorPosition`, `setSelection`) are UTF-16 units; they differ once the text contains an emoji. `ChatInput` and the completers keep code-point offsets and convert at the Qt boundary. |

Related rules:

- Link previews (hover tooltips) go through `fetch_title()` in `gui/chat/link_preview.py`, which refuses loopback, private and link-local addresses on every redirect hop.
- History lines from the third-party recent-messages service are filtered (`PRIVMSG` for the joined channel only, `pinned-chat-*` tags dropped) before they are treated like Twitch data.
- Log lines that print a launch command go through `redact_command()` in `core/streamlink.py`, because the Twitch Turbo header is a full web session token.
- Theme files: a theme's slug is reduced to a plain file name inside the themes folder, and only known color fields holding a hex color or a plain color name survive loading, so a theme cannot write elsewhere or inject stylesheet rules.
- KWin scripts are built with `json.dumps`, never by interpolating window titles into JavaScript.

---

## Persistence

- `channels.json`, `trash.json` and `settings.json` are written to a temp file, fsynced and renamed, so a crash leaves the old file or the new one.
- Channel entries load one at a time; one bad entry does not lose the rest.
- A file that cannot be read in full is copied or renamed to `<name>.corrupt-<time>` before anything is saved over it. If no copy can be made, saving is refused for the session.
- `Settings.save()` deletes a keyring entry only if this `Settings` object once held that secret. That is how a logout is told apart from "never loaded", and it keeps stored logins from being wiped after a corrupted `settings.json`.
- Imports go through `apply_imported_settings()` in `core/settings.py`. It copies preference values in place (sub-objects keep their identity, because the launcher, notifier and API clients hold references to them) and never imports secrets, program paths or arguments, folders, or window geometry. `auto_launch` on imported channels is ignored.
- When adding or removing a setting (other than cookies/tokens), update both `gui/dialogs/export.py` and the import path.

---

## Key Files

| File | Purpose |
|------|---------|
| `gui/app.py` | QApplication, AsyncWorker, entry point |
| `gui/main_window.py` | MainWindow, `ask()`/`tell()`, import, trash and shortcut dialogs |
| `gui/safe_text.py` | Showing network text without letting Qt parse it as markup |
| `gui/chat/link_preview.py` | `BackgroundCalls` (widget-scoped background work) and the link-title fetcher with its public-address checks |
| `gui/dialogs/themed.py` | Theme-following colors for dialogs (`set_tone()`, `follow_theme()`, `themed_link()`) |
| `gui/dialogs/preferences/` | Preferences dialog and its tabs; `form_utils.py` has `set_row_enabled()` and `note_label()` |
| `core/urls.py` | `is_web_url()`, `open_url()` — the only way to open a URL |
| `core/text_offsets.py` | Python code-point ↔ Qt UTF-16 offset conversion |
| `core/single_instance.py` | Single-instance guard (`QLocalServer`/`QLocalSocket`) |
| `core/streamlink.py` | StreamlinkLauncher, `preflight()` / `last_error`, `redact_command()` |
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
matches by app id, applies position        closeEvent saves the cached value
```

**Design points:**

- **Matched by Wayland app id, not PID.** KWin reports the app id as
  `resourceClass`; it is pinned with `setDesktopFileName(WAYLAND_APP_ID)`, so
  it is the same for native and Flatpak runs, and matching is narrowed to a
  known caption list. The PID cannot be used: inside the Flatpak sandbox
  `os.getpid()` is not the PID KWin sees.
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

Connection classes emit status signals that the UI uses to show reconnection state. See [[Chat-System#connection-health]].

### Errors the User Can Fix

A failure the user caused or can fix is shown, not only logged: a missing streamlink or player (`StreamlinkLauncher.preflight()` / `last_error`, shown as "Can't Start Playback"), a failed refresh (status bar), a login that was denied or timed out, an import that added nothing. A raw exception is never the whole message: a sentence comes first and the technical reason after it.

---

## See Also

- [[API-Clients]] - Platform API details
- [[Chat-System]] - Chat architecture
- [[Contributing]] - Development setup
