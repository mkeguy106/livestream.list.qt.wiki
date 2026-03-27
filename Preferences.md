# Preferences

Open Preferences with **Ctrl+,** or from the menu.

---

## General Tab

### UI Style

Choose layout density:

| Style | Description |
|-------|-------------|
| **Default** | Standard spacing, full details |
| **Compact 1** | Reduced padding |
| **Compact 2** | Further reduced |
| **Compact 3** | Maximum density |

### Platform Colors

Color channel names by platform:
- **Twitch** - Purple
- **Kick** - Green
- **YouTube** - Red
- **Chaturbate** - Orange

### Hide Offline Channels

When enabled, only live channels appear in the list.

### Notifications

| Setting | Description |
|---------|-------------|
| **Enable notifications** | Desktop notifications when streams go live |
| **Play sound** | Play a sound with notifications (default: off) |
| **Custom sound** | Path to a custom sound file (WAV/OGG/MP3/FLAC). Empty = system default |
| **Urgency** | Notification priority: Low, Normal (default), Critical |
| **Timeout** | Auto-dismiss after N seconds (0 = system default) |
| **Platform filter** | Enable notifications per platform (Twitch, YouTube, Kick, Chaturbate) |
| **Quiet hours** | Enable + start/end times (e.g., 22:00 to 08:00) to silence notifications |
| **Raid notifications** | Desktop notification when a channel you're chatting in gets raided |
| **Test Notification** | Send a test notification to verify settings |

**Note:** The `notify-send` notification backend is Linux-only and will not appear as an option on Windows. On Windows, notifications use the native Windows toast notification system.

### Show System Tray Icon

Display icon in system tray. Required for "Run in background" feature.

### Run in Background

When enabled, closing the window minimizes to tray instead of quitting.

### Launch on Startup

Start the app automatically when you log in.

### Always on Top (Main Window)

Keep the main window above all other windows. Toggle via **View menu > Always on Top**.

Uses KWin scripting on KDE Plasma (avoids window recreation on Wayland), falls back to Qt `WindowStaysOnTopHint` on other desktops. Persists across sessions and is included in config export/import.

---

## Appearance Tab

### Theme Selection

Choose from 6 built-in themes or create custom themes:

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme |
| **Light** | Light theme |
| **High Contrast** | High contrast for accessibility |
| **Nord** | Nord color palette |
| **Monokai** | Monokai color scheme |
| **Solarized** | Solarized dark |

### Theme Editor

Click **Customize** to open the theme editor:

- Colors grouped by category (Backgrounds, Chat, UI, etc.)
- Click any color swatch to open the color picker
- Reset individual colors to the base theme value
- **Save** / **Save As** to create custom themes
- **Import** / **Export** for sharing themes as JSON files
- **Delete** to remove custom themes

Changes preview live as you edit.

---

## Accounts Tab

### Twitch

- **Login** - Authorize with Twitch OAuth
- **Import Follows** - Add all followed channels (requires login)
- **Logout** - Remove Twitch authorization

Your Twitch login is used for:
- Importing followed channels
- Sending messages in Twitch chat (built-in chat)

### Kick

- **Login** - Authorize with Kick OAuth 2.1 + PKCE
- **Logout** - Remove Kick authorization

Your Kick login is used for:
- Sending messages in Kick chat (built-in chat)

### Chaturbate

Chaturbate uses an embedded browser for authentication — sign in to your Chaturbate account directly inside the app.

- **Sign in** - Opens a Chaturbate sign-in window inside the app. Your session is stored in a persistent browser profile and survives app restarts.
- **Import Follows** - Import followed channels (requires sign-in)
- **Logout** - Clear all Chaturbate cookies from the persistent profile

Chaturbate chat is displayed using an embedded web view (QWebEngineView) that shares the same persistent profile, so once you sign in, chat works automatically.

### YouTube

YouTube uses an embedded browser for authentication — sign in to your Google account directly inside the app.

