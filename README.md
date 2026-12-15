# FxmlKino for Samsung, LG and Android TVs

[Русская версия](README.ru.md)

**Step-by-step guides with videos: [fxmlkino.vercel.app](https://fxmlkino.vercel.app)** · [overview on YouTube](https://youtu.be/ra_tcWIw6oU)

**FxmlKino** shows the movie sites [HDRezka](https://kz.rezka.biz/), [Kinogo](https://sim.kinogo.tm/) and
[Filmix](https://filmix.gg/) (its own Fork browser portal, filmix.red), a Lampa-style TMDB catalog, and two TV services on Samsung (Tizen) and
LG (webOS) Smart TVs, Android TV, TV boxes and phones, as [Fork browser](https://wiki.forkbrowser.top/wiki/FXML)
(FXML) pages.

## Install

| Device | Guide |
|---|---|
| Samsung (Tizen, 2017 on, including 2022+) | [INSTALL-SAMSUNG.md](INSTALL-SAMSUNG.md) |
| LG (webOS) | [INSTALL-LG.md](INSTALL-LG.md) |
| Android TV, TV boxes, phones (Android 6+) | [INSTALL-ANDROID.md](INSTALL-ANDROID.md) |

TV services (need your own account): [QINO ТВ](QINO.md) · [Казахтелеком ТВ](KAZAKHTELECOM.md).

## What it does

- No ads and no account needed for HDRezka and Kinogo.
- **A title's page** looks like VilkaDB's: the film's backdrop, poster, ratings (TMDB, IMDb, Kinopoisk),
  description, then buttons: the site's videos or seasons, **Трейлеры**, **Торренты**, **Ещё** (the same
  title on the other sites). Below: visitors' comments from the site, the cast with photos, related titles.
- Pick the season and the voice-over; its episodes then play one after another. Quality up to 1080p:
  videos start at Fork browser's **Settings → Video & Audio → Video quality** (720p by default) and can be
  switched in the player. Episodes start quickly: the TV prepares the next one while one plays.
- **Trailers** from YouTube (via TMDB), Russian ones first, played by Fork browser's YouTube player.
- **Torrents** for every title, from the [JacRed](https://github.com/jacred-fdb/jacred) search (rutracker,
  kinozal, rutor, nnmclub and others), as in Lampa: filters by quality and season, sorting by seeders, size
  or date. They play through Fork browser's **Fork TorrServe**: when a torrent needs it, choose
  **Установить Fork Torrserve**.
  - LG and Android: the app downloads the official [TorrServer](https://github.com/YouROK/TorrServer)
    (about 60 MB) once and runs it while FxmlKino is open.
  - Samsung: a Samsung TV doesn't let an app run TorrServer, so FxmlKino has a torrent client of its
    own. Nothing is downloaded for it; the film is kept in the TV's memory only while you watch, and
    nothing is uploaded to other people.
- **Lampa**: the TMDB catalog the way [Lampa](https://github.com/yumata/lampa) shows it (now watching, in
  cinemas, popular, top, genres, search), title cards with trailers, torrents, TMDB reviews and the cast,
  and a search for the title on the three sites.
- **Filmix** (since 1.3.15): the portal's Filmix item opens [filmix.red](http://filmix.red/), Filmix's own
  portal for Fork browser (the real Filmix catalog, up to 4K). It needs a free Filmix account: the first
  time it shows a 4-character code; enter it on [filmix.gg/consoles](https://filmix.gg/consoles) (page
  «Приставки», up to 2 devices), then press **OK** on the remote. FullHD and above need Filmix PRO/PRO+.
  See [FILMIX.md](FILMIX.md).
- The sites are read **by the TV itself**: once installed, it needs no PC and no server. If the sites
  open on your computer, they should work on your TV too.
- Everything Fork browser needs is inside the app: it doesn't load its engine from Fork's servers.
  Since 1.3.12 it is the engine of Fork browser 1.3.1.
- **Updates itself** (Samsung and LG, from 1.3.12): the app checks this repository's latest release a
  minute after the start and every 12 hours, downloads the new version, checks its signature and switches
  to it at the next start. A version that doesn't start is skipped. Versions that change the package itself
  still need a new install; the portal says so. Android: install the new `FxmlKino.apk` from the release.
- **Настройки** on the portal: **При запуске** opens the last page (default), Fork browser's start page or
  the «FXML Кино» portal; the state of the updates, and **Вернуть версию из пакета** to go back to the
  installed version.
- The «FXML Кино» shortcut on Fork browser's start page can't be deleted by accident (it can be moved).

Tested on a Samsung UE65TU7500 (2020, Tizen 5.5) and an LG 55UP91 (webOS 6).

## If a video doesn't start

The app shows a short notice in the middle of the screen when a video doesn't start (format not
supported, torrent without peers, video unreachable…) and keeps a journal. To report an error:

1. Start the video, wait for the error and take a photo of the screen.
2. Open **«Журнал»** on the «FXML Кино» portal. Its first line shows an address like
   `http://<TV IP>:8787/log.txt`.
3. Open that address in a browser on a phone or PC (on the same network as the TV), copy the text and
   attach it to your report together with the TV model.

The journal is kept only in the TV's memory and is gone once the TV is switched off. It holds the
addresses of the pages you opened and the sites' answers, no logins or codes.

## Files

| File | Purpose |
|---|---|
| `FxmlKino.wgt` | The app for Samsung TVs before Tizen 7 (2017–2021), signed the way [TizenBrew](https://github.com/reisxd/TizenBrew) signs its build for them. TizenBrew Installer re-signs it for 2022+ TVs. Also attached to each [release](https://github.com/bizhuka/FxmlKino-TV/releases). |
| `FxmlKino.ipk` | The app for LG webOS TVs ([INSTALL-LG.md](INSTALL-LG.md)). |
| `FxmlKino.apk` | Release only (not in this repository): the Android app ([INSTALL-ANDROID.md](INSTALL-ANDROID.md)). |
| `FxmlKino-Installer-win-x64.zip`, `FxmlKino-Installer.apk` | Release only: FxmlKino Installer for Samsung TVs, from a Windows PC or an Android phone ([INSTALL-SAMSUNG.md](INSTALL-SAMSUNG.md#fxmlkino-installer-windows-or-android)). Built from [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung) v3.2.1 (MIT License). |
| `installer-apps.json`, `icon.png` | FxmlKino Installer's app list and FxmlKino's icon in it; the installer reads them from here. |
| `install.bat`, `install.ps1`, `tv-common.ps1`, `sdb.exe`, `FxmlKino-tizen7.wgt`, `README.txt` | The author's own installer and test package, for internal use. Not needed to install FxmlKino. |

This repository is generated by the author's build tool. The app's source isn't published here.
