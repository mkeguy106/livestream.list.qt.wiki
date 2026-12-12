# Features

Livestream List (Qt) is a comprehensive livestream monitoring application for **Linux** and **Windows**. This page details all available features.

---

## Multi-Platform Support

Monitor channels from four streaming platforms:

| Platform | Live Detection | Chat | Notes |
|----------|---------------|------|-------|
| **Twitch** | Helix API + GraphQL | Full support | OAuth login available |
| **YouTube** | yt-dlp | Embedded web chat | Log in with Google in-app |
| **Kick** | REST API | Full support | OAuth 2.1 + PKCE |
| **Chaturbate** | REST API (bulk + individual) | Embedded web chat + native WebSocket | Log in via embedded browser; all 4 tabs (Chat, PM, Users, Settings). Private/hidden room detection with dimmed channel name and tooltip. |

### URL Auto-Detection

Paste any URL and the platform is automatically detected:
- `https://twitch.tv/username`
- `https://www.youtube.com/@channelname`
- `https://www.youtube.com/channel/UCxxxxxxxxx`
- `https://kick.com/channelname`
- `https://chaturbate.com/username`

### Clipboard Auto-Paste

When opening the Add Channel dialog, any streaming URL in your clipboard is automatically pasted.

### Add Channel Dialog

- Stays open after each add, so several channels can be added in a row
- Reports every outcome: added, already in your list, not found, or lookup failed
- Refuses links to videos and other non-channel pages, and says what to paste instead

See [[Adding-Channels]].

---

## Desktop Notifications

Get notified when your favorite streamers go live.

- **Smart startup behavior** - No notification flood when launching the app
- **Per-channel control** - Disable notifications for specific channels
- **Watch button** - Launch stream directly from notification
- **Custom sound** - Choose a custom notification sound (WAV/OGG/MP3/FLAC), disabled by default
- **Urgency levels** - Low, normal, or critical notification priority
- **Configurable timeout** - Auto-dismiss after a set duration
- **Per-platform filter** - Enable/disable notifications per platform (Twitch, YouTube, Kick, Chaturbate)
- **Quiet hours** - Schedule a time range where notifications are silenced (e.g., 22:00 to 08:00)
- **Raid notifications** - Desktop notification when a Twitch channel you're chatting in gets raided
- **Works without notify-send** - On Linux, notifications are sent with `notify-send` when it is installed and over D-Bus otherwise; Windows uses native notifications
- **No repeat alerts after an outage** - A channel that was live before a failed check and is still on the same broadcast afterwards does not notify again

---

## System Tray

Keep the app running in the background with an icon in the tray.

- **Tray icon** - Follows the app's theme colors
- **Click to restore** - Single click brings window back
- **Right-click menu** - Open Livestream List (Qt), Notifications on/off, Recent Notifications..., Quit
- **Desktop compatibility** - Works on KDE, XFCE, Cinnamon, Budgie, LXQt, MATE
- **GNOME support** - Requires [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/)

---

## Run in Background

Keep the app running when the window is closed to continue receiving notifications.

- **First-close prompt** - Choose **Keep Running** or **Quit** the first time you close the window (**Cancel** leaves it open)
- **Minimized, not hidden** - While it keeps running, closing the window minimizes it; quit with File > Quit (**Ctrl+Q**) or from the tray icon
- **Configurable** - Change it anytime in Preferences > General ("Keep running (minimized) when the window is closed")
- **Needs a tray icon** - Without a system tray the option is disabled and closing the window always quits

---

## Single Instance

Only one instance of the app can run at a time. If you try to launch a second instance:

- The existing window is brought to the foreground
- A warning dialog is shown ("Already Running")
- The second instance exits cleanly

To override this behavior, use the `--allow-multiple` (or `-m`) command-line flag:

```bash
livestream-list-qt --allow-multiple
```

---

## Launch on Startup

Start the app automatically when you log in.

- Enable in Preferences > General
- Uses XDG autostart on Linux
- Works with both native and Flatpak installations

