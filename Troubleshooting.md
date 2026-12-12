# Troubleshooting

Solutions to common problems.

---

## Stream Won't Launch

### "Can't Start Playback"

When Streamlink or the video player cannot be found, the app shows a **Can't Start Playback** message instead of failing silently. It names the missing program and where it was looked for, for example `Streamlink was not found: looked for "streamlink" on the PATH.` Click **Open Playback Preferences** to go straight to the settings.

Outside Flatpak, Preferences > Playback also shows under each location field whether the program was found.

### Streamlink was not found

**Cause:** Streamlink isn't installed or not in PATH.

**Solution:**
1. Install Streamlink: `sudo apt install streamlink` (or your package manager)
2. Or set the full path in Preferences > Playback > Streamlink location

**Flatpak users:** Streamlink must be installed on your host system, not inside the Flatpak.

### The video player was not found

**Cause:** Configured player isn't installed.

**Solution:**
1. Install the player: `sudo apt install mpv` or `sudo apt install vlc`
2. Or set the full path in Preferences > Playback > Player location

### "Channel Shown as Offline" when I try to play

**Cause:** The channel was offline at the last refresh, its last check failed, or the first check has not finished yet. The list can be behind, so playing is still allowed.

**Solution:** Click **Play Anyway** to try it, or **Cancel** and press **F5** to check again.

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

You can also turn on **Show streamlink console output** in Preferences > Playback. A "Player output" window then shows what Streamlink or yt-dlp printed for each stream.

### Chaturbate streams don't play (versions before v1.12.1)

**Cause:** Since 2026-12-11 Chaturbate's video servers refuse every client that does not look like a web browser. yt-dlp and mpv get `403 Forbidden` (the log shows `x-reason: w3: Forbidden`), so no Chaturbate room plays.

**Solution:** Update to v1.12.1 or later, which fetches Chaturbate streams itself and passes them to the player.

### Chaturbate opens in mpv and closes at once

**Cause:** mpv's `low-latency` profile cannot open streams whose audio and video arrive separately, as Chaturbate's do. The app overrides the one option responsible, but a `--profile=low-latency` in **Player arguments** comes after it and wins.

**Solution:** Move `profile=low-latency` from the player arguments into `mpv.conf`, or remove it.

### "Can't Start Playback" says a Chaturbate room is in a private show, group show, hidden show, away, or offline

**Cause:** Only public shows can be played. The message comes from the room status Chaturbate reports when the stream is opened.

**Solution:** Try again when the room is public.

---

## Chat Won't Connect

### Built-in Chat

**Cause:** Network/firewall blocking WebSocket connections.

**Solution:**
1. Check internet connection
2. Ensure firewall allows outbound connections to:
   - Twitch: `irc-ws.chat.twitch.tv:443`
   - Kick: `ws-us2.pusher.com:443` (the server name can change; the app asks Kick for the current one when it connects)

### Chat Says "Chat disconnected. Reconnecting…"

