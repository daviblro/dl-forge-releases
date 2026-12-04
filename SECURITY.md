# Security Policy

## Supported versions

Only the [latest release](https://github.com/daviblro/dl-forge-releases/releases/latest) gets security fixes.
Installed copies update themselves from this repository when **Check for updates automatically** is on.

## Reporting a vulnerability

Please report it privately, **not** in a public issue: open the
[Security tab › Report a vulnerability](https://github.com/daviblro/dl-forge-releases/security/advisories/new) form.

Include the DLForge version, what an attacker could do, and the steps or a file/link that shows it. You should get
an answer within a week. Once a fix is released, the report can be published as an advisory, crediting you if you
like.

## Scope

In scope: the DLForge app, its installer and update mechanism, and how it handles files, links and downloaded
tools.

Out of scope, please report to the project concerned:

- problems in yt-dlp itself: [yt-dlp security policy](https://github.com/yt-dlp/yt-dlp/security/policy);
- problems in ffmpeg, Deno, Electron or Chromium that DLForge does not make worse.

## Good to know

- Builds are not code-signed yet, so Windows SmartScreen warns on first run. Check downloads against
  `SHA256SUMS.txt` in each release.
- yt-dlp and Deno are downloaded by DLForge and checked against their published SHA-256 checksums.
- The library PIN lock is a privacy screen, not encryption: it does not protect files from someone with access to
  your Windows account.