---

## Remembers Window Position

The main window and the chat window reopen where you last closed them, at the
same size.

- Position and size are saved when the window closes
- If the saved spot is no longer on any screen — you unplugged a monitor, or
  changed your display layout — the app ignores it and lets your desktop place
  the window as it normally would. It never gets stranded off-screen.
- Nothing to configure; it is always on

**Linux note:** this requires KWin, the KDE Plasma window manager. Wayland
gives applications no way to read or set their own position, so the app asks
KWin to do it. On GNOME, wlroots compositors, or any other Wayland desktop, the
compositor decides where windows open and the app cannot override it. An X11
session is unaffected by this limitation. Windows and macOS work normally.

---

## Streamlink Integration

Launch streams in your preferred video player.

- **Right-click context menu** - Play / Stop Playback, Open Chat, Open in Browser, Add to / Remove from Favorites, Enable / Disable Auto-play, Move to Trash...
- **Double-click to play** - Quick stream launch
- **Clear launch errors** - If Streamlink or the player is missing, a "Can't Start Playback" message names the missing program and offers to open Preferences > Playback
- **Play a channel shown as offline** - The list can be behind, so an offline channel can still be tried: the app asks first, and **Play Anyway** launches it
- **Windows note** - Streamlink and mpv must be installed separately and available in PATH
- **Per-platform launch method** - Choose Streamlink or yt-dlp for Twitch, YouTube and Kick (Preferences > Playback)
- **Defaults** - YouTube uses yt-dlp, Twitch and Kick use Streamlink
- **Chaturbate playback** - The app fetches Chaturbate streams itself through a local relay and passes them to the player, because Chaturbate's video servers refuse Streamlink and yt-dlp. The hover preview uses the same relay
- **Playback tracking** - Shows "Playing" indicator with stop button
- **Player selection** - mpv (default), VLC, or custom player
- **Custom arguments** - Configure streamlink and player arguments
- **Console window** - View streamlink/yt-dlp output in real-time in a "Player output" window (Preferences > Playback), auto-closes when stream ends (configurable)
- **Record streams** - Save streams to disk while watching as `.ts` files with auto-generated filenames (Preferences > Playback)
- **Auto-play** - Start the player by itself when a channel goes live (toggle the "A" button on each channel row, or right-click > Enable Auto-play). The "A" button in the toolbar pauses and resumes auto-play for all channels at once.
- **Low latency** - `--twitch-low-latency`, `--kick-low-latency` for minimal delay
- **Twitch Turbo** - Automatic browser auth-token extraction for ad-free viewing (enabled by default; needs a Twitch login)

See [[Streamlink]] for detailed configuration.

---

## Built-in Chat Client

Native multi-channel chat with full feature support.

### Interface
- **Tabbed interface** - Multiple channels in one window
- **Pop-out tabs** - Detach any tab into standalone window
- **Customizable colors** - Set tab colors via color picker
- **Font size control** - Adjust for readability
- **Tab menu** - Right-click a tab for Pop Out and Close Tab

### Connection
- **Automatic reconnect** - A dropped chat reconnects by itself, waiting a little longer after each failed attempt (up to a minute between tries), and keeps trying
- **Dead-connection detection** - A connection that went silent (after suspend, or a network change) is checked and replaced
- **Reconnect now** - A button next to the countdown skips the wait
- **Failed sends are reported** - A message that could not be sent (not connected, rejected by slow mode, and so on) is shown in the banner above the input instead of disappearing
- **Log in from chat** - The "Not logged in" banner has a **Log in...** link that opens Preferences > Accounts

