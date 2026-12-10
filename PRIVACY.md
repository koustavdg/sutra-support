# Privacy Policy

Effective June 2026. Updated December 2026 (what leaves your device and how to control it; who is responsible, how long data is kept, your rights and plain-HTTP servers).

Sutra is built to respect your privacy. In short: we don't collect your reading data,
we don't track you, and we don't run analytics.

## What We Collect

The developer of Sutra does not collect your reading data and runs no account system, analytics or telemetry. Some features send data to other services at your request; each one is listed under What Leaves Your Device. If you write to us, we receive your email address and your message (see Who Is Responsible). We do not sell personal information.

## What Stays on Your Device

- **Library & reading data** — your connected servers, favorites, collections,
  bookmarks, and reading progress are stored locally on your device.
- **Server credentials** — usernames, passwords, and API keys you enter are
  stored securely in the iOS Keychain and are sent only to the server you
  connect to, to authenticate your requests.
- **Downloaded books** — stored on your device for offline reading.

## iCloud Sync (Optional)

If you enable iCloud progress sync, your reading position is synced through
**your own** Apple iCloud account so you can resume across your devices. This
data lives in your iCloud account; we have no access to it. You can turn this
off in Settings.

## What Leaves Your Device

Sutra has no account system and its developer does not receive your reading data. Some features still contact a service, and you can see and control each:

- **iCloud (optional switches, your own account).** Reading position syncs only if you leave *iCloud Progress Sync* on. Bookmarks, highlights and looked-up words sync through your iCloud account whenever iCloud is available, independent of that switch. Your own **pronunciation fixes** (the word, how you spelled its sound, and an author or series name if you set one) also sync through your iCloud account; the switch *Sync pronunciation fixes with iCloud* in Settings > Privacy stops Sutra from sending them and from applying changes from your other devices. Turning a switch off does not delete what is already in iCloud, and Apple's iCloud key-value storage is shared by all of Sutra's synced data and cannot be switched off for a single item. We cannot see any of it.
- **Online dictionary (switch).** Words are looked up in the dictionary built into the app first. Only when a word is not there, and only after you have said yes (Sutra asks once, the first time, and does not ask again), the word you tapped is sent to api.dictionaryapi.dev, a free public dictionary service, to get a definition. The switch *Look up unknown words online* in Settings > Privacy & Data changes your answer at any time; a request already sent cannot be recalled. api.dictionaryapi.dev is run by another party and is served through Cloudflare, which may handle requests outside your country. We do not know how long it keeps a looked-up word or your IP address; its operator has published no policy that we found. We send a tapped word to the online dictionary only if you have said yes (consent), and you can change that at any time.
- **Voice downloads.** Downloading a voice contacts GitHub (and its content network), which sees an ordinary download request: the address, the time and your network address. Synthesis itself runs on your device and your book text never leaves it. We contact GitHub to download a voice because you asked for it.
- **Servers you connect.** The App talks to the servers and catalogs you add; their privacy practices are their own. If you confirm a plain-HTTP (not HTTPS) server, your credentials and requests reach it unencrypted.
- **Apple.** Purchases and TestFlight or App Store distribution are handled by Apple under Apple's terms.

Questions about privacy or security can be sent privately to koustav.dasgupta.apps@gmail.com. We use your email address and message to reply to you, because you wrote to us.

## Third-Party Servers

When you connect to a server or catalog (e.g., your Kavita/Calibre server, or
Project Gutenberg), the App communicates directly with it. Those services
have their own privacy practices, which we do not control.

## Who Is Responsible

Sutra is published by an individual developer. Sutra has no account system and its developer does not receive your reading data (see What Leaves Your Device). For anything in this Policy, write privately to koustav.dasgupta.apps@gmail.com.

## How Long Data Is Kept

The developer keeps none of your reading data. What Sutra stores is on your device, or in your own iCloud account if you use the iCloud features, until you delete it: remove a book, delete a pronunciation fix, or delete the app. Turning off a sync switch stops further syncing; it does not delete what is already in your iCloud account. api.dictionaryapi.dev, GitHub and the servers you connect handle the requests they receive under their own policies, and what they keep cannot be recalled by Sutra. If you write to the private address, we keep your message only to reply to you. Deleting a downloaded voice removes only that voice's files; it does not delete your books, progress or pronunciation fixes.

## Your Rights

Because the developer does not hold your data, you can see and delete it yourself in the app and, for iCloud, in your Apple account. You can also write to the private address above with a question, a request or a concern. If you live in the European Economic Area, you may also complain to the data-protection authority of the country where you live.

You can withdraw your consent to online dictionary lookups at any time in Settings > Privacy & Data. Because we hold no account or reading data, we may not be able to identify you from a request; we will say so if that applies.

## Children

Sutra is not directed at children under 13 and does not knowingly collect
information from them.

## Changes

We may update this Policy; material changes will be reflected here with a new
effective date.

## Contact

Questions? [Open an issue](https://github.com/koustavdg/sutra-support/issues)
on this repo, or write privately to koustav.dasgupta.apps@gmail.com.
