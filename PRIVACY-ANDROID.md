# Privacy Policy

Effective October 2026. Updated December 2026 (who is responsible, how long data is kept, your rights, plain-HTTP servers and contact).

This policy covers the Sutra app for Android. In short: Sutra does not collect your
reading data, track you, or run analytics.

## What We Collect

The developer of Sutra does not collect your reading data. Sutra has no account system, no backend of ours, no analytics, crash reporting, advertising or telemetry, and it does not upload diagnostics. Some features send data to other services at your request; each one is listed under What Leaves Your Device. If you write to us, we receive your email address and your message (see Who Is Responsible). We do not sell personal information.

## What Stays on Your Device

- **Library and reading data** — your connected servers, cached catalog,
  favorites, collections, bookmarks, highlights, notes, reading progress, and
  reading statistics are stored locally in the app's private storage.
- **Server credentials** — usernames, passwords, and API keys you enter are
  encrypted with the Android Keystore and are sent only to the server you
  connect to, to authenticate your requests.
- **Downloaded and imported books** — stored on your device for offline
  reading.
- **No cloud backup** — Sutra opts out of Android's automatic backup and
  device-to-device transfer, so this data does not leave your device unless you
  export it yourself.

## Exporting Your Data

Settings includes an "Export My Data" option that writes your reading data to a
JSON file you choose where to save. Sutra does not send that file anywhere; what
you do with it is up to you.

## What Leaves Your Device

Sutra has no account system and its developer does not receive your reading data. Some features still contact a service, and you can see and control each:

- **Online dictionary (switch).** Words are looked up in the dictionary built into the app first. Only when a word is not there, and only after you have said yes (Sutra asks once, the first time, and does not ask again), the word you tapped is sent to api.dictionaryapi.dev, a free public dictionary service, to get a definition. The switch *Look up unknown words online* in Settings > Privacy & Data changes your answer at any time; a request already sent cannot be recalled. api.dictionaryapi.dev is run by another party and is served through Cloudflare, which may handle requests outside your country. We do not know how long it keeps a looked-up word or your IP address; its operator has published no policy that we found. We send a tapped word to the online dictionary only if you have said yes (consent), and you can change that at any time.
- **Pronunciation fixes.** Your pronunciation fixes stay on this device. Sutra does not sync them to a cloud account; they leave the device only when you share a pronunciation pack.
- **Voice downloads.** Downloading a voice contacts GitHub (and its content network), which sees an ordinary download request: the address, the time and your network address. Synthesis itself runs on your device and your book text never leaves it. We contact GitHub to download a voice because you asked for it.
- **Servers you connect.** The App talks to the servers and catalogs you add; their privacy practices are their own. If you confirm a plain-HTTP (not HTTPS) server, your credentials and requests reach it unencrypted.
- **Google.** Purchases and Play distribution are handled by Google under Google's terms.

Questions about privacy or security can be sent privately to koustav.dasgupta.apps@gmail.com. We use your email address and message to reply to you, because you wrote to us.

## Third-Party Servers

When you connect a server or catalog (for example your Kavita, Komga, Calibre,
or WebDAV server, another OPDS catalog, Project Gutenberg, or Standard Ebooks),
the app communicates directly with it. For Kavita and Komga, reading progress is
sent to your own server. Those services have their own privacy practices, which
we do not control.

## Purchases

Sutra Pro and tips are processed by Google Play Billing. Google handles your
payment information; Sutra receives only whether a purchase is active, and we do
not see your payment details.

## Who Is Responsible

Sutra is published by an individual developer. Sutra has no account system and its developer does not receive your reading data (see What Leaves Your Device). For anything in this Policy, write privately to koustav.dasgupta.apps@gmail.com.

## How Long Data Is Kept

The developer keeps none of your reading data. What Sutra stores stays on your device until you delete it: remove a book or delete the app. api.dictionaryapi.dev, GitHub and the servers you connect handle the requests they receive under their own policies, and what they keep cannot be recalled by Sutra. If you write to the private address, we keep your message only to reply to you. Deleting a downloaded voice removes only that voice's files; it does not delete your books, progress or pronunciation fixes.

## Your Rights

Because the developer does not hold your data, you can see and delete it yourself in the app. You can also write to the private address above with a question, a request or a concern. If you live in the European Economic Area, you may also complain to the data-protection authority of the country where you live.

You can withdraw your consent to online dictionary lookups at any time in Settings > Privacy & Data. Because we hold no account or reading data, we may not be able to identify you from a request; we will say so if that applies.

## Children

Sutra is not directed at children under 13 and does not knowingly collect
information from them.

## Changes

We may update this policy; material changes will be reflected here with a new
effective date.

## Contact

Questions? [Open an issue](https://github.com/koustavdg/sutra-support/issues)
on the support repo, or write privately to koustav.dasgupta.apps@gmail.com.
