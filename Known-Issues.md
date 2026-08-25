# Known Issues

This page documents current limitations and platform-specific issues.

---

## YouTube Subscriber-Only Chat Restrictions

**Issue:** When a YouTube stream has "Subscribers-only mode" enabled (e.g., "Messages from people who've subscribed for 20 minutes or longer"), the app cannot send messages even if you are a valid subscriber who can chat in the browser.

**Symptoms:**
- Error message: "Cannot send: Subscribers-only mode"
- You can read chat messages normally
- You can send messages in the YouTube browser popout chat

**Cause:** YouTube's subscriber-only chat requires browser-specific state (localStorage, ServiceWorker, or JavaScript-based checks) that cannot be replicated with standard HTTP requests. The app authenticates successfully (you appear logged in), but YouTube's server doesn't provide the necessary send endpoint for restricted chats outside of a real browser environment.

**Workaround:** When this error appears, the app shows an "Open in Browser" button. Click it to open the YouTube chat popout in your default browser, where you can send messages normally.

**Affected:** YouTube chats with subscriber/member-only restrictions. Unrestricted YouTube chats work normally.

**Status:** This is a YouTube platform limitation. A potential future solution would be to embed a full browser (QtWebEngine) for YouTube chat, but this adds significant complexity and resource usage.

---

## YouTube API Limitations

**Issue:** YouTube does not provide an official API for checking livestream status like Twitch does.

**How it works:** The app uses yt-dlp to detect live status by attempting to extract stream information from channel pages.

**Limitations:**
- Slower than Twitch/Kick API calls
- May occasionally miss live status for private/unlisted streams
- Batch size limited to 5 channels at a time

**Workaround:** None needed - the app handles this transparently. Refresh if you suspect a channel is live but not showing.

---

## Kick Rate Limiting

**Issue:** Kick's API may rate-limit requests when checking many channels.

**Symptoms:**
- Some channels show stale data
- "Too many requests" errors in logs

**Workaround:**
- Reduce refresh frequency
- Remove inactive Kick channels
- The app automatically retries failed requests

---

## System Tray on GNOME

**Issue:** GNOME removed system tray support by default.

**Symptoms:**
- Tray icon doesn't appear
- "Run in background" doesn't work

**Solution:** Install the [AppIndicator extension](https://extensions.gnome.org/extension/615/appindicator-support/):

1. Visit the extension page
2. Click the toggle to install
3. Restart the app

Works on GNOME 40+.

---

## Window Position Not Remembered (non-KDE Wayland)

**Issue:** On a Wayland session that is not running KWin, the app opens
wherever the compositor decides rather than where you closed it.

**Symptoms:**
- The window opens under the mouse cursor, or centered, every launch
- Position is correct on KDE Plasma but not on GNOME or a wlroots desktop

**Cause:** The Wayland protocol deliberately does not let a client read or set
its own absolute position — this is a design decision, not a bug in the app.
KDE exposes a scripting interface that lets the app ask KWin to place the
window; most other Wayland compositors expose no equivalent.

**Workarounds:**
- Log into an X11 session instead, where position works normally
- On GNOME, use an extension that forces window positions per application
- On KDE, verify KWin scripting is reachable:
  `qdbus org.kde.KWin /Scripting` should list methods

Sizes are still remembered everywhere — only position is affected.

---

## Flatpak Sandbox Restrictions

**Issue:** Flatpak's sandbox limits some functionality.

**Affected features:**

| Feature | Status | Workaround |
|---------|--------|------------|
| YouTube cookie import | Not available | Manual cookie entry |
| Browser data access | Blocked | Use browser extensions to export cookies |
| Streamlink | Host system | Install Streamlink on host, not in Flatpak |

The Flatpak uses `flatpak-spawn --host` to access host system programs like Streamlink, browsers, and KWin D-Bus (for Always on Top on KDE Plasma).

---

## High Memory Usage with Large Chat History

**Issue:** Chat windows may use significant memory if left open with busy channels.

**Cause:** Message history accumulates in memory.

**Workaround:**
1. Open **Preferences > Chat**
2. Reduce **Max messages** setting (e.g., 500 or 1000)
3. Older messages are automatically removed

---

## OAuth Port Conflicts

**Issue:** OAuth login fails if port 65432 is in use.

**Symptoms:**
- Login window opens but never completes
- "Address already in use" in logs

**Cause:** Another application is using port 65432.

**Workaround:**
1. Find what's using the port: `lsof -i :65432`
2. Stop that application or wait for it to release the port
3. Try login again

---

## datetime Timezone Warnings

**Issue:** Occasional warnings about timezone-aware vs naive datetime comparisons.

**Impact:** None - functionality works correctly.

**Status:** Minor code issue, will be fixed in future update.

---

## Reporting New Issues

If you encounter an issue not listed here:

1. Check [GitHub Issues](https://github.com/mkeguy106/livestream.list.qt/issues) for existing reports
2. If new, [create an issue](https://github.com/mkeguy106/livestream.list.qt/issues/new) with:
   - Steps to reproduce
   - Expected vs actual behavior
   - App version (Help > About)
   - Linux distribution and desktop environment
