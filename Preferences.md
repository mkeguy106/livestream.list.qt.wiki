# Preferences

Open Preferences with **Ctrl+,** or **Edit > Preferences...**

The tabs are General, Playback, Chat, Appearance and Accounts. Changes are saved as you make them.

A setting that cannot have any effect at the moment is greyed out, with a line or tooltip saying what it needs. Examples: the options under a checkbox that is off, **Auto-close console** while the console is off, the recording folder while recording is off, **Use my Twitch login to skip ads** without a Twitch login, and **Open in new window** while the browser is System Default.

---

## General Tab

### Row Density

**Row density** (in the Channel List group) chooses how much room each channel takes in the list:

| Style | Description |
|-------|-------------|
| **Default** | Standard spacing, full details |
| **Compact 1** | Reduced padding |
| **Compact 2** | Further reduced |
| **Compact 3** | Maximum density |

The row density button at the right end of the main window's menu bar cycles through the same styles.

### Platform Colors

**Color channel names by platform** draws each channel's name and platform letter in its platform's color:
- **Twitch** - Purple
- **Kick** - Green
- **YouTube** - Red
- **Chaturbate** - Orange

### Hide Offline Channels

Not a Preferences setting: toggle it with **View > Hide Offline** in the main window. When enabled, only live channels appear in the list.

### Refresh Interval

How often all channels are checked, 10 to 300 seconds (default 60).

### Notifications

| Setting | Description |
|---------|-------------|
| **Enable notifications** | Desktop notifications when channels go live. Raid and @mention notifications have their own switches |
| **Play sound for channels going live** | Play a sound with "now live" and raid notifications (default: off) |
| **Send notifications via** | Auto (default), D-Bus or notify-send. Leave on Auto unless notifications don't appear. The **Watch** button is only available on notifications sent via D-Bus |
| **Custom sound** | Path to a custom sound file (WAV/OGG/MP3/FLAC). Empty = system default |
| **Urgency** | Notification priority: Low, Normal (default), Critical |
| **Timeout** | Auto-dismiss after N seconds (0 = system default) |
| **Platforms** | Which platforms' channels notify you when they go live (Twitch, YouTube, Kick, Chaturbate) |
| **Enable quiet hours** | Enable + From/To times (e.g., 22:00 to 08:00) to silence notifications |
| **Notify about raids in channels whose chat is open** | Desktop notification when a channel you're chatting in gets raided |
| **Play sound for @mentions** / **Mention sound** | Sound when someone mentions you in chat |
| **Send test notification** / **Send test mention notification** | Show a sample notification and play its sound |

Controls that depend on a switch that is off are disabled. For example, the Platforms row needs **Enable notifications**, and the quiet-hours times need **Enable quiet hours**.

**Note:** With **Auto**, notifications are sent with `notify-send` when it is installed and over D-Bus otherwise, so they also work on systems without `notify-send`. The **Send notifications via** row is hidden on Windows, where notifications always use the native Windows toast notification system.

### Keep Running When the Window Is Closed

**Keep running (minimized) when the window is closed**: closing the window minimizes it instead of quitting, so you still get notifications. Quit with File > Quit (**Ctrl+Q**) or from the tray icon.

This needs a system tray icon. Without one the checkbox is disabled, with the note "No system tray available, so closing the window always quits."

### Launch on Login

**Launch on login** starts the app automatically when you log in.

### Reset to Defaults

**Reset to Defaults** at the bottom of the General, Playback and Chat tabs puts that tab's settings back to their defaults.

### Always on Top (Main Window)

Keep the main window above all other windows. Toggle via **View menu > Always on Top**.

Uses KWin scripting on KDE Plasma (avoids window recreation on Wayland), falls back to Qt `WindowStaysOnTopHint` on other desktops. Persists across sessions and is included in config export/import.

---

## Appearance Tab

### Theme Selection

Choose from 7 built-in themes or create custom themes:

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme |
| **Light** | Light theme |
| **High Contrast** | High contrast for accessibility |
| **Nord Dark** | Nord color palette |
| **Monokai** | Monokai color scheme |
| **Solarized Dark** | Solarized dark |
| **Obsidian Mono** | Near-monochrome dark theme |

