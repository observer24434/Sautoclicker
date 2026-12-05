# Sautoclicker

**A very fast, modern auto clicker for Linux. Works on both Wayland and X11.**

Many Linux auto clickers rely on `xdotool`, which only works on X11. Sautoclicker sends clicks through the kernel (`uinput`), so it works on Wayland and X11 and can do thousands of clicks per second.

- Works on **Wayland and X11**
- Global **F6** start/stop hotkey on both Wayland and X11
- Modern look that follows your system **dark / light** theme
- Your settings (interval, button, click limit, start delay) are **saved automatically**
- Live click counter and speed
- Needs only Python and Tk, no extra Python packages

> Linux only for now. The script also contains Windows and macOS code, but it is untested and there is no installer for them.

---

# 📥 Install

```sh
git clone https://github.com/observer24434/Sautoclicker.git
cd Sautoclicker
sh install.sh
```

**Then log out and back in once**, and open **Sautoclicker** from your app menu.

The installer installs Python and Tk, sets up the permissions, and adds Sautoclicker to your app menu. Do not run it with `sudo`; it asks for your password itself when needed.

It also adds a `sautoclicker` command to `~/.local/bin`, so you can start the app from any terminal. If your terminal says the command is not found, add `~/.local/bin` to your `PATH`.

Supported package managers:

| Distros | Package manager |
|---|---|
| Arch, Manjaro, CachyOS, EndeavourOS | `pacman` |
| Debian, Ubuntu, Linux Mint, Pop!_OS | `apt` |
| Fedora, Nobara | `dnf` |
| openSUSE | `zypper` |
| Void, Alpine | `xbps`, `apk` (best effort, less tested) |

If a package step fails, the installer prints a warning and keeps going, since the packages may already be installed.

### Immutable systems (Silverblue, Kinoite, Bazzite ...)

The installer cannot install packages there. If Tk is missing, run `rpm-ostree install python3-tkinter` and reboot, or run the installer inside a toolbox/distrobox container.

### Any other distro (Gentoo, NixOS ...)

1. Install **Python 3** and **Tk** (`tkinter`) with your package manager.
2. Give yourself access to `/dev/uinput`:

   ```sh
   echo 'KERNEL=="uinput", GROUP="input", MODE="0660", TAG+="uaccess"' | sudo tee /etc/udev/rules.d/99-uinput.rules
   sudo modprobe uinput
   sudo udevadm control --reload-rules && sudo udevadm trigger --name-match=uinput
   sudo usermod -aG input $USER
   ```

3. Run `sh install.sh --no-system`, then log out and back in.

---

# 🖱️ How to use

1. Open **Sautoclicker**.
2. Set the **interval** in milliseconds. The default is `50` ms.
3. Choose the **mouse button** (left, middle or right).
4. Set a **click limit** (`0` = endless) and a **start delay** in seconds. Your settings are saved automatically.
5. Press **Start** (or **F6**), then move the mouse to your target during the countdown.
6. Press **F6** again, or click **Stop**, to stop.

Clicks always happen at the current mouse pointer position.

**About 0 and 1 ms:** these are the fastest settings, but they can freeze or crash browsers and games. The app shows a warning and a **Use 50** button. Most websites and games cannot use more than 100 to 200 clicks per second anyway.

## The F6 hotkey

- **X11:** uses `pynput` if it is installed (the installer tries to install it).
- **Wayland:** the app reads the F6 key directly from `/dev/input`. This needs the `input` group, which the installer sets up, so you must log out and back in once. The app only looks for the F6 key press and does not store or log anything.
- If neither works, F6 only works while the Sautoclicker window is focused. The app tells you this in its status line.

You can also stop by moving the mouse onto the **Stop** button, using a click limit, or binding a key in your desktop settings to `pkill -f sautoclicker.py`.

---

# 🛠️ Troubleshooting

Run the built-in check and read what it says:

```sh
sautoclicker --check                # after install.sh
python3 sautoclicker.py --check     # from inside the cloned repo folder
```

- The badge in the app should say **uinput**. If it says **slow mode** or **xtest**, the check tells you why (usually: log out and back in once).
- The `hotkey F6` line should say **evdev** (Wayland) or **pynput** (X11). If it says **window**, F6 only works with the window focused.
- Errors are saved to `~/.config/sautoclicker/error.log`.
- If the app seems to keep running after you close it, check with `pgrep -af sautoclicker` and open an issue with the output.

# 🗑️ Uninstall

```sh
sh install.sh --uninstall
```

Your settings in `~/.config/sautoclicker` are kept. The uinput permission rule is also left in place; delete `/etc/udev/rules.d/99-uinput.rules` yourself if you want it gone.

---

## Files in this repo

- `install.sh` - one-file installer (contains the whole app)
- `sautoclicker.py` - the app (same code as inside `install.sh`)
- `cursor.png` - the app icon

## License

MIT, see [LICENSE](LICENSE).
