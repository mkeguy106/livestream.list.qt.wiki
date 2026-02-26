# Chat System

This page documents the built-in chat client architecture.

---

## Overview

The chat system consists of:

```
ChatWindow (QMainWindow)
    │
    ├── QTabWidget
    │   ├── ChatWidget (channel 1)
    │   ├── ChatWidget (channel 2)
    │   └── ...
    │
ChatManager (QObject)
    │
    ├── ChatConnectionWorker (QThread)
    │   └── TwitchChatConnection
    ├── ChatConnectionWorker (QThread)
    │   └── KickChatConnection
    └── EmoteLoader
        └── EmoteCache
```

---

## ChatManager

`chat/manager.py` orchestrates all chat functionality:

- Creates and manages connection workers
- Handles connection lifecycle (connect, disconnect, reconnect)
- Loads emotes per-channel
- Routes messages to the appropriate ChatWidget via signals

### Key Signals

```python
messages_received = Signal(str, list)    # channel_key, list[ChatMessage]
chat_connected = Signal(str)             # channel_key
chat_error = Signal(str, str)            # channel_key, error_message
emote_cache_updated = Signal()           # emote pixmaps updated, repaint needed
emote_map_updated = Signal(str)          # channel_key (or "" for all)
whisper_received = Signal(str, object)   # platform, ChatMessage
auth_state_changed = Signal(bool)        # True = authenticated
raid_received = Signal(str, object)      # channel_key, ChatMessage (is_raid=True)
```

---

## Connection Classes

Each platform has a `BaseChatConnection` subclass.

### TwitchChatConnection (`chat/connections/twitch.py`)

Uses IRC protocol over WebSocket.

**Connection:**
```
wss://irc-ws.chat.twitch.tv
```

**Message Types:**
- `PRIVMSG` - Regular chat messages
- `USERNOTICE` - Subs, resubs, raids, gift subs
- `CLEARCHAT` - User timeout/ban
- `CLEARMSG` - Single message deletion

**Authentication:**
- OAuth token for sending messages
- Can read chat anonymously with `justinfan<random>` nick

### KickChatConnection (`chat/connections/kick.py`)

Uses Pusher protocol for reading, REST API for sending.

**Reading - Pusher WebSocket:**
```
wss://ws-us2.pusher.com
```

Subscribe to: `chatrooms.{channel_id}.v2`

**Sending - Public API:**
```
POST https://api.kick.com/public/v1/chat
```

Requires OAuth 2.1 + PKCE authentication.

**Important:** Kick echoes sent messages via WebSocket. Don't implement local echo like Twitch needs.

### YouTubeChatConnection

**Reading:** pytchat library polls for messages via `run_in_executor` to avoid blocking the event loop.

**Sending:** InnerTube API (`/youtubei/v1/live_chat/send_message`) with SAPISIDHASH authentication. Required cookies: SID, HSID, SSID, APISID, SAPISID. The send params (`sendLiveChatMessageEndpoint.params`) are extracted from the `live_chat` page HTML on connection.

**Key implementation details:**
- HTTP session must use `aiohttp.DummyCookieJar()` — the default cookie jar processes YouTube's `Set-Cookie` responses and overwrites the manual auth cookies, causing intermittent send failures
- Response parsing: `addChatItemAction` in response = message delivered. No `addChatItemAction` = silently dropped (rate limit/spam filter). `dimChatItemAction` or `errorMessage` = explicit rejection (slow mode, automod, etc.)
- Session is persistent across sends to maintain consistent identity
- SAPISIDHASH = `"SAPISIDHASH {timestamp}_{sha1(timestamp + SAPISID + origin)}"`

**Cookie management:** Requires browser cookies for any functionality. Detects expired cookies by checking the `LOGGED_IN` flag in the live_chat HTML response. When cookies were imported via "Import from Browser", the app automatically re-extracts fresh cookies from the same browser (`CookieRefreshWorker` in manager.py). This is a one-shot attempt per session — if the browser also has expired cookies, the standard error banner is shown.

