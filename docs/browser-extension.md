# Installing the Ragnar browser extension

The extension is what makes Ragnar feel like magic in the browser:

* clicking a download link opens Ragnar's **Download File** window instead of the browser's
  download bar (hold **Alt** while clicking to let the browser handle it),
* a **Download video** button appears over video players — choose **MP4 + quality** or
  **MP3**,
* right-click menu: *Download with Ragnar*, *Download all links / images / videos*,
* the toolbar popup lists every video and audio stream found on the page, one row per stream
  with its qualities to pick from; it follows the page as you move around a site, and **Clear**
  empties it.

> The Ragnar **app must be installed first** — the extension talks to it through a small
> helper that the installer registers. Ragnar → **Settings → Browser integration** shows the
> status of every browser and repairs it with one click.

> **Easiest way:** Ragnar guides you through this on first start, and any time from
> **Settings → Browser integration**, and turns green when the extension connects.

> **Chrome Web Store listing is on the way.** Until then, Chrome-based browsers add the
> extension by hand as shown below; it takes about a minute. Firefox installs it in one click.

## Chrome, Edge, Brave, Opera, Vivaldi, Helium

1. Ragnar → **Settings → Browser integration** → *Add it by hand*, or download
   `ragnar-chromium.zip` from the
   [latest release](https://github.com/azeemkhannn/ragnar-downloader/releases/latest) and unzip
   it into a folder that stays.
2. Open the extensions page (`chrome://extensions`, `edge://extensions`, `brave://extensions`, …)
   and turn on **Developer mode**.
3. Click **Load unpacked** and pick that folder.
4. Pin the Ragnar icon: click the puzzle icon in the toolbar → pin **Ragnar**.
5. Click the Ragnar icon — it should say **Connected**.

A copy added by hand doesn't update by itself: after a Ragnar update, click ↻ next to Ragnar on
the extensions page.

## Firefox, Zen and Waterfox

**[Install Ragnar's Firefox add-on](https://azeemkhannn.github.io/ragnar-downloader/firefox/ragnar-firefox.xpi)**
(Firefox 140 or later)

1. Open the link above in Firefox, Zen or Waterfox.
2. Firefox asks whether to add Ragnar: click **Add**.
3. Click the Ragnar icon in the toolbar — it should say **Connected**.

The add-on is signed by Mozilla and updates itself. It is published by Azee studio on GitHub,
not listed on the Firefox Add-ons site.

### Prefer to add it by hand?

Firefox keeps an extension added by hand only until it restarts, unless it is a Developer
Edition, Nightly or ESR:

* **Try it now (until restart):** open **`about:debugging#/runtime/this-firefox`** →
  **Load Temporary Add-on…** → pick `manifest.json` inside the **`firefox`** folder. Ragnar →
  Settings → Browser integration shows the folder (it's also in `ragnar-firefox.zip` on the
  [latest release](https://github.com/azeemkhannn/ragnar-downloader/releases/latest)).
* **Permanent (Firefox Developer Edition / Nightly / ESR):** open `about:config`, set
  `xpinstall.signatures.required` to `false`, then open `about:addons` → gear icon →
  **Install Add-on From File…** → pick `ragnar-firefox.zip`.

## Already using IDM or another download manager?

Their browser extensions compete for the same downloads. Disable (or remove) the
*IDM Integration Module* or similar extensions in `chrome://extensions`, otherwise they may
grab downloads before Ragnar sees them.

## Troubleshooting

| Symptom | Fix |
|---|---|
| Popup says **Not connected** / *Ragnar isn't reachable* | Start Ragnar (it lives in the tray), then click **Retry** in the popup. Still failing → Ragnar → Settings → Browser integration → **Repair**, then restart the browser. |
| *Failed to start native messaging host* (Windows) while Ragnar runs and Browser integration is green | The browser couldn't start Ragnar's helper. Update Ragnar: since 1.2.6 the helper no longer needs the Visual C++ Redistributable. Still failing → Windows lacks the `ComSpec` variable, which Chrome needs to start any helper: run `setx ComSpec "%SystemRoot%\system32\cmd.exe"` in a terminal, then quit the browser completely and start it again. Chrome started with `--enable-logging --v=1` writes the reason to its log (search for `launch_context_win`). |
| Downloads still go to the browser | Make sure *Capture downloads* is on in the popup; check the file type is in Settings → File types (e.g. images are not captured by default); `blob:` downloads (some web apps) can't be handed over. |
| No **Download video** button | Hover the video; check *Show video button* in the extension options; reload the page after installing. |
| "Extension ID" mismatch in Browser integration | You loaded a modified copy — load the folder Ragnar shows in Settings → Browser integration; its ID is `mgfnjalhcpfmdeafnchaodjaaefbplln`. |
| Linux Flatpak/Snap browsers | Flatpak browsers can't run native helpers (browser limitation). Snap Firefox asks for permission once. Use a deb/rpm browser for full integration. |

## Privacy

The extension sends a download's address, the page it came from, the browser's user agent
and that site's cookies **only to the Ragnar app on your own computer** (through native
messaging — no network, no servers, no analytics). This is what lets downloads that need
your login continue in Ragnar.
