# Getting Started

This guide will help you set up Livestream List and start monitoring your favorite streamers.

---

## First Launch

When you first launch the app, you'll see an empty channel list. Let's add some channels!

---

## Adding Your First Channel

1. Click the **+** button in the toolbar, or press **Ctrl+N**
2. The Add Channel dialog opens
3. Paste a channel URL (e.g., `https://twitch.tv/shroud`)
   - The platform is auto-detected from the URL
   - If you have a URL in your clipboard, it's auto-pasted
4. Click **Add**

The channel appears in your list. If it's currently live, you'll see viewer count and stream title.

---

## Refreshing

Click the **Refresh** button or press **Ctrl+R** / **F5** to update all channel statuses.

The app automatically refreshes periodically in the background.

---

## Watching a Stream

When a channel is live:

1. **Double-click** the channel row
2. The stream launches in your configured player (mpv by default)
3. A "Playing" indicator appears with a stop button

If you haven't configured a player yet, see [[Streamlink]].

---

## Opening Chat

Click the **chat icon** on any live channel to open chat.

By default, this opens the built-in chat window. You can switch to browser chat in Preferences > Chat.

---

## System Tray

The app minimizes to your system tray.

- **Click** the tray icon to show/hide the window
- **Right-click** for quick access menu (Refresh, Preferences, Quit)

### First Close Behavior

The first time you close the window, you'll be asked:

- **Quit** - Close the app completely
- **Run in background** - Hide to tray, continue receiving notifications

You can change this later in Preferences > General.

---

## Notifications

When a channel goes live, you'll receive a desktop notification with:

- Channel name and platform
- Stream title
- **Watch** button to launch immediately

### Smart Notifications

- No notification flood when the app starts
- Only notifies when streams transition from offline to live

---

## Next Steps

- [[Adding-Channels]] - More ways to add channels (import follows, bulk add)
- [[Chat]] - Configure built-in or browser chat
- [[Streamlink]] - Set up your preferred player
- [[Preferences]] - Customize the app