- **Sign in** - Opens a Google sign-in window inside the app. Your session is stored in a persistent browser profile and survives app restarts.
- **Import Subscriptions** - Import YouTube subscriptions as channels (requires sign-in)
- **Logout** - Clear all YouTube cookies from the persistent profile

YouTube chat is displayed using an embedded web view (QWebEngineView) that shares the same persistent profile, so once you sign in, chat works automatically in all YouTube channels.

---

## Chat Tab

### Chat Type

- **Built-in chat** - Native chat client (recommended)
- **Browser chat** - Open in web browser

### Built-in Chat Settings

| Setting | Description |
|---------|-------------|
| **Font size** | Chat text size (8-72pt), also adjustable with Ctrl+Wheel |
| **Line spacing** | Vertical space between messages |
| **Show timestamps** | Display time with each message |
| **Timestamp format** | 12-hour (default) or 24-hour |
| **Show badges** | All badges or moderator-only |
| **Show name colors** | Platform username colors |
| **Show emotes** | Inline emote display |
| **Animate emotes** | GIF/WEBP animation |
| **User card on hover** | Show user card when hovering usernames (default: enabled) |
| **Spellcheck** | Real-time spellcheck with custom dictionary (hunspell on Linux, pyspellchecker on Windows) |
| **Auto-correct** | Automatically fix obvious typos (requires spellcheck enabled). Also togglable from the gear menu. |
| **Max messages** | Buffer limit (reduces memory) |
| **Alternating row colors** | Even/odd row backgrounds (customizable) |
| **Mention highlight color** | Background for @mention messages |
| **Show stream title** | Toggle title banner |
| **Show socials** | Toggle socials banner |
| **Banner colors** | Title banner background and text |
| **Deleted messages** | How to display moderated messages: Strikethrough (default), Truncated, or Hidden |
| **Emote cache size** | Disk cache limit (50-5000 MB) |
| **Always on Top** | Keep chat window above all other windows (gear menu toggle). Uses KWin scripting on KDE Plasma, Qt flag on other desktops. Persists across sessions. |

### Highlight Keywords

Messages containing these words will be highlighted like @mentions (case-insensitive).

- **Add** - Enter a keyword to highlight
- **Remove Selected** - Remove selected keywords
- **Search filter** - Filter the keyword list

### Blocked Users

Users blocked via right-click in chat. Shows display names and platform.

- **Remove Selected** - Unblock selected users
- **Clear All** - Unblock everyone
- **Search filter** - Filter by name
- **Platform filter** - Filter by All / Twitch / YouTube / Kick / Chaturbate

### User Nicknames

Custom display names set via right-click in chat. Platform-specific.

- **Add** - Add a nickname (platform + username + nickname)
- **Edit** - Edit the selected nickname
- **Remove Selected** - Remove selected nicknames
- **Search filter** - Filter by name or nickname
- **Platform filter** - Filter by All / Twitch / YouTube / Kick / Chaturbate

### User Notes

Private notes attached to users via right-click in chat. Shows notebook icon in chat.

- **Add** - Add a note (platform + username + note text)
- **Edit** - Edit the selected note
- **Remove Selected** - Remove selected notes
- **Search filter** - Filter by name or note text
- **Platform filter** - Filter by All / Twitch / YouTube / Kick / Chaturbate

### Chat Logging

| Setting | Description |
|---------|-------------|
| **Enable chat logging** | Save chat messages to disk per-channel |
| **Max disk usage** | Global disk limit for all chat logs (10-5000 MB, default 100 MB) |
| **Log format** | JSONL (machine-readable, supports history loading) or Plain text |
| **Load history on open** | Show recent messages from disk logs when opening a channel |
| **History lines** | Number of recent messages to load (10-1000, default 100) |
| **Disk usage** | Shows current disk usage of chat logs |

Logs are stored at `~/.local/share/livestream-list-qt/chat_logs/{channel_key}/`.

### Emote Providers

