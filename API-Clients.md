# API Clients

This page documents how Livestream List interacts with streaming platform APIs.

---

## Overview

Each platform has different API availability:

| Platform | Live Status | Chat Read | Chat Send | Follow Import |
|----------|-------------|-----------|-----------|---------------|
| Twitch | Helix + GraphQL | IRC WebSocket | IRC WebSocket + Helix API | Helix API |
| YouTube | yt-dlp | Polling | Internal API | No |
| Kick | REST API | Pusher WebSocket | Public API | No |
| Chaturbate | REST API (bulk + individual) | WebSocket + QWebEngine | QWebEngine (session cookies) | Web scraping (session cookies) |

---

## Twitch

### Helix API (Authenticated)

Used for authenticated operations:
- Import followed channels
- Get user information

Requires OAuth token from user login.

### GraphQL (Unauthenticated)

Used for public data without authentication:
- Check live status
- Get stream information
- Get viewer counts

**Key advantage:** Works without user login, enabling live detection for all users.

### Batched Queries

Live status is batched through the plural `users(logins:)` field:
- Up to 100 channels per request, with the logins passed as GraphQL variables
- Results come back in request order, with `null` for logins that no longer exist (banned, renamed, deleted)

```python
# Batch query structure
query = """
query GetStreamsBatch($logins: [String!]) {
  users(logins: $logins) { id login stream { ... } lastBroadcast { startedAt } }
}
"""
variables = {"logins": ["channel1", "channel2", ...]}
```

**Do not batch with aliases** (`u0: user(login: "a") u1: user(login: "b") ...`). Since 2026-10-07 Twitch rejects any query with more than 15 root field aliases with HTTP 400 (`The number of root field aliases N exceeds the root field aliases limit allowed (15)`). Versions before v1.11.4 batched 35 aliases per request and every Twitch channel showed as offline.

### Chat: IRC WebSocket

Twitch chat uses IRC protocol over WebSocket:
- Connection: `wss://irc-ws.chat.twitch.tv`
- Handles: PRIVMSG, USERNOTICE, CLEARCHAT, CLEARMSG
- OAuth token required for sending

### EventSub WebSocket

Used for real-time event subscriptions:
- **Whispers**: `user.whisper.message` event type for receiving direct messages

### Helix API Endpoints

Additional Helix endpoints used:
- `POST /helix/whispers` — Send whisper/DM messages
- `GET /helix/chat/badges/global` + `GET /helix/chat/badges` — Fetch global and channel badges
- `GET /helix/chat/emotes/user` — Fetch user's subscriber emotes from other channels (requires `user:read:emotes` scope)

### Recent Messages API

On channel join, recent chat history is loaded from the third-party robotty.de API:
```
GET https://recent-messages.robotty.de/api/v2/recent-messages/{channel}?limit=50
```

Messages are parsed through the same IRC handler as live messages.

---

## YouTube

### Live Detection: yt-dlp

YouTube doesn't provide a public live status API. The app uses yt-dlp:

```bash
yt-dlp --dump-json --no-download <channel_url>
```

This extracts stream information if the channel is live.

**Limitations:**
- Slower than direct API calls (~1-2s per channel)
- Batch size limited to 5 channels
- May miss private/unlisted streams

### Chat

YouTube chat uses polling + internal API:
- **Reading:** Polls live chat endpoint
- **Sending:** Uses internal YouTube API with browser cookies

### Authentication

YouTube doesn't support OAuth for third-party apps. Browser cookies are required:
- SID, HSID, SSID, APISID, SAPISID

