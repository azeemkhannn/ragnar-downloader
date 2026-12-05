# Privacy policy

*Ragnar Downloader and the Ragnar browser extension, by Azee studio. Last updated: December 5, 2026.*

## Short version

Ragnar does not collect, sell or share your personal data. There are no accounts, no ads, no
telemetry and no analytics. Everything Ragnar knows about your downloads stays on your computer.

## The browser extension

The extension's only job is to hand downloads from your browser to the Ragnar app installed on
the same computer. To do that it reads:

* the **address of the file** you download and of the **page** it came from,
* the **file name** and **size** the browser reports,
* your browser's **user agent**,
* the **cookies of that site only**, so downloads that need your login (for example a file in
  your cloud storage) keep working in Ragnar. Cookies of account and sign-in sites are not read,
* addresses of **video and audio streams** on the page you are on, to show them in the popup and
  the *Download video* button.

All of this goes **only to the Ragnar app on your own computer**, through the browser's native
messaging. The extension makes no network requests of its own and talks to no server: not ours,
not anyone else's. It keeps its settings (for example whether to capture downloads) in your
browser's local storage.

The extension asks for broad permissions (access to all sites, cookies, downloads) because a
download manager must be able to take over a download from any site. It uses them only as
described above.

## The desktop app

The app stores your download list, settings and logs in its data folder on your computer
(`%APPDATA%\Ragnar` on Windows, `~/Library/Application Support/Ragnar` on macOS,
`~/.local/share/ragnar` on Linux). Nothing is uploaded.

The app connects to the internet only:

* to **download the files you ask for**, from the sites they are on,
* to **github.com**, to download and update its video tools (yt-dlp, ffmpeg, deno) from their
  official releases,
* to **huggingface.co**, only if you download an AI model from there,
* to **sponsor.ajay.app** (SponsorBlock), only if you turn that feature on. It is off by default.

The in-app update check is turned off for now; new versions are published on our
[Releases page](https://github.com/azeemkhannn/ragnar-downloader/releases).

**Export diagnostics** (Settings → Advanced) creates a zip of logs on your computer. It is shared
only if you choose to attach it to a bug report yourself.

## Children

Ragnar is a general-purpose tool and does not knowingly collect any information from anyone,
including children.

## Changes

If this policy changes, the new version will be published here with a new date.

## Contact

Questions about privacy: [open an issue](https://github.com/azeemkhannn/ragnar-downloader/issues).