Themes can also be switched from **View > Theme** in the main window.

### Theme Editor

Built-in themes can't be edited. Click **Customize** to make an editable copy:

- Colors grouped by category (Backgrounds, Chat, UI, etc.)
- Click any color swatch to open the color picker
- **Default** next to a color puts back the standard color for that item
- **Save** / **Save As...** to create custom themes
- **Discard Changes** to go back to the colors that were last saved
- **Import** / **Export** for sharing themes as JSON files
- **Delete Theme** to remove custom themes

Changes preview live as you edit, but they are not kept until you save. While there are unsaved edits the editor shows "Unsaved changes", and if you switch themes, import one, or close Preferences it asks whether to **Save** or **Discard** them (**Cancel** keeps you in the editor).

Imported theme files are checked: only recognised color fields with a valid color are used.

---

## Accounts Tab

Accounts are optional. Log in to send chat messages and to import the channels you follow. Each section shows its status ("Logged in as <name>" or "Not logged in"). If a login is denied in the browser or times out, the app says so and you can try again.

### Twitch

- **Log in** - Authorize with Twitch OAuth
- **Import Follows** - Add all followed channels (requires login)
- **Log out** - Remove Twitch authorization

Your Twitch login is used for:
- Importing followed channels
- Sending messages in Twitch chat (built-in chat)

### Kick

- **Log in** - Authorize with Kick OAuth 2.1 + PKCE
- **Log out** - Remove Kick authorization

Your Kick login is used for:
- Sending messages in Kick chat (built-in chat)

Kick has no follow import. Add Kick channels with the **+** button.

### Chaturbate

Chaturbate uses an embedded browser for authentication — log in to your Chaturbate account directly inside the app.

- **Log in** - Opens a "Log in to Chaturbate" window inside the app. Your session is stored in a persistent browser profile and survives app restarts.
- **Import Follows** - Import followed channels (requires login)
- **Log out** - Clear all Chaturbate cookies from the persistent profile

Chaturbate chat is displayed using an embedded web view (QWebEngineView) that shares the same persistent profile, so once you log in, chat works automatically.

Being logged in also makes live checks faster: your followed rooms are checked together in one or two requests. Rooms in your list that the account does not follow are checked one by one, and one that was offline is checked again at most every 5 minutes.

### YouTube

YouTube uses an embedded browser for authentication — log in to your Google account directly inside the app.

- **Log in** - Opens a "Log in to YouTube" window inside the app. Your session is stored in a persistent browser profile and survives app restarts.
- **Import Subscriptions** - Import YouTube subscriptions as channels (requires login)
- **Log out** - Clear all YouTube cookies from the persistent profile

YouTube chat is displayed using an embedded web view (QWebEngineView) that shares the same persistent profile, so once you log in, chat works automatically in all YouTube channels.

---

## Chat Tab

### Chat Client

**Client** chooses how chat opens:

- **Built-in** - Native chat client (recommended)
- **Browser** - Open in web browser

**Open chat when I play a stream** opens chat automatically whenever you start playback.

### Built-in Chat Settings

