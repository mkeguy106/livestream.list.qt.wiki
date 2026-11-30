# Adding Channels

There are several ways to add channels to Livestream List.

---

## URL Auto-Detection

The easiest way to add a channel is by pasting its URL.

1. Open the Add Channel dialog (**Ctrl+N** or click **+**)
2. Paste the channel URL
3. The platform is automatically detected, and a line under the field shows what was understood ("Detected: Twitch / name")
4. Click **Add Channel** (or press **Enter**)

The dialog stays open after an add, so you can paste the next link straight away. Under the button it reports each outcome:

- **Added** - the channel is now in your list
- **Already in your list** - nothing was changed
- **Not found** - no channel with that name exists on that platform, or the platform could not be reached; check the spelling and your connection
- **Lookup failed** - the platform could not be asked; try again

Click **Close** when you are done.

### Links That Are Not Channels

The link has to be a channel's page. A link to a video (for example `youtube.com/watch?v=...`, `youtu.be/...` or `twitch.tv/videos/...`) or to another page of the site (a directory, search or settings page) is refused: the dialog says so, shows an example of a channel link, and **Add Channel** stays disabled until the link is changed.

### Supported URL Formats

**Twitch:**
- `https://twitch.tv/username`
- `https://www.twitch.tv/username`
- `twitch.tv/username`

**YouTube:**
- `https://www.youtube.com/@channelname`
- `https://youtube.com/@channelname`
- `https://www.youtube.com/channel/UCxxxxxxxxx`
- `https://www.youtube.com/c/channelname`

**Kick:**
- `https://kick.com/channelname`
- `kick.com/channelname`

**Chaturbate:**
- `https://chaturbate.com/username`
- `chaturbate.com/username`

---

## Clipboard Auto-Paste

When you open the Add Channel dialog, the app checks your clipboard.

If a valid streaming URL is found, it's automatically pasted into the input field.

This makes adding channels fast:
1. Copy URL from browser
2. Press **Ctrl+N**
3. Click **Add Channel** (URL already filled in)

---

## Manual Entry

You can also add channels by name:

1. Open Add Channel dialog
2. Type the channel name (without URL)
3. Select the platform from the dropdown (Twitch, YouTube, Kick, Chaturbate)
4. Click **Add Channel**

**Note:** For YouTube, channel names (handles) start with `@`. You can enter either:
- `@channelname`
- `channelname` (@ is added automatically)

---

## Import Follows

Import channels you follow from Twitch, YouTube or Chaturbate. With an empty list, the **Import Followed Channels...** button in the main window takes you straight to Preferences > Accounts.

### Twitch

1. Open **Preferences** (**Ctrl+,**) > **Accounts** tab
2. In the Twitch section, click **Log in**
3. Authorize the app in your browser
4. Click **Import Follows** — all followed channels are added

Twitch follows can also be imported from the **Import follows** tab of the Add Channel dialog.

### YouTube

1. Open **Preferences** (**Ctrl+,**) > **Accounts** tab
2. In the YouTube section, click **Log in** and log in to your Google account in the window that opens
3. Click **Import Subscriptions**

### Chaturbate

1. Open **Preferences** (**Ctrl+,**) > **Accounts** tab
2. In the Chaturbate section, click **Log in**
3. Log in to Chaturbate in the embedded browser
4. Click **Import Follows** — followed channels are imported

Channels you already have are skipped (no duplicates).

Kick has no follow import. Add Kick channels by name or link.

---

## Import from Backup

Restore channels from a previous export, or add a channel list someone shared with you.

1. Go to **File** menu
2. Click **Import...**
3. Select the JSON file
4. If the file also contains settings, choose **Import Channels Only** or **Import Channels and Settings**
5. Channels are added (duplicates skipped) and a summary says what was added and what was left out

Imported channels never have auto-play turned on, even if they had it in the file, and program paths, arguments, folders and logins are never taken from a file.

See also: [[Preferences#export-import]]

---

## Bulk Adding

To add multiple channels quickly:

1. Press **Ctrl+N** to open the Add Channel dialog
2. Paste a URL and press **Enter**
3. Repeat for the next channel; the dialog stays open
4. Click **Close** when you are done

Or use **Import Follows** if your channels are on Twitch, YouTube or Chaturbate.

---

## Managing Channels

### Favorites

Click the star on a channel's row, or right-click it and select **Add to Favorites** (**Remove from Favorites** to undo).

- Favorites appear with a filled star
- Show only favorites with **View > Favorites Only**

### Don't Notify

Right-click and select **Don't Notify** to disable notifications for a channel.

Useful for channels that stream frequently or you don't want alerts for.

### Auto-play

Right-click and select **Enable Auto-play** (or click the **A** on the channel's row) to have the player start by itself when that channel goes live. See [[Preferences#auto-play]].

### Move to Trash

Right-click a channel and select **Move to Trash...**, or highlight it and press **Delete**. The app asks first. Channels in the trash are not checked or shown, and can be brought back.

### Trash Bin

Open **View > Trash Bin...** to see the channels you moved to the trash.

- **Restore Selected** - put the selected channels back in your list
- **Delete Permanently** - remove the selected channels for good (asks first; cannot be undone)
- **Empty Trash** - permanently delete everything in the trash

---

## Selection Mode

Move several channels to the trash at once:

1. Click the **☑** button in the toolbar, choose **Edit > Selection Mode**, or press **Ctrl+A** (which also ticks every channel shown)
2. Click channels to tick them (**Shift+click** ticks a range); **Select All** and **Deselect All** are in the bar at the bottom
3. Click **Move to Trash** (or press **Delete**) and confirm
4. Click **Cancel** or press **Escape** to leave Selection Mode without moving anything