---

## ChatConnectionWorker

`QThread` wrapper that runs connection's async operations:

```python
class ChatConnectionWorker(QThread):
    def __init__(self, connection, parent=None):
        super().__init__(parent)
        self.connection = connection

    def run(self):
        loop = asyncio.new_event_loop()
        asyncio.set_event_loop(loop)
        try:
            loop.run_until_complete(self.connection.run())
        finally:
            loop.close()
```

Each connection runs in its own thread with its own event loop.

---

## Message Rendering

### ChatMessageDelegate (`gui/chat/message_delegate.py`)

Custom `QStyledItemDelegate` that renders:
- Username with color
- Badges (inline images)
- Message text with inline emotes
- Timestamps (optional)
- Special styling for alerts (subs, raids)

### Layout

```
[badge1][badge2][notebook?] Username: [emote] text [emote] more text
```

The notebook icon is drawn inline (via QPainter) after platform badges when the user has an attached note. Hovering shows the note text as a tooltip.

All elements are positioned manually using `QPainter` for precise control.

---

## Emotes

### Supported Providers

| Provider | Type | Scope |
|----------|------|-------|
| Twitch | Native | Global + Channel |
| Kick | Inline-parsed | Per-message (`[emote:ID:name]` tokens) |
| 7TV | Third-party | Global + Channel |
| BTTV | Third-party | Global + Channel |
| FFZ | Third-party | Global + Channel |

**Note:** Kick emotes are not fetched via a provider API like the others. Instead, they are parsed inline from `[emote:ID:name]` tokens embedded in chat message content.

### Loading Flow

1. User opens chat for channel
2. `ChatManager` triggers emote loading
3. `EmoteLoader` fetches from each enabled provider
4. Emotes stored in `EmoteCache`
5. `emotes_loaded` signal notifies ChatWidget

### EmoteCache (`chat/emotes/cache.py`)

Two-tier cache (memory LRU + disk) for emote images:

- **Memory cache**: LRU with 2000 entry limit for fast rendering
- **Disk cache**: Up to 500 MB (configurable) of raw image files (.raw for animated, .png for static)
- **Priority queue**: Downloads use `DOWNLOAD_PRIORITY_HIGH` (0) or `DOWNLOAD_PRIORITY_LOW` (1) for ordering
- **Animation support**: Detects animated images at decode time via `_is_animated()`, stores raw bytes for frame extraction
- **`animated_dict`**: Maps cache keys to extracted frame lists (`list[QPixmap]`) with per-frame delays
- **`has_animation_data(key)`**: Returns `True` if the key has raw data on disk (needed for frame extraction)
- **`request_animation_frames(key)`**: Queues frame extraction from raw data for animated emotes
- **Stale-while-revalidate**: User emotes are served from cache while being refreshed in the background
- **Optimized emote pipeline**: Emote images download concurrently (up to 10 at a time) with shared `aiohttp` sessions and connection pooling across provider API calls and image fetches. Disk cache stores raw bytes directly (no PNG re-encode), and `QImage` decoding happens off the main thread — only the final `QPixmap` conversion runs on the Qt main thread. Together these optimizations significantly reduce emote load times when joining channels.

### ImageSet / ImageRef (`chat/emotes/image.py`)

Emotes are represented as `ImageSet` objects containing `ImageRef` entries at multiple scales (1x, 2x, 3x):

- `ImageSet.get_image_or_loaded(scale)` returns the best available image, preferring the requested scale
- `ImageSet.prefetch(scale, priority)` queues a download without blocking
- `ImageRef.request(priority)` calls through to `EmoteCache.request()` with the emote's URL and cache key
- `ImageSpec` dataclass defines the URL, cache key, scale, and `animated` flag per variant

---

## Message Model

