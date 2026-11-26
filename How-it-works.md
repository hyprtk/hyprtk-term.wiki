# How it works

```
PTY (pty.fork)  ->  libvterm (ctypes)  ->  row runs  ->  QPainter  ->  QML
```

- `hyprtk_term/vtcapi.py` — every libvterm signature and struct in one dict, so
  no call can be added with a missing `restype` (that bug segfaults).
- `hyprtk_term/vt.py` — the emulator: feed, damage-tracked row cache,
  scrollback ring of raw cells, key/mouse encoders, OSC 52 hooks.
- `hyprtk_term/ptyproc.py` — fork/exec, winsize, non-blocking reads.
- `hyprtk_term/terminal.py` — one QT object per tab, PTY watched by a
  `QSocketNotifier` on the GUI thread.
- `hyprtk_term/view.py` — the painted grid, selection, mouse, keys.
- `hyprtk_term/boxdraw.py` — geometry for box drawing and block elements,
  emitted through a small canvas protocol so it needs no Qt and is unit tested
  against a recording canvas.
- `hyprtk_term/qml/` — tabs, settings, theme.

Measured on this machine: 12 MB/s parse throughput, ~2 ms to re-read an 80x24
grid, ~3 ms to paint it. Numbers and method in [RESEARCH.md](RESEARCH.md).

---

Back to **[Home](Home)** · [repository ↗](https://github.com/hyprtk/hyprtk-term)
