# Security policy

## Supported versions

Only the latest release gets security fixes. Please check that the problem still happens on it
before reporting.

## Reporting a vulnerability

Please report it privately on GitHub:
[**Report a vulnerability**](https://github.com/azeemkhannn/ragnar-downloader/security/advisories/new).
Don't open a public issue for it.

A useful report includes the Ragnar version, the operating system, the browser if the extension
is involved, the steps to reproduce it, and who is affected and how.

You get a first answer as soon as possible. Once the problem is confirmed, a fix is prepared and
the advisory is published when the fixed version is out. Reporters are credited unless they
prefer not to be.

Out of scope: bugs in yt-dlp, ffmpeg or deno themselves (please report them to those projects,
and tell us too if the way Ragnar uses them makes them exploitable), attacks that need
administrator access to the computer, and scanner output without a demonstrated impact.

## Verify a download

`SHA256SUMS.txt`, in every release, lists the hash of each file. Checking it catches a damaged
download:

```sh
sha256sum -c --ignore-missing SHA256SUMS.txt
```

On Windows, compare the line of your file with `Get-FileHash <file>` (PowerShell); on macOS with
`shasum -a 256 <file>`.
