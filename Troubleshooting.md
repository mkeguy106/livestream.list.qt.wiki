# Troubleshooting

Solutions to common problems.

---

## Stream Won't Launch

### "Streamlink not found"

**Cause:** Streamlink isn't installed or not in PATH.

**Solution:**
1. Install Streamlink: `sudo apt install streamlink` (or your package manager)
2. Or set full path in Preferences > Streamlink > Streamlink Path

**Flatpak users:** Streamlink must be installed on your host system, not inside the Flatpak.

### "Player not found"

**Cause:** Configured player isn't installed.

**Solution:**
1. Install the player: `sudo apt install mpv` or `sudo apt install vlc`
2. Or set full path in Preferences > Streamlink > Player

### Stream starts but closes immediately

**Possible causes:**
- Player crashed
- Stream quality unavailable

**Solution:**
Test manually in terminal:
```bash
streamlink https://twitch.tv/channelname best --player mpv
```

Check for errors in the output.

---

## Chat Won't Connect

### Built-in Chat

**Cause:** Network/firewall blocking WebSocket connections.

**Solution:**
1. Check internet connection
2. Ensure firewall allows outbound connections to:
   - Twitch: `irc-ws.chat.twitch.tv:443`
   - Kick: `ws-us2.pusher.com:443`

### Can't Send Messages

**Cause:** Not authenticated.

**Solution:**
1. Open Preferences > Accounts
2. Click **Login** for the appropriate platform
3. Complete OAuth authorization in browser
4. Return to app

### OAuth Login Never Completes

**Cause:** Port 65432 may be in use.

**Solution:**
1. Check what's using the port: `lsof -i :65432`
2. Kill that process or wait for it to finish
3. Try login again

---

## Notifications Not Showing

### Desktop Environment Settings

**Cause:** System notifications may be disabled.

**Solution:**
1. Check your DE's notification settings
2. Ensure the app has permission to send notifications
3. Check "Do Not Disturb" mode isn't active

### App Setting

**Cause:** Notifications disabled in app.

**Solution:**
1. Open Preferences > General
2. Enable "Notifications"

---

## Tray Icon Not Visible

### GNOME

GNOME removed tray support. Install the AppIndicator extension:

1. Go to [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/)
2. Install the extension
3. Restart the app

### Other Desktop Environments

Most DEs (KDE, XFCE, Cinnamon, MATE, LXQt) support tray icons natively.

If missing:
1. Check your DE's panel settings
2. Look for "System Tray" or "Status Area" widget
3. Add it to your panel

---

## YouTube Chat Shows "Login Expired" Error

**Cause:** YouTube browser cookies have expired. The app checks the `LOGGED_IN` flag in YouTube's response and shows a clear error banner when cookies are stale.

**Solution:**
1. Open your browser and sign into YouTube
2. Re-export your cookies (SID, HSID, SSID, APISID, SAPISID)
3. Paste them into Preferences > Accounts > YouTube Cookies
4. Reopen the chat channel

---

## Twitch Channels All Show Offline

### Every Twitch channel is offline, or the list is empty with "Hide offline" on

**Cause:** On 2026-10-07 Twitch started rejecting the live-status query used by versions up to v1.11.3. Every Twitch channel comes back offline, so with *Hide offline* enabled they all disappear. Being logged in to Twitch makes no difference, because live status is checked without your login.

**How to confirm:** The log shows this line once per batch on every refresh:

```
livestream_list.api.twitch - WARNING - GraphQL batch query failed with status 400
```

The log is at `~/.var/app/app.livestreamlist.LivestreamListQt/data/livestream-list-qt/logs/livestream-list-qt.log` (Flatpak) or `~/.local/share/livestream-list-qt/logs/livestream-list-qt.log` (from source).

**Solution:** Update to v1.11.4 or later. From v1.11.4 the warning also includes Twitch's own error message, so a future change on Twitch's side is diagnosable straight from the log.

---

## Stream List Stops Updating for Several Minutes

### Live statuses freeze, then all update at once