**Cause:** The connection to the chat server dropped (network change, suspend/resume, or a problem on the platform's side).

**Solution:** Nothing is needed: the chat reconnects by itself and keeps trying, waiting up to a minute between attempts. Click **Reconnect now** to skip the wait.

If the line reads "Chat disconnected and will not reconnect on its own.", click **Reconnect**. If that keeps failing, log out and log in again in Preferences > Accounts.

### Chat Went Quiet After Suspend or a Network Change

**Cause:** A connection can die without the app being told. Before v1.12.0 such a chat could stay silent without any sign that it was disconnected.

**Solution:** Update to v1.12.0 or later. A connection that has been silent for about a minute is checked, and replaced if the server does not answer.

### Kick Chat Never Connects

**Cause:** In October 2026 Kick changed the connection details its chat uses. Older versions kept trying the old ones and reconnected over and over without showing an error.

**How to confirm:** The log shows `Chat reconnecting in 1.0s` again and again for Kick channels.

**Solution:** Update to v1.12.0 or later, which asks Kick for the current connection details each time it connects.

### Can't Send Messages

**Cause:** Not logged in.

**Solution:**
1. Click the **Log in...** link in the banner above the chat input, or open Preferences > Accounts
2. Click **Log in** for the appropriate platform
3. Complete OAuth authorization in browser
4. Return to app

### A Message Was Not Sent

**Cause:** The chat was not connected, the login has expired, or the platform refused the message (slow mode, followers-only mode, a ban).

**Solution:** The banner above the input says which. If the chat was not connected, your text is still in the box: send it again once the chat is back. If the login has expired, log in again in Preferences > Accounts.

### OAuth Login Never Completes

**Cause:** Port 65432 may be in use, or the authorization was not finished in the browser.

**Solution:**
1. Check what's using the port: `lsof -i :65432`
2. Kill that process or wait for it to finish
3. Try login again

A login that is denied in the browser, or not finished within 2 minutes, is reported as not completed. Click **Log in** to try again.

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
2. Tick **Enable notifications** (the tray icon's menu has the same switch as **Notifications**)
3. Check that the channel's platform is ticked under **Platforms**, and that quiet hours are not active
4. Click **Send test notification**

### No `notify-send` on the System

**Cause:** Versions before v1.12.0 sent every notification through the `notify-send` program. On a system without it (Windows, and some Flatpak hosts) nothing appeared and nothing was logged.

**Solution:** Update to v1.12.0 or later. With **Send notifications via** set to **Auto**, notifications use `notify-send` when it is installed and D-Bus otherwise. If notifications still don't appear, try the other choices in that list.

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

From v1.12.0 each platform's results are shown as soon as that platform answers, so one slow platform no longer holds back the others.

---

## Channels Flip Offline and Back

### Live channels go offline and come back, with repeated notifications

**Cause:** In versions before v1.12.0 a check that failed (a network hiccup, or a platform not answering) was treated as "the channel went offline". When the next check worked, every live channel "went live" again, notified again, and auto-play started again.

**Solution:** Update to v1.12.0 or later. A live channel now stays live through a failed check and is shown offline only after three failed checks in a row. If the broadcast is still the same one when checks work again, there is no second notification.

### Status bar says "Could not update ... Showing last known status."

**Cause:** One platform, or some of its channels, could not be checked in the last refresh. The message names the platform and the reason.

**Solution:** Usually nothing: the list keeps the last known status and the warning goes away after the next refresh without problems. If it stays, check your connection, and press **F5** to try again.

### A Chaturbate room I added by link takes minutes to show as live

**Cause:** While you are logged in to Chaturbate, the rooms your account follows are checked together. A room in your list that the account does not follow has to be checked on its own, and one that was offline is checked again at most every 5 minutes.

**Solution:** Follow the room on Chaturbate if you want it checked on every refresh.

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
2. Reduce "Messages kept per chat" to 500 or 1000
3. Close chat windows when not in use

### Many channels

**Cause:** Checking many channels frequently.

**Solution:**
- Remove channels you no longer watch
- YouTube channels are slowest - prioritize Twitch/Kick

---

## Import/Export Issues

### Import fails

**Cause:** Corrupted or incompatible backup file. An **Import Failed** message gives the reason, and nothing is changed.

**Solution:**
1. Open the JSON file in a text editor
2. Verify it's valid JSON
3. Check for the expected structure (channels array, settings object)

### Import did not change my player, paths or folders

**Cause:** This is intended. Program paths and arguments, folders, logins and window positions are never taken from an imported file, and settings are only imported at all if you choose **Import Channels and Settings**.

**Solution:** Set these by hand in Preferences > Playback and Preferences > General.

### Imported channels no longer auto-play

**Cause:** Also intended: imported channels always start with auto-play off, so that a file cannot make anything start by itself. The Import Complete message says how many channels this applied to.

**Solution:** Turn auto-play on again with the **A** button on each channel's row.

### Export location error

**Cause:** No write permission to selected location.

**Solution:** Export to your home directory or Documents folder.

---

## Settings or Channels Missing After a Crash

### "Settings Could Not Be Read" at startup

**Cause:** `settings.json` was damaged (for example by a crash or a full disk with an older version) and could not be read.

**What the app does:** It starts with default settings and keeps the unreadable file next to the original as `settings.json.corrupt-<time>`. Your stored logins are not removed.

**Solution:** Set your preferences again, or close the app, repair the kept file in a text editor and copy it back to `settings.json`. A channel list that cannot be read in full is kept the same way, as `channels.json.corrupt-<time>` in the config directory.

From v1.12.0 these files are written in a way that cannot leave a half-written file behind.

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
# Remove the stale socket manually (Linux, v1.12.0 and later)
rm "$XDG_RUNTIME_DIR/livestream-list-qt"

# Flatpak
rm "$XDG_RUNTIME_DIR/app/app.livestreamlist.LivestreamListQt/livestream-list-qt"

# Or use --allow-multiple to bypass the check
livestream-list-qt --allow-multiple
```

Versions before v1.12.0 kept the socket in the shared temporary directory (`/tmp/livestream-list-qt`).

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
