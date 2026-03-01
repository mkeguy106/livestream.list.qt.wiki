# Chat

Livestream List provides two ways to participate in stream chat: a built-in chat client and browser-based chat.

---

## Built-in Chat (Recommended)

The built-in chat client offers a native experience with full emote and badge support.

### Opening Chat

Click the **chat icon** on any live channel, or right-click and select **Open Chat**.

### Interface

- **Tabbed window** - Multiple channels in one window (tabs wrap to multiple rows when needed)
- **Pop-out tabs** - Right-click a tab and select "Pop Out" to create a standalone window
  - Pop-out windows have a "Pop In" button to re-dock the tab
- **Tab colors** - Platform-colored dot icons (purple for Twitch, red for YouTube, green for Kick, orange for Chaturbate)
- **Tab flashing** - Tabs flash orange when you receive an @mention in an inactive tab (auto-stops after 60 seconds)
- **Stream title banner** - Shows the current stream title at the top of chat, with clickable `!command` links
- **Socials banner** - Clickable social media links (Discord, Twitter, etc.) below the title banner
- **Auth banner** - "Not logged in" indicator when not authenticated (read-only mode)

### Quick Settings (Gear Icon)

Click the gear icon for a dropdown with quick toggles:
- Show Name Colors
- Show Timestamps
- Show Badges
- Show Emotes
- Animate Emotes
- User Card on Hover
- Spellcheck
- Always on Top
- More Settings...

---

## Message Display

### Text & Formatting
- **Usernames** - Bold, colored with platform-specific colors, clickable to view user history
- **URLs** - Automatically detected, underlined, and clickable (opens in browser)
- **@Mentions** - Colored and clickable to show conversation between users
- **Action messages** - `/me` messages displayed in italics without colon separator
- **Moderation** - Moderated messages shown with strikethrough and reduced opacity

### Badges
- Platform badges (moderator, VIP, subscriber, broadcaster, staff, etc.)
- Descriptive tooltips on hover (e.g., "6-Month Subscriber", "VIP")
- Configurable: show all badges or only moderator badges
- Per-channel subscriber/bits badges

### Emotes

The built-in chat supports emotes from multiple providers:

| Provider | Description |
|----------|-------------|
| **Twitch** | Native Twitch emotes |
| **Kick** | Emotes parsed inline from `[emote:ID:name]` tokens in chat messages |
| **7TV** | Third-party emotes (channel + global) |
| **BTTV** | BetterTTV emotes (channel + global) |
| **FFZ** | FrankerFaceZ emotes (channel + global) |

Additional emote features:
- **Animated emotes** - GIF/WEBP animations with configurable toggle, animated in picker with viewport culling
- **Zero-width emotes** - Overlay emotes supported
- **User emotes** - Twitch subscriber emotes from other channels (requires `user:read:emotes` scope)
- **Emote scaling** - Emotes scale with font size
- **Emote caching** - Two-tier cache (memory + disk) for fast loading
- **Emote refresh** - Chat menu > Refresh Emotes (**Ctrl+Shift+E**) to clear cache and re-fetch

Configure which providers to use in Preferences > Chat.

### Alerts & Events

Special events displayed with themed styling:

- **Subscriptions** - New sub and resub messages
- **Gift subs** - Gift subscription events
- **Raids** - Incoming raid notifications with orange banner showing raider name, viewer count, and live countdown timer (120 seconds)
- **Hype Chat** (Twitch) - Paid pinned messages appear as a dismissible yellow banner at the top
- **Hype Train banner** (Twitch) - Purple-themed banner showing level, progress bar, and countdown timer when a Hype Train is active. Powered by EventSub WebSocket. Auto-hides when the train ends.
- **Raid banner** (Twitch) - Orange-themed banner with raider name, viewer count, and live countdown timer (120 seconds). Desktop notification also sent if raid notifications are enabled in Preferences.

---

## Autocomplete

### Emote Tab-Completion

Type `:` followed by an emote name and press **Tab** or **Enter** to complete it:
- Dropdown shows up to 15 suggestions with emote icons and provider labels
- Prefix matches shown first, sorted by length
- Navigate with **Up/Down** arrows, dismiss with **Escape**

### @Mention Autocomplete

Type **@** followed by letters to see a list of usernames from the current chat:
- Up to 15 suggestions from users seen in the channel
- Navigate with **Up/Down** arrows, select with **Tab** or **Enter**

---

## Replying to Messages

Right-click a message and select **Reply** to reply with threading:
- A visual indicator bar shows "Replying to @username" above the input
- Press **Escape** to cancel a pending reply
- Recipients see your reply linked to the original message
- Reply context (parent author + text) is displayed above the reply in chat

---

## @Mention Highlighting

