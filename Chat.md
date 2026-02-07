# Chat

Livestream List provides two ways to participate in stream chat: a built-in chat client and browser-based chat.

---

## Built-in Chat (Recommended)

The built-in chat client offers a native experience with full emote and badge support.

### Opening Chat

Click the **chat icon** on any live channel, or right-click and select **Open Chat**.

### Interface

- **Tabbed window** - Multiple channels in one window
- **Pop-out tabs** - Right-click a tab and select "Pop Out" to create a standalone window
- **Tab colors** - Right-click a tab to set a custom color

### Emotes

The built-in chat supports emotes from multiple providers:

| Provider | Description |
|----------|-------------|
| **Twitch** | Native Twitch emotes |
| **Kick** | Native Kick emotes |
| **7TV** | Third-party emotes (channel + global) |
| **BTTV** | BetterTTV emotes (channel + global) |
| **FFZ** | FrankerFaceZ emotes (channel + global) |

Configure which providers to use in Preferences > Chat.

### Tab-Completion

Type the beginning of an emote name and press **Tab** to complete it.

Example: Type `Kappa` then **Tab** to insert the Kappa emote.

### Tooltips

Hover over emotes and badges to see:
- Emote/badge name
- Provider (Twitch, 7TV, BTTV, etc.)

### Replying to Messages

Right-click a message and select **Reply** to reply with threading:
- A visual indicator shows the parent message above your reply
- Press **Escape** to cancel a pending reply
- Recipients see your reply linked to the original message

### @Mention Autocomplete

Type **@** followed by letters to see a list of usernames from the current chat. Select a user to insert their @mention.

### @Mention Highlighting

When someone mentions your username:
- The message is highlighted with a colored background and accent bar
- The chat tab flashes to get your attention (auto-stops after 60 seconds)
- Flashing stops when you focus the tab

### Conversation View

Click on an **@mention** or a **reply** indicator to open the conversation view, which shows the back-and-forth messages between participants in context.

### Whispers / Direct Messages (Twitch)

Send and receive Twitch whispers (DMs) directly in the app:
- Incoming whispers appear in a dedicated whisper tab
- Conversations are persisted between sessions
- Requires Twitch OAuth login

### Spellcheck

Real-time spellcheck underlines misspelled words as you type:
- Right-click underlined words for correction suggestions
- Add words to your custom dictionary
- Custom dictionary is stored in the app's data directory

### Scroll Pause

In busy channels, scrolling up pauses the chat feed so you can read:
- New messages continue to arrive but the view stays put
- Auto-resumes scrolling after 5 minutes of inactivity
- Click "Scroll to bottom" or scroll down to resume

### Recent Chat History (Twitch)

When joining a Twitch channel, the last ~50 messages are loaded automatically so you see chat context immediately.

### User Interactions

- **Click username** - View the user's chat history in the channel
- **Right-click username** - Menu with options:
  - Block user (hides their messages)
  - Open channel (if they stream)

### Alerts

The chat displays special events with themed styling:

- **Subscriptions** - New sub and resub messages
- **Gift subs** - Gift subscription events
- **Raids** - Incoming raid notifications
- **Hype Chat** (Twitch) - Paid pinned messages appear as a banner at the top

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

### YouTube Authentication

YouTube chat requires browser cookies. See [YouTube Cookies Setup](https://github.com/mkeguy106/livestream.list.qt/blob/main/docs/youtube-cookies.md) for instructions.

**Note:** YouTube subscriber-only chats have limitations. See [[Known-Issues#youtube-subscriber-only-chat-restrictions]].

---

## Chat Settings

Configure chat in **Preferences > Chat**:

| Setting | Description |
|---------|-------------|
| **Font size** | Text size in chat (8-24pt) |
| **Show timestamps** | Display time for each message |
| **Emote providers** | Which emote sources to load (7TV, BTTV, FFZ) |
| **Show badges** | Display user badges (sub, mod, VIP) |
| **Show colors** | Use username colors |
| **Max messages** | Limit messages to reduce memory usage |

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

---

## Tips

### Reduce Memory Usage

If chat uses too much memory, reduce **Max messages** in Preferences > Chat. Messages beyond this limit are removed from the display.

### Multiple Channels

The tabbed interface lets you monitor multiple chats simultaneously. Pop out tabs for important channels to keep them visible.

### Emote Loading

Emotes are loaded per-channel when you join. Large emote sets may take a moment to fully load.
