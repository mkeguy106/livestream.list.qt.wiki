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

**Key advantage:** Works without user login, enabling live detection for all users. The monitor asks each client `ready_for_status()` before a refresh, and the Twitch client always answers `True`: an expired Twitch login must never make every Twitch channel show as offline. Do not gate status lookups on `is_authorized()`.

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

Messages are parsed through the same IRC handler as live messages. Because the service is a third party, its lines are filtered first: only `PRIVMSG` lines for the joined channel are kept, and `pinned-chat-*` tags are dropped.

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
- Connection: `wss://ws-{cluster}.pusher.com/app/{key}`
- The app key and cluster are fetched at connect time from Kick's realtime descriptor (`POST https://web.kick.com/api/v1/realtime/connection`, accepting only the `pusher` provider). `PUSHER_APP_KEY` / `PUSHER_CLUSTER` in `chat/connections/kick.py` are the fallback.
- Subscribe to channel-specific chat room
- Receives all chat events in real-time
- Any first frame other than `pusher:connection_established` is logged as a handshake failure (Pusher answers a retired key with `pusher:error` 4001)
- The channel info is fetched once per connection even when a chatroom id is passed in: it is the only source of the broadcaster's user id, without which nothing can be sent

### Sending Messages: Public API

Sending requires OAuth authentication:
- Endpoint: `POST https://api.kick.com/public/v1/chat`
- OAuth 2.1 + PKCE flow
- Requires `chat:write` and `user:read` scopes
- A reply names its parent in the `reply_to_message_id` field (a UUID string)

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

**Token refresh:** Every Kick chat has its own thread, and they all find the token expired together after a sleep. Kick replaces the refresh token on use, so refreshes are serialised across connections by `_REFRESH_GUARD` in `chat/connections/kick.py`; a connection that waited takes the token the first one stored.

**Callback server:** The local callback server (`api/oauth_server.py`) refuses a callback whose `state` is not the pending login's and keeps waiting, so a stale browser tab cannot cancel a login in progress.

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

**The bulk list is only used with a real login.** Any visit to the site leaves anonymous cookies behind, and without a valid session the endpoint ignores `follow=true` and answers with every room on the site. So the bulk request is skipped unless a `sessionid` cookie is present, and a first page that contains `is_following: false` rows or reports a huge `total_count` (an expired session) is abandoned for the per-channel fallback.

**Rooms the account does not follow.** The followed list says nothing about a room the logged-in account does not follow (for example one added by URL). Channels not known to be followed (not imported from the follow list, and not yet seen in it this session) are checked through the individual endpoint. One that answers plainly offline is asked again at most every `UNFOLLOWED_RECHECK_SECONDS` (5 minutes, at a random point in the second half of that window); anything else (live, a private show, a failed request) is asked about again on the next refresh.

**Private shows.** The bulk API reports private rooms as online, so live channels are verified through the individual endpoint's `room_status` during the refresh.

**Fallback:** when the bulk API can't be used (not logged in, or the bulk request fails or times out), each channel is checked through the individual endpoint, `INDIVIDUAL_CONCURRENCY` (6) requests at a time. That takes ~2.5s for ~100 channels. Before v1.11.6 these checks ran one at a time with a 2s pause between them, about 4 minutes for 100 channels, and the whole list stopped updating for that time. Never add fixed sleeps to a platform's refresh path.

### Authentication

No OAuth. Django session/cookie-based. Session cookies are obtained via QWebEngine login in Preferences > Accounts. The shared `QWebEngineProfile` ("chaturbate_chat") persists cookies to disk.

**Cookie management pitfall:** QWebEngine fires `cookieRemoved` then `cookieAdded` when rotating cookies. `CookieTracker` (`gui/chat/youtube_web_chat.py`, shared by the YouTube and Chaturbate web profiles) only honours a removal after a 5 second grace period, so rotation never drops the session while a real logout or expiry still does. Cookies are keyed by (domain, name) and matched by exact host or dot-suffix, never by substring.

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

