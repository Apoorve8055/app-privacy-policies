# Privacy Policy for M3U8 Stream Hub Pro

**Last updated:** 5 August 2026
**Applies to:** version 2.0 and later

## Overview

M3U8 Stream Hub Pro is a Chrome extension that plays M3U8/HLS video streams and manages IPTV playlists. Your privacy is important to us. This policy explains how we handle your data.

## Data Collection

**We do NOT collect any personal data.** This extension does not collect, transmit, or share any user information with us or any third parties.

## Local Data Storage

Everything the extension saves is stored by your browser, on your device, in two forms.

**Your library** is kept in the browser's IndexedDB database (named `m3u8-stream-hub`):

- Playlists you have added, including the playlist name and the source URL you entered
- The channels in each playlist and their metadata (name, stream URL, logo URL, group, language)
- Folders you create to organize playlists
- Channels you mark as favorites
- Play history: which channels you have played, when you last played each one, and how many times you have played it

**Your settings** are kept using Chrome's extension storage API:

- Filter and sort preferences, including your last search text, resolution, source type, genre, and language
- Theme selection, which also determines the background
- Lucid Mode video enhancement settings
- Auto-view mode setting
- A record of which release notes you have already seen

Stream health status (working/error indicators) is held in memory for the current session only and is never saved.

**A note on credentials.** Many IPTV providers issue playlist and channel URLs with a username and password embedded in the address itself. The extension stores whatever URL you give it, exactly as you entered it, and displays it in the Library view. If your URLs contain credentials, treat your device and browser profile as you would anywhere else you keep a password.

**This data never leaves your device** and is not accessible to us or anyone else. Nothing is synced to your Google account.

## External Communications

**We do not operate any servers.** The extension does not communicate with any servers owned or operated by us, and it never sends your playlists, play history, or settings anywhere.

Your browser does make requests to third-party addresses in the following situations:

- **Fetching M3U playlist files** from URLs you enter.
- **Playing video streams** you select. Playback contacts more than the one address you picked: to deliver a stream, your browser follows further addresses written inside the playlist itself. These can include content-delivery servers hosting the actual video, servers holding the decryption keys for protected streams, subtitle and alternate-audio sources, and — for playlists that carry advertising — ad servers. All of these are chosen by whoever authored the playlist, not by us, and we have no control over them.
- **Checking stream availability.** The extension sends a lightweight `HEAD` request, whose response it never reads, to confirm a stream is reachable. These checks only run for channels currently visible on your screen, and each result is reused for the rest of the session.
- **Loading channel logos.** Playlists commonly include a logo image address for each channel. When a channel scrolls into view, your browser loads that image directly from whichever server the playlist points to. The operator of that image server can see your IP address, your browser details, and any cookies your browser already holds for that host, exactly as if you had opened the image in a tab. These addresses come from the playlist you loaded, not from us. If you prefer to avoid this, use a playlist without logo metadata.

Because playlists are supplied by you, the extension has no control over which third-party servers they reference. Those operators' own privacy practices apply to any request your browser makes to them.

## Video Enhancement (Lucid Mode)

Lucid Mode sharpens and adjusts the picture while you watch. All processing happens on your own device using your browser's graphics capabilities. **No video frames, screenshots, or images are uploaded, transmitted, or stored anywhere.** Only your slider settings are saved.

## Permissions

- **Storage:** Used to save your library and preferences locally.
- **Host Permissions (Optional):** Requested when you add a stream or load a playlist, scoped to that address. When you import channels from a playlist, broader access is requested, because a single playlist routinely references channels across many different servers and playback would otherwise fail. You are always asked by Chrome before any access is granted, and you can revoke it at any time from Chrome's extension settings.

## Third-Party Services

This extension does not use any:
- Analytics or tracking services
- Advertising networks
- Error reporting services
- Any other third-party data collection

## Data Security

Your data is stored locally by your browser, in storage that is sandboxed to this extension and cannot be read by the websites you visit. Note that this storage is not separately encrypted by the extension; it is protected by your browser and by the security of your own device and user account.

## Data Deletion

- **The Reset button** in the Browse view clears your library — every playlist, channel, folder, favorite, and your play history. Your saved settings, such as theme, filters, and Lucid Mode preferences, are kept.
- **Deleting a single playlist** from the Library view removes that playlist and its channels. Note that per-channel play counts are not erased by this; use Reset or uninstall to clear those.
- **Uninstalling the extension** removes everything, library and settings alike.
- **Clearing extension data in Chrome settings** (Settings > Privacy and Security > Clear browsing data > Advanced > Extensions) also removes everything.

## Children's Privacy

This extension does not knowingly collect any information from children under 13 years of age.

## Changes to This Policy

We may update this privacy policy from time to time. Any changes will be posted on this page with an updated revision date.

## Contact

If you have questions about this privacy policy, please contact:
- Website: https://apoorveverma.com
