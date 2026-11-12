Welcome to the ShapeshifterTCG-Privacy-and-Security wiki!

# Privacy and Security

If you need further support, you may email me at barnelks@gmail.com

Last updated: November 12, 2026

## Short Version

Shapeshifter TCG does not operate its own servers, but it does use Google Firebase as a hosted backend for account, backup, friend-profile, and trade-request features. The app does not include third-party advertising, does not sell personal data, and is not designed to build advertising profiles.

That does not mean the app can be described as collecting no personal data in every context. If you choose to enter profile details, friend contact details, notes, avatar images, deck names, trade data, or other freeform content, that information may be stored on your device, synced through Apple iCloud on iOS, uploaded to your Firebase account when you use Firebase Library Backup, exported into files, shared through QR codes or share sheets, published to Apple CloudKit records, or stored in Cloud Firestore for Firebase account, friend-profile, and live-trade features.

Payment information for Shapeshifter Plus is handled by Apple through StoreKit and the App Store. The developer does not receive your full payment card details.

## Fan-Made Application Notice

Shapeshifter TCG is unofficial Fan Content permitted under the Wizards of the Coast Fan Content Policy. Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

Shapeshifter TCG is an unofficial companion app for Magic: The Gathering, Yu-Gi-Oh!, and Disney Lorcana players. It is not affiliated with, endorsed by, sponsored by, or approved by Wizards of the Coast LLC, Scryfall, Konami, Ravensburger, Disney, YGOPRODeck, Lorcast, TCGplayer, Apple, Google, or Firebase.

All trademarks, card names, set names, game names, mana symbols, artwork, logos, brand assets, card images, pricing data, rulings, rules text, Commander references, combo information, and other intellectual property remain the property of their respective owners.

## What the App Offers

Shapeshifter TCG helps players:

- Search card databases and view card details, images, rulings, prices, set data, and printings.
- Build decks, import deck lists, run deck simulation tools, view deck statistics, and use Commander-related reference features.
- Manage card collections, quantities, conditions, languages, collection names, prices, and notes.
- Track trades, loans, friends, looking-for lists, tradable lists, and live trade requests.
- Run life counters for supported games.
- Scan trading cards and friend QR codes using the camera when permission is granted.
- Maintain offline card databases, cached rulings, cached set data, and other provider data where supported.
- Import and export supported backup, collection, profile, trade-list, and deck-list files when you choose to do so.
- Use optional iCloud sync, optional Sign in with Apple, optional Firebase email-and-password accounts, Firebase Library Backup, Firebase friend profiles and trade requests, optional public friend profile publishing, optional live trade sharing, and optional Shapeshifter Plus subscription features.

The current game selector offers Magic: The Gathering, Yu-Gi-Oh!, and Disney Lorcana.

### Platform differences

- **iOS:** App data is stored locally and may sync through the iCloud/CloudKit store when available. Sign in with Apple and StoreKit are iOS features. Firebase Account sign-in uses email and password. Creating or signing in to a Firebase account currently publishes a small Firebase friend-profile record containing the account user ID, profile identifier, display name, and email address so friends can resolve a profile identifier. Firebase Library Backup is a separate, manual action and uploads collection entries and decks.
- **Android:** App data is stored locally unless you choose a Firebase feature. Firebase email-and-password sign-in is optional. Publishing a Firebase friend profile requires consent; you can choose automatic or manual publishing, or stop publishing. Android's manual Firebase Library Backup uploads the saved library payload for that account. Android does not use iCloud or Sign in with Apple, and it currently has no Shapeshifter Plus entitlement system.

The available features and exact backup fields differ by platform. A Firebase account does not automatically sync the whole local app database between iOS and Android.

## What the App Does Not Offer

Shapeshifter TCG is not an official game client, marketplace, tournament tool, judging authority, financial product, investment product, professional appraisal tool, or official rules source.

The app does not provide financial, legal, tournament, judging, investment, or professional advice. Card prices, trade values, rules, format legality, deck statistics, Commander bracket estimates, combo information, and database results are informational reference material only.

The app is not designed to:

