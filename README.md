# linux-google-chat — Linux Google Chat

**Current version: 0.1.11 (2026-12-12)**

Google Chat in its own window on Ubuntu – a light, native GTK4/libadwaita app with the Google Chat web page inside
(WebKitGTK). It stays signed in, lives in the tray, counts unread messages on the dock icon and shows GNOME
notifications that open the right conversation.

**Unofficial – not affiliated with, endorsed or sponsored by Google.** "Google Chat" is a trademark of Google LLC.
The app icon is our own design. The interface is available in **English and Polish**.

## Features

- **Google Chat in a native window**: our own header bar (Home, Reload, Do Not Disturb, menu) with the unread count
  under the title; the Chat page itself is the real one from Google.
- **Stays signed in**: you sign in once on Google's own page – the app never sees or stores your password. The session
  (cookies, site data) is kept in `~/.local/share/linux-google-chat`.
- **Tray icon** with a dot for new messages and a menu: Show Chat (with the count), Do Not Disturb, Preferences, Quit.
  Closing the window keeps the app running in the tray (can be turned off). Needs the AppIndicator extension, which
  Ubuntu has by default.
- **Unread counter on the dock icon** (Ubuntu Dock).
- **GNOME notifications** for new messages; clicking one opens the window on that conversation.
- **Do Not Disturb**: one click mutes notifications (also from the tray); shown under the window title.
- **Downloads** go straight to your Downloads folder (no overwriting – a number is added), with an *Open* button.
- **Links** outside Google open in your default browser.
- **Spell checking** in Polish and English (uses the `hunspell-pl` / `hunspell-en-us` dictionaries).
- **Zoom**: Ctrl + / Ctrl − / Ctrl 0, remembered between runs.
- **Themes** (menu → Theme, or Preferences): **System** (standard Ubuntu/GNOME look), **Aurora** (pastel glass in light
  mode, an aurora glow on deep navy in dark mode – follows the system light/dark setting; violet → cyan gradient on the
  main buttons) and **Studio Pro** (dark, ergonomic: graphite, one muted amber accent, tabular digits).
- **App icon follows the system light/dark theme** – also while the app is closed: a tiny session service started
  with GNOME waits for the theme-change signal and swaps the icon in the dock and app grid at once.
- **Start with the system** in the background (only the tray icon), splash screen with the version, About with the
  project link.

## Installation

Download the latest `linux-google-chat_<version>_all.deb` from the
[Releases page](https://github.com/jgu-linux-apps/linux-google-chat/releases/latest):

```bash
sudo apt install ./linux-google-chat_<version>_all.deb
```

Requirements: Ubuntu 24.04+ (libadwaita ≥ 1.5, WebKitGTK 6). Dependencies install automatically.

```bash
linux-google-chat              # open
linux-google-chat --hidden     # start in the tray only
linux-google-chat --version
```

## Keyboard shortcuts

| Keys | Action |
|---|---|
| F5 | Reload |
| Ctrl + / Ctrl − / Ctrl 0 | Zoom in / out / actual size |
| Ctrl , | Preferences |
| Ctrl Q | Quit |

## Building from source

The source code lives in the repository's `src/` folder; `.deb` packages are published on
[Releases](https://github.com/jgu-linux-apps/linux-google-chat/releases). Pushing a `vX.Y.Z` tag that matches `VERSION`
in `src/src/lgc/__init__.py` runs GitHub Actions, which build the package and publish the release. Inside `src/`:

```bash
python3 tools/make_icons.py data/icons     # app and tray icons
./packaging/build-deb.sh                   # -> dist/linux-google-chat_<version>_all.deb
./bin/linux-google-chat                    # run without installing
```

Layout: `src/lgc/window.py` (window, WebKit session, links, downloads, zoom), `src/lgc/app.py` (splash, tray, dock
counter, notifications, Do Not Disturb, About), `src/lgc/themes.py`, `src/lgc/prefs.py`, `src/lgc/desktop.py` (dock
counter, autostart, light/dark icon service), `src/lgc/tray.py` (StatusNotifierItem over D-Bus), `src/lgc/i18n.py`.

## Version history

- **0.1.11** (2026-12-12) – Chat no longer piles up empty "Google Chat" players in GNOME's media pill: WebKit registered an MPRIS player for every page sound, so short sounds (notification chimes) now play through Web Audio, which registers nothing; videos, calls and longer recordings play as before.
- **0.1.10** (2026-12-05) – videos (mp4) sent in Chat show their picture again (black with the NVIDIA driver: WebKit no longer takes GStreamer frames as DMA-BUF); Do Not Disturb now also mutes the page, so Chat's own notification sound stays quiet and does not show up in GNOME's media player pill.
- **0.1.9** (2026-11-22) – notifications work again after a restart (Chat is allowed to notify from the start, WebKit forgot the permission between runs); Chat no longer shows up in GNOME's media player pill because of its notification sounds.
- **0.1.8** (2026-11-18) – pasting and dropping images and files works: Ctrl+V with a screenshot or with files copied in Files (Nautilus), and files dragged from Files, now arrive in Chat as attachments instead of nothing or a `file://` path.
- **0.1.7** (2026-11-15) – the dark tray icon has no gradient rim any more, like the app icon (new icon names, so GNOME shows the new look at once, without logging out).
- **0.1.6** (2026-11-14) – the dark app icon has no gradient rim any more, the same as the other apps of the series (the tray icon keeps it, for contrast on the dark top bar).
- **0.1.5** (2026-11-14) – notifications disappear from GNOME after you click them, when you read the message in the app, and when nothing is unread any more (they now go straight through `org.freedesktop.Notifications`, so the app can close them itself); the same for the “keeps running in the tray” hint. The splash screen no longer shows light corners with the Aurora and Studio Pro themes.
- **0.1.2** (2026-11-13) – the Chat page now turns dark with dark themes (Studio Pro, and System/Aurora when the system is dark): WebKitGTK reads the page colour scheme only from GTK's “prefer dark theme” flag, which libadwaita does not set; the splash screen is no longer transparent. Tip: in Google Chat settings set *Theme* to *System default* so the page follows the app.
- **0.1.1** (2026-11-13) – **critical fix:** a separator in the tray menu used item id 0, which in the DBusMenu protocol is the menu root. The AppIndicator extension then saw a menu containing itself and **froze GNOME Shell** seconds after the app started. Ids are now unique and positive, and the tray module refuses id 0. Do not use 0.1.0.
- **0.1.0** (2026-11-13) – first version.

---

made by: JGu · Supported by Claude
