
# My Custom Serpantinum & Hyprland Preset

My custom Serpantinum shell and Hyprland window manager preset for Arch Linux and Arch-based distros (CachyOS, EndeavourOS, Manjaro).

## 📸 Preview
<img width="1920" height="1078" alt="Screenshot_2026-12-31-190302" src="https://github.com/user-attachments/assets/8a5e39c3-f85b-4448-991f-192f3288eec4" />
<img width="1920" height="1078" alt="Screenshot_2026-12-31-190309" src="https://github.com/user-attachments/assets/4712a63e-12da-4f58-9e82-4b23a644c722" />
<img width="1920" height="1078" alt="Screenshot_2026-12-31-190314" src="https://github.com/user-attachments/assets/f985c297-dd09-486c-aac2-1aae501316bf" />
<img width="1920" height="1078" alt="Screenshot_2026-12-31-190324" src="https://github.com/user-attachments/assets/fe34fe36-4ed7-4de4-8390-c89888bf11ad" />
## 📦 What's Included

- `.config/serpantinum/` — shell and panel settings
- `.config/hypr/` — Hyprland configuration (keybinds, monitors, autostart, animations)
- `.config/kitty/` — terminal theme and configuration
- `.config/fish/` — Fish shell configuration
- `.config/gtk-3.0/` & `.config/gtk-4.0/` — GTK application themes
- `.config/qt6ct/` — Qt6 color scheme

 📥 How to Download and Install (for Arch-based distros)

### 1. Install the required packages (git, hyprland, kitty, fish, qt6ct)

```sudo pacman -S --needed git hyprland kitty fish qt6ct ```

(The Serpantinum shell itself must be installed separately.)

2. Clone the preset from GitHub

```git clone https://github.com/juk18385-arch/My-custom-Serpantinum-Hyprland-preset-for-Arch-Linux-.git```

3. Navigate into the cloned folder

```cd My-custom-Serpantinum-Hyprland-preset-for-Arch-Linux-```

4. Back up your current configs (optional, but recommended)
For Bash / Zsh:

```mkdir -p ~/.config_backup```

``` cp -r ~/.config/{hypr,serpantinum,kitty,fish,gtk-3.0,gtk-4.0,qt6ct} ~/.config_backup/ 2>/dev/null || true``` 

For Fish:

```mkdir -p ~/.config_backup ```
```for d in hypr serpantinum kitty fish gtk-3.0 gtk-4.0 qt6ct```
    ```cp -r ~/.config/$d ~/.config_backup/ 2>/dev/null
end```

5. Copy the preset files to your config directory

```cp -r .config/* ~/.config/```

6. Apply the changes
Simply reboot your PC (or run the command below in the terminal):

```reboot```

Or Download as ZIP
Click the green <> Code button → Download ZIP.

Extract the archive.

Copy the contents of the .config folder into your home directory (~/.config/).

Reboot your PC.