### ChatMessageModel (`gui/chat/message_model.py`)

Custom `QAbstractListModel` that manages the message buffer with deferred trimming:

- Maintains a list of `ChatMessage` objects
- **Scroll pause**: When the user scrolls up, `_trim_paused` is set to `True`, deferring buffer trimming so older messages aren't removed while the user is reading
- When the user scrolls back to the bottom, deferred trims are flushed
- Auto-resumes after 5 minutes of inactivity

---

## Whisper System

### Architecture

- **Receiving**: EventSub WebSocket subscription for `user.whisper.message` events
- **Sending**: Twitch Helix API `POST /helix/whispers`
- **Persistence**: `WhisperStore` (`chat/whisper_store.py`) saves conversations to the data directory

### Flow

1. EventSub delivers incoming whisper via WebSocket
2. `ChatManager` routes it to whisper UI
3. User replies via input field
4. Message sent via Helix API
5. Conversation persisted via `WhisperStore`

---

## Reply Threading

### Twitch

Uses the `@reply-parent-msg-id` IRC tag on PRIVMSG to identify the parent message. `ChatMessage` stores `reply_parent_msg_id`, `reply_parent_display_name`, and `reply_parent_text` for rendering and thread collection.

### Kick

Uses `metadata.original_message.id` for the parent message ID, and `reply_to_original_message_id` field in the `POST /public/v1/chat` API payload for sending replies.

### Rendering

The delegate renders a small reply context block above the message showing the parent author and text. Clicking the reply context opens a `ReplyThreadDialog`.

### Reply Thread Popup

`ReplyThreadDialog` (`gui/chat/chat_widget.py`) shows the full reply thread when clicking reply context:

- Collects the root message and all descendants (replies to replies) by walking `reply_parent_msg_id` chains
- Displays messages chronologically with full rendering (emotes, badges, timestamps)
- Live updates: new replies appear in real-time
- Supports Ctrl+F search, Ctrl+C copy, and Ctrl+Wheel font size

---

## @Mention Autocomplete

`MentionCompleter` (`gui/chat/mention_completer.py`) provides username suggestions when typing `@`:

1. Tracks usernames seen in the current channel
2. On `@` followed by characters, filters and shows matching usernames
3. Selection inserts the full `@username` into the input

---

## Spellcheck & Auto-Correct

### Architecture

- **Engine**: `SpellChecker` (`chat/spellcheck/checker.py`) — hunspell (Linux, fast C extension) or pyspellchecker (Windows/cross-platform, pure Python fallback)
- **UI**: `SpellCompleter` (`gui/chat/spell_completer.py`) — popup showing correction suggestions
- **Autocorrect**: `get_confident_correction()` on `SpellChecker` — returns a fix only when confidence is high
- **Custom dictionary**: Stored in the app's data directory, persists user-added words
- **Rendering**: Red wavy underlines (misspelled) and green straight underlines (autocorrected) drawn in `ChatInput.paintEvent()`

### Spellcheck Flow

1. Text input triggers debounced spellcheck (150ms) on `textChanged`
2. `SpellChecker.check_text()` returns misspelled word ranges
3. Misspelled words get red wavy underlines via `paintEvent()`
4. Click or right-click shows corrections via `SpellCompleter`
5. User can add words to custom dictionary

### Autocorrect Flow

