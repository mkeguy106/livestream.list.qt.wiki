# Features

Livestream List (Qt) is a comprehensive livestream monitoring application for **Linux** and **Windows**. This page details all available features.

---

## Multi-Platform Support

Monitor channels from four streaming platforms:

| Platform | Live Detection | Chat | Notes |
|----------|---------------|------|-------|
| **Twitch** | Helix API + GraphQL | Full support | OAuth login available |
| **YouTube** | yt-dlp | Embedded web chat | Sign in via Google in-app |
| **Kick** | REST API | Full support | OAuth 2.1 + PKCE |
| **Chaturbate** | REST API (bulk + individual) | Embedded web chat + native WebSocket | Sign in via embedded browser; all 4 tabs (Chat, PM, Users, Settings). Private/hidden room detection with dimmed channel name and tooltip. |

### URL Auto-Detection

Paste any URL and the platform is automatically detected:
- `https://twitch.tv/username`
- `https://www.youtube.com/@channelname`
- `https://www.youtube.com/channel/UCxxxxxxxxx`
- `https://kick.com/channelname`
- `https://chaturbate.com/username`

### Clipboard Auto-Paste

When opening the Add Channel dialog, any streaming URL in your clipboard is automatically pasted.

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

---

## System Tray

Minimize to tray and stay running in the background.

- **Tray icon** - Shows app status
- **Click to restore** - Single click brings window back
- **Right-click menu** - Quick access to refresh, preferences, quit
- **Desktop compatibility** - Works on KDE, XFCE, Cinnamon, Budgie, LXQt, MATE
- **GNOME support** - Requires [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/)

---

## Run in Background

Keep the app running when the window is closed to continue receiving notifications.

- **First-launch prompt** - Choose behavior on first close
- **Configurable** - Change setting anytime in Preferences > General
- **Tray indicator** - Shows when running in background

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

- **Right-click context menu** - Play/Close Channel, Open Chat, Open in Browser, Favorite/Unfavorite
- **Double-click to play** - Quick stream launch
- **Windows note** - Streamlink and mpv must be installed separately and available in PATH
- **Per-platform launch method** - Choose Streamlink or yt-dlp per platform (Preferences > Playback)
- **Defaults** - YouTube uses yt-dlp, Twitch and Kick use Streamlink, Chaturbate uses yt-dlp
- **Playback tracking** - Shows "Playing" indicator with stop button
- **Player selection** - mpv (default), VLC, or custom player
- **Custom arguments** - Configure streamlink and player arguments
- **Console window** - View streamlink/yt-dlp output in real-time (Preferences > Playback), auto-closes when stream ends (configurable)
- **Record streams** - Save streams to disk while watching as `.ts` files with auto-generated filenames (Preferences > Playback)
- **Auto-play** - Per-channel auto-launch when a stream goes live (toggle the "A" button on each channel row). Global auto-play toggle in toolbar enables/disables all auto-launching at once.
- **Low latency** - `--twitch-low-latency`, `--kick-low-latency` for minimal delay
- **Twitch Turbo** - Automatic browser auth-token extraction for ad-free viewing (enabled by default)

See [[Streamlink]] for detailed configuration.

---

## Built-in Chat Client

Native multi-channel chat with full feature support.

### Interface
- **Tabbed interface** - Multiple channels in one window
- **Pop-out tabs** - Detach any tab into standalone window
- **Customizable colors** - Set tab colors via color picker
- **Font size control** - Adjust for readability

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
- **Twitch OAuth** - Login to send messages
- **Kick OAuth 2.1 + PKCE** - Secure login for Kick chat
- **YouTube Google sign-in** - Sign in to Google directly in-app; persistent session across restarts
- **Chaturbate sign-in** - Sign in via embedded browser; session cookies persist across restarts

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

Import your followed channels from Twitch or Chaturbate.

**Twitch:**
1. Login to Twitch in Preferences > Accounts
2. Click "Import Follows"
3. All followed channels are added automatically

**Chaturbate:**
1. Sign in to Chaturbate in Preferences > Accounts
2. Click "Import Follows"
3. Followed channels are imported from your account

---

## Export/Import

Backup and restore your channels and settings.

- **Export** - Save channels and settings to JSON file
- **Import** - Restore from backup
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
- Playing status (currently playing first)

### Hide Offline
Toggle to show only live streams.

---

## Last Seen Timestamps

Know when offline channels were last live.

- Relative time display: "2h ago", "3d ago", "1w ago"
- Updates automatically on refresh
- Helps identify inactive channels

---

## Selection Mode

Bulk operations on multiple channels.

- Enter selection mode from toolbar
- Select multiple channels (Shift+click for range selection)
- Trash bin for soft-delete with restore
- Delete selected channels in bulk
- Exit selection mode when done

---

## Theme System

Customize the look and feel with built-in and custom themes.

### Built-in Themes

6 built-in themes are available:

| Theme | Description |
|-------|-------------|
| **Dark** | Default dark theme |
| **Light** | Light theme |
| **High Contrast** | High contrast for accessibility |
| **Nord** | Nord color palette |
| **Monokai** | Monokai color scheme |
| **Solarized** | Solarized dark |

### Quick Theme Cycling

Click the theme button in the toolbar to cycle through all built-in themes.

### Theme Editor

Open **Preferences > Appearance** to access the full theme editor:

- Select a built-in theme as a starting point
- Customize individual colors by category (Backgrounds, Chat, UI, etc.)
- Live preview as you edit
- Save custom themes
- Import/export themes as JSON files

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
