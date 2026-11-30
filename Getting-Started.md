# Getting Started

This guide will help you set up Livestream List and start monitoring your favorite streamers.

---

## First Launch

When you first launch the app, the window says **No channels yet** and offers two buttons:

- **Add a Channel...** - add one channel by pasting its link or typing its name
- **Import Followed Channels...** - opens Preferences > Accounts, where you log in and import the channels you already follow

---

## Adding Your First Channel

1. Click **Add a Channel...**, the **+** button in the toolbar, or press **Ctrl+N**
2. The Add Channel dialog opens
3. Paste a channel URL (e.g., `https://twitch.tv/shroud`)
   - The platform is auto-detected from the URL
   - If you have a URL in your clipboard, it's auto-pasted
4. Click **Add Channel** (or press **Enter**)

The dialog stays open and tells you what happened ("Added ...", already in your list, or not found), so you can add the next channel right away. Click **Close** when you are done.

The channel appears in your list. If it's currently live, you'll see viewer count and stream title.

---

## Refreshing

Click the **Refresh** button or press **Ctrl+R** / **F5** to update all channel statuses.

The app automatically refreshes periodically in the background (every 60 seconds by default; change it in Preferences > General).

If a platform cannot be reached, the status bar says which one ("Could not update ... Showing last known status.") and the list keeps what it knew. A channel that was live stays shown as live until three checks in a row have failed.

---

## Watching a Stream

When a channel is live:

1. **Double-click** the channel row
2. The stream launches in your configured player (mpv by default)
3. A "Playing" indicator appears with a stop button

If Streamlink or the video player cannot be found, a **Can't Start Playback** message says which program is missing and offers **Open Playback Preferences**. See [[Streamlink]] for setup.

You can also play a channel the list shows as offline (it may have gone live since the last refresh): the app asks first, and **Play Anyway** tries it.

---

## Opening Chat

Click the **chat icon** on any live channel to open chat.

By default, this opens the built-in chat window. You can switch to browser chat in Preferences > Chat.

---

## System Tray

The app shows an icon in your system tray.

- **Click** the tray icon to bring the window back
- **Right-click** for a menu: Open Livestream List (Qt), Notifications (on/off), Recent Notifications..., Quit

### First Close Behavior

The first time you close the window, you'll be asked whether to keep Livestream List running:

- **Keep Running** - Closing the window minimizes it instead, so you still get notifications. Quit with File > Quit (**Ctrl+Q**) or from the tray icon.
- **Quit** - Closing the window closes the app completely
- **Cancel** - Leave the window open

You can change this later in Preferences > General ("Keep running (minimized) when the window is closed").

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