### Emotes & Badges
- **Platform emotes** - Twitch native emotes; Kick emotes parsed inline from chat messages
- **Third-party emotes** - 7TV, BTTV, FFZ support
- **HiDPI emote rendering** - Emotes render at native resolution on high-DPI displays using 2x/3x image variants
- **Optimized emote loading** - Concurrent downloads (10 at a time), shared sessions, raw-bytes disk cache, and off-thread image decoding for fast emote loading
- **Channel badges** - Subscriber, VIP, moderator badges
- **Tooltips** - Hover to see emote/badge name and provider
- **Zero-width emotes** - 7TV overlay emotes that stack on top of other emotes (e.g., slide, rainbow)
- **FFZ animated emotes** - Animated FFZ emotes (GIF/WEBP) play in chat and the emote picker
- **Emote picker** - Searchable grid organized by provider (Ctrl+E), channel emotes first with separator, sub-only emotes greyed out
- **Animated emotes in picker** - Emotes animate in the picker with viewport culling (only visible emotes use CPU)
- **Emote picker filter** - Dropdown to filter by All / Animated / Static
- **Emote picker auto-download** - Missing emotes download on open, channel emotes prioritized over global

### Chat Features
- **Tab-completion** - Press Tab while typing emote names
- **@mention autocomplete** - Type @ to suggest usernames from chat
- **@mention highlighting** - Messages mentioning you are highlighted with tab flashing
- **Reply to messages** - Right-click → Reply, with visual indicator showing parent message
- **Reply thread popup** - Click reply context to open the full conversation between the two users (via @mentions and replies) in a dedicated window. Reply context shows the full parent message with word-wrap (no truncation).
- **Conversation view** - Click @mention to see the back-and-forth conversation
- **Clickable category/game** - Title banner shows stream category (e.g., "Just Chatting") as a clickable link that opens the platform's category page (Twitch directory, Kick category). YouTube shows category as plain text.
- **Whispers/DMs** (Twitch) - Send and receive direct messages
- **Spellcheck & Auto-Correct** - Real-time spellcheck with custom dictionary and automatic correction of obvious typos. Uses hunspell on Linux, pyspellchecker on Windows.
- **Smooth scrolling** - Animated scroll on new messages with instant jump for manual scroll-to-bottom
- **Scroll pause** - Busy channels pause scrolling when you scroll up (auto-resumes after 5 min)
- **Recent chat history** (Twitch) - Load ~50 recent messages when joining a channel
- **Badge tooltips** - Descriptive titles on hover (e.g., "6-Month Subscriber", "Predicted: Blue")
- **User card popup** - Click or hover username to see profile image, bio, followers, follow age, pronouns, badges, session messages, notes, and history (YouTube: avatar, bio, subscriber count, join date, country)
- **User card text selection** - Select and copy text from user cards (Ctrl+C or right-click)
- **In-chat search** - Ctrl+F with predicates: `from:user`, `has:link`, `has:emote`, `is:sub`, `is:mod`, `is:first`, `is:system`, `is:action`, `is:hype`
- **Link tooltip previews** - Hover URLs to see page title and domain
- **Right-click menu** - Block user, set nickname, add note, open channel
- **User nicknames** - Set custom display names for chatters (shown as "nickname (original)")
- **User notes** - Attach notes to users with notebook icon indicator and hover tooltip
- **Highlight keywords** - Custom word list triggers mention-style highlighting (case-insensitive)
- **Copy messages** - Ctrl+C to copy selected messages
- **Message history** - Up/Down arrows to cycle through previously sent messages
- **Character counter** - Shows remaining characters (500 Twitch/Kick, 200 YouTube)
- **Timestamp format** - Configurable 12-hour (default) or 24-hour display
- **Chat mode indicators** - Shows sub-only, emote-only, slow mode, followers-only, R9K status with dismissable banner
- **Slow mode countdown** - Countdown timer in input box showing when you can send next
- **Deleted message options** - Configurable display: strikethrough (default), truncated, or hidden
- **Chat log export** - Right-click → "Export chat log..." to save messages as timestamped text file
- **Emote usage tracking** - Autocomplete prioritizes recently used emotes

