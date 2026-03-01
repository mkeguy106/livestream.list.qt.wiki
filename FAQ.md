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

### How do I sign in to YouTube?

Go to **Preferences > Accounts > YouTube** and click **Sign in**. A Google sign-in window opens directly inside the app. Once signed in, your session persists across app restarts — no need to sign in again.

### How does YouTube chat work?

YouTube chat uses an embedded web view (QWebEngineView) that loads YouTube's native popout chat page. Since it shares the same persistent browser profile as your sign-in, chat works automatically once you're logged in. This provides the full YouTube chat experience including emotes, Super Chats, and membership features.

### Do I need to re-sign in after restarting the app?

No. Your Google session is stored in a persistent browser profile on disk and survives app restarts. You only need to sign in once.

### Why is YouTube channel detection slower?

YouTube doesn't have a public API for checking live status. The app uses yt-dlp to extract stream information, which is slower than direct API calls.

---

## Kick

### Why does Kick require OAuth?

Kick requires OAuth 2.1 authentication to send chat messages. This is their official API requirement for third-party applications.

### Why can't I import Kick follows?

Kick's API doesn't currently provide an endpoint to list followed channels. Only Twitch supports follow import.

---

## Chaturbate

### How do I sign in to Chaturbate?

Go to **Preferences > Accounts > Chaturbate** and click **Sign in**. A Chaturbate login window opens directly inside the app. Once signed in, your session persists across app restarts.

### How does Chaturbate chat work?

Chaturbate chat uses an embedded web view (QWebEngineView) that loads the room page and isolates just the chat panel using CSS/JS injection. Since it shares the same persistent browser profile as your sign-in, chat works automatically once you're logged in.

### Can I import my followed channels from Chaturbate?

Yes. After signing in, click **Import Follows** in Preferences > Accounts > Chaturbate. All your followed channels are added to the app.

### Why do my Chaturbate channels disappear after the first refresh?

This was a known bug where QWebEngine's cookie rotation (remove old + add new) caused the session cookie to be lost. It has been fixed — if you experience this, update to the latest version.

---

## Playback

### Can I use VLC instead of mpv?

Yes! Change the player in Preferences > Streamlink > Player to `vlc`.

### Can I use a different player?

Any video player that accepts stream URLs works. Set the full path in Preferences > Streamlink > Player.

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
- **Twitch:** Login in Preferences > Accounts
- **Kick:** Login in Preferences > Accounts
- **YouTube:** Sign in via Preferences > Accounts
- **Chaturbate:** Sign in via Preferences > Accounts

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

Use File > Export to save channels and settings to a JSON file.

To restore: File > Import and select your backup file.

### Can I sync between computers?

Not directly. Export your settings on one computer and import on another. Or sync the config files manually using cloud storage.

### Are my login tokens secure?

OAuth tokens are stored in your local settings file. They are not encrypted, so protect your config directory appropriately. Tokens can be revoked by logging out in the app or changing your password on the platform.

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
