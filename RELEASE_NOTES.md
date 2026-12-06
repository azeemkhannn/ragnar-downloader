# Ragnar Downloader 1.3.1 — Many connections. One file.

A fast, open-source download manager for Windows, Linux and macOS, with browser integration
and video downloads.

## What's new in 1.3.1

* **New look**: a raven logo and a blue theme.
* **Firefox add-on on Mozilla's add-on site**: install it from
  [addons.mozilla.org](https://addons.mozilla.org/firefox/addon/ragnar-downloader/) and Firefox
  keeps it up to date. *Settings → Browser integration → Add to Firefox* opens it.
* **Drag files out of the list**: drag a finished download by its icon into a folder, a chat, an
  e-mail or a video editor. When its row is selected, every selected finished file goes along.
  Windows and macOS.
* **Open the file from its notification**: on Windows, clicking the *Download complete*
  notification opens the file.
* **Source page opens in the browser**: the *Source page* row under the list has a button that
  opens the page.
* **Toolbar buttons show their icons** in Settings → Appearance, and *Stop all* has a pause sign.

### Fixes

* **Windows**: Ragnar no longer turns itself back on in the startup apps after you turned it off
  in Windows (Task Manager or Settings → Apps → Startup).
* **macOS**: long MP4 videos no longer lose their sound after about 5 minutes in QuickTime and
  other Apple players.
* **Windows**: the installer shows what it's doing instead of hiding it behind *Show details*.
* When a file can't be prepared for dragging out of Ragnar, the drag stops and the log says why,
  instead of Ragnar closing.

These come from Prism 1.3.1, the project Ragnar is based on.

## What's new in 1.3.0

* **First Ragnar release.** Ragnar Downloader is based on
  [Prism](https://github.com/FortoGraphy/prism-download-manager) 1.3.0 by Jan Sechovec and the
  Prism contributors (MIT). It has everything Prism 1.3.0 has: segmented downloads with resume,
  queues and scheduling, speed limits, torrents and magnet links, video downloads through
  yt-dlp, the browser extension for Chrome, Edge, Brave and Firefox, and control from AI agents
  and the command line (off until you turn it on in Settings → *MCP & CLI*).
* **New name** everywhere you see it (`ragnar.exe`, `ragnar-native-host`, the data folder `%APPDATA%\Ragnar`, `.ragnarpart`
  for unfinished files).
* **Own browser extension IDs**, so Ragnar and Prism can be installed side by side without
  taking over each other's extension.
* **In-app updates are turned off** until Ragnar has its own update signing key. New versions
  come from the [releases page](https://github.com/azeemkhannn/ragnar-downloader/releases).
* **Security fixes** in bundled libraries (url, cookie, rustls-webpki, root certificates, zip).

Prism's own release history, up to 1.3.0, is in
[its release notes](https://github.com/FortoGraphy/prism-download-manager/blob/main/docs/RELEASE_NOTES.md).