- Sell personal information.
- Run third-party advertising.
- Track users across unrelated apps or websites.
- Build advertising profiles from user activity.
- Collect unrelated sensitive personal information.
- Upload camera captures to a developer-operated server.
- Process subscription payments directly.
- Guarantee card data, pricing, legality, sync, imports, exports, scans, notifications, purchases, or third-party service availability.

## Data Stored by the App

Depending on the features you use, the app may store:

- Collection entries, including card identifiers, card names, set information, quantities, foil status, condition, language, binder or collection names, tags, notes, purchase prices, current prices, and date added.
- Deck data, including deck names, formats, commanders, companions, deck descriptions, tags, card lists, categories, quantities, prices, Commander bracket fields, known combo results, and related card image URLs.
- Trade and loan records, including card names, quantities, foil status, values, trade partners, loaned or borrowed status, expected return dates, and notes.
- Friend contact records, including display names, profile identifiers, phone numbers, email addresses, notes, avatar image data or icon names, shared deck summaries, shared deck snapshots, trade list data, incoming trade request data, unread counts, and related timestamps.
- App profile data, including display name, generated profile identifier, optional phone number, optional email address, optional notes, optional avatar image or icon, Sign in with Apple identifiers, Apple-provided name or email when granted, and Firebase account identifiers or email address when you use Firebase sign-in.
- Subscription access data, including StoreKit product identifiers and active entitlement status returned by Apple.
- App settings, including selected trading card game, display preferences, language preferences, pricing preferences, sync mode, cached set metadata, local database timestamps, life counter state, and import or sync status timestamps.
- Offline card database files, cached card metadata, cached rulings, cached set data, cached images or image references, and cached Commander reference data downloaded from supported card data providers.
- Imported and exported backup files, collection files, friend profile files, trade list files, and plain-text deck lists when you choose to import or export them.

Storage depends on the platform and features used. iOS stores app records using Apple platform storage; lightweight settings and profile fields may use UserDefaults, and a generated profile identifier may use Keychain Services. When the CloudKit-backed store is available, collection, deck, trade, friend, and loan records may sync through the iCloud account configured on the device. Android stores app records and settings in local app storage. Firebase Authentication processes email-and-password sign-in credentials and account-management data. Cloud Firestore stores Firebase account metadata, manually uploaded library backups, friend-profile records, private friend links, and trade-request records when those features are used.

## Cloud Sync and Public Sharing

The app uses Apple CloudKit and Google Firebase in distinct ways:

- Private CloudKit storage may sync your app database across devices signed into the same iCloud account.
- Public CloudKit records may be used when you publish a friend profile or send live trade requests.
- Firebase Authentication provides an optional email-and-password Shapeshifter Account on iOS and Android. Google states Firebase Authentication may process passwords, email addresses, phone numbers, IP addresses, and user-agent information to provide authentication and account management; see [Firebase privacy and security](https://firebase.google.com/support/privacy).
- Cloud Firestore stores the Firebase account profile, a manually initiated library backup, Firebase friend-profile directory records, private friend links, and Firebase trade requests. Backups are serialized library data split into Firestore documents when needed; the fields differ by platform.
- Firebase friend-profile records are looked up by the exact profile identifier a person shares. Current Firestore rules require sign-in for this lookup and do not allow listing the profile directory. User records, friend links, and backup records are restricted to their account owner; trade requests are readable by their sender and recipient. See the app's [Firestore rules](https://github.com/Darkelkk/Shapeshifter-TCG-Android/blob/main/firestore.rules) and Google's [Cloud Firestore security rules](https://firebase.google.com/docs/firestore/security/rules-conditions).

Apple CloudKit friend profiles can include your profile identifier, display name, optional phone number, optional email address, optional notes, optional avatar image, storefront details, shared deck summaries or snapshots, and shared looking-for or tradable card lists. Firebase profile-directory records currently include an account user ID, profile identifier, display name, email address, schema version, and update time. Firebase friend links can include the two account IDs, profile identifier, display name, email address, schema version, and update time. Firebase trade requests include sender and recipient account IDs and profile identifiers, names, offered and requested card names, notes, game and request type, status, timestamps, and—where supported by the platform—printing identifiers, set and collector details, quantities, foil status, prices, and image URLs.

On Android, Firebase profile publishing requires your consent and can be stopped in Settings. On iOS, creating or signing in to a Firebase account currently publishes the small Firebase profile-directory record described above. Do not publish profile fields, notes, avatar images, deck snapshots, trade lists, or Firebase account-linked records that you do not want the relevant recipients or services to access. CloudKit public records and Firebase records are not the same as your private iCloud database.

## Account, Subscription, and Purchase Features

Sign in with Apple is optional. If you use it, the app may store your Apple user identifier and, when Apple provides them and you allow access, your name and email address. The app uses this information to populate your local profile and show account connection status.

iCloud and CloudKit features described here are available on iOS, not Android. iOS may use CloudKit for cloud availability checks, private database sync, public profile publishing, live trade request records, and CloudKit notification subscriptions where available. Android reads and writes Firebase trade requests when you use its Firebase friend/trade features; it does not use iOS CloudKit notifications.

Firebase Authentication is used when you choose to create or sign in to a Shapeshifter Account with an email address and password. Cloud Firestore is used for the Firebase account profile, manually initiated Firebase Library Backup, Firebase friend-profile directory, friend links, and Firebase trade requests. On iOS, Firebase account sign-in also publishes the minimal profile-directory record; on Android, publishing is governed by the profile-publishing consent setting. Firebase use is optional, but Firebase-backed features cannot operate without it. Google's Firebase services may process service data under Google's own privacy terms and service documentation.

StoreKit is used to load subscription products, make purchases, restore purchases, and check active subscription entitlements. Subscription transactions, refunds, taxes, renewals, cancellations, family sharing eligibility, and payment processing are handled by Apple and the App Store.

## Camera, Photos, Notifications, and Files

Camera access is used only when you choose card scanning or QR scanning features. Captured card images are processed on device for recognition or QR payload handling. The app is not designed to save camera captures to your photo library as part of scanning.

Photo library access may be used when you choose an image for your profile artwork through the system photo picker. Selected image data may be stored in your app profile, backup files, friend profile exports, or published friend profile records if you choose to share or publish it.

On iOS, notifications may be requested for CloudKit-related trade updates, including live trade requests. Notification delivery is handled by Apple services and device settings. The current Android app does not request notification permission or use Firebase Cloud Messaging for trade alerts; it loads trade data through its in-app Firebase features.

File import and export features read or write data only when you choose files through the system file picker, share sheet, or supported file-opening flows. Supported files may include Shapeshifter profile backups, collection exports, friend profiles, trade lists, and plain-text deck lists.

## Third-Party Data Sources

The app downloads, displays, searches, caches, or processes card and set information from third-party data sources. These may include:

- Scryfall
- YGOPRODeck
- Lorcast
- TCGCSV and TCGplayer-derived feeds
- Commander Spellbook
- Wizards of the Coast web pages for Commander reference information
- Other public, licensed, or user-selected APIs, feeds, and metadata providers added in future versions

Requests to these services may reveal standard network information such as your IP address, device network details, request timing, and the specific endpoints, card names, deck contents, or search queries needed to provide the feature. Commander combo lookup may send decklist card names and quantities to Commander Spellbook. Third-party services are governed by their own terms, privacy notices, rate limits, and operational practices.

Third-party materials are provided for reference, search, collection tracking, deck building, life tracking, trade support, and other companion-app purposes only. Use of third-party data does not transfer ownership to Shapeshifter TCG or its developer.

Google Firebase provides optional account, library-backup, friend-profile, and trade-request services; it is not a card-data provider. Google's [Firebase privacy information](https://firebase.google.com/support/privacy) describes data Firebase may process to operate those services.

## Personal Data Collection Position

For App Store privacy and plain-language disclosure purposes, the app should not claim an absolute “no personal data collected” posture while profile, friend, iCloud sync, Sign in with Apple, public sharing, import/export, or subscription features remain enabled.

The more accurate current statement is:

Shapeshifter TCG does not use its own servers, advertising SDK, or tracking SDK to collect personal data. It does use Firebase-hosted services for the features described above. The app may store or process personal data that you provide or authorize, including profile details, contact details, notes, avatar images, Apple account fields, Firebase sign-in and account data, Firestore records, CloudKit records, exported files, and shared trade/profile data. Apple, Google Firebase, and card-data providers may process information needed to provide iCloud, StoreKit, Sign in with Apple, Firebase Authentication, Cloud Firestore, notifications, card data, pricing, images, search, and combo lookup. Their handling of service data is described in their own privacy notices.

## Security

The iOS app relies on Apple platform protections, SwiftData, UserDefaults, Keychain Services for selected persistent identifiers, system permission prompts, StoreKit transaction verification, CloudKit transport and storage, Firebase Authentication and Cloud Firestore, security-scoped file access, and system share sheets or file pickers. The Android app relies on Android app storage and permission controls, Firebase Authentication and Cloud Firestore for the Firebase features described above, and Android system document and share interfaces. Firebase access is governed by the project's Firestore security rules and Google's service controls; no storage or network service can guarantee absolute security.

The apps may create temporary export files or CloudKit asset files when needed to complete export, sharing, or upload workflows. Firebase Library Backup serializes library data before uploading it to Cloud Firestore. Temporary files and data may remain subject to normal system cleanup behavior.

No software, storage system, network service, or cloud provider can guarantee absolute security. You are responsible for deciding what to enter, publish, import, export, scan, or share, and with whom to share it.

## Imports, Exports, QR Codes, and Sharing

Profile backups can contain a broad snapshot of your app data, including profile fields, settings, collections, decks, trades, friends, loans, notes, prices, and image data. Collection exports contain collection card data. Friend profile files and QR codes can contain profile identifiers and contact fields. Trade list files can contain sender, recipient, card, pricing, and contact details.

Anyone who receives a file, QR code, profile link, trade list, or backup may be able to read, store, modify, or redistribute the information it contains. Only share these materials with people and services you trust.

Imported files and scanned QR codes may contain user-supplied content. The developer is not responsible for inaccuracies, malicious content, misuse, or unauthorized redistribution of files or QR payloads shared by users.

## Data Deletion and Backups

The apps include local data-management and sign-out features. Signing out of a Firebase account does not delete the Firebase Authentication account or its Firestore records. Android's Clear All Data action clears local app-managed profile and library data but retains the Firebase sign-in and downloaded card catalogs; it does not delete a remote Firebase backup, account record, friend profile, friend link, or trade request. Stopping Android profile publishing removes the Firebase directory record when that operation succeeds, but does not delete other Firebase records. iOS local data clearing or sign-out likewise does not by itself delete Firebase account or Firestore data. At this time, the apps do not provide a single in-app action that deletes the Firebase account and all associated Firestore records. Contact barnelks@gmail.com to request help with Firebase account or data deletion. CloudKit profile/trade cleanup depends on the iOS deletion or unpublishing controls and may be incomplete if records cannot be reached.

Deletion may not immediately remove data already synced through iCloud, stored in Firebase, exported to files, already imported by another user, already sent to another user, already copied from QR codes or share sheets, retained by Apple, Google, Firebase, or other third-party services under their own policies, or stored in backups outside the app’s control. Firebase retention and deletion are also subject to Google's service terms and policies.

Users should maintain their own backups where appropriate. Sync, import, export, backup, restore, purchase, entitlement-check, and deletion operations can fail or produce incomplete results.

## No Warranty

This app and its related documentation are provided on an "as is" and "as available" basis to the maximum extent permitted by applicable law. The developer makes no guarantee that:

- third-party data will always be accurate, complete, current, available, or legally usable in every context
- card prices, legality information, set data, images, Commander references, combo information, and metadata will be correct
- synchronization, public sharing, imports, exports, backups, purchases, notifications, deletions, or scans will never fail
- the app will be uninterrupted, error-free, or compatible with every device, service, file, or future API change

## Changes

This document may be updated as the application evolves, subscription features change, new features are added, third-party integrations change, or legal and operational needs change.

## Contact and Rights Concerns

If you are a rights holder, API provider, or user with a privacy, security, attribution, purchase, or data concern, please contact the developer to request review, correction, attribution updates, or removal where appropriate.