### Alerts & Events
- **Sub/resub alerts** - Themed styling for subscription events
- **Raid alerts** - Incoming raid notifications with orange-themed banner and live countdown timer (120 seconds)
- **Gift sub alerts** - Gift subscription events
- **Hype Chat** - Paid pinned messages with dismissable banner
- **Hype Train banner** (Twitch) - Purple-themed banner showing level, progress, and countdown when a Hype Train is active
- **Raid banner** (Twitch) - Orange-themed banner showing raider name, viewer count, and live countdown timer (120 seconds)
- **Sub Anniversary banner** (Twitch) - Shows sub anniversary milestone with "Share on Twitch" link. Auto-dismisses on share, persists dismissal across sessions (keyed by billing cycle)

### Chat Logging
- **Persistent logs** - Per-channel JSONL or plain text logging to disk
- **Disk rotation** - Configurable disk limit (default 100 MB) with automatic old log cleanup
- **History on open** - Optionally load recent messages from disk logs when opening a channel
- **Configurable** - Enable/disable, choose format, set history line count in Preferences > Chat

### Authentication
- **Twitch OAuth** - Log in to send messages
- **Kick OAuth 2.1 + PKCE** - Secure login for Kick chat
- **YouTube Google login** - Log in to Google directly in-app; persistent session across restarts
- **Chaturbate login** - Log in via embedded browser; session cookies persist across restarts

See [[Chat]] for full documentation.

---

## Browser Chat

Alternative to built-in chat - open in your browser.

- **URL types** (Twitch): Popout, Embedded, Default
- **Auto-open** - Automatically open when launching streams
- **Browser selection** - System default, Chrome, Chromium, Edge, Firefox
- **Platform support** - Twitch popout, Kick chatroom, YouTube live chat

---

## Import Follows

Import your followed channels from Twitch, YouTube or Chaturbate.

**Twitch:**
1. Log in to Twitch in Preferences > Accounts
2. Click "Import Follows"
3. All followed channels are added automatically

**YouTube:**
1. Log in to YouTube in Preferences > Accounts
2. Click "Import Subscriptions"

**Chaturbate:**
1. Log in to Chaturbate in Preferences > Accounts
2. Click "Import Follows"
3. Followed channels are imported from your account

---

## Export/Import

Backup and restore your channels and settings.

- **Export** - Save channels and settings to JSON file (login tokens and cookies are never exported)
- **Import** - Restore from backup; when the file contains settings, you choose between importing the channels only or the channels and the settings
- **Safe to share** - Logins, program paths and arguments, folders and window positions are never taken from an imported file, and imported channels are never set to auto-play, so a channel list someone shares with you cannot change what runs on your computer
- **Import summary** - A message says how many channels were added, how many were already in your list, and what was left out
- **Version tracking** - Includes app version for compatibility
- **Human-readable** - JSON format for easy inspection

---

## Channel Organization

### Favorites
- Star your favorite channels
- Filter to show only favorites
- Favorites persist across sessions

### Platform Filter
Filter channel list by platform:
- All platforms
- Twitch only
- YouTube only
- Kick only
- Chaturbate only

### Name Filter
Search channels by name:
- Case-insensitive
- Wildcard support (e.g., `*gaming*`)
- Real-time filtering

### Sort Options
Sort channel list by:
- Name (alphabetical)
- Viewers (highest first)
- Playing (currently playing first)
- Last Seen (offline channels by most recently live)
- Time Live (longest-running streams first)

### Hide Offline
Toggle to show only live streams (View > Hide Offline).

### Empty List Messages
When no channel is listed, the window says why and offers the way out:
- With no channels at all: **Add a Channel...** and **Import Followed Channels...** buttons
- With filters hiding everything: the active filters are named, with a **Clear Filters** button (or **Show Offline Channels** when only Hide Offline is on)

---

## Last Seen Timestamps

Know when offline channels were last live.

- Relative time display: "2h ago", "3d ago", "1w ago"
- Updates automatically on refresh
- Helps identify inactive channels

---

## Selection Mode

Bulk operations on multiple channels.