When someone mentions your username:
- The message is highlighted with a colored background and orange left accent bar
- The chat tab flashes to get your attention (auto-stops after 60 seconds)
- Flashing stops when you focus the tab

---

## Conversation View

Click on an **@mention** or a **reply** indicator to open a conversation dialog, which shows the back-and-forth messages between participants in context.

---

## Message Search

Press **Ctrl+F** to open the search bar:
- Search across all messages in the current channel
- **Previous/Next** buttons to navigate matches
- Match counter shows current position (e.g., "3/12")
- Press **Escape** to close the search bar

---

## Whispers / Direct Messages (Twitch)

Send and receive Twitch whispers (DMs) directly in the app:
- Incoming whispers appear in a dedicated DM tab (prefixed with "DM:")
- Start a new whisper via **Chat > New Whisper** (**Ctrl+W**) or right-click a message > "Send Whisper"
- Conversations are persisted between sessions
- Tab flashes on new incoming whispers
- Requires Twitch OAuth login

---

## Spellcheck & Auto-Correct

Real-time spellcheck underlines misspelled words as you type:
- Right-click or click underlined words for correction suggestions (up to 5)
- "Add to Dictionary" option to save custom words
- Custom dictionary is stored in the app's data directory
- Toggle on/off via the gear icon quick settings

**Auto-correct** automatically fixes obvious typos as you type:
- When you finish a misspelled word (space + next letter), it's replaced with the correct spelling
- Only triggers for high-confidence corrections (unambiguous typos like "teh" → "the")
- Ambiguous words (e.g., "helo" which could be "help" or "hell") are left underlined in red
- Corrected words are highlighted with a green underline for 3 seconds
- Toggle in Preferences > Chat or the gear menu (requires spellcheck to be enabled)

---

## Scroll Pause

In busy channels, scrolling up pauses the chat feed so you can read:
- New messages continue to arrive but the view stays put
- A "New messages" button appears to jump back to the bottom
- Auto-resumes scrolling after 5 minutes of inactivity
- Click the button or scroll down to resume

---

## Recent Chat History (Twitch)

When joining a Twitch channel, the last ~50 messages are loaded automatically so you see chat context immediately.

---

## Chat Logging

Persistently log chat messages to disk and optionally load them when opening a channel.

### Enable

Enable in **Preferences > Chat > Chat Logging**. Disabled by default.

### Storage

Logs are saved per-channel at `~/.local/share/livestream-list-qt/chat_logs/{channel_key}/`, organized by date.

### Settings

| Setting | Description |
|---------|-------------|
| **Enable** | Turn on/off chat logging |
| **Max disk** | Global disk limit across all channels (default 100 MB) |
| **Format** | JSONL (supports history loading) or Plain text |
| **Load history** | Show recent messages from disk when opening a channel |
| **History lines** | Number of messages to load (default 100) |

### Disk Rotation

Old log files are automatically deleted when total usage exceeds the disk limit. The oldest files are removed first, regardless of channel.

---

## User Interactions

- **Click username** - View the user card with profile image, bio, followers, follow age, pronouns, and chat history
- **Hover username** - Shows user card on hover (configurable, 400ms delay)
- **Right-click message** - Context menu with:
  - Copy message
  - Reply (enter reply mode)
  - Send Whisper (Twitch, opens DM tab)
  - Copy Username
  - Block / Unblock user
  - Set / Edit / Clear Nickname
  - Add / Edit / Remove Note
  - Open Channel

### User Nicknames

Set custom display names for any chatter:
- Right-click a message and select **Set Nickname**
- The nickname is shown as **"nickname (original)"** in chat
- Platform-specific: a Twitch nickname won't affect the same user on Kick
- Manage all nicknames in **Preferences > Chat** (search, filter by platform, edit, remove)

### User Notes

Attach private notes to chatters:
- Right-click a message and select **Add Note**
- A small **notebook icon** appears after the user's badges in chat
- **Hover** the icon to see the note text in a tooltip
- Notes are shown in the right-click menu header when viewing that user
- Manage all notes in **Preferences > Chat** (search, filter by platform, edit, remove)

### Highlight Keywords

Add custom words that trigger mention-style highlighting:
- Configure in **Preferences > Chat > Highlight Keywords**
- Case-insensitive matching against all chat messages
- Messages containing keywords get the same highlight as @mentions (colored background + orange accent bar)
- Add/remove keywords with search filtering

---

## Sending Messages

To send messages, you must authenticate with the streaming platform.

### Twitch Authentication

1. Open **Preferences** > **Accounts**
2. In the Twitch section, click **Login**
3. Authorize in your browser
4. Return to the app - you're now logged in

### Kick Authentication

1. Open **Preferences** > **Accounts**
2. In the Kick section, click **Login**
3. Authorize in your browser
4. Return to the app - you're now logged in

