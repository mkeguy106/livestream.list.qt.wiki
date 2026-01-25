# Adding Channels

There are several ways to add channels to Livestream List.

---

## URL Auto-Detection

The easiest way to add a channel is by pasting its URL.

1. Open the Add Channel dialog (**Ctrl+N** or click **+**)
2. Paste the channel URL
3. The platform is automatically detected
4. Click **Add**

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

---

## Clipboard Auto-Paste

When you open the Add Channel dialog, the app checks your clipboard.

If a valid streaming URL is found, it's automatically pasted into the input field.

This makes adding channels fast:
1. Copy URL from browser
2. Press **Ctrl+N**
3. Click **Add** (URL already filled in)

---

## Manual Entry

You can also add channels by name:

1. Open Add Channel dialog
2. Type the channel name (without URL)
3. Select the platform from the dropdown (Twitch, YouTube, Kick)
4. Click **Add**

**Note:** For YouTube, channel names (handles) start with `@`. You can enter either:
- `@channelname`
- `channelname` (@ is added automatically)

---

## Import Twitch Follows

Import all channels you follow on Twitch with one click.

### Setup

1. Open **Preferences** (**Ctrl+,**)
2. Go to **Accounts** tab
3. In the Twitch section, click **Login**
4. Authorize the app in your browser
5. Return to the app

### Import

1. In Preferences > Accounts > Twitch
2. Click **Import Follows**
3. All followed channels are added to your list

Channels you already have are skipped (no duplicates).

---

## Import from Backup

Restore channels from a previous export.

1. Go to **File** menu
2. Click **Import**
3. Select your backup JSON file
4. Channels are restored (duplicates skipped)

See also: [[Preferences#export-import]]

---

## Bulk Adding

To add multiple channels quickly:

1. Copy URLs one at a time
2. Press **Ctrl+N**, URL auto-pastes
3. Click **Add**
4. Repeat

Or use **Import Twitch Follows** if your channels are on Twitch.

---

## Managing Channels

### Favorites

Right-click a channel and select **Favorite** to star it.

- Favorites appear with a star icon
- Filter to show only favorites using the filter dropdown

### Don't Notify

Right-click and select **Don't Notify** to disable notifications for a channel.

Useful for channels that stream frequently or you don't want alerts for.

### Delete

Right-click and select **Delete**, or use Selection Mode for bulk deletion.

---

## Selection Mode

Delete multiple channels at once:

1. Click the **Select** button in the toolbar
2. Click channels to select them (checkboxes appear)
3. Click **Delete Selected**
4. Click **Select** again to exit selection mode
