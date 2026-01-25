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
message_received = Signal(str, ChatMessage)  # channel_key, message
connection_status = Signal(str, str)         # channel_key, status
emotes_loaded = Signal(str, dict)            # channel_key, emotes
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

Uses polling for reading, internal API for sending.

Requires browser cookies for any functionality.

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
[badge1][badge2] Username: [emote] text [emote] more text
```

All elements are positioned manually using `QPainter` for precise control.

---

## Emotes

### Supported Providers

| Provider | Type | Scope |
|----------|------|-------|
| Twitch | Native | Global + Channel |
| Kick | Native | Global + Channel |
| 7TV | Third-party | Global + Channel |
| BTTV | Third-party | Global + Channel |
| FFZ | Third-party | Global + Channel |

### Loading Flow

1. User opens chat for channel
2. `ChatManager` triggers emote loading
3. `EmoteLoader` fetches from each enabled provider
4. Emotes stored in `EmoteCache`
5. `emotes_loaded` signal notifies ChatWidget

### EmoteCache (`chat/emotes/cache.py`)

Shared pixmap dictionary for all loaded emotes:

```python
class EmoteCache:
    _emotes: dict[str, QPixmap] = {}

    @classmethod
    def get(cls, emote_id: str) -> Optional[QPixmap]:
        return cls._emotes.get(emote_id)

    @classmethod
    def set(cls, emote_id: str, pixmap: QPixmap):
        cls._emotes[emote_id] = pixmap
```

Pixmaps are cached in memory for fast rendering.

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

### Loading

Badges load alongside emotes from the platform's badge API.

### Rendering

Badges appear before username, rendered as small inline images.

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
