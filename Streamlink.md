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

Each platform can be configured to launch streams with either **Streamlink** or **yt-dlp**:

| Platform | Default Method |
|----------|---------------|
| Twitch | Streamlink |
| YouTube | yt-dlp |
| Kick | Streamlink |

Configure per-platform launch methods in **Preferences > Playback**.

The `LaunchMethod` setting lets you choose between Streamlink (better ad-blocking and low-latency options) and yt-dlp (better URL extraction for some platforms) on a per-platform basis.

---

## Configuration

Configure Streamlink in **Preferences > Playback**.

### Streamlink Path

Default: `streamlink`

If Streamlink isn't in your PATH, specify the full path:
- `/usr/bin/streamlink`
- `~/.local/bin/streamlink`

### Streamlink Arguments

Custom arguments passed to Streamlink. Common options:

| Argument | Description |
|----------|-------------|
| `--twitch-low-latency` | Lower stream delay |
| `--twitch-disable-ads` | Skip/mute Twitch ads |
| `--player-passthrough hls` | Pass stream directly to player |

**Recommended configuration:**
```
--twitch-low-latency --twitch-disable-ads --kick-low-latency
```

Default mpv low-latency arguments are applied automatically when using Streamlink.

### Player

Default: `mpv`

Choose your video player:
- `mpv` (recommended)
- `vlc`
- Any other player that accepts stream URLs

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

### "Streamlink not found"

**Symptom:** Error when launching stream.

**Solution:**
1. Verify Streamlink is installed: `which streamlink`
2. If not in PATH, set full path in Preferences > Streamlink > Streamlink Path
3. Flatpak users: ensure Streamlink is installed on your host system (not in a container)

### "Player not found"

**Symptom:** Streamlink runs but player doesn't open.

**Solution:**
1. Verify player is installed: `which mpv` or `which vlc`
2. Set full path in Preferences > Streamlink > Player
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

Ensure you have `--twitch-disable-ads` in Streamlink Arguments.

Note: This doesn't block all ads, but reduces them significantly.

**Twitch Turbo subscribers:** Enable "Include Twitch OAuth for Turbo/subscriber benefits" in Preferences > Playback. This passes your Twitch OAuth token to streamlink for fully ad-free viewing. Requires being logged into Twitch in Preferences > Accounts.

---

## Twitch Turbo (Ad-Free Viewing)

If you have a [Twitch Turbo](https://www.twitch.tv/turbo) subscription, you can pass your OAuth token to streamlink for completely ad-free viewing.

### Setup

1. Login to Twitch in **Preferences > Accounts**
2. Go to **Preferences > Playback**
3. Check **"Include Twitch OAuth for Turbo/subscriber benefits"**
4. Launch any Twitch stream — it will now use your authenticated token

### How It Works

When enabled, the app appends `--twitch-api-header=Authorization=Bearer <token>` to the streamlink command for Twitch streams. This tells Twitch's servers that you're a Turbo subscriber, and they serve the stream without ads.

### Troubleshooting

If authentication fails, the app will show a dialog within a few seconds offering to **disable Turbo and retry** the stream. Common causes:

- **Token expired** — Re-login to Twitch in Preferences > Accounts
- **No Turbo subscription** — The token will be rejected if your account doesn't have Turbo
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

To record while watching:
```
--record /path/to/file.ts --record-and-play
```

---

## See Also

- [Streamlink Documentation](https://streamlink.github.io/)
- [Streamlink Twitch Options](https://streamlink.github.io/cli/plugins/twitch.html)
- [[Preferences]] - All app settings
