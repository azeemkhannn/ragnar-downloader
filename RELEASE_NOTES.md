# Ragnar Downloader 1.3.0 — Many connections. One file.

A fast, open-source download manager for Windows, Linux and macOS, with browser integration
and video downloads.

## What's new in 1.3.0

* **First Ragnar release.** Ragnar Downloader is based on
  [Prism](https://github.com/FortoGraphy/prism-download-manager) 1.3.0 by Jan Sechovec and the
  Prism contributors (MIT). It has everything Prism 1.3.0 has: segmented downloads with resume,
  queues and scheduling, speed limits, torrents and magnet links, video downloads through
  yt-dlp, the browser extension for Chrome, Edge, Brave and Firefox, and control from AI agents
  and the command line (off until you turn it on in Settings → *MCP & CLI*).
* **New name and look**: the Ragnar rune logo, an ember theme, and new names everywhere you see
  them (`ragnar.exe`, `ragnar-native-host`, the data folder `%APPDATA%\Ragnar`, `.ragnarpart`
  for unfinished files).
* **Own browser extension IDs**, so Ragnar and Prism can be installed side by side without
  taking over each other's extension.
* **In-app updates are turned off** until Ragnar has its own update signing key. New versions
  come from the [releases page](https://github.com/azeemkhannn/ragnar-downloader/releases).
* **Security fixes** in bundled libraries (url, cookie, rustls-webpki, root certificates, zip).

Prism's own release history, up to 1.3.0, is in
[its release notes](https://github.com/FortoGraphy/prism-download-manager/blob/main/docs/RELEASE_NOTES.md).
