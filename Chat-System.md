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
    ├── ChatConnectionWorker (QThread)
    │   └── ChaturbateChatConnection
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
chat_disconnected = Signal(str)          # channel_key
chat_reconnecting = Signal(str, float)   # channel_key, delay before the next attempt
chat_reconnect_failed = Signal(str)      # channel_key, no further attempts
chat_error = Signal(str, str)            # channel_key, error_message (connection or send)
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
wss://ws-{cluster}.pusher.com/app/{key}
```

The app key and cluster are fetched at connect time from Kick's realtime descriptor (`POST https://web.kick.com/api/v1/realtime/connection`, accepting only the `pusher` provider), with `PUSHER_APP_KEY`/`PUSHER_CLUSTER` as the fallback. Offered `centrifugo` as well, Kick hands back Centrifugo, which this client doesn't speak. Any first frame other than `pusher:connection_established` is logged as a handshake failure.

Subscribe to: `chatrooms.{chatroom_id}.v2`

The channel info is always fetched once per connection, even when a chatroom id is passed in: it is the only source of the broadcaster's user id, without which nothing can be sent.

**Sending - Public API:**
```
POST https://api.kick.com/public/v1/chat
```

Requires OAuth 2.1 + PKCE authentication.

**Important:** Kick echoes sent messages via WebSocket. Don't implement local echo like Twitch needs.

### YouTube Embedded Chat (QWebEngineView)

YouTube chat uses an embedded QWebEngineView (`gui/chat/youtube_web_chat.py`) that loads YouTube's native popout chat URL. All reading, sending, and rendering are handled by YouTube's web UI.

**Architecture:**
- Shared persistent `QWebEngineProfile` ("youtube_chat") stores cookies to disk automatically
- `CookieTracker` follows the profile's `cookieAdded`/`cookieRemoved` signals (merged with what the profile's database already holds) for instant login status checks
- `YouTubeWebChatWidget` embeds the QWebEngineView with title and socials banners above it (matching native ChatWidget banners)
- Ctrl+scroll zoom is handled via an event filter on `focusProxy()` (installed after `loadFinished`) because Chromium's built-in zoom-out is broken

**Authentication:** Users sign into Google directly inside the app via `_YouTubeLoginWindow` — a persistent top-level QWidget (never destroyed) that opens the Google login page in the shared profile. The persistent profile means users stay logged in across app restarts.

**Wayland considerations:**
- The login window is never destroyed because destroying a QWebEngineView on Wayland corrupts the focus state (QTBUG-73321)
- The login window sets `ApplicationModal` to receive input while Preferences (also modal) is open
- Transient parent must be set via `windowHandle().setTransientParent()` BEFORE `show()` for correct stacking

### ChaturbateChatConnection (`chat/connections/chaturbate.py`)

Native WebSocket chat connection for Chaturbate.

**Connection:**
1. Fetch `/api/chatvideocontext/{channel_id}/` to get `wschat_host`, `chat_username`, `chat_password`
2. Connect to `wss://{wschat_host}/{random_3}/{random_8}/websocket`
3. Authenticate with provided credentials
4. Join room and enter message receive loop

**Message Types:**
- `room_message` — Regular chat messages (user, text, color, font, gender)
- `receive_tip` — Tip events (amount + message)
- `room_count` — Viewer count updates
- `kick` — User kicked from room

**Message Parsing:** Triple JSON decode: the raw websocket data needs multiple layers of JSON parsing.

### Chaturbate Embedded Chat (QWebEngineView)

Chaturbate chat uses an embedded QWebEngineView (`gui/chat/chaturbate_web_chat.py`) that loads the full room page and injects CSS/JS to isolate just the chat panel.

