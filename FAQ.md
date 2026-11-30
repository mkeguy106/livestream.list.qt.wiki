# Frequently Asked Questions

---

## General

### What platforms are supported?

Livestream List supports four platforms:
- **Twitch** - Full support (API, chat, emotes)
- **YouTube** - Live detection via yt-dlp, embedded web chat
- **Kick** - Full support (API, chat with OAuth)
- **Chaturbate** - Full support (API, embedded web chat, follow import)

### Why is it called "Livestream List"?

The name comes from its purpose: maintaining a list of livestream channels you want to monitor. It was inspired by [Livestream.Monitor](https://github.com/laurencee/Livestream.Monitor) for Windows.

### Is this app open source?

Yes! The source code is available under GPL-2.0 at [GitHub](https://github.com/mkeguy106/livestream.list.qt).

---

## YouTube

### How do I log in to YouTube?

Go to **Preferences > Accounts > YouTube** and click **Log in**. A Google login window opens directly inside the app. Once logged in, your session persists across app restarts — no need to log in again.

### How does YouTube chat work?

YouTube chat uses an embedded web view (QWebEngineView) that loads YouTube's native popout chat page. Since it shares the same persistent browser profile as your sign-in, chat works automatically once you're logged in. This provides the full YouTube chat experience including emotes, Super Chats, and membership features.

### Do I need to log in again after restarting the app?

No. Your Google session is stored in a persistent browser profile on disk and survives app restarts. You only need to log in once.

### Why is YouTube channel detection slower?

YouTube doesn't have a public API for checking live status. The app uses yt-dlp to extract stream information, which is slower than direct API calls.

---

## Kick

### Why does Kick require OAuth?

Kick requires OAuth 2.1 authentication to send chat messages. This is their official API requirement for third-party applications.

### Why can't I import Kick follows?

Kick's API doesn't currently provide an endpoint to list followed channels. Follow import is available for Twitch, YouTube (subscriptions) and Chaturbate. Add Kick channels by name or link.

---

## Chaturbate

### How do I log in to Chaturbate?

Go to **Preferences > Accounts > Chaturbate** and click **Log in**. A Chaturbate login window opens directly inside the app. Once logged in, your session persists across app restarts.

### How does Chaturbate chat work?

Chaturbate chat uses an embedded web view (QWebEngineView) that loads the room page and isolates just the chat panel using CSS/JS injection. Since it shares the same persistent browser profile as your sign-in, chat works automatically once you're logged in.

### Can I import my followed channels from Chaturbate?

Yes. After logging in, click **Import Follows** in Preferences > Accounts > Chaturbate. All your followed channels are added to the app.

### Do I have to log in to Chaturbate to monitor channels?

No. Without a login each Chaturbate channel is checked individually. With a login, the rooms your account follows are checked together in one or two requests. Rooms in your list that the account does not follow are still checked individually, and one that was offline is checked again at most every 5 minutes, so it can take a few minutes to show as live.

### Why do my Chaturbate channels disappear after the first refresh?

This was a known bug where QWebEngine's cookie rotation (remove old + add new) caused the session cookie to be lost. It has been fixed — if you experience this, update to the latest version.

---

## Playback

### Can I use VLC instead of mpv?

Yes! Change **Player location** in Preferences > Playback to `vlc`.

### Can I use a different player?

Any video player that accepts stream URLs works. Set the full path in Preferences > Playback > Player location.

### Why does it say "Can't Start Playback"?

Streamlink or the video player could not be found. The message names the missing program and where it was looked for. Install it, or click **Open Playback Preferences** and set its location. See [[Troubleshooting#stream-wont-launch]].

### Can I play a channel that is shown as offline?

Yes. The list can be behind (the channel went live since the last refresh) or a check may have failed. Double-click the channel and choose **Play Anyway** when asked.

### What does the "A" button do?

It is auto-play. The **A** on a channel's row marks that channel: the player starts by itself when it goes live. The **A** in the toolbar pauses or resumes auto-play for all channels at once.

### Why does Streamlink need to be installed separately?

Streamlink is a large dependency with its own requirements. For Flatpak, we use `flatpak-spawn --host` to run Streamlink from your host system, keeping the Flatpak size small.

---

## Chat

### How do I enable emotes?

Emotes are enabled by default. Configure which providers to use in Preferences > Chat:
- Native platform emotes are always loaded
- Third-party: 7TV, BTTV, FFZ (enable/disable individually)

### How do I send messages?

You need to authenticate first:
- **Twitch:** Log in in Preferences > Accounts
- **Kick:** Log in in Preferences > Accounts
- **YouTube:** Log in in Preferences > Accounts
- **Chaturbate:** Log in in Preferences > Accounts

While you are not logged in, the banner above the chat input has a **Log in...** link that takes you there.

### What happens when chat disconnects?

The chat reconnects by itself and keeps trying; a line under the messages shows the countdown, with a **Reconnect now** button to skip the wait. A message you try to send while chat is down is not lost: it stays in the input box and a notice tells you it was not sent.

### How do I unblock someone I blocked in chat?

Open Preferences > Chat > Blocked Users, select the user and click **Remove Selected**. You can also right-click one of their earlier messages and choose **Unblock User**.

### Can I use the chat without watching?

Yes! Click the chat icon on any channel (live or offline) to open chat. For offline channels, you can still view and participate in chat if the streamer has it enabled.

### How do I reply to a message?

Right-click a message and select **Reply**. A reply indicator appears above your input field showing the parent message. Press Escape to cancel the reply.

### How do I send whispers/DMs?

Whispers are currently supported on **Twitch only**. Press **Ctrl+W** in the chat window to open the New Whisper dialog, or click on an existing whisper conversation. Whisper history is persisted locally.

### How do I search chat messages?

Press **Ctrl+F** in the chat window to toggle the message search bar. Type to filter messages in the current channel.

### What does spellcheck do?

When enabled (Preferences > Chat), misspelled words are underlined in red as you type. Right-click an underlined word to see correction suggestions. You can add words to a custom dictionary so they won't be flagged again.

### What is auto-correct?

Auto-correct automatically fixes obvious typos when you move past a misspelled word (type space + start the next word). Only high-confidence corrections are applied — for example, "teh" is corrected to "the" because it's unambiguous, but "helo" is left underlined because it could be "help" or "hello". Corrected words show a green underline for 3 seconds. You can toggle auto-correct in Preferences > Chat or the gear menu in the chat window (requires spellcheck to be enabled).

---

## Data & Privacy

### Where is my data stored?

All data is stored locally:
- `~/.config/livestream-list-qt/settings.json` - Settings
- `~/.config/livestream-list-qt/channels.json` - Channel list

No data is sent to external servers (except API calls to the streaming platforms).

### How do I backup my channels?

Use File > Export... to save channels and settings to a JSON file.

To restore: File > Import... and select your backup file. If the file contains settings, you are asked whether to import the channels only or the channels and the settings.

### Is it safe to import a channel list someone sent me?

An import can add channels and, only if you choose **Import Channels and Settings**, change preferences such as appearance, notifications and chat options. It never imports logins, program paths or arguments, folders, or window positions, and imported channels never have auto-play turned on, so a shared file cannot change which programs run on your computer or start anything by itself.

### I removed a channel by mistake. Can I get it back?

Yes. Removing a channel moves it to the trash. Open **View > Trash Bin...**, select it and click **Restore Selected**. Only **Delete Permanently** and **Empty Trash** remove channels for good.

### My settings were reset. What happened?

If `settings.json` could not be read at startup, the app starts with default settings, tells you so, and keeps the unreadable file next to it as `settings.json.corrupt-<time>`. Your logins are not affected. The same kind of copy is made for a channel list that cannot be read.

### Can I sync between computers?

Not directly. Export your settings on one computer and import on another. Or sync the config files manually using cloud storage.

### Are my login tokens secure?

Login tokens are stored in your system keyring (for example GNOME Keyring or KWallet) when one is available. If no keyring is available they fall back to your local settings file, where they are not encrypted, so protect your config directory appropriately. Tokens can be revoked by logging out in the app or changing your password on the platform. Tokens and cookies are never written to an export file.

---

## Technical

### What is PySide6?

PySide6 is the official Python binding for Qt6. It provides the GUI framework for this app.

### Why Qt instead of GTK?

The original app used GTK4/Libadwaita. This Qt port was created to:
- Work better on KDE and other Qt-based desktops
- Avoid GTK4 compatibility issues on some distributions
- Provide more consistent styling across desktops

### Does it work on Wayland?

Yes! PySide6/Qt6 has good Wayland support. The app works on both X11 and Wayland.

### Can I run it on macOS?

macOS is not officially supported, but the code may work with some adjustments. PRs welcome for macOS support!

---

## Windows

### How do I install on Windows?

Download the `Setup.exe` installer from the [GitHub Releases](https://github.com/mkeguy106/livestream.list.qt/releases/latest) page and run it. The installer handles everything including Python dependencies.

### Do I need Streamlink and mpv on Windows?

Yes. Streamlink and mpv are not bundled with the installer and must be installed separately. Make sure both are available in your system PATH so the app can find them.

- [Streamlink installation](https://streamlink.github.io/install.html)
- [mpv installation](https://mpv.io/installation/)

### Spellcheck doesn't work on Windows

On Windows, spellcheck uses pyspellchecker (a pure Python engine with a bundled English frequency dictionary). It should work out of the box with no additional setup. If spellcheck is not working, check that it's enabled in Preferences > Chat. Note: pyspellchecker only supports English; on Linux, hunspell supports additional languages via system dictionaries.

---

## Troubleshooting Quick Links

- [[Troubleshooting]] - Full troubleshooting guide
- [[Known-Issues]] - Platform limitations
- [Report an Issue](https://github.com/mkeguy106/livestream.list.qt/issues)
