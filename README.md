# Exrent

A small, simple BitTorrent client for Windows 11.

**[Download ExrentSetup.exe](https://github.com/Exon833/Exrent/releases/latest/download/ExrentSetup.exe)**

- Opens magnet links and torrent files
- Lets you choose which files to download before anything starts
- Supports BitTorrent versions 1 and 2, and encrypted connections
- Shows progress, peers, files and trackers for every torrent
- Has download and upload limits
- Follows the light and dark mode of Windows

## Install

Run `ExrentSetup.exe` on 64-bit Windows 11. It installs Exrent for everyone who uses the computer, so Windows asks for administrator approval.

The setup is not digitally signed, so Windows shows "Unknown publisher" and may display a SmartScreen warning. You can compare the SHA-256 checksum of your download with the one on the [release page](https://github.com/Exon833/Exrent/releases/latest):

```powershell
Get-FileHash ExrentSetup.exe
```

To remove Exrent, uninstall it in the Windows settings under **Apps > Installed apps**. Your downloads and your list of torrents are kept.

## Good to know

BitTorrent also uploads the files you download to other people, who can see your IP address. Only download and share what you have the right to.

## Copyright

Copyright © 2026 Exon833. All rights reserved.

Exrent is free to use, but it is not open source. Distributing, changing or selling it is not allowed. See [LICENSE](LICENSE) for the full terms.
