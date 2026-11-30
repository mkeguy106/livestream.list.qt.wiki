# Contributing

Guide for developers who want to contribute to Livestream List.

---

## Development Setup

### Prerequisites

- Python 3.10+
- Git

### Clone Repository

```bash
git clone https://github.com/mkeguy106/livestream.list.qt.git
cd livestream.list.qt
```

### Create Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install with Dev Dependencies

```bash
pip install -e ".[dev]"
```

This installs:
- The app in editable mode
- ruff (linting)
- mypy (type checking)
- pytest (testing)

---

## Windows Development

### Setup

Install Python 3.10+ from [python.org](https://www.python.org/), then:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
```

### Platform Detection

`core/platform.py` provides platform constants:

- `IS_WINDOWS` - True on Windows
- `IS_LINUX` - True on Linux
- `IS_FLATPAK` - True when running inside Flatpak

When adding platform-specific code, use these constants rather than checking `sys.platform` directly. The exception is a guard around Windows-only modules such as `winreg` or `winsound`: write `sys.platform == "win32"` there, because mypy narrows on `sys.platform` but does not understand custom constants.

### Building Windows Installer

The PyInstaller spec is at `livestream-list-qt.spec` and the Inno Setup script is at `installer/livestream-list-qt.iss`.

To test a Windows build locally:

```powershell
pip install pyinstaller
pyinstaller livestream-list-qt.spec --noconfirm
```

This creates the frozen app in `dist/`. To build the installer, open `installer/livestream-list-qt.iss` in [Inno Setup](https://jrsoftware.org/isinfo.php) and compile.

---

## Running the App

### Standard Launch

```bash
livestream-list-qt
```

### Development Relaunch

Kill existing instance and start fresh:

```bash
pkill -9 -f livestream-list-qt 2>/dev/null; sleep 0.5
.venv/bin/livestream-list-qt 2>&1 &
```

---

## Code Quality

### Linting with Ruff

```bash
# Check for issues
ruff check src/

# Auto-fix issues
ruff check src/ --fix

# Format code
ruff format src/
```

### Ruff Configuration

- Line length: 100
- Target: Python 3.10
- Selected rules: `E`, `F`, `I`, `N`, `W`, `UP`

### Type Checking with Mypy

```bash
mypy src/
```

Strict mode is enabled and CI blocks on errors. Run mypy from the venv (`pip install -e ".[dev]"`), or it reports false `import-not-found` errors for PySide6, aiohttp and keyring.

---

## Testing

### Run All Tests

```bash
pytest tests/
```

### Run Single Test

```bash
pytest tests/test_file.py::test_name -v
```

### Configuration

pytest uses `asyncio_mode = "auto"` - no `@pytest.mark.asyncio` decorator needed.

### Widget Tests

- Widget tests run offscreen (`QT_QPA_PLATFORM=offscreen`).
- `tests/conftest.py` collects garbage between tests. A widget a test showed and dropped is otherwise freed whenever the cyclic collector next runs, and if that happens while Qt is painting during a later test, the process segfaults in `QPainter`.
- **Tests that can reach a browser, a player or a notification must stub the launcher.** A test that reaches a link click or an "open in browser" path must stub `webbrowser.open` and `core.urls._open`, or it opens real browser tabs on the machine running the tests.
- `tests/test_ux_main_window.py` and `tests/test_ux_chat_window.py` pin the keyboard shortcuts. Do not reassign an existing shortcut.
- `tests/test_theme_contrast.py` checks that every built-in theme's accent has a readable text color.
- `tests/test_pyside_refcounts.py` guards the PySide6 pin (see Known Pitfalls); it only runs on Python older than 3.12.

---

## Project Structure

```
src/livestream_list/
├── __init__.py              # __version__ (read from package metadata)
├── main.py                  # Entry point
├── api/                     # Platform API clients
│   ├── base.py
│   ├── twitch.py
│   ├── youtube.py
│   ├── kick.py
│   ├── chaturbate.py        # Chaturbate bulk + individual API
│   └── oauth_server.py      # Local HTTP server for OAuth callbacks
├── chat/                    # Chat system
│   ├── manager.py
│   ├── models.py
│   ├── workers.py           # ChatConnectionWorker (reconnect loop), fetch workers
│   ├── chat_log_store.py    # Per-channel chat logging
│   ├── whisper_store.py     # Whisper conversation persistence
│   ├── auth/
│   ├── connections/
│   ├── emotes/
│   └── spellcheck/
│       ├── checker.py       # Spell engine (hunspell/pyspellchecker)
│       └── dictionary.py    # Custom dictionary management
├── core/                    # Core logic
│   ├── models.py
│   ├── monitor.py
│   ├── settings.py
│   ├── chat.py
│   ├── streamlink.py        # Launcher, preflight(), redact_command()
│   ├── credential_store.py  # Secure credential storage
│   ├── single_instance.py   # Single-instance guard
│   ├── theme_data.py        # Theme definitions and theme file I/O
│   ├── urls.py              # is_web_url(), open_url(): the only way to open a URL
│   ├── text_offsets.py      # Python code-point <-> Qt UTF-16 offsets
│   └── autostart.py         # Launch on startup (XDG autostart)
├── gui/                     # UI components
│   ├── app.py
│   ├── main_window.py
│   ├── tray.py
│   ├── theme.py             # App theme/styling
│   ├── safe_text.py         # Showing network text without Qt parsing it as markup
│   ├── kwin_placement.py    # Window position on KDE Wayland
│   ├── streamlink_console.py  # "Player output" window
│   ├── dialogs/
│   │   ├── preferences/     # dialog.py + one module per tab, form_utils.py
│   │   ├── themed.py        # Theme-following colors for dialogs
│   │   ├── theme_editor.py
│   │   ├── add_channel.py
│   │   ├── about.py
│   │   ├── export.py
│   │   ├── import_follows.py
│   │   ├── youtube_import.py
│   │   └── chaturbate_import.py  # Import Chaturbate follows
│   ├── stream_list/
│   │   ├── stream_delegate.py
│   │   └── stream_model.py
│   └── chat/
│       ├── chat_window.py
│       ├── chat_widget.py
│       ├── youtube_web_chat.py   # YouTube embedded QWebEngineView chat
│       ├── chaturbate_web_chat.py  # Chaturbate embedded QWebEngineView chat
│       ├── message_delegate.py
│       ├── message_model.py
│       ├── emote_completer.py
│       ├── emote_picker.py
│       ├── mention_completer.py
│       ├── spell_completer.py
│       ├── search_mixin.py
│       ├── link_preview.py       # BackgroundCalls + safe link-title fetcher
│       ├── user_card.py
│       └── user_popup.py
└── notifications/
    └── notifier.py
```

---

## Code Style Guidelines

### Crash Diagnostics

`faulthandler` is enabled in `main.py` at startup — on segfaults, Python prints a traceback to stderr instead of silently crashing. Always-on, zero-cost unless a crash occurs.

### Threading

- **Always pass `parent=self`** to AsyncWorker
- **Use Qt Signals** for cross-thread communication
- **Call `monitor.reset_all_sessions()`** when switching event loops (it only touches the calling thread's sessions)
- **Use `worker.on_thread_finished(callback)`** to act once a worker's thread has really ended; `AsyncWorker.finished` fires while the thread is still running
- **Never parent a short-lived fetch thread to a widget that can be closed while it runs.** Use `BackgroundCalls` (`gui/chat/link_preview.py`)

See [[Architecture#threading-model-critical]] for the full rules.

### Text and URLs from the Network

Chat text, names, titles, bios, emote names and links are written by strangers, and Qt labels and tooltips render markup they are given.

- Never pass network text to a bare `setText()` or `setToolTip()`. Use `escape()`, `plain_tooltip()`, `safe_link()` and `set_plain_text()` from `gui/safe_text.py`
- Open URLs only with `open_url()` from `core/urls.py` (http(s) only, off the GUI thread), never `webbrowser.open` or `setOpenExternalLinks(True)`
- Convert between Python and Qt text offsets with `core/text_offsets.py`
- Log a launch command only through `redact_command()` (`core/streamlink.py`)

See [[Architecture#untrusted-text-and-urls]].

### Interface Text and Dialogs

The app is meant to be learnable without the wiki. When adding or changing anything the user reads:

- **One vocabulary.** "Log in" / "Log out" (status "Logged in as <name>" / "Not logged in"), "Preferences..." for the settings dialog, "Auto-play", "Selection Mode", "channel" for a list entry and "stream" only for a live broadcast, "Move to Trash" for the restorable removal and "Delete Permanently" for the other. Menu items that open a dialog end in "...".
- **Platform names** come from `platform.label` on `StreamPlatform` ("YouTube"), never `value.title()` or the raw value.
- **Message boxes** say what happened and then what the user can do, as plain text, with buttons that name their action. Use `ask()` and `tell()` in `gui/main_window.py`. A raw exception is never the whole message.
- **A failure the user caused or can fix is shown, not only logged.**
- **A control that cannot have an effect is disabled, with a line saying why.** `set_row_enabled()` and `note_label()` in `gui/dialogs/preferences/form_utils.py` are the helpers.
- **Colors in dialogs come from the theme**: `set_tone()`, `follow_theme()` and `themed_link()` in `gui/dialogs/themed.py`, never `color: green` or `gray`. Text on `theme.accent` uses `contrasting_text_color()` from `gui/theme.py`.
- **Icon-only buttons need a tooltip that explains the effect and an accessible name**, and the tooltip follows the state.
- **New settings** must be added to `gui/dialogs/export.py` and to the import path (`apply_imported_settings()` in `core/settings.py`), unless they are secrets, program paths, folders or window geometry, which are never imported.

### Error Handling

- Log errors with context
- Don't swallow exceptions silently
- Show user-friendly messages in UI
- An API client that could not ask a platform returns a `Livestream` with `error_message` set, not a bare `live=False`

### Commits

- Keep commits focused on single changes
- Write clear commit messages

---

## Known Pitfalls

Common issues encountered during development:

| Issue | Solution |
|-------|----------|
| QThread destroyed while running | Pass `parent=self` to AsyncWorker |
| aiohttp session attached to different loop | Call `monitor.reset_all_sessions()` before new event loop |
| Notification Watch button does nothing | Use Qt Signal to marshal to main thread |
| Port 65432 already in use (OAuth) | Use `ReuseAddrHTTPServer` with `allow_reuse_address = True` |
| offset-naive/offset-aware datetime mismatch | Use `datetime.now(timezone.utc)` |
| Kick wrong duration | Use `start_time` field, add UTC timezone |
| OAuth login UI not updating | Use Qt Signal instead of QTimer.singleShot from background thread |
| Kick chat send 401 | Token expired; auto-refresh handles it |
| auth_state_changed affects wrong platform | Check widget's platform before applying |
| Kick shows duplicate messages | Don't use local echo for Kick |
| `livestream.platform` AttributeError | Use `livestream.channel.platform` |
| Badge images showing wrong channel's sub badges | Per-channel `_badge_url_map` with channel-scoped cache keys |
| Chat scrolls even when user scrolled up | Defer buffer trimming with `_trim_paused` flag, flush on scroll-to-bottom |
| Chaturbate cookie rotation loses sessionid | `CookieTracker` (`gui/chat/youtube_web_chat.py`) only honours a removal after a 5 second grace period, so rotation never drops the session |
| Chaturbate keyboard input blocked | Chaturbate's JS intercepts keydown/keypress globally; use capture-phase `stopImmediatePropagation()` on document AND window |
| `webbrowser.open()` blocks the main thread | Always go through `open_url()` in `core/urls.py`; tests must stub `webbrowser.open` and `core.urls._open` |
| App crashes or eats memory when a chat message, bio or emote name arrives | Network text reached a `QLabel` or tooltip as rich text; use `gui/safe_text.py` |
| `QThread: Destroyed while thread is still running`, exit 134 | A fetch thread was parented to a widget destroyed mid-run; use `BackgroundCalls`, and stop + wait for manager-owned threads in `disconnect_all()` |
| Every channel flips offline and back, re-notifying | A failed poll was applied as "went offline"; clients must return an error, and the monitor needs `FAILED_POLL_OFFLINE_THRESHOLD` (3) failures in a row |
| All Twitch channels offline while the Twitch login is expired | Gate status lookups on `ready_for_status()`, never `is_authorized()` |
| Channel list or settings lost after a crash | Files are written to a temp file, fsynced and renamed; unreadable files are kept as `<name>.corrupt-<time>` |
| Stored logins vanish after `settings.json` got corrupted | `Settings.save()` deletes a keyring entry only if this object once held that secret |
| A shared export file changes which program plays streams | Imports go through `apply_imported_settings()`; never import program paths, arguments, folders or secrets |
| Theme file overwrites other files or injects stylesheet rules | Slugs are reduced to a file name inside the themes folder; only known color fields with a valid color load |
| Console window opens for every stream, or the "authentication failed" check stops working | Whether a console attaches follows the `show_console` setting, never the presence of a pipe |
| Autocorrect or a completer edits the wrong characters after an emoji | Convert offsets with `core/text_offsets.py` at the Qt boundary |
| Notifications silently never appear | `Notifier` delivers through one backend; `auto` uses notify-send and falls back to desktop-notifier. Title and body go after `--`, and the body is HTML-escaped |
| Stale single-instance socket | Socket is `livestream-list-qt` inside `XDG_RUNTIME_DIR` (the shared `app/<id>` folder in Flatpak); `removeServer()` only follows a failed connect |
| Enter stops working in a dialog after its default button was disabled once | Set the default button after the layout is built and again whenever the button is re-enabled |
| A button is disabled until a field is left, and clicking it does nothing | Enable it on `textEdited` and work out the real state when the field is left |
| `Fatal Python error: none_dealloc` | PySide6 6.12.0 on Python < 3.12; `pyproject.toml` pins `PySide6<6.12` |

---

## Versioning

The version is derived from git tags by `hatch-vcs`; there is no version file to edit. At runtime `__version__` is read from the installed package metadata (`src/livestream_list/__init__.py`).

```bash
git tag v1.12.0
git push --tags
```

---

## Testing Changes Locally

**Always test before releasing:**

```bash
pkill -9 -f livestream-list-qt 2>/dev/null; sleep 0.5
.venv/bin/livestream-list-qt 2>&1 &
```

Test the specific functionality that was changed.

---

## Pull Request Guidelines

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run linting: `ruff check src/ && ruff format src/`
5. Run type check: `mypy src/`
6. Run tests: `pytest tests/`
7. Test manually
8. Submit PR with clear description

### PR Description Template

```markdown
## Summary
Brief description of what this PR does.

## Changes
- List of specific changes

## Testing
How was this tested?

## Screenshots
(If UI changes)
```

---

## Documentation

### Wiki

Wiki documentation lives in a separate repo:
```bash
git clone https://github.com/mkeguy106/livestream.list.qt.wiki.git
```

### CLAUDE.md

Project-specific guidance for AI assistants. Keep updated with architectural decisions and common pitfalls.

### Changelog

Update `CHANGELOG.md` for user-facing changes.

---

## Release Process

1. Update `CHANGELOG.md`
2. Test locally
3. Merge the pull request to `main` (direct commits to `main` are not allowed)
4. Tag the release (`git tag vX.Y.Z && git push --tags`)
5. CI builds and attaches the Flatpak and the Windows installer, then publishes the release

The release workflow runs on GitHub-hosted runners. Its screenshots job checks out without credentials and with a read-only job token; the token that can push to `main` is given to the final push step alone.

---

## Getting Help

- Check [[Architecture]] for system overview
- Check [[API-Clients]] for platform specifics
- Check [[Chat-System]] for chat implementation
- Open an issue for questions

---

## See Also

- [[Architecture]] - System design
- [[API-Clients]] - API documentation
- [[Chat-System]] - Chat architecture
