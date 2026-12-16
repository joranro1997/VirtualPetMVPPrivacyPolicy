# RetroPet — Privacy Policy

**Effective date:** 16 December 2026

This Privacy Policy explains what data the RetroPet mobile app ("RetroPet", "we",
"us") collects, why, and your choices. By using RetroPet you agree to this policy.

## Who we are / contact

RetroPet is operated by the app's publisher. For privacy questions or data
requests, contact: **midwayofdraenor@gmail.com**

## What we collect and why

We collect only what the app needs to function, plus product analytics and diagnostics.

| Data | Examples | Why | Linked to you? |
|------|----------|-----|----------------|
| Account | Email address, username, hashed password; if you use social login, the account identifier, email and name provided by Apple, Google or Discord (and your Google profile-photo link or Discord avatar); your app language, time zone and device platform (iOS or Android); when your app last contacted our server, and which app version you use; if you started as a guest, when you made it an account; the devices your account was used on and, if you paid for a gift, whether the store refunded it, to prevent fraud | Create and secure your account, sync your pet across devices, localize notifications, keep your pet's night and the times we send notifications on your local time, count how many players use iOS or Android and how many are active, pause your pet when you have been away for 3 days or more, choose which reminders to send you while you are away (including up to two about your paused pet), and keep what our server sends compatible with your app version | Yes |
| Profile picture (optional) | A photo you choose from your device (not available to guests) | Shown with your username to other players (for example on your profile, in friends lists, user search and rankings) | Yes |
| Gameplay | Pet state, life history, scores, collection, achievements, friends/connections, the players you block, and the items you give friends or receive from them (a friend who receives one sees your username) | Provide the core game and social features, hide you and the players you block from each other, and keep impossible game scores out of records, rankings, the daily challenge and achievements | Yes |
| Purchases | In-app purchase / subscription status (via the App Store, Google Play and RevenueCat). When you buy a gift with real money, the purchase record (product, price and store transaction) stays on your account and names the friend who received it; the friend sees your username, never your payment details | Deliver and restore purchases, deliver gifts to your friends, and take back a refunded gift | Yes |
| Location (optional) | Latitude/longitude when you search for nearby players | Match you with players within ~5 km. Held **in memory only** and never stored: discarded at the latest at the first check (every 60 seconds) that finds nobody near you, and in any case 10 minutes after your search last reached our server; usually sooner, when you cancel the search, leave the Connect screen or disconnect | Yes, while it is held |
| Product interaction | Events such as game played, pet evolved, screens viewed, with the app version and device platform; on Android, from app version 1.0.15, the Google Play campaign the app was installed from (the network, medium and campaign names in the store link, never a click identifier); from app version 1.0.11, when the app starts, also the device model, its operating system version and the size of the app's window; some events about playing with another player (a connection, a breeding, a visit to their pet or a gift) also include that player's user ID. Firebase may add an identifier for your installation of the app, the device model, OS version and an approximate area derived from your IP address. When you log out (deleting your account logs you out too), the app clears your user ID from Firebase Analytics on your device and resets that identifier, so whoever uses the app next is not linked to you | Understand usage and improve the app (our backend and Firebase Analytics) | Yes |
| Diagnostics | Crash logs and performance traces (Sentry), from the app and from our server | Find and fix crashes and slowdowns | No. The app's reports carry a random ID for your installation of the app, not your account, and can include a log of recent app activity, such as the addresses of requests the app made, and a report about a failed purchase names the product; when they reach Sentry, account IDs, store transaction numbers, other device identifiers, the approximate area worked out from your IP address and what you type in a friend search are removed or masked. Our server's reports describe the error, or how long a request took, and the endpoint it happened on; they leave out the request's headers, body and query string and your IP address, mask account IDs and most email addresses in error messages, and are not tied to the app's reports |
| Device push token | APNs/FCM token, Live Activity token | Send reminders and news about your pet and notifications about friends, breeding, achievements, the daily challenge and seasons (if you allow notifications), and Live Activity updates on iOS (on unless you turn them off in Settings) | Yes |
| Feedback (optional) | What you send with Send feedback: the message, the name and email you enter and any images you attach, plus the app version, device model, OS version and language the app adds | Read and answer your message, and fix what you report | Yes |
| Reports (optional) | When you report a player: who you report, the reasons you pick, an optional comment of up to 300 characters, and a copy of what you saw (their username, profile picture and pet's name) | Review the report and act on it. The player you report is not told | Yes |

We **do not** sell your data, and we **do not** use it for cross-app or
cross-site tracking. We do not use advertising identifiers: the app does not
collect your device's advertising ID or, on Android, its Android ID. Our iOS
Privacy Manifest declares `NSPrivacyTracking = false`.

## Guests

You can play as a guest without creating an account. The app then creates a
guest account on our backend, linked to your device by a random identifier the
app generates. It holds your game data (such as your pet and your progress),
without an email or password. If you later create an account, your guest
account becomes that account and keeps your progress. If you sign in to an
existing account instead, your guest account stays on our backend as a separate
account, still linked to your device.

A guest account is kept and deleted like any other account (see "Retention and
deletion"): you can delete it in **Settings → Delete Account**. After logging
out, choosing to continue as a guest starts a new guest from zero and deletes
your device's previous guest account in the same way.

## Nearby players (location)

The nearby-connection feature is optional and only works if you grant location
permission. When you search, your coordinates are sent to our server solely to
match you with players within ~5 km. They are kept **in server memory only** —
they are never written to our database, never shared with other players (players
searching near you see only your username and how far away you are, to 0.1 km),
and are discarded at the latest at the first check (every 60 seconds) that finds
nobody near you, and in any case 10 minutes after your search last reached our
server; usually sooner, when you cancel the search, leave the Connect screen or
disconnect. If your connection drops and comes back while your search is still
open, the app may send them again, and the 10 minutes start over. Our server
logs record, with your account ID, when you search for nearby players and when
you send one of them a connection request, but not your coordinates, who the
request went to or the distance between you (until 29 October 2026, they also
recorded who it went to and the distance). If the player accepts, our logs
record both account IDs, as for any other connection, and our analytics record
that the connection was made through a nearby search. You can always connect by
QR code or through your friends list without sharing any location.

## Promo links

Links we share on social networks can go through our server (addresses ending in
`/go/` and the network's name, such as `/go/tiktok`). Depending on the device
your browser reports, they take you straight to RetroPet in the App Store
(iPhone or iPad) or Google Play (Android), or to a page with a link to each
store that loads nothing from other sites. Our server counts these visits per
day, network and device type (iPhone or iPad, Android, or other), and the taps
on that page's links per day, network and store; the store links carry only the
network's name and our campaign details. It reads your browser's user agent only
to tell device types apart and to leave out bots, sets no cookies and stores no
IP address, user agent or other identifier. To limit abuse, it keeps your IP
address in memory for at most 2 minutes after your last visit; it is not stored
in our database. The counts identify no one and are kept indefinitely.

## Where data is processed

Account and gameplay data are stored on our backend (MongoDB) and processed by
the service providers below. Data may be processed in countries other than your
own; we rely on appropriate safeguards for any such transfers.

## Service providers

- **Apple App Store / Google Play** and **RevenueCat** — purchase processing and
  receipt validation.
- **Sign in with Apple, Google Sign-In, Discord** — optional social login. We
  receive your account identifier, email address and name (and your Google
  profile-photo link or Discord avatar) from the provider you choose; if you
  create your account this way, your starting username is based on that name,
  and other players can see your username. We never see your password for
  those services.
- **Google Firebase (Analytics, Cloud Messaging)** — product analytics and push
  notifications.
- **Apple Push Notification service** — Live Activity updates on iOS.
- **Sentry** — crash and performance diagnostics.
- **Cloud hosting** — backend and database hosting.

Each provider processes data under its own privacy terms.

## Retention and deletion

We keep account and gameplay data, and the feedback messages and reports you
send us, for as long as your account exists, except the copy of the reported
player's profile picture in a report, which we delete when we resolve the
report, and at the latest 90 days after it was made. You can
**delete your account at any time** in **Settings → Delete Account**. This
permanently removes from our backend your account (username, email, password,
profile picture), your pets, friends, friend requests and blocks, connections,
breeding proposals, daily challenge scores and prizes, and the feedback messages
and reports you sent us. Records you share with other players (friendships,
connections, breeding proposals) are deleted for them too, and their own records
no longer point to your account. An item you gave a friend stays theirs, without
your name. A report that another player made about you stays after you delete
your account, with only its reasons and comment: it no longer points to your
account, and the copy of your username, profile picture and pet's name is
deleted.

In our database, two kinds of records are kept after the deletion, with nothing
that identifies you:

- **Product analytics**: the in-app events the app sent to our backend (such as
  "game played"), the purchases our server could not verify (the product and
  why), and the day your account was created, are kept under a
  random identifier that is not linked to you or to any account, so that our
  usage statistics stay accurate. Each event is deleted at most 400 days (about
  13 months) after it was sent, and the creation day 400 days after that day.
- **Purchase records**: the store, the product, the date and the store's
  transaction number of each purchase are kept indefinitely, no longer linked to
  any account, to prevent fraud (the same purchase being redeemed twice) and to
  count our sales. A gift's record also forgets the friend who received it once
  that friend's account is deleted.

Crash reports from the app are not linked to you: they carry a random ID for
your installation of the app, not your account (a report about a failed purchase
names the product), and account IDs, store transaction numbers, other device
identifiers, the approximate area worked out from your IP address and what you
type in a friend search are removed or masked when they reach Sentry. Our
server's reports describe the error, or how long a request took, and the
endpoint it happened on; they leave out the request's headers, body and query
string and your IP address, and mask account IDs and most email addresses in
error messages. Reports sent until 29 October 2026 may include more: the app's,
account IDs (yours too), purchase details, the approximate area worked out from
your IP address and what you typed in a friend search; our server's, the request
being handled, such as your email address, account ID or IP address.
Our server logs, which can include your account ID, and any database backups
are kept by our hosting providers under their retention settings and are not
changed when you delete your account. Data held by our service providers (such
as Sentry and Firebase Analytics) is kept under their own retention settings.

## Your rights

Depending on your region (e.g. GDPR/UK GDPR, CCPA), you may have the right to
access, correct, export or delete your personal data, and to object to or
restrict certain processing. To exercise these rights, use in-app account
deletion or contact us at the address above.

## Children

RetroPet is **not directed to children under 13** (or the minimum age required
in your country). We do not knowingly collect personal data from children under
that age. If you believe a child has provided us personal data, contact us and
we will delete it.

## Security

Passwords are stored hashed, transport is encrypted (HTTPS), and access tokens
expire and refresh. Our server keeps your IP address in memory for at most 30
minutes after your last request, to limit abusive request rates; it is not
stored in our database. It is no longer included in the crash and performance
reports our server sends to Sentry. No system is perfectly secure, but we take
reasonable measures to protect your data.

## Changes

We may update this policy. Material changes will be reflected by a new effective
date here and, where appropriate, an in-app notice.