Since 2026-12-11 the video CDN (`*.live.mmcdn.com`) answers `403` with `x-reason: w3: Forbidden` to every request (master playlist, per-quality playlists, segments) unless the TLS handshake looks like a browser's and `Referer`/`Origin` are `https://chaturbate.com`. Headers alone do not pass, and neither yt-dlp, streamlink (no Chaturbate plugin) nor ffmpeg can produce the handshake (yt-dlp issue #18231).

Playback therefore goes through `core/chaturbate_relay.py`:

- `ChaturbateRelay.open(room, key)` reads `hls_source` from `/api/chatvideocontext/{room}/` and fetches that master playlist **once** (its token is single-use; the per-quality playlists and segments are reusable from any connection). It returns `http://127.0.0.1:<port>/<session id>/master.m3u8` for the player.
- Every request goes through curl_cffi with `impersonate="chrome"`; sessions are pooled because they are not thread-safe.
- Playlists are rewritten so their links point back at the relay; segments pass through unchanged.
- It is not an open proxy: it binds 127.0.0.1, session ids are unguessable, and a session only forwards to the CDN host named for it.
- A session lives while its player runs, ends at once when the user stops the stream, and ends 60 s after the last request once the player process has exited (players such as umpv hand the URL to a running instance and exit).

The `chaturbate_launch_method` setting is no longer read; it is kept so older settings files load.

---

## Base Client

All API clients inherit from `BaseApiClient` (`api/base.py`):

```python
class BaseApiClient(ABC):
    @abstractmethod
    async def get_channel_info(self, channel_id: str) -> Channel | None: ...

    @abstractmethod
    async def get_livestream(self, channel: Channel) -> Livestream: ...

    @abstractmethod
    async def get_livestreams(self, channels: list[Channel]) -> list[Livestream]: ...

    async def ready_for_status(self) -> bool: ...
```

### Retry Logic

Base client provides retry with exponential backoff:
- Max retries: 3
- Backoff factor: 2
- Handles transient network errors
- Retries are for one flaky request, not for a platform that is down: after `RETRY_EXHAUSTED_LIMIT` (3) operations in a row have used up every retry, later ones get a single attempt until something succeeds

### Session Management

Each client keeps **one aiohttp session per event loop**. The clients are shared by every `AsyncWorker` thread, each running its own loop, and a session only works on the loop that created it:

```python
@property
def session(self) -> aiohttp.ClientSession:
    loop = asyncio.get_running_loop()
    with self._sessions_lock:
        entry = self._loop_sessions.get(loop)
        if entry is not None and not entry[1].closed:
            return entry[1]
        session = aiohttp.ClientSession(...)
        self._loop_sessions[loop] = (threading.get_ident(), session)
        return session
```

`reset_session()` forgets only the sessions created on the calling thread (plus any whose loop has since been closed), and `close()` closes only the running loop's session, so one worker can never break another worker's requests.

### Refresh

`StreamMonitor.refresh()` queries every platform concurrently and applies each platform's results as soon as it answers, so a slow platform delays only itself. Each platform has a generous deadline (`platform_deadline()`: 120s, or 0.5s per channel if larger) as a backstop against hangs.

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

**A status lookup that could not ask must say so.** `get_livestream()` / `get_livestreams()` return a `Livestream` with `error_message` set (use `describe_error()` from `api/base.py`, which is never empty) when the platform could not be asked, not a bare `live=False`. The monitor treats a result with an error as a failed poll: a live channel keeps its state and is shown offline only after `FAILED_POLL_OFFLINE_THRESHOLD` (3) failures in a row. A bare `live=False` would flip the channel offline at once and notify again when the next poll works.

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
3. Implement `get_channel_info()`, `get_livestream()` and `get_livestreams()`; give the platform its display name through `StreamPlatform.label`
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