Kick uses OAuth 2.1 with PKCE for secure authentication.

### Message Input Features

- **Character counter** — Shows remaining characters next to the input. Turns orange at 50 remaining, red when over the limit. Limits: 500 (Twitch/Kick/Chaturbate), 200 (YouTube).
- **Message history** — Press **Up/Down** arrows to cycle through previously sent messages (up to 100 per tab). Any in-progress text is preserved as a draft.

### Chaturbate Authentication

1. Open **Preferences** > **Accounts**
2. In the Chaturbate section, click **Sign in**
3. Log in to Chaturbate in the embedded browser window
4. Return to the app - you're now logged in

Chaturbate uses session cookies stored in a persistent QWebEngineView profile.

### YouTube Authentication

YouTube chat requires browser cookies. See [YouTube Cookies Setup](https://github.com/mkeguy106/livestream.list.qt/blob/main/docs/youtube-cookies.md) for instructions.

**Note:** YouTube subscriber-only chats have limitations. See [[Known-Issues#youtube-subscriber-only-chat-restrictions]].

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| **Enter** | Send message |
| **Up/Down** | Cycle through previously sent messages |
| **Tab** / **Enter** | Accept autocomplete suggestion |
| **Escape** | Cancel reply / close search / dismiss popup |
| **Ctrl+C** | Copy selected message(s) |
| **Ctrl+F** | Toggle message search |
| **Ctrl+W** | New Whisper dialog |
| **Ctrl+,** | Open Chat Settings |
| **Ctrl+Shift+E** | Refresh emotes |
| **Ctrl+Wheel** | Adjust font size (8-72pt) |
| **Up/Down** | Navigate autocomplete suggestions |

---

## Chat Settings

Configure chat in **Preferences > Chat**:

| Setting | Description |
|---------|-------------|
| **Font size** | Text size in chat (adjustable with Ctrl+Wheel) |
| **Line spacing** | Vertical space between messages |
| **Show timestamps** | Display time for each message |
| **Timestamp format** | 12-hour (default) or 24-hour |
| **Emote providers** | Which emote sources to load (7TV, BTTV, FFZ) |
| **Show emotes** | Toggle inline emote display |
| **Animate emotes** | Toggle emote animation |
| **Show badges** | Display user badges (all or moderator-only) |
| **Show name colors** | Use platform username colors |
| **Spellcheck** | Enable real-time spellcheck |
| **Auto-Correct** | Automatically fix obvious typos (requires spellcheck) |
| **Max messages** | Message buffer limit to reduce memory usage |
| **Alternating row colors** | Even/odd row background colors |
| **Mention highlight color** | Background color for @mention messages |
| **Banner colors** | Stream title banner background and text colors |
| **Show stream title** | Toggle stream title banner |
| **Show socials** | Toggle channel socials banner |
| **Deleted messages** | How to display moderated messages: Strikethrough, Truncated, or Hidden |
| **Highlight keywords** | Custom words that trigger mention-style highlighting |
| **Blocked users** | Manage blocked users with search and platform filters |
| **User nicknames** | Manage custom display names with search and platform filters |
| **User notes** | Manage user notes with search and platform filters |
| **Emote cache size** | Disk cache size limit for emote images |

---

## Browser Chat

Alternative to built-in chat - opens in your web browser.

### Enable Browser Chat

1. Open **Preferences** > **Chat**
2. Uncheck "Use built-in chat"
3. Configure browser chat options

### Chat URL Type (Twitch)

| Type | Description |
|------|-------------|
| **Popout** | Clean chat-only window (recommended) |
| **Embedded** | Chat with minimal controls |
| **Default** | Legacy URL format |

### Browser Selection

Choose which browser opens chat:
- System Default
- Chrome
- Chromium
- Edge
- Firefox

### Auto-Open

Enable "Auto-open chat with stream" to automatically open chat when you launch a stream.

### Platform Support

| Platform | Chat Type |
|----------|-----------|
| **Twitch** | Popout, Embedded, or Default |
| **Kick** | Chatroom page |
| **YouTube** | Live chat (when stream is live) |
| **Chaturbate** | Room page |

---

## Tips

### Reduce Memory Usage

If chat uses too much memory, reduce **Max messages** in Preferences > Chat. Messages beyond this limit are removed from the display. Scrolling up defers trimming so you don't lose messages while reading.

### Multiple Channels

The tabbed interface lets you monitor multiple chats simultaneously. Pop out tabs for important channels to keep them visible.

### Emote Loading

Emotes are loaded per-channel when you join. Large emote sets may take a moment to fully load. Use **Ctrl+Shift+E** to refresh emotes if they appear stale.

### Font Size

Use **Ctrl+Mouse Wheel** to quickly adjust chat font size without opening settings.
