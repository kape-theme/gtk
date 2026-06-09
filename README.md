# ☕ Kape for GTK

Kape is a warm, dark color theme for **GTK-based desktop environments**, rooted in coffee, earth, and amber tones. It supports GTK 2, GTK 3, GTK 4, GNOME Shell, Cinnamon, XFCE (Xfwm4), Labwc, Plank, and Metacity.

---

## Color Palette

| Element | Hex | Description |
|---------|-----|-------------|
| **Main Background** | `#181616` | Cozy dark background |
| **Sidebar / Titlebar** | `#1e1b1b` | Slightly lighter dark for contrast |
| **Text** | `#d4be98` | Warm cream/beige foreground |
| **Accent / Selection** | `#a08060` | Earthy coffee-brown highlight |
| **Success** | `#b4c76e` | Soft moss green |
| **Warning** | `#e7bb5c` | Amber yellow |
| **Error** | `#b53535` | Deep brick red |

See the main [Kape repository](https://github.com/kape-theme/kape) for the complete palette with RGB and HSL values.

---

## Prerequisites

To ensure all applications (especially older GTK 2 apps) render correctly, install the Murrine and Pixmap theme engines:

- **Arch Linux / Fedora / openSUSE / Gentoo**:
  - Install the Murrine engine package (e.g., `gtk-engine-murrine` or `gtk-engines-murrine`).
- **Debian / Ubuntu / Linux Mint**:
  ```bash
  sudo apt install gtk2-engines-murrine gtk2-engines-pixbuf
  ```

---

## Installation

### Option 1: Using Git (Recommended for updates)

1. Clone this repository directly into your local themes directory:
   ```bash
   git clone https://github.com/kape-theme/gtk.git ~/.themes/Kape-Dark
   ```

2. To update the theme in the future:
   ```bash
   cd ~/.themes/Kape-Dark
   git pull
   ```

### Option 2: Manual Installation

1. Create a `.themes` folder in your home directory if it doesn't already exist:
   ```bash
   mkdir -p ~/.themes
   ```

2. Download and extract this repository to `~/.themes/Kape-Dark/` (ensure that files like `index.theme` are located directly in `~/.themes/Kape-Dark/index.theme`).

---

## Applying the Theme

### GNOME / Budgie
Use **GNOME Tweaks** (Legacy Applications / GTK Theme) and the **User Themes** GNOME Shell extension to apply the shell theme.
- **Legacy Applications (GTK3)**: Set to `Kape-Dark`.
- **Shell Theme**: Set to `Kape-Dark`.

### XFCE
1. Go to **Settings** -> **Appearance** -> **Style** and select `Kape-Dark`.
2. Go to **Settings** -> **Window Manager** -> **Style** and select `Kape-Dark`.

### Cinnamon
Go to **System Settings** -> **Themes** and select `Kape-Dark` under Application and Desktop theme sections.

### Labwc
Copy the `labwc` theme folder to your config:
```bash
mkdir -p ~/.config/labwc
cp -r ~/.themes/Kape-Dark/labwc/* ~/.config/labwc/
```

### Plank Dock
To apply the Plank theme:
```bash
mkdir -p ~/.local/share/plank/themes/
ln -sf ~/.themes/Kape-Dark/plank ~/.local/share/plank/themes/Kape-Dark
```
Then open Plank preferences (`plank --preferences`) and choose `Kape-Dark` as the theme.

---

## Troubleshooting & Tweaks

### GTK 4 / Libadwaita Applications
Many modern GNOME applications use **Libadwaita** and ignore user-installed GTK themes by default. To force them to use Kape-Dark, symlink the GTK 4 styles to your config folder:
```bash
mkdir -p ~/.config/gtk-4.0
ln -sf ~/.themes/Kape-Dark/gtk-4.0/assets ~/.config/gtk-4.0/assets
ln -sf ~/.themes/Kape-Dark/gtk-4.0/gtk.css ~/.config/gtk-4.0/gtk.css
ln -sf ~/.themes/Kape-Dark/gtk-4.0/gtk-dark.css ~/.config/gtk-4.0/gtk-dark.css
```

### Flatpak Applications
Flatpak applications do not read from your local `~/.themes` directory by default. To make Kape-Dark available to Flatpak applications, run the following commands:

```bash
# Allow Flatpaks to read the user themes folder
flatpak --user override --filesystem=~/.themes:ro

# Force Flatpaks to use Kape-Dark
flatpak --user override --env=GTK_THEME=Kape-Dark
```

---

## Components Included

- **`gtk-2.0`** - Legacy GTK 2 styles
- **`gtk-3.0`** - Modern GTK 3 style rules
- **`gtk-4.0`** - Modern GTK 4 style rules
- **`gnome-shell`** - Custom style for the GNOME desktop shell
- **`cinnamon`** - Theme layout for the Cinnamon Desktop environment
- **`xfwm4`** - Window decorations for XFCE's window manager
- **`metacity-1`** - Metacity window manager decorations
- **`labwc`** - Configuration for the Labwc Wayland compositor
- **`plank`** - Sleek docking container style

---

## Credits

Special thanks to [meaayu](https://github.com/meaayu) for the initial implementation of this port.

## Contributing

Found a bug, visual inconsistency, or want to add support for another desktop element? Feel free to open an issue or submit a Pull Request.

Contributions to the main theme scheme should be directed to the [main Kape repository](https://github.com/kape-theme/kape).

## License

MIT © [gabiuz](https://github.com/gabiuz)