| Setting | Description |
|---------|-------------|
| **Font size** | Chat text size (4-24pt here; Ctrl+Wheel in chat goes up to 30pt) |
| **Line spacing** | Vertical space between messages |
| **Messages kept per chat** | How far back you can scroll; once a chat holds this many messages, the oldest are dropped (reduces memory) |
| **Emote providers** | 7TV, BTTV, FFZ |
| **Show timestamps** | Display time with each message |
| **Timestamp format** | 12-hour (default) or 24-hour |
| **Show name colors** | Draw each chatter's name in the color they chose on the platform |
| **Show badges** / **Show mod/VIP badges** | Which badges are shown |
| **Show emotes** | Inline emote display |
| **Animate emotes** | GIF/WEBP animation |
| **Alternating row colors** | Even/odd row backgrounds (colors come from the theme) |
| **Show diagnostics in the chat window's status bar** | Emote cache and message queue counters, useful when reporting a problem |
| **Enable spellcheck** | Real-time spellcheck with custom dictionary (hunspell on Linux, pyspellchecker on Windows) |
| **Auto-correct misspelled words** | Automatically fix obvious typos (requires spellcheck enabled). Also togglable from the gear menu. |
| **Show user card on hover** | Show user card when hovering usernames (default: enabled) |
| **Deleted messages** | How to display moderated messages: Strikethrough (default), Truncated, or Hidden |
| **Show stream title banner** | Toggle title banner |
| **Show channel socials banner** | Toggle socials banner |
| **Mention highlight / banner colors** | Set in the theme (Appearance tab) |
| **Emote disk cache limit** | Disk cache limit (50-5000 MB); found on the General tab under Storage |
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
| **Enable chat logging to disk** | Save chat messages to disk per-channel |
| **Max disk usage** | Global disk limit for all chat logs (10-5000 MB, default 100 MB) |
| **Format** | Structured (JSONL files, needed for chat history) or Plain text (easier to read, but cannot be loaded back) |
| **Load history on chat open** | Show recent messages from disk logs when opening a channel |
| **Messages to load** | Number of recent messages to load (10-1000, default 100) |
| **Current usage** | Shows current disk usage of chat logs |

The other logging settings are disabled while logging is off, and **Messages to load** while history loading is off. Chat history is read from Structured logs only.

Logs are stored at `~/.local/share/livestream-list-qt/chat_logs/{channel_key}/`.

### Emote Providers

Enable/disable third-party emote sources (the **Emote providers** row of the built-in chat settings):
- **7TV** - Popular third-party emotes
- **BTTV** - BetterTTV emotes
- **FFZ** - FrankerFaceZ emotes

### Browser Chat Settings

| Setting | Description |
|---------|-------------|
| **Open chat when I play a stream** | Open chat when launching stream |
| **Browser** | Which browser to use: System Default, Chrome, Chromium, Firefox, Edge |
| **Open in new window** | Open chat in a browser window of its own instead of a tab. Disabled for System Default, which opens chat wherever it chooses; pick a specific browser to use it |

---

## Playback Tab

Changes on this tab apply the next time you play a stream.

### Per-Platform Launch Method

Twitch, YouTube and Kick can each use either **Streamlink** or **yt-dlp** to launch streams (the **Launch Method** group). Switch a platform to the other method if playback fails:

| Platform | Default |
|----------|---------|
| Twitch | Streamlink |
| YouTube | yt-dlp |
| Kick | Streamlink |

**Chaturbate** shows "Player, through the app" instead of a choice: Chaturbate's video servers refuse Streamlink and yt-dlp, so the app fetches the stream itself and passes it to the player (see [Streamlink](Streamlink#chaturbate)). Chaturbate streams are never recorded, and the Recording section says so.

### Auto-Play

| Setting | Description |
|---------|-------------|
| **Global auto-play toggle** | Toolbar button ("A") in the main window that pauses or resumes auto-play for all channels. When ON, the button has an accent-colored background. When paused, per-channel "A" buttons appear greyed out but remain toggleable. Default: enabled. |
| **Per-channel auto-play** | Toggle the "A" button on a channel row (or right-click > Enable Auto-play) to start the player by itself when that channel goes live. Only fires when the global auto-play toggle is also on. |

These are controls in the main window, not in the Preferences dialog. **View > Auto-play Only** lists only the channels marked for auto-play.

### Streamlink Location

**Streamlink location** is the path to the Streamlink executable.

Default: `streamlink` (uses system PATH)

Examples:
- `/usr/bin/streamlink`
- `~/.local/bin/streamlink`

A line under the field says whether the program was found ("Found: ..." or "Not found. Install Streamlink, or enter the full path to it."). **Browse...** picks the file. Inside Flatpak the programs run on the host system, so neither the check nor Browse is shown there.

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
| **Use my Twitch login to skip ads** | Passes your browser auth-token to streamlink via `--twitch-api-header`. Skips ads if you have Twitch Turbo or a subscription to the channel. The token is read from the Twitch login in your web browser. Enabled by default; disabled until you log in to Twitch in the Accounts tab. |

