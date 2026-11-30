# Installation

## Requirements

- **Python 3.10+** (for source installation)
- **PySide6** (Qt6 bindings)
- **yt-dlp** (for YouTube stream detection)
- **Streamlink** (optional, for launching streams)
- **mpv** (optional, default video player)

---

## Flatpak (Recommended)

Flatpak is the easiest way to install Livestream List. All dependencies are bundled.

### Download

1. Go to the [Releases page](https://github.com/mkeguy106/livestream.list.qt/releases/latest)
2. Download `livestreamListQt-vX.Y.Z.flatpak`

### Install

```bash
# Install the Flatpak (installs KDE runtime from Flathub if needed)
flatpak install --user ~/Downloads/livestreamListQt-v*.flatpak
```

### Run

```bash
# From terminal
flatpak run app.livestreamlist.LivestreamListQt

# Or launch from your application menu: "Livestream List (Qt)"
```

### Update

Download the new version and install it over the existing one:

```bash
flatpak install --user ~/Downloads/livestreamListQt-vNEW.flatpak
```

---

## Windows

### Download

1. Go to the [Releases page](https://github.com/mkeguy106/livestream.list.qt/releases/latest)
2. Download `livestream-list-qt-vX.Y.Z-Setup.exe`

### Install

Run the installer and follow the prompts. The installer bundles all Python dependencies and en_US spellcheck dictionaries.

### External Dependencies

Streamlink and mpv are **not** included in the installer. Install them separately and make sure they are in your system PATH:

- [Streamlink](https://streamlink.github.io/install.html) - Required for launching Twitch and Kick streams
- [mpv](https://mpv.io/installation/) - Default video player

yt-dlp (used for YouTube stream detection and playback) is bundled with the installer.

If Streamlink or the player cannot be found when you play a stream, the app shows a "Can't Start Playback" message naming the missing program. Preferences > Playback shows under each location field whether the program was found.

### Uninstall

Use **Settings > Apps > Installed apps** (Windows 11) or **Control Panel > Programs and Features** (Windows 10) to uninstall. To remove configuration data, delete:

- `%APPDATA%\livestream-list-qt\`

---

## From Source

For developers or users who prefer native installation.

### Clone Repository

```bash
git clone https://github.com/mkeguy106/livestream.list.qt.git
cd livestream.list.qt
```

### Create Virtual Environment

```bash
python -m venv .venv
source .venv/bin/activate
```

### Install

```bash
# Standard installation
pip install -e .

# With development dependencies (ruff, mypy, pytest)
pip install -e ".[dev]"
```

### Run

```bash
# Using the installed command
livestream-list-qt

# Or run as module
python -m livestream_list
```

---

## Dependencies (Source Installation)

If installing from source, you may need to install system dependencies:

### Debian/Ubuntu

```bash
sudo apt install python3-pip python3-venv streamlink mpv
```

### Fedora

```bash
sudo dnf install python3-pip streamlink mpv
```

### Arch Linux

```bash
sudo pacman -S python-pip streamlink mpv
```

### yt-dlp

yt-dlp is required for YouTube stream detection:

```bash
pip install yt-dlp
# or
sudo apt install yt-dlp  # Debian/Ubuntu
```

---

## Uninstall

### Flatpak

```bash
flatpak uninstall app.livestreamlist.LivestreamListQt
```

### Source Installation

Remove the virtual environment and config directory:

```bash
rm -rf .venv
rm -rf ~/.config/livestream-list-qt
rm -rf ~/.local/share/livestream-list-qt
```

---

## Configuration Paths

| Path | Contents |
|------|----------|
| `~/.config/livestream-list-qt/settings.json` | App settings |
| `~/.config/livestream-list-qt/channels.json` | Channel list |
| `~/.local/share/livestream-list-qt/` | Data files |

---

## Next Steps

After installation:

1. [[Getting-Started]] - Add your first channels
2. [[Preferences]] - Configure the app
3. [[Streamlink]] - Set up stream playback
