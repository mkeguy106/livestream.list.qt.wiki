# Streamlink

Streamlink is a command-line utility that extracts streams from various services and pipes them to a video player. Livestream List uses Streamlink to launch streams in your preferred player.

---

## What is Streamlink?

[Streamlink](https://streamlink.github.io/) is the recommended way to watch streams. Benefits:

- **Ad-free viewing** (with Twitch options)
- **Low latency** options
- **Your choice of player** (mpv, VLC, etc.)
- **No browser required**

---

## Installation

### Flatpak Users

If you installed Livestream List via Flatpak, Streamlink is **not bundled**. Install it on your host system:

```bash
# Debian/Ubuntu
sudo apt install streamlink

# Fedora
sudo dnf install streamlink

# Arch Linux
sudo pacman -S streamlink
```

The Flatpak app uses `flatpak-spawn --host` to run Streamlink from your host system.

### Source Installation

```bash
pip install streamlink
# or install from your package manager
```

---

## Per-Platform Launch Method

Twitch, YouTube and Kick can each be set to launch streams with either **Streamlink** or **yt-dlp**:

| Platform | Default Method |
|----------|---------------|
| Twitch | Streamlink |
| YouTube | yt-dlp |
| Kick | Streamlink |
| Chaturbate | Player, through the app (not configurable) |

Configure per-platform launch methods in **Preferences > Playback**.

The `LaunchMethod` setting lets you choose between Streamlink (better ad-blocking and low-latency options) and yt-dlp (better URL extraction for some platforms) on a per-platform basis.

### Chaturbate

Chaturbate has no launch method to choose. Since 2026-12-11 Chaturbate's video servers refuse every client that does not look like a web browser, Streamlink and yt-dlp included, so since v1.12.1 the app fetches Chaturbate streams itself (through a small relay that listens only on this computer, `127.0.0.1`) and hands the player a local address. Streamlink is not used for Chaturbate, and only the player needs to be installed.

With mpv the app adds `--demuxer-lavf-probe-info=auto` ahead of your own player arguments, because mpv's `low-latency` profile (`demuxer-lavf-probe-info=nostreams`) cannot open Chaturbate's streams, which carry audio and video separately. If you put `--profile=low-latency` in the player arguments yourself, it overrides this and Chaturbate will not open; keep the profile in `mpv.conf` instead. Other players get only the stream address.

The Flatpak needs its network permission for this, because the player runs on the host and reads the relay inside the sandbox.

---

## Configuration

Configure Streamlink in **Preferences > Playback**. Changes apply the next time you play a stream.

### Streamlink Location

Default: `streamlink`

If Streamlink isn't in your PATH, specify the full path in **Streamlink location** (or pick it with **Browse...**):
- `/usr/bin/streamlink`
- `~/.local/bin/streamlink`

A line under the field shows "Found: ..." with the path that will be used, or "Not found" if the program is missing. The Flatpak build cannot make this check (Streamlink runs on the host system there), so it shows neither the line nor the Browse button.

### Streamlink Arguments

Custom arguments passed to Streamlink. Common options:

| Argument | Description |
|----------|-------------|
| `--twitch-low-latency` | Lower stream delay |
| `--kick-low-latency` | Lower delay for Kick streams |
| `--loglevel debug` | Verbose output (useful with console window) |
| `--player-passthrough hls` | Pass stream directly to player |

**Default configuration:**
```
--twitch-low-latency --kick-low-latency
```

Default mpv low-latency arguments are applied automatically when using Streamlink.

### Show Console Output

When enabled, a window titled "Player output — <channel>" opens alongside each stream and displays the streamlink/yt-dlp console output. Shows connection info, stream metadata, errors, and exit codes. Useful for debugging playback issues.

Default: **Disabled**

### Auto-close Console

When enabled, the console window automatically closes when the streamlink/yt-dlp process exits (e.g., when you close the video player). Disable this if you want to review the output after the stream ends. The option is greyed out while the console is off.

Default: **Enabled**

### Player

Default: `mpv`

Choose your video player in **Player location**:
- `mpv` (recommended)
- `vlc`
- Any other player that accepts stream URLs

If the field is left empty, Streamlink picks a player itself and yt-dlp launches use mpv.

### Player Arguments

Arguments passed to the player. Examples:

| Player | Arguments | Description |
|--------|-----------|-------------|
| mpv | `--fullscreen` | Start fullscreen |
| mpv | `--volume=80` | Set volume to 80% |
| mpv | `--ontop` | Keep window on top |
| VLC | `--fullscreen` | Start fullscreen |
| VLC | `--no-video-title-show` | Hide title on start |

---

## How It Works

When you double-click a live stream:

1. Livestream List runs: `streamlink [args] [url] best --player [player] [player-args]`
2. Streamlink fetches the stream URL
3. The stream opens in your player
4. A "Playing" indicator appears in the app

Click the stop button to close playback.

Before launching, the app checks that the programs it needs exist. If Streamlink or the player is missing, nothing is launched and a **Can't Start Playback** message says which program was not found and where it was looked for.

A channel shown as offline can still be played: the app asks first ("Channel Shown as Offline"), and **Play Anyway** launches it. This is useful when a channel went live after the last refresh.

---

## YouTube Default: yt-dlp

By default, YouTube streams use **yt-dlp** instead of Streamlink because:
- Better YouTube support
- More reliable URL extraction
- Handles various YouTube URL formats

This is configurable per-platform in Preferences > Playback if you prefer to use Streamlink for YouTube.

yt-dlp is bundled in the Flatpak and automatically installed with `pip install -e .`.

---

## Troubleshooting

### "Can't Start Playback": Streamlink was not found

**Symptom:** A "Can't Start Playback" message when launching a stream, naming Streamlink.

**Solution:**
1. Verify Streamlink is installed: `which streamlink`
2. If not in PATH, click **Open Playback Preferences** in the message and set the full path in **Streamlink location**
3. Flatpak users: ensure Streamlink is installed on your host system (not in a container)

### "Can't Start Playback": the video player was not found

**Symptom:** A "Can't Start Playback" message when launching a stream, naming the video player.

**Solution:**
1. Verify player is installed: `which mpv` or `which vlc`
2. Set full path in Preferences > Playback > Player location
3. Try a different player

### Stream doesn't start

**Possible causes:**
- Stream is offline (refresh to check)
- Streamlink version outdated (update Streamlink)
- Geographic restrictions (try a VPN)

**Debug:**
```bash
# Test Streamlink directly
streamlink https://twitch.tv/channelname best
```

### "No playable streams found"

**For Twitch:** The channel may be subscriber-only or have restricted content.

**For YouTube:** Try updating yt-dlp:
```bash
pip install -U yt-dlp
```

### Twitch ads still showing

Streamlink 7.6+ has **mandatory ad segment filtering** — the `--twitch-disable-ads` flag was removed. You may see "Will skip ad segments" in the console output; this is normal and cannot be disabled.

**Twitch Turbo subscribers:** Turbo support is enabled by default. When you log in to Twitch in Preferences > Accounts, the app automatically extracts your browser's `auth-token` cookie and passes it to streamlink for ad-free viewing.

---

## Twitch Turbo (Ad-Free Viewing)

If you have a [Twitch Turbo](https://www.twitch.tv/turbo) subscription, the app can pass your authentication to streamlink for ad-free viewing.

### Setup

1. Log in to Twitch in **Preferences > Accounts** (uses the same browser where you're logged into Twitch)
2. The app automatically extracts the `auth-token` cookie from your browser
3. Launch any Twitch stream — it will use your authenticated token

The setting "Use my Twitch login to skip ads" is enabled by default in **Preferences > Playback**. It needs Twitch Turbo or a subscription to the channel, and is greyed out until you are logged in to Twitch.

### How It Works

When you log in to Twitch, the app reads the `auth-token` cookie from your browser's cookie database (Chrome, Firefox, Brave, etc.). On stream launch, it passes `--twitch-api-header Authorization=OAuth <token>` to streamlink, authenticating you with Twitch's API so the stream is served without ads.

The token is stored securely in your system keyring (GNOME Keyring, KWallet). It is replaced by `***` wherever the app writes a launch command to its log.

### Troubleshooting

If authentication fails, the app will show a dialog within a few seconds offering to **disable Turbo and retry** the stream. Common causes:

- **Token expired** — Log out and log in to Twitch again in Preferences > Accounts (re-extracts the browser cookie)
- **No Turbo subscription** — The token will be rejected if your account doesn't have Turbo
- **Different browser** — The app tries all detected browsers; make sure you're logged into Twitch in at least one
- **Streamlink version** — Requires streamlink 5.0+ (uses `--twitch-api-header`)

---

## Advanced Configuration

### Stream Quality

By default, the app requests "best" quality. Streamlink automatically selects the highest available.

To specify quality manually, you can add it to Streamlink Arguments:
```
--default-stream 720p,480p,best
```

### HTTP/HTTPS Proxy

If you need to use a proxy:
```
--http-proxy http://proxy:port
```

### Recording Streams

Enable recording in **Preferences > Playback > Recording**:

1. Check **"Record streams to disk"**
2. Select a save directory via **Browse...**
3. Launch any stream — a `.ts` file is automatically saved to the directory

Recording needs a folder that exists. Until one is chosen, a line under the field says "Choose a folder to enable recording." and nothing is recorded.

Filenames are generated as `ChannelName_YYYY-MM-DD_HH-MM-SS.ts`. The `.ts` (MPEG-TS) format handles interrupted recordings gracefully — if you close the stream mid-recording, the file plays up to that point.

Recording only applies to streams launched via Streamlink (not yt-dlp). The Recording section names the platforms currently set to yt-dlp, which will not be recorded. Chaturbate streams are never recorded.

To record manually via CLI instead:
```
streamlink --record /path/to/file.ts <URL> best
```

---

## See Also

- [Streamlink Documentation](https://streamlink.github.io/)
- [Streamlink Twitch Options](https://streamlink.github.io/cli/plugins/twitch.html)
- [[Preferences]] - All app settings