### Console Output

| Setting | Description |
|---------|-------------|
| **Show streamlink console output** | Opens a window showing streamlink/yt-dlp output when launching a stream. Shows connection info, errors, and stream metadata. |
| **Auto-close console when stream ends** | Automatically closes the console window when the streamlink/yt-dlp process exits. Default: enabled. Disabled while the console is off. |

The console window is titled "Player output — <channel>".

### Recording

| Setting | Description |
|---------|-------------|
| **Record streams to disk** | Save a copy of the stream while watching. Uses streamlink's `--record` flag. Only applies to streams launched via Streamlink (not yt-dlp). Default: disabled. |
| **Save to** | Directory where recordings are saved. Files are named `ChannelName_YYYY-MM-DD_HH-MM-SS.ts`. The `.ts` (MPEG-TS) format handles interrupted recordings without corruption. |

Recording needs a folder that exists. While recording is on without one, a line says so ("Choose a folder to enable recording." or "This folder does not exist, so nothing will be recorded."). Another line names the platforms that are set to yt-dlp and will therefore not be recorded.

### Video Preview

| Setting | Description |
|---------|-------------|
| **Show live preview on hover** | Show a small live video preview when hovering over a live channel. Also toggled by the eye button in the main toolbar. |
| **Enable audio in preview** | Play audio in the hover preview (muted by default). Disabled while the preview is off. |

### Player

**Player location** is the video player for streams.

Default: `mpv`

Options: `mpv`, `vlc`, or any player path. As with Streamlink, a line under the field says whether the program was found.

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

1. File menu > **Export...**
2. Leave **Include settings** ticked to save your preferences too, or untick it to export the channel list only
3. Choose save location

The export includes:
- All channels (with favorites, notification settings)
- App settings, if included (login tokens and cookies are never exported)
- App version (for compatibility)

### Import

Restore from a backup file.

1. File menu > **Import...**
2. Select your backup JSON file
3. If the file contains settings, choose what to import:
   - **Import Channels Only** (the default) - your preferences stay as they are
   - **Import Channels and Settings** - also replaces your current preferences (appearance, playback options, notifications and chat) with the ones in the file; this cannot be undone
   - **Cancel** - nothing is imported
4. Channels are added (duplicates skipped)
5. An **Import Complete** message says how many channels were added, how many were already in your list, and what was left out

**Note:** Import adds channels - it doesn't replace existing ones. Duplicates are automatically detected and skipped.

An export file is often passed around as "my channel list", so some things are never taken from a file, whatever you choose:

- Logins (tokens and cookies)
- Program paths and arguments (Streamlink location, player location, and their arguments)
- Folders and file locations (recording folder, log folder, custom sound files)
- Window size and position
- Auto-play marks: imported channels always start with auto-play off, so nothing starts playing by itself. Turn it on for a channel with its **A** button.

If the file names a custom theme that is not installed on this computer, your current theme is kept. "Launch on login" is also left as it is.

If the file cannot be read, an **Import Failed** message says why and nothing is changed.

---

## Configuration Files

Settings are stored in standard locations:

| File | Contents |
|------|----------|
| `~/.config/livestream-list-qt/settings.json` | All preferences |
| `~/.config/livestream-list-qt/channels.json` | Channel list |
| `~/.local/share/livestream-list-qt/trash.json` | Soft-deleted channels (trash bin) |
| `~/.local/share/livestream-list-qt/` | Data directory (emote cache, whisper history, chat logs, custom dictionary) |

These are plain JSON files and can be edited manually if needed (with the app closed).

Login tokens are kept in the system keyring when one is available, not in `settings.json`.

The channel list, trash and settings are saved in a way that cannot leave a half-written file after a crash. If one of these files cannot be read at startup, it is not overwritten: a copy is kept next to it as `<name>.corrupt-<time>` (for example `settings.json.corrupt-...`), and the app tells you if the settings had to be reset to defaults.
