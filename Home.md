<p align="center"><img src="banner.png" alt="hyprtk-term — part of the hyprtk suite" width="100%" /></p>

# hyprtk-term

**Part of the hyprtk suite** · version **0.2.7** · [repository ↗](https://github.com/hyprtk/hyprtk-term) · [changelog ↗](https://github.com/hyprtk/hyprtk-term/blob/main/CHANGELOG.md)


A fast, theme-aware terminal emulator for the hyprtk desktop — Qt Quick/QML on
the front, Python in the middle and **libvterm** (Neovim's emulator core)
underneath. It follows the wallpaper, opens in a few hundred milliseconds and
keeps a real shell honest: alt screen, truecolor, wide characters, scrollback,
mouse reporting and bracketed paste all work.


![hyprtk-term rendering a shell](probe.png)
![scrollback search](search.png)

## Features

**Emulation**
- libvterm core: ECMA-48 / xterm, DEC private modes, alt screen, scroll regions, reflow on resize
- 16-colour palette from pywal, 256-colour cube, 24-bit truecolor
- Bold, italic, underline (single/double/curly), strike, reverse, conceal, blink
- Wide (CJK) and combining characters, emoji fallback through the system font
- **Box drawing and block elements are drawn, not typed**: every code point in
  U+2500-U+259F is painted as rectangles, lines and arcs inside its cell, so
  frames, rules and block art stay seamless whatever the font contains
- OSC 52 clipboard (both directions), OSC 0/2 window title, bracketed paste
- Mouse reporting (click, drag, any-motion) for TUI apps, with Shift to override

**Window**
- Tabs with the running program's title, middle-click to close, bell indicator
- Scrollback (10,000 lines by default) with wheel scroll and jump-to-bottom
- **Scrollback search** (`Ctrl+Shift+F`): plain or regex, case toggle, match
  count, next/previous, active match highlighted
- Linear selection, double-click word select, select-all, copy/paste
- Right-click menu, font zoom, settings sheet (`Ctrl+,`)

**Suite**
- Palette resolved from the same pywal/bar source as the editor, the file
  manager and the bar; a wallpaper change reloads every open tab
- Symbols Nerd Font chrome, v09 suite icon, `hyprtk-term.desktop`

## Install

**Arch**

```bash
sudo pacman -S libvterm python-pyside6
./install.sh
```

**Debian / Ubuntu** — `sudo apt install libvterm0 python3-pyside6.qml`
(Debian 12 and Ubuntu 24.04 package PySide6 without the QML modules; the
installer falls back to a private venv for those).

**Fedora** `sudo dnf install libvterm python3-pyside6`, **openSUSE**
`sudo zypper in libvterm0 python3-pyside6`, **Void** `sudo xbps-install libvterm
python3-PySide6`, **Alpine** `apk add libvterm py3-pyside6`.

The installer copies a tree to `~/.local/share/hyprtk-term`, links
`~/.local/bin/hyprtk-term`, writes the desktop entry with absolute paths and
registers the icon. `--system` installs under `/usr/local` for the live ISO,
`--uninstall` removes it again.

## In this wiki

- **[Configuration](Configuration)**
- **[Development](Development)**
- **[How it works](How-it-works)**
- **[Usage](Usage)**

---

Install instructions are in the [repository README ↗](https://github.com/hyprtk/hyprtk-term#install); the wiki keeps the longer-form notes.
