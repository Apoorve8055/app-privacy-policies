# Privacy Policy — Open PDF

_Last updated: 2026-05-01_

This privacy policy describes how the **Open PDF** Android application
("the app") handles your information.

## TL;DR

The app **does not collect, transmit, sell, or share any personal data**.
It is a local PDF reader. The only outbound network request is the URL
you choose to open.

## Information the app handles

| Item                                 | Where it lives                                                                | Sent to a server? |
| ------------------------------------ | ----------------------------------------------------------------------------- | ----------------- |
| PDF files you open from your device  | Read into the app's local cache for the current viewing session, then evicted | No                |
| PDFs you open from a link            | Downloaded once into the local cache and rendered on-device                   | No (only the URL you supplied is contacted) |
| Theme preference                     | Local AsyncStorage on your device                                             | No                |
| Acceptance of the in-app disclaimer  | Local AsyncStorage on your device                                             | No                |

## Network requests

The app contacts only the URL **you** enter. The PDF rendering library
(Mozilla's PDF.js, ISC/Apache 2.0) is **shipped inside the app**; it does
not load executable code from the internet at runtime.

There is no analytics SDK, no crash reporter, no advertising SDK, no
third-party tracker, and no developer-operated server.

Only `https://` links are supported. `http://` and other protocols are
rejected at the form level.

## Permissions

| Permission             | Why it is requested                                                                  |
| ---------------------- | ------------------------------------------------------------------------------------ |
| `INTERNET`             | To fetch a PDF from a `https://` URL you paste.                                      |
| `ACCESS_NETWORK_STATE` | To detect whether the device has connectivity before attempting a download.          |

The app does **not** request access to your camera, microphone, location,
contacts, calendar, photos, or broad file storage. Local PDFs are picked
one at a time through the Android Storage Access Framework (system file
picker); the app never receives blanket file-system access.

## Children

The app is not directed at children under 13. It opens whatever PDF the
user selects or links to; the user is responsible for choosing
age-appropriate sources.

## Third-party services

None. The app does not embed any third-party SDK. The PDF rendering
library is bundled locally and runs entirely on-device inside an isolated
WebView.

## Changes to this policy

If the policy changes in a way that affects your use of the app, the
in-app version number is bumped and you will be asked to re-acknowledge
the disclaimer before continuing. The "Last updated" date will be updated.

## Data retention and deletion

Because nothing is sent to a server we operate, there is nothing for us
to retain or delete on your behalf. To remove all local app data:

> **Android Settings → Apps → Open PDF → Storage & cache → Clear storage**

Uninstalling the app removes everything it has stored on your device.

## Your rights (GDPR, CCPA, equivalent laws)

The app collects, transmits, sells, and shares **no** personal data, so
the developer holds no records to access, correct, port, delete, or
restrict on your behalf. Local data on your device is fully under your
control via Android Settings (see above). If you wish to confirm this
directly, contact us at the address below.

## Contact

Developer: **Apoorve Verma**
Email: **apoorveverma@protonmail.com**
Website: https://apoorveverma.com/
