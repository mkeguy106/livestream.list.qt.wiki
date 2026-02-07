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
                for client in self.monitor._clients.values():
                    client._session = None
            result = loop.run_until_complete(self.coro_func())
            self.finished.emit(result)
        finally:
            if self.monitor:
                for client in self.monitor._clients.values():
                    client._session = None
            loop.close()
```

### Key Rules

1. **Always pass `parent=self`** when creating AsyncWorker to prevent garbage collection crashes
2. **Use Qt Signals** for all cross-thread communication (they're thread-safe)
3. **Reset `client._session = None`** before/after async operations in threads (aiohttp sessions are tied to event loops)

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

| Signal | From | To | Purpose |
|--------|------|-----|---------|
| `finished` | AsyncWorker | MainWindow | Async operation complete |
| `error` | AsyncWorker | MainWindow | Async operation failed |
| `message_received` | ChatConnection | ChatWidget | New chat message |
| `connection_status` | ChatConnection | ChatWidget | Connection state change |
| `emotes_loaded` | EmoteLoader | ChatWidget | Emotes ready for display |

---

## Session Handling

aiohttp sessions are tied to the event loop they're created on. This causes issues when running async operations in worker threads.

### The Pattern

```python
# Before running in thread
client._session = None

# Run async operation
loop.run_until_complete(coro())

# After completion
client._session = None
```

This ensures each thread creates fresh sessions on its own event loop.

---

## Key Files

| File | Purpose |
|------|---------|
| `gui/app.py` | QApplication, AsyncWorker, entry point |
| `gui/main_window.py` | MainWindow, StreamRow, dialogs |
| `gui/tray.py` | System tray icon |
| `gui/chat/chat_window.py` | Chat window with tabs |
| `gui/chat/chat_widget.py` | Single channel chat |
| `gui/chat/message_delegate.py` | Message rendering |
| `chat/manager.py` | Chat orchestration |
| `chat/connections/*.py` | Platform-specific connections |
| `chat/emotes/cache.py` | Shared emote pixmaps |
| `core/monitor.py` | Channel/stream state |
| `core/settings.py` | Configuration |
| `core/models.py` | Data classes |
| `chat/whisper_store.py` | Whisper conversation persistence |
| `gui/chat/spell_completer.py` | Spellcheck correction popup |
| `gui/chat/mention_completer.py` | @mention autocomplete |
| `chat/spellcheck/checker.py` | Spellcheck engine |
| `gui/chat/message_model.py` | Chat message list model with deferred trim |
| `api/*.py` | Platform API clients |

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