Enable/disable third-party emote sources:
- **7TV** - Popular third-party emotes
- **BTTV** - BetterTTV emotes
- **FFZ** - FrankerFaceZ emotes

### Browser Chat Settings

| Setting | Description |
|---------|-------------|
| **Chat URL type** | Popout, Embedded, or Default (Twitch only) |
| **Auto-open with stream** | Open chat when launching stream |
| **Browser** | Which browser to use |

---

## Playback Tab

### Per-Platform Launch Method

Each platform can use either **Streamlink** or **yt-dlp** to launch streams:

| Platform | Default |
|----------|---------|
| Twitch | Streamlink |
| YouTube | yt-dlp |
| Kick | Streamlink |
| Chaturbate | yt-dlp |

### Auto-Play

| Setting | Description |
|---------|-------------|
| **Global auto-play toggle** | Toolbar button ("A") that enables/disables all auto-launching globally. When ON, the button has an accent-colored background. When OFF, per-channel auto-launch buttons appear greyed out but remain toggleable. Default: enabled. |
| **Per-channel auto-launch** | Toggle the "A" button on each channel row to auto-launch that channel when it goes live. Only fires when the global auto-play toggle is also enabled. |

### Streamlink Path

Path to Streamlink executable.

Default: `streamlink` (uses system PATH)

Examples:
- `/usr/bin/streamlink`
- `~/.local/bin/streamlink`

### Streamlink Arguments

Arguments passed to Streamlink.

**Default:**
```
--twitch-low-latency --kick-low-latency
```

See [[Streamlink]] for all options.

### Twitch Turbo

| Setting | Description |
|---------|-------------|
| **Include Twitch OAuth for Turbo/subscriber benefits** | Passes your browser auth-token to streamlink via `--twitch-api-header`. Enables ad-free viewing for Twitch Turbo subscribers. The token is automatically extracted from your browser when you login to Twitch. Enabled by default. |

### Console Output

| Setting | Description |
|---------|-------------|
| **Show streamlink console output** | Opens a window showing streamlink/yt-dlp output when launching a stream. Shows connection info, errors, and stream metadata. |
| **Auto-close console when stream ends** | Automatically closes the console window when the streamlink/yt-dlp process exits. Default: enabled. |

### Recording

| Setting | Description |
|---------|-------------|
| **Record streams to disk** | Save a copy of the stream while watching. Uses streamlink's `--record` flag. Only applies to streams launched via Streamlink (not yt-dlp). Default: disabled. |
| **Save to** | Directory where recordings are saved. Files are named `ChannelName_YYYY-MM-DD_HH-MM-SS.ts`. The `.ts` (MPEG-TS) format handles interrupted recordings without corruption. |

### Player

Video player for streams.

Default: `mpv`

Options: `mpv`, `vlc`, or any player path.

### Player Arguments

Arguments passed to the player.

Examples:
- `--fullscreen`
- `--volume=80`
- `--ontop`

**Default low-latency mpv args** are applied automatically when using Streamlink.

---

## Export/Import

### Export

Save channels and settings to a JSON file.

1. File menu > **Export**
2. Choose save location
3. All channels and settings are saved

The export includes:
- All channels (with favorites, notification settings)
- App settings
- App version (for compatibility)

### Import

Restore from a backup file.

1. File menu > **Import**
2. Select your backup JSON file
3. Channels are added (duplicates skipped)
4. Settings are restored

**Note:** Import adds channels - it doesn't replace existing ones. Duplicates are automatically detected and skipped.

---

## Configuration Files

Settings are stored in standard locations:

| File | Contents |
|------|----------|
| `~/.config/livestream-list-qt/settings.json` | All preferences |
| `~/.config/livestream-list-qt/channels.json` | Channel list |
| `~/.local/share/livestream-list-qt/trash.json` | Soft-deleted channels (trash bin) |
| `~/.local/share/livestream-list-qt/` | Data directory (emote cache, whisper history, chat logs, custom dictionary) |

These are plain JSON files and can be edited manually if needed.