**Architecture:**
- Shared persistent `QWebEngineProfile` ("chaturbate_chat") stores cookies to disk (separate from YouTube's profile)
- Cookies are tracked by `CookieTracker` (`gui/chat/youtube_web_chat.py`, shared by both web profiles). QWebEngine fires remove+add when rotating cookies, so a removal is only honoured after a 5 second grace period: rotation never drops the `sessionid` the bulk API needs, while a real logout or expiry still does. Cookies are keyed by (domain, name) and matched by exact host or dot-suffix, never by substring
- DOM isolation via `_ISOLATE_CHAT_JS`: finds `#ChatTabContainer`, marks ancestors with `data-llqt-path`, hides everything else, makes chat fill the viewport
- `MutationObserver` on `document.body` tags dynamically added elements with `data-llqt-popup` to prevent hiding
- Native Qt overlay label covers the web view during loading to prevent flash of the full Chaturbate page
- Overlay is removed once DOM isolation succeeds (or after 30s safety timeout)
- Age gate dismissal runs before isolation attempt
- Isolation retries up to 5 times with 2s delays

**Keyboard input fix:** Chaturbate's JS has global `keydown`/`keypress` handlers on both `document` and `window` that intercept keyboard events and call `preventDefault()`. This blocks typing in the `contenteditable` chat input. The fix installs capture-phase `stopImmediatePropagation()` listeners on both `document` AND `window` for `keydown`, `keypress`, `keyup`, `beforeinput`, and `textInput` events. The Enter key is exempted so Chaturbate's send handler still works.

**Settings tab:** All four native tabs (CHAT, PM, USERS, SETTINGS) are available. The settings tab button is included in the `tabIds` array and has a click handler that uses multi-strategy matching (last child of `.window`, `#SettingsTab`, or class containing "settings") to find and display the settings content panel.

**Authentication:** Users sign in via `_ChaturbateLoginWindow` (persistent top-level QWidget, same pattern as YouTube). Navigates to `https://chaturbate.com/auth/login/`, detects login completion when URL navigates to main page.

**Cookie management:** Cookies from QWebEngine are used both for embedded chat and for the bulk API client (`api/chaturbate.py`). `get_chaturbate_cookie_string()` returns what `CookieTracker` holds: the profile's SQLite database merged with the changes seen in this run.

---

## ChatConnectionWorker

`QThread` wrapper (`chat/workers.py`) that runs a connection's async operations and reconnects it:

```python
class ChatConnectionWorker(QThread):
    reconnecting = Signal(float)   # delay in seconds before next attempt
    reconnect_failed = Signal()    # gave up: no further attempts will be made

    def __init__(self, connection, channel_id, parent=None, **kwargs):
        super().__init__(parent)
        self.connection = connection
        self.channel_id = channel_id

    def run(self):
        self._loop = asyncio.new_event_loop()
        asyncio.set_event_loop(self._loop)
        try:
            self._loop.run_until_complete(self._run_with_reconnect())
        finally:
            self._loop.close()
```

Each connection runs in its own thread with its own event loop.

### Connection Health

Neither Twitch IRC nor Pusher tells the client when a socket has silently died (suspend/resume, network switch).

- **Keepalive.** After `KEEPALIVE_IDLE` (60s) of silence the connection pings the server and treats no reply within `KEEPALIVE_PONG_TIMEOUT` (15s) as a dead socket (`BaseChatConnection._next_frame`).
- **Reconnect.** `ChatConnectionWorker` reconnects with exponential backoff (starting at 1s, doubling, capped at 60s, with jitter) and never gives up on its own. `reconnect_failed` only fires when the connection itself rules out retrying. The attempt counter starts over whenever a connection was established.
- **Reconnect now.** `request_immediate_reconnect()` wakes the backoff sleep; the chat widget's "Reconnect now" button calls it through the manager.
- **Failed sends.** A send that cannot go out (not connected, token dropped, a rejection NOTICE such as slow mode) is reported through `chat_error`, and the Twitch local echo is shown only after the write succeeded.
- **Widget side.** `ChatWidget` shows the status line (`set_disconnected`, `set_reconnecting`, `set_reconnect_failed`). Errors in the banner above the input time out after `ERROR_BANNER_DURATION_MS` and are cleared on reconnect or when a message of ours goes out; only the "not connected" notice stays until the chat is back. The manager batches messages, so the last batch before a drop can reach the widget after `disconnected`: `add_messages` only hides the connection status while not disconnected.
- **Quit.** `ChatManager.disconnect_all()` stops and waits for every thread parented to the manager, against one shared deadline. A `QThread` still running when its parent is destroyed aborts the process.

---

## Message Rendering

### ChatMessageDelegate (`gui/chat/message_delegate.py`)

Custom `QStyledItemDelegate` that renders:
- Username with color
- Badges (inline images)
- Message text with inline emotes
- Timestamps (optional)
- Special styling for alerts (subs, raids)
- Reply context with word-wrapped parent message text

### Stream Title Banner

The title banner shows stream title, viewer count, uptime, and category/game. The category is a clickable link for Twitch and Kick (opens category page in browser). `ClickableTitleLabel` uses `QTextDocument.documentLayout().anchorAt()` for link hit-testing because Qt's `linkActivated` signal doesn't fire reliably for `<a>` tags after `<br>` or inside styled `<span>` elements. Links open via `open_url()` (`core/urls.py`), which accepts only http(s) and launches the browser on a daemon thread to avoid blocking the UI.

### Untrusted Text

Everything shown in chat comes from strangers: message text, display names, titles, bios, emote names, social links. None of it may reach a `QLabel` or tooltip as rich text. Use `gui/safe_text.py` (`escape()`, `plain_tooltip()`, `safe_link()`, `set_plain_text()`) and never a bare `setText`/`setToolTip` with text from the network. See [[Architecture#untrusted-text-and-urls]].

### Layout

```
[badge1][badge2][notebook?] Username: [emote] text [emote] more text
```

The notebook icon is drawn inline (via QPainter) after platform badges when the user has an attached note. Hovering shows the note text as a tooltip.

All elements are positioned manually using `QPainter` for precise control.

All wrapping in the delegate goes through `_layout_words`, so paint, size hint and hit-testing cannot disagree. Row heights are cached per message and the cache key follows the display settings; `ChatWindow.relayout_all()` must be called when a display setting changes (Preferences reaches the chat window through `update_*` calls, not `settings_changed`).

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
- **Failed downloads recover**: a download blocked after repeated failures clears its pending mark and starts afresh when the 60s pause ends, and an undecodable cache file is deleted and fetched again, so an emote does not stay as text for the rest of the session after a network blip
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

Uses `metadata.original_message.id` for the parent message ID, and the `reply_to_message_id` field (a UUID string) in the `POST /public/v1/chat` API payload for sending replies.

### Rendering

The delegate renders a reply context block above the message showing the parent author and full text (word-wrapped, not truncated). Height is calculated via `QFontMetrics.boundingRect(TextWordWrap)` for accurate multi-line layout.

Clicking the reply context opens a `ConversationDialog` showing the full @mention conversation between the two users — not just the narrow reply chain. This collects all messages where user A mentions/replies to user B and vice versa.

### Reply Thread Popup

`ReplyThreadDialog` (`gui/chat/chat_widget.py`) shows the full reply thread (used as fallback when the replied-to user can't be determined):

- Collects the root message and all descendants (replies to replies) by walking `reply_parent_msg_id` chains
- Displays messages chronologically with full rendering (emotes, badges, timestamps)
- Live updates: new replies appear in real-time
- Supports Ctrl+F search, Ctrl+C copy, and Ctrl+Wheel font size

### Conversation Dialog

`ConversationDialog` (`gui/chat/chat_widget.py`) shows the full conversation between two users:

- Collects messages where user A @mentions or replies to user B, and vice versa
- Opened by clicking reply context or @mentions in chat
- Same rendering capabilities as ReplyThreadDialog (search, copy, font scaling)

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
2. For past words, `get_confident_correction()` is called (the decision itself is the pure `choose_confident_correction(word, suggestions)`, which unit-tests without a backend). Words the caret is currently inside are skipped (`caret_inside`)
3. **Confidence rule**: correct if an apostrophe expansion matches (dont→don't), only 1 suggestion exists, or the top suggestion is within Damerau-Levenshtein distance 1 (covers transpositions like teh→the), and only if the word is not capitalized (names) and the replacement is a single word. Apostrophe expansions are exempt from the capitalization rule
4. Confident corrections are applied with `setSelection()` + `insert()`, not `setText()`, so they go through the undo stack and Ctrl+Z reverts them. Python offsets are code points and Qt offsets are UTF-16 units, so positions are converted with `core/text_offsets.py` (they differ once the text contains an emoji)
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

**Async fetch:** The card's fetches (`UserCardFetchWorker`) run off the GUI thread through `BackgroundCalls`, so closing the tab while one is still running is harmless. For Twitch: createdAt, profileImageURL, bio, followers, followedAt via GraphQL, profile image bytes, and pronouns from pronouns.alejo.io. For YouTube: avatar, bio, subscriber count, join date, and country scraped from the channel's /about page.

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

- `fetch_title()` fetches the first 16KB of HTML and extracts `<title>` via regex. It refuses loopback, private and link-local addresses on every redirect hop, so a link in chat cannot make the app probe the local network
- Fetches run through `BackgroundCalls`: daemon threads that nothing owns, with the result delivered by signal and dropped if the widget is gone. A `QThread` parented to a chat widget would abort the process when the tab closes mid-fetch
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
5. Store token (in the system keyring when available, see `core/credential_store.py`)

### Kick OAuth 2.1 + PKCE

Secure flow:
1. Generate PKCE code_verifier and code_challenge
2. Open browser to Kick auth URL with challenge
3. User authorizes
4. Redirect to local OAuth server with auth code
5. Exchange code + verifier for token
6. Store token (with refresh token) in settings

**Auto-refresh:** When token expires (401 response), automatically refresh using refresh token. Kick replaces the refresh token on use and every Kick chat runs on its own thread, so refreshes are serialised across connections by `_REFRESH_GUARD` in `chat/connections/kick.py`; a connection that waited takes the token the first one stored.

**Callback server:** `api/oauth_server.py` refuses a callback whose `state` is not the pending login's and keeps waiting, so a stale browser tab cannot cancel a login.

### Chaturbate Session Cookies

No OAuth — uses Django session cookies via QWebEngine embedded browser. Users sign in at `https://chaturbate.com/auth/login/` inside the app. The `sessionid` cookie enables bulk API access and follow import. Cookies persist across app restarts via the shared `QWebEngineProfile`.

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
| Crash or runaway memory when a message, bio or emote name arrives | Network text reached a `QLabel` or tooltip as rich text | Use `gui/safe_text.py`, never a bare `setText`/`setToolTip` |
| `QThread: Destroyed while thread is still running` (exit 134) on closing a tab or quitting | A fetch thread was parented to a widget destroyed mid-run | `BackgroundCalls` for widget-scoped fetches; stop + wait for manager-owned threads in `disconnect_all()` |
| Kick chat reconnects every ~1s with no error | Retired Pusher app key; the `pusher:error` frame was ignored | Key and cluster come from Kick's realtime descriptor; ask it for `pusher` only |
| Autocorrect or a completer edits the wrong characters after an emoji | Code-point offsets passed to `QLineEdit.setSelection()` (UTF-16 units) | Convert with `core/text_offsets.py` at the Qt boundary |
| Autocorrect cannot be undone | `QLineEdit.setText()` clears the undo stack | `setSelection()` + `insert()` |
| Emote stays as text after a network blip | Download left marked pending after being blocked | Fixed in `EmoteCache`; a blocked download starts afresh after the 60s pause |
| Rows clipped or overlapping after changing font size or timestamps | Cached row heights not invalidated | Call `ChatWindow.relayout_all()` when a display setting changes |
| Reconnect status disappears while chat is still down | Last message batch arrives after `disconnected` | `add_messages` only hides the status while not disconnected |
| Message history (Up/Down) stuck on one line | Recalled text opened a completer popup, which takes Up/Down first | `ChatInput._recall()` dismisses the completers |
| Chaturbate session lost on cookie rotation | `cookieRemoved` then `cookieAdded` | `CookieTracker` honours a removal only after a 5 second grace period |

---

## See Also

- [[Architecture]] - Overall app structure
- [[API-Clients]] - Platform API details
- [[Chat]] - User documentation
