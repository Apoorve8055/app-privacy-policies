# Privacy Policy for M3U8 Stream Hub Pro (Android)

**Last updated:** 15 August 2026
**Effective:** 15 August 2026

This is the privacy policy for the Android application **M3U8 Stream Hub Pro**,
distributed on Google Play.

| | |
| --- | --- |
| **App name (Google Play listing)** | M3U8 Stream Hub Pro |
| **Application ID** | `com.apoorve.m3u8streamhubpro` |
| **Applies to** | version 2.0 and later |
| **Developer** | Apoorve Verma |
| **Contact** | vapoorve@gmail.com |
| **Policy URL** | https://raw.githubusercontent.com/Apoorve8055/app-privacy-policies/refs/heads/main/android-app/m3u8-stream-hub-pro/PRIVACY_POLICY.md |

This policy covers the Android app only. The browser extension of the same name
is a separate product with its own policy.

## 

M3U8 Stream Hub Pro is an offline-first player for M3U/M3U8 playlists and HLS
streams. It has no accounts, no servers operated by the developer, and no
analytics. **The developer collects no personal or sensitive user data**, and
therefore shares none with anyone.

The one thing worth understanding before you read further: the app connects
directly to the playlist and stream addresses **you** give it, and the servers
at those addresses can see your IP address. That is how streaming works over the
internet, and it is not something this app controls.

## Data the developer collects

**None.** The app does not collect, transmit, or receive any user data. There is
no account, no sign-up, no email address or phone number, no device identifier,
no advertising ID, and no telemetry of any kind. The developer operates no
server that the app contacts.

## Data the app stores on your device

Everything below is written to the app's own private storage — sandboxed by
Android to this app — and never leaves your device except as described under
"Data shared with third parties".

| What | Where | Why |
| --- | --- | --- |
| Playlists you import, including the source URL you entered | On-device database | So your library survives closing the app |
| Channels from those playlists (name, stream URL, logo address, category, language) | On-device database | To list and play them |
| Favourites, hidden channels, and custom channel names | On-device database | To remember your preferences |
| Recently played channels | On-device database | To fill the Recent list |
| Seconds watched per day, for the last 30 days | On-device database | To draw the activity chart on the home screen |
| Theme, accent colour, filters, sort order | On-device key-value storage | To restore the app as you left it |
| Channel logo images | App cache directory | So the grid does not re-download logos on every launch |

The activity chart is measured on your device, for your device: the app records
how many seconds of playback fell on each day and nothing else — no channel, no
time of day, no session detail. It is never transmitted.

### Credentials embedded in playlist URLs

Many IPTV providers issue playlist links with a username and password embedded
in the address itself, for example
`https://example.com/get.php?username=me&password=secret`.

If you import such a link, that address — credentials included — is stored in
the app's database in plain text so the playlist can be reloaded later. On a
normal, non-rooted device, Android's app sandbox means only this app can read
it.

Two deliberate choices follow from this:

- **Android Auto Backup is disabled for this app** (`allowBackup="false"`).
  Backup would otherwise copy the database, and therefore any embedded
  credentials, to your Google Drive. The trade-off is that your library is not
  restored automatically when you move to a new device. **Export backup** in
  Settings is the replacement: you choose when a copy is made and where it goes.
- **Deleting a playlist deletes its stored URL** along with its channels.

## Data shared with third parties

The developer shares **no** data with anyone, because none is collected. There
are no advertising networks, no analytics providers, no crash-reporting
services, and no other third-party SDKs that receive data.

Your device does, however, make direct network requests to third-party servers
that you or your playlist provider chose. These happen only in response to
something you do:

1. **Downloading a playlist** — when you tap Load Playlist, the app fetches the
   URL you entered, directly from that server.
2. **Playing a channel** — the app connects to that channel's stream address,
   and to any further addresses written inside the stream itself (content
   delivery servers, decryption key servers, subtitle or alternate audio
   tracks). These are chosen by whoever authored the playlist.
3. **Loading channel logos** — images are fetched from the logo addresses inside
   your playlist.
4. **Checking whether a channel is reachable** — the app makes a short request
   to channels currently visible on screen so it can mark dead ones.
5. **Opening the developer's website** — only if you tap the credit link, and it
   opens in your browser.

The operator of each of those servers can see your IP address, the time of the
request, and the general device and network details that any HTTP client sends.
What they do with that is governed by **their** privacy policy, not this one.
The developer receives none of it and operates no server involved in any of it.

**The app sends nothing on its own, in the background, or on a schedule.**

## Google Play Data safety declaration

This policy matches the app's Data safety declaration in the Google Play
listing:

| Data safety question | This app |
| --- | --- |
| Does the app collect or share any user data? | No |
| Data types collected | None |
| Data types shared with third parties | None |
| Is data processed ephemerally? | Not applicable — no data is sent off the device |
| Is data encrypted in transit? | Yes — the release build permits HTTPS connections only |
| Can users request data deletion? | Yes — all data is on-device and can be erased in the app, in Android's settings, or by uninstalling |
| Does the app contain ads or an advertising ID? | No |
| Does the app use third-party analytics or crash reporting? | No |
| Is the app aimed at children? | No |

## Distribution through Google Play

The app is distributed by Google Play, and Google collects data related to app
downloads, installs, updates, and purchases under **Google's own Privacy
Policy** (https://policies.google.com/privacy). That processing is between you
and Google; the developer neither controls it nor receives the data from it, and
the app itself contains no Google SDKs.

## Exporting and importing your library

**Settings → Export backup** writes your playlists, channels, favourites, hidden
channels, renames, recently played list, watch time, and app settings into a
single file, saved into a folder you choose.

That file contains your playlist addresses, so it contains any credentials
embedded in them. Treat it as you would treat those addresses. Nothing is
uploaded: the app writes one file, to the folder you picked, and nowhere else.

Choosing that folder grants the app Android's standard scoped access to that one
directory, until you revoke it in Android's settings. The app uses it to write
the backup file and for nothing else; it does not read what is already there.
Picking an empty folder, or one made for the purpose, keeps that grant as narrow
as possible.

**Import backup** reads a file you pick and replaces the app's current contents
with it. It is a local read; nothing is sent anywhere.

## Data security

- All app data is held in Android's per-app private storage, which other apps on
  the device cannot read.
- The released app connects over **encrypted HTTPS only**. Cleartext `http://`
  traffic is disabled in the release build, because on an untrusted network it
  would expose the playlist contents — and any credentials in the URL — to
  anyone able to observe the connection.
- Because no data is transmitted to the developer, there is no server-side
  store of your information to be breached.
- App data is not separately encrypted by the app beyond this; it is protected
  by Android's sandbox and by the security of your device, its lock screen, and
  your user account.

## Data retention and deletion

The developer retains nothing, so there is nothing on the developer's side to
delete. Data stored on your device is retained until you remove it, and you can
remove it at any time:

- **Watch history older than 30 days** is discarded automatically; the activity
  chart never holds more than that.
- **Delete a playlist** in Library to remove that playlist, its channels, and
  its stored URL.
- **Settings → Clear library** erases every playlist, channel, favourite, hidden
  channel, rename, recently played entry, and all watch-time history.
- **Android Settings → Apps → M3U8 Stream Hub Pro → Storage → Clear storage**
  returns the app to a fresh state, cached logos included.
- **Uninstalling the app** deletes everything it stored. Because Auto Backup is
  disabled, no copy remains on Google's servers.

Since the app has no accounts, there is no account to delete and no account data
held anywhere.

## Permissions

| Permission | Why |
| --- | --- |
| `INTERNET` | To download playlists and play streams |
| `VIBRATE` | Short haptic feedback when you tap controls |
| `ACCESS_NETWORK_STATE` | Added by the image library, which checks whether you are online before fetching a channel logo |

That is the entire list. None of these are classed by Android as sensitive or
runtime permissions, so none of them prompt you. Permissions that bundled
libraries would otherwise have contributed — `READ_EXTERNAL_STORAGE`,
`WRITE_EXTERNAL_STORAGE`, and `SYSTEM_ALERT_WINDOW` ("display over other apps")
— are explicitly removed from the released app, because it does not need them.

The app requests no location, contacts, camera, microphone, photo, or file
permissions.

## Clipboard

On the Add Streams screen, the app checks once whether your clipboard already
contains a playlist address, so it can offer it as a one-tap paste. The
clipboard is read only at that moment, its content is never sent anywhere, and
it is discarded when you leave the screen. Nothing is pasted unless you tap it.

Android 13 and later display a system notice whenever any app reads the
clipboard, so you will see when this happens.

## Children

This app is not directed at children and does not knowingly collect information
from anyone, of any age. The channels reachable through it depend entirely on
the playlists you supply, and are not curated, moderated, or age-rated by the
app.

## Content

The app is a player. It ships with no channels and no playlists, hosts no
content, and provides no way to search for or discover streams. Everything it
plays comes from an address you enter. You are responsible for having the right
to access whatever you point it at.

## Changes to this policy

If this policy changes, the date at the top changes with it and the revised
version is published at the Policy URL above. That address is the one linked
from the app's Google Play listing, and the same text ships inside the app under
**Settings → Privacy**, so it stays readable offline and always matches the
installed version.

Material changes will be reflected in the app before the version that makes them
is released.

## Contact

Questions about this policy, or any request relating to your data, can be sent
to the developer, who aims to respond within 30 days:

- **Email:** vapoorve@gmail.com
- **Developer:** Apoorve Verma
- **Website:** https://apoorveverma.com