1. During `_run_check()`, each misspelled word is checked for "past" status (text after word starts with space + alpha char — meaning the user has moved on to the next word)
2. For past words, `get_confident_correction()` is called
3. **Confidence rule**: correct if an apostrophe expansion matches (dont→don't), only 1 suggestion exists, or the top suggestion is within Damerau-Levenshtein distance 1 (covers transpositions like teh→the)
4. Confident corrections are applied via `setText()` with `blockSignals(True)` to prevent infinite recursion
5. Corrections are applied end-to-start to preserve earlier character positions
6. Case is preserved: all-caps stays all-caps, title-case stays title-case
7. Corrected words get a green straight underline for 3 seconds (via `_green_timer`)
8. Settings: `autocorrect_enabled` in `BuiltinChatSettings`, togglable in Preferences > Chat and the gear menu

---

## Recent Messages

On Twitch channel join, `TwitchChatConnection._load_recent_messages()` fetches from the robotty.de API:

```
GET https://recent-messages.robotty.de/api/v2/recent-messages/{channel}?limit=50
```

Messages are parsed through the same IRC message handler (`parse_irc_message` → `_handle_privmsg`) and flushed as a batch before the live message loop starts.

---

## Per-Channel Badge Caching

Badge images are cached per-channel to avoid showing the wrong channel's subscriber badges:

- `_badge_url_map`: `dict[str, dict[str, tuple[str, str]]]` — maps `channel_key → badge_id → (url, title)`
- Badge titles (e.g., "6-Month Subscriber") are stored alongside URLs for tooltip display

---

## Tab Completion

`EmoteCompleter` provides tab-completion:

1. User types partial emote name
2. Presses Tab
3. Completer searches loaded emotes
4. Best match inserted into text field
5. Subsequent Tab presses cycle through alternatives

---

## Badges

### Types

- **Global badges** - Twitch partner, staff, etc.
- **Channel badges** - Subscriber tiers, VIP, moderator
- **Special badges** - Hype Train, predictions, etc.

### Prediction Badges

Prediction badges include the chosen outcome color in the tooltip. The badge ID format is `predictions/blue-1` or `predictions/pink-2` — the color is extracted from the version string and displayed as "Predicted: Blue" or "Predicted: Pink".

### Loading

Badges load alongside emotes from the platform's badge API.

### Rendering

Badges appear before username, rendered as small inline images.

---

## User Card Popup

`UserCardPopup` (`gui/chat/user_card.py`) — a `QFrame` with `Qt.WindowType.Popup` shown on username click or hover.

**Content:**
- Profile image (70x70 avatar, fetched async)
- Display name (bold, user color), `@username`, platform label
- Badge images rendered horizontally
- Pronouns (Twitch only, fetched from pronouns.alejo.io API)
- Bio / channel description
- Follower count
- Follow age (how long the user has followed the channel)
- Account created date (Twitch only, fetched async via GraphQL)
- Subscriber count (YouTube, scraped from /about page)
- Join date (YouTube, scraped from /about page)
- Country (YouTube, scraped from /about page)
- Session message count
- Nickname and note if set
- Action buttons: "Chat History" and "Open Channel"

**Text selection:** All text labels support mouse selection. Ctrl+C copies selected text, right-click provides Copy and Copy All options.

**Hover trigger:** User card appears on 400ms hover over a username (configurable via gear menu toggle "User Card on Hover"). Hovering a different username auto-closes the previous card.

**Async fetch:** `_CardFetchThread` runs an event loop to fetch user info in parallel. For Twitch: createdAt, profileImageURL, bio, followers, followedAt via GraphQL, profile image bytes, and pronouns from pronouns.alejo.io. For YouTube: avatar, bio, subscriber count, join date, and country scraped from the channel's /about page.

---

## In-Chat Search Predicates

`ChatSearchMixin` (`gui/chat/search_mixin.py`) provides Ctrl+F search with predicate support.

**Predicates:**
- `from:username` — filter by display name (case-insensitive partial match)
- `has:link` — messages containing `http://` or `https://`
- `has:emote` — messages with emote positions
- `is:sub` — user has subscriber badge
- `is:mod` — user has moderator badge
- `is:first` — first-time chatter message
- `is:system` — system messages (USERNOTICE)
- `is:action` — /me action messages
- `is:hype` — Hype Chat (paid pinned) messages

Predicates can be combined with plain text: `from:user hello` matches messages from "user" containing "hello".

---

## Emote Picker

`EmotePickerWidget` (`gui/chat/emote_picker.py`) — resizable popup with searchable emote grid.

- Activated via smiley button or Ctrl+E shortcut
- Emotes grouped by provider tabs, ordered: platform first (Twitch, Kick), then third-party alphabetically (7TV, BTTV, FFZ)
- Within each tab, channel-specific emotes appear first with a "Channel" label, followed by a separator line and "Global" emotes
- Sub-only channel emotes (Twitch/Kick) are greyed out with 35% opacity and "Subscribe to use" tooltip if the user isn't subscribed
- Deferred tab building: first tab loads immediately, remaining tabs load via timer for fast popup display
- Click an emote to insert its name at the cursor position
- Search bar filters emotes by name across all providers
- **Filter dropdown**: "All", "Animated", "Static" — filters by emote type using `cache.has_animation_data()`. Combines with search text.
- Emote metadata refreshes when closing and reopening a chat (images remain cached on disk)

### Animated Emotes in Picker

Emotes that support animation (GIF/WEBP) play their animation frames directly in the picker grid:

- `_detect_animated_buttons()` scans all buttons on open and identifies emotes with animation data
- `_on_gif_tick()` advances frames only for buttons visible in the scroll viewport (CPU-conscious)
- Frame selection respects per-frame delays via `_pick_frame()`
- GIF timer connects on show, disconnects on hide to avoid unnecessary work
- `_gif_connected` flag prevents duplicate signal connections

### Priority Downloads for Missing Emotes

When the picker opens, `_request_missing_emotes()` triggers downloads for any emotes not yet cached:

- Channel-specific emotes use `DOWNLOAD_PRIORITY_HIGH`
- Global emotes use `DOWNLOAD_PRIORITY_LOW`
- Uses `ImageSet.prefetch()` which checks `has_in_memory` and `is_pending` to skip already-loaded emotes

### Late-Arriving Animation Detection

Third-party emotes (7TV, BTTV, FFZ) may not be downloaded when the picker first opens. The `refresh_icons()` method handles this:

- Called by `_do_emote_repaint()` when `emote_cache_updated` fires after downloads complete
- When setting a new icon, checks `has_animation_data()` for the newly-loaded emote
- If animated, appends to `_animated_buttons` and requests animation frames
- Connects the GIF timer if not already connected

---

## Link Tooltip Previews

`LinkPreviewCache` (`gui/chat/link_preview.py`) — provides page title tooltips on URL hover.

- `LinkPreviewWorker` (QThread) fetches first 16KB of HTML, extracts `<title>` via regex
- LRU cache of 200 entries, deduplicates in-flight requests
- Shows "Loading..." while fetching, then "Page Title\ndomain.com"

---

## Authentication

### Twitch OAuth

Uses implicit flow:
1. Open browser to Twitch auth URL
2. User authorizes
3. Redirect to local OAuth server
4. Extract token from URL fragment
5. Store token in settings

### Kick OAuth 2.1 + PKCE

Secure flow:
1. Generate PKCE code_verifier and code_challenge
2. Open browser to Kick auth URL with challenge
3. User authorizes
4. Redirect to local OAuth server with auth code
5. Exchange code + verifier for token
6. Store token (with refresh token) in settings

**Auto-refresh:** When token expires (401 response), automatically refresh using refresh token.

### YouTube Cookies

No OAuth - uses browser cookies imported manually or from browser.

**Auto-refresh:** When cookies are imported via "Import from Browser", the app remembers the browser ID (stored in `YouTubeSettings.cookie_browser`). If expired cookies are detected on connect, `CookieRefreshWorker` headlessly re-extracts from the same browser via `extract_cookies_headless()`. Controlled by `YouTubeSettings.cookie_auto_refresh` (default: enabled). The auto-refresh guard (`_yt_cookie_auto_refresh_attempted`) is one-shot per session to prevent infinite loops when the browser itself has expired cookies.

---

## Data Models

### ChatMessage (`chat/models.py`)

```python
@dataclass
class ChatMessage:
    id: str
    user: ChatUser
    content: str
    timestamp: datetime
    emotes: list[ChatEmote]
    badges: list[ChatBadge]
    is_action: bool = False
    is_system: bool = False
    reply_parent_msg_id: str = ""
    reply_parent_display_name: str = ""
    reply_parent_text: str = ""
    is_whisper: bool = False
    whisper_target: str | None = None
    # ... more fields for special messages
```

### ChatUser

```python
@dataclass
class ChatUser:
    id: str
    name: str
    display_name: str
    color: Optional[str] = None
```

### ChatEmote

```python
@dataclass
class ChatEmote:
    id: str
    name: str
    url: str
    provider: str  # "twitch", "7tv", "bttv", "ffz"
    start: int     # Position in message
    end: int
```

---

## Hype Train Banner

`DismissibleBanner` in `chat_widget.py` displays a purple-themed banner when a Twitch Hype Train is active.

### EventSub Integration

Hype Train events are received via EventSub WebSocket. The manager subscribes to Hype Train events per Twitch channel using the broadcaster ID obtained from the IRC ROOMSTATE message on channel join.

**Subscribed events:**
- `channel.hype_train.begin` — Train started
- `channel.hype_train.progress` — Level/progress updated
- `channel.hype_train.end` — Train ended

No special OAuth scopes are required for these subscriptions.

### Banner Display

- Purple background theme matching Twitch Hype Train branding
- Shows current level indicator (e.g., "Level 3")
- Animated progress bar showing progress toward the next level
- Countdown timer showing remaining time
- Dismiss button to hide the banner manually
- Auto-hides when the Hype Train ends

---

## Raid Banner

Orange-themed banner shown when a Twitch channel receives a raid.

### Detection

Raids are detected via `USERNOTICE` IRC messages with `msg-id=raid` tag. The `msg-param-viewerCount` tag provides the viewer count. `ChatMessage` fields `is_raid` and `raid_viewer_count` are set accordingly.

### Banner Display

- Orange background theme (colors from active theme)
- Shows raider name and viewer count
- Live countdown timer showing "(Ns remaining)" updated every second
- Dismiss button to hide manually
- Auto-hides after 120 seconds (2 minutes)

### Desktop Notification

When `raid_notifications_enabled` is `True` in notification settings, a desktop notification is also sent via `send_raid_notification_sync()`.

---

## Chat Log Store

`chat/chat_log_store.py` provides persistent per-channel chat logging.

### Storage

- Path: `~/.local/share/livestream-list-qt/chat_logs/{channel_key}/{YYYY-MM-DD}.jsonl`
- Formats: JSONL (default, supports history loading) or plain text
- Buffered writes: flushes at 50 messages or every 5 seconds

### Disk Rotation

`enforce_disk_limit()` scans all channel log directories and deletes the oldest files globally when total usage exceeds `max_disk_mb` (default 100 MB). Runs every 60 seconds.

### History Loading

`load_recent_history()` reads from the most recent JSONL files and returns the last N messages (configurable, default 100). Called when opening a chat channel if enabled in settings.

---

## Pop-out Windows

Right-click a tab to pop it out into a standalone window:

1. Create new `QMainWindow`
2. Move `ChatWidget` from tab to new window
3. Window title shows channel name
4. Closing window returns tab (optional)

---

## Known Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Duplicate Kick messages | Local echo + server echo | Don't use local echo for Kick |
| Wrong platform auth update | Handler applies to all widgets | Check widget's platform before updating |
| High memory with busy chat | Message accumulation | Limit max messages in settings |

---

## See Also

- [[Architecture]] - Overall app structure
- [[API-Clients]] - Platform API details
- [[Chat]] - User documentation
