# YouTube Ripper

YouTube video downloader — originally built on **Linux Mint**, hosted here for cross-machine backup.

## What it does

Downloads YouTube videos (and optionally audio-only) to local storage. Intended as a simple desktop-friendly ripper for personal archival use.

## Status

**Awaiting source upload** — repo scaffold created; scripts from the Linux Mint install are not yet on the Kali machine.

## Planned features

- Paste a YouTube URL and download video or audio
- Format/quality selection
- Desktop launcher integration

## Related

- Legacy repo: [Kali-Youtube-ripper](https://github.com/willlccasey/Kali-Youtube-ripper) (superseded by this one)
- Kali launchers: [kali-custom-launchers](https://github.com/willlccasey/kali-custom-launchers)

## Upload source

From the Mint machine (or once files are copied here):

```bash
cd /path/to/youtube-ripper
git init -b main
git remote add origin https://github.com/willlccasey/youtube-ripper.git
git add .
git commit -m "Initial upload from Linux Mint"
git push -u origin main
```