# **Gnome in Arch**

⬅️ [Arch Linux](Arch-Linux.md)

> First, do a minimal Install of Arch Linux and then continue

## **Steps**

```bash
# Basic Stuff
sudo pacman -Syu
sudo pacman -S git vim base-devel 

# Install Paru
git clone https://aur.archlinux.org/paru.git
cd paru && makepkg -si

# Install Basic Gnome stuff
sudo pacman -S gnome-shell gnome-session gnome-control-center gnome-terminal nautilus xdg-desktop-portal-gnome

# Install Login manager (terminal based)
paru -S greetd greetd-tuigreet
```

---

### Edit the configuration file

Open `/etc/greetd/config.toml` with an editor (such as `vim`):

```bash
sudo vim /etc/greetd/config.toml
```

Find the `[default_session]` section and modify the `command` line to point to `tuigreet`. To allow you to choose between Hyprland (Caelestia) and GNOME at login, it is recommended to use the `--sessions` parameter to point to the session directory:

```toml
[default_session]
command = "tuigreet --sessions /usr/share/wayland-sessions:/usr/share/xsessions" # Edit this line
user = "greeter" # Leave this line as it is
```

*Save and Quit this config file.*

> **Note**: The `user` defaults to `greeter`, and usually no modification is needed.

### Enable the service

```bash
sudo systemctl enable greetd.service
```

### Reboot to test

```bash
reboot
```

After reboot, you should see the TUI login interface in the terminal.

---

## **Gnome Related stuffs**
- Log into the system Using GUI
- Open `Settings`
- Go to `Power`
- Turn off `Automatic Screen Blank`