**Cause:** In versions up to v1.11.4, if the Chaturbate bulk check couldn't be used (not logged in to Chaturbate, or the bulk request timed out), Chaturbate channels were checked one at a time with a 2-second pause between them. With 100 Chaturbate channels that took about 4 minutes. Every platform's refresh waits for the slowest one, so Twitch, YouTube and Kick stopped updating too.

**How to confirm:** The log shows `Chaturbate bulk API error`, or `Chaturbate bulk: no cookies available`, followed by several `Refresh already in progress, ignoring request` lines.

**Solution:** Update to v1.11.6 or later, where the same check takes a few seconds. Logging in to Chaturbate (Preferences > Accounts) also avoids the per-channel check in normal operation.

---

## YouTube Channels Not Detecting Live Status

### Channel not showing as live

**Cause:** yt-dlp may need updating or the channel URL format changed.

**Solutions:**
1. Update yt-dlp: `pip install -U yt-dlp`
2. Try removing and re-adding the channel
3. Use the `@username` format for YouTube channels

### Slow detection

**Cause:** YouTube detection uses yt-dlp which is slower than API calls.

**Solution:** This is expected behavior. YouTube is checked in batches of 5 channels.

---

## High CPU/Memory Usage

### Chat windows

**Cause:** Large message history.

**Solution:**
1. Open Preferences > Chat
2. Reduce "Max messages" to 500 or 1000
3. Close chat windows when not in use

### Many channels

**Cause:** Checking many channels frequently.

**Solution:**
- Remove channels you no longer watch
- YouTube channels are slowest - prioritize Twitch/Kick

---

## Import/Export Issues

### Import fails

**Cause:** Corrupted or incompatible backup file.

**Solution:**
1. Open the JSON file in a text editor
2. Verify it's valid JSON
3. Check for the expected structure (channels array, settings object)

### Export location error

**Cause:** No write permission to selected location.

**Solution:** Export to your home directory or Documents folder.

---

## Windows v1.11.5 Crashes on Start

### `Fatal Python error: none_dealloc: deallocating None`

**Cause:** The v1.11.5 Windows installer was built with PySide6 6.12.0, which has a bug in how it tracks Python's `None` object. The Windows build runs Python 3.10, where that bug crashes the app soon after it starts drawing. The Flatpak runs Python 3.12 and is not affected. v1.11.5 was withdrawn within the hour.

**Solution:** Install v1.11.6 or later, which keeps PySide6 on 6.11.

---

## App Crashes (Segfault)

The app enables Python's `faulthandler` at startup. If it crashes with a segfault (SIGSEGV), a Python traceback is printed to stderr.

**To capture a crash log:**
```bash
livestream-list-qt 2> /tmp/crash.log
# After the crash:
cat /tmp/crash.log
```

Include the traceback when reporting crash issues.

---

## App Won't Start

### Flatpak

```bash
# Check for errors
flatpak run app.livestreamlist.LivestreamListQt 2>&1

# Reinstall if needed
flatpak uninstall app.livestreamlist.LivestreamListQt
flatpak install --user ~/Downloads/livestreamListQt-*.flatpak
```

### From Source

```bash
# Activate venv
source .venv/bin/activate

# Check for import errors
python -c "import livestream_list"

# Run with verbose output
livestream-list-qt 2>&1
```

### "Already Running" but app isn't visible

If the app crashed without cleaning up its socket, the next launch may think it's already running. This is handled automatically (the app removes stale sockets and retries), but if it persists:

```bash
# Remove the stale socket manually (Linux)
rm /tmp/livestream-list-qt

# Or use --allow-multiple to bypass the check
livestream-list-qt --allow-multiple
```

---

## Resetting the App

To start fresh:

```bash
# Remove config files
rm -rf ~/.config/livestream-list-qt

# Remove data files
rm -rf ~/.local/share/livestream-list-qt
```

Next launch will start with default settings and empty channel list.

---

## Getting Help

If your issue isn't covered here:

1. Check [[Known-Issues]] for platform limitations
2. Search [existing issues](https://github.com/mkeguy106/livestream.list.qt/issues)
3. [Create a new issue](https://github.com/mkeguy106/livestream.list.qt/issues/new) with:
   - Steps to reproduce
   - Error messages (if any)
   - App version
   - Linux distro and DE