- Enter Selection Mode from the toolbar, Edit > Selection Mode, or Ctrl+A
- Tick multiple channels (Shift+click for range selection)
- **Move to Trash** moves the ticked channels to the trash in one step (asks first)
- Leave Selection Mode with Cancel or Escape

### Trash Bin

Removing a channel moves it to the trash, where it can be restored.

- **Move to Trash...** in a channel's right-click menu, or the **Delete** key
- **View > Trash Bin...** lists trashed channels with **Restore Selected**, **Delete Permanently** and **Empty Trash**
- Only **Delete Permanently** and **Empty Trash** remove a channel for good, and both ask first

---

## Theme System

Customize the look and feel with built-in and custom themes.

### Built-in Themes

7 built-in themes are available:

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme |
| **Light** | Light theme |
| **High Contrast** | High contrast for accessibility |
| **Nord Dark** | Nord color palette |
| **Monokai** | Monokai color scheme |
| **Solarized Dark** | Solarized dark |
| **Obsidian Mono** | Near-monochrome dark theme |

### Quick Theme Switching

Pick any built-in or custom theme from **View > Theme**.

### Theme Editor

Open **Preferences > Appearance** to access the full theme editor:

- Select a built-in theme as a starting point
- Customize individual colors by category (Backgrounds, Chat, UI, etc.)
- Live preview as you edit
- Save custom themes
- Import/export themes as JSON files
- Unsaved edits are marked, and the editor asks whether to save or discard them before you switch themes, import one, or close Preferences

### Stream List Alternating Row Colors

The stream list uses alternating row background colors from the active theme for readability.

---

## UI Styles

Choose your preferred layout density.

| Style | Description |
|-------|-------------|
| **Default** | Full-size rows with all information |
| **Compact 1** | Reduced padding, smaller fonts |
| **Compact 2** | Further reduced, more channels visible |
| **Compact 3** | Maximum density, minimal spacing |

All UI elements (buttons, icons, toolbar) scale appropriately with each style.

Switch styles with the row density button at the right end of the menu bar, or with **Row density** in Preferences > General.

---

## Platform Colors

Color-code channel names by platform.

- **Twitch** - Purple
- **Kick** - Green
- **YouTube** - Red
- **Chaturbate** - Orange

Enable/disable in Preferences > General.

---

## Window Persistence

Window size and position are saved between sessions.

- Remembers last window size
- Restores on next launch

---

## Always on Top

Keep the app windows above all other windows.

- **Main window** - Toggle via View menu → "Always on Top"
- **Chat window** - Toggle via gear menu → "Always on Top"
- **Independent controls** - Main window and chat window have separate toggles
- **KDE Plasma support** - Uses KWin scripting on Plasma to avoid window recreation on Wayland
- **Flatpak support** - KWin D-Bus calls work from inside the Flatpak sandbox via `flatpak-spawn --host`
- **Cross-desktop fallback** - Uses Qt `WindowStaysOnTopHint` on other desktop environments
- **Persistent** - Both settings are saved and restored on next launch
- **Export/import** - Included in config export/import

---

## Built-in Help

- **Help > Keyboard Shortcuts...** - Every shortcut in one list
- **Help > Open Wiki** - Opens this wiki in your browser
- **Tooltips** - Icon-only buttons explain what they do, and follow their state (play/stop, favorite on/off)
- **Disabled settings say why** - In Preferences, a setting that cannot have an effect is greyed out with a line explaining what it needs

---

## Reliability

- **Failed checks don't flip channels offline** - If a platform cannot be reached, a live channel stays shown as live until three checks in a row have failed, and the status bar says which platform could not be updated
- **Platforms update independently** - Each platform's results appear as soon as it answers, so a slow platform delays only its own channels
- **Safe saving** - The channel list, trash and settings are written so that a crash cannot leave a half-written file. A file that cannot be read is kept as a `.corrupt-<time>` copy instead of being overwritten
- **Links** - Only `http` and `https` links from chat, titles and bios are opened
