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

When adding platform-specific code, use these constants rather than checking `sys.platform` directly.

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

---

## Project Structure

```
src/livestream_list/
├── __init__.py
├── __main__.py              # Entry point
├── __version__.py           # Version string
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
│   ├── streamlink.py
│   ├── credential_store.py  # Secure credential storage
│   └── autostart.py         # Launch on startup (XDG autostart)
├── gui/                     # UI components
│   ├── app.py
│   ├── main_window.py
│   ├── tray.py
│   ├── theme.py             # App theme/styling
│   ├── dialogs/
│   │   ├── preferences.py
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
- **Call `monitor.reset_all_sessions()`** when switching event loops

### Error Handling

- Log errors with context
- Don't swallow exceptions silently
- Show user-friendly messages in UI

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
| Chaturbate cookie rotation loses sessionid | `_on_cookie_removed` must NOT remove from `_tracked_cookies` — cookies only cleared on explicit logout |
| Chaturbate keyboard input blocked | Chaturbate's JS intercepts keydown/keypress globally; use capture-phase `stopImmediatePropagation()` on document AND window |
| Chaturbate settings tab blank | React components need full page context; hidden via CSS in isolation |

---

## Versioning

Version is defined in `src/livestream_list/__version__.py`:

```python
__version__ = "0.21.0"
```

Update this before creating a release.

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

1. Update version in `__version__.py`
2. Update `CHANGELOG.md`
3. Test locally
4. Commit changes
5. Create GitHub release with tag
6. CI builds and attaches Flatpak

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