See [YouTube Cookies Setup](https://github.com/mkeguy106/livestream.list.qt/blob/main/docs/youtube-cookies.md).

---

## Kick

### REST API

Kick provides a straightforward REST API:
- Live status: `GET https://kick.com/api/v2/channels/{channel}`
- Stream info included in channel response

### Stream Duration

**Important:** Use `start_time` field (not `created_at`) for stream duration. The `start_time` is when the stream actually started.

```python
# Correct
start = datetime.fromisoformat(data["start_time"]).replace(tzinfo=timezone.utc)

# Wrong - this is when the VOD was created
created = data["created_at"]  # Don't use for duration
```

### Chat: Pusher WebSocket

Reading chat uses Pusher protocol:
- Connection: `wss://ws-us2.pusher.com`
- Subscribe to channel-specific chat room
- Receives all chat events in real-time

### Sending Messages: Public API

Sending requires OAuth authentication:
- Endpoint: `POST https://api.kick.com/public/v1/chat`
- OAuth 2.1 + PKCE flow
- Requires `chat:write` and `user:read` scopes

### OAuth Details

```python
DEFAULT_KICK_CLIENT_ID = "..."  # Hardcoded app credentials
DEFAULT_KICK_SECRET = "..."

# Redirect URI
REDIRECT_URI = "http://localhost:65432/redirect"

# Scopes
SCOPES = ["chat:write", "user:read"]
```

**Note:** Kick echoes your sent messages back via WebSocket, unlike Twitch. Don't implement local echo.

---

## Chaturbate

### REST API

Chaturbate provides two main endpoints:

**Individual channel status (public, no auth):**
```
GET https://chaturbate.com/api/chatvideocontext/{username}/
```

Returns `room_status`, `num_viewers`, `room_title`, HLS stream URL, and WebSocket chat credentials (`wschat_host`, `chat_username`, `chat_password`).

**Bulk followed channels (requires session cookies):**
```
GET https://chaturbate.com/api/ts/roomlist/room-list/?follow=true&limit=90&offset=0
```

Returns all online followed rooms in a paginated response. Requires `sessionid` cookie from QWebEngine login. This is the primary monitoring method — typically 1-2 requests for all followed channels.

**Fallback:** when the bulk API can't be used (not logged in, or the bulk request fails or times out), each channel is checked through the individual endpoint, 6 requests at a time. That takes ~2.5s for ~100 channels. Before v1.11.6 these checks ran one at a time with a 2s pause between them, about 4 minutes for 100 channels. Every platform's refresh waits for the slowest one, so the whole list stopped updating for that time.

### Authentication

No OAuth. Django session/cookie-based. Session cookies are obtained via QWebEngine login in Preferences > Accounts. The shared `QWebEngineProfile` ("chaturbate_chat") persists cookies to disk.

**Cookie management pitfall:** QWebEngine fires `cookieRemoved` then `cookieAdded` when rotating cookies. The `_on_cookie_removed` handler must NOT remove from `_tracked_cookies` to prevent the API client from losing the `sessionid` cookie between refresh cycles.

### Chat: WebSocket

Native chat uses WebSocket protocol:
- Connection: `wss://{wschat_host}/{3_random_digits}/{8_random_alphanum}/websocket`
- Credentials obtained from `/api/chatvideocontext/` response
- Events: `room_message`, `receive_tip`, `room_count`, `kick`

### Chat: Embedded QWebEngineView

The primary chat mode embeds the Chaturbate room page in a QWebEngineView and injects CSS/JS to isolate just the chat panel (`#ChatTabContainer`). The DOM isolation uses `data-llqt-*` attributes and hides everything outside the chat hierarchy.

### Follow Import

Followed channels are imported by scraping `https://chaturbate.com/followed-cams/` with session cookies via aiohttp, parsing the HTML to extract usernames.

### Playback

Chaturbate URLs work with yt-dlp out of the box. Default launch method is yt-dlp.

---

## Base Client

All API clients inherit from `BaseAPIClient` (`api/base.py`):

```python
class BaseAPIClient(ABC):
    @abstractmethod
    async def get_channel_info(self, channel_id: str) -> Optional[Channel]:
        pass

    @abstractmethod
    async def get_livestream(self, channel: Channel) -> Optional[Livestream]:
        pass
```

### Retry Logic

Base client provides retry with exponential backoff:
- Max retries: 3
- Backoff factor: 2
- Handles transient network errors

### Session Management

Sessions are created lazily and must be reset when switching event loops:

```python
@property
async def session(self):
    if self._session is None:
        self._session = aiohttp.ClientSession()
    return self._session
```

---

## Rate Limiting

### Twitch

Helix API has generous limits for authenticated requests. GraphQL has no official limits but should be used reasonably.

### YouTube

yt-dlp doesn't have rate limits, but each call is slow. Batch size is limited to 5.

### Kick

Kick may rate limit aggressive requests. The app handles this with automatic retries.

### Chaturbate

The bulk endpoint needs 1-2 requests per refresh. The individual-endpoint fallback runs at most 6 requests at once; at that rate 107 channels were measured to return no 429s. A 429 is retried with backoff, holding its slot while it waits.

---

## Error Handling

### Network Errors

```python
try:
    async with session.get(url) as response:
        return await response.json()
except aiohttp.ClientError as e:
    logger.error(f"Network error: {e}")
    return None
```

### API Errors

- 401: Token expired, trigger re-auth
- 404: Channel not found
- 429: Rate limited, backoff and retry
- 5xx: Server error, retry

---

## Adding a New Platform

To add support for a new streaming platform (see `api/chaturbate.py` for a recent example):

1. Create client in `api/newplatform.py`
2. Inherit from `BaseAPIClient`
3. Implement `get_channel_info()` and `get_livestream()`
4. Add to `StreamPlatform` enum in `core/models.py`
5. Register in `StreamMonitor._clients`
6. Add platform color/icon in `gui/stream_list/stream_delegate.py` and `gui/theme.py`
7. Add to platform filter in `gui/main_window.py` and `gui/dialogs/add_channel.py`
8. (Optional) Add chat connection in `chat/connections/`
9. (Optional) Add QWebEngine chat widget in `gui/chat/`

---

## See Also

- [[Architecture]] - Overall app structure
- [[Chat-System]] - Chat implementation details
- [[Contributing]] - Development guide
