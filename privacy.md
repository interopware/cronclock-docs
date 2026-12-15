---
title: Privacy Policy
description: The privacy policy for CronClock: Alarms & Reminders — no data collection, no server, no tracking.
---

# Privacy Policy

**Effective date: December 13, 2026**

This policy explains what **CronClock: Alarms & Reminders** does and does not do with your information.

**Short version: the app collects nothing, has no server, and keeps your data on your device. Backups go to your own iCloud Drive, and iCloud Sync, on unless you turn it off, uses your own iCloud account; nobody but you, or someone with access to your iCloud account, can read them. Backups and exported files are not encrypted by the app, so anyone who has an exported file can read it.**

## No data collection

CronClock does **not** collect any personal data. It does not ask you to create an account, and no account is required to use any feature.

## No server

The app has **no server** and makes no connection to the developer or to any third party. Everything works offline; the network is used only for Apple's services: iCloud, for the copies described below, and Apple's push service, which iCloud uses to tell the app that another of your devices changed something. A web link you write in a note opens in your browser only after you tap it and confirm. Your information is never sent to the developer or to anyone else, except what you choose to send in a support email (see Contacting support). The only copies made off the device are the backups described below (in your own iCloud Drive), any file you export yourself, and, unless you turn it off, iCloud Sync (in your own iCloud account).

## No third-party SDKs, ads, analytics, or trackers

The app contains **no third-party SDKs, no advertising, no analytics, and no trackers**. There is no code in the app whose purpose is to observe, profile, or report on your behavior.

## Your data stays on your device

Everything you create in the app — your **alarms, reminders, medications, journal entries, and history logs** — is stored **on your device**, in the app's own storage. Your settings are kept in the app's settings storage on the device, and sounds you import are kept in the app's Library/Sounds folder. The only copies kept anywhere else are your backups, any file you export, and, unless you turn it off, iCloud Sync (below).

While an alarm or a reminder set to ring until stopped is ringing, its title is shown on the Lock Screen and in the Dynamic Island. An alarm that sends a notification shows its name and time there. Ordinary reminder and medication notifications show, on the Lock Screen and in banners, the reminder's or medication's name, a source line (its category, and Reminders or Meds), when it was due and how late it is, its notes, and the name of its color if it has one.

The **Show medication names** switch in the app's Settings › Privacy is on by default. When you add your first medication, the app asks whether to show medication names on the Lock Screen, and your answer sets the switch. When you turn it off, every medication alert reads "Medication reminder", with no name, notes, or category (the dose time and color name still show) — in notifications, in the full-screen alert for medications set to ring until stopped, and in the Live Activity. The switch covers medications only; other reminders and alarms keep their names. iOS's own Settings › Notifications › Show Previews hides notification content for every app.

## Backups, in your own iCloud

The app backs up your data so you don't lose it. Backups use **your own iCloud**, not any service run by the developer:

- **Automatic backups** are **on by default**. The app makes one when you leave the app, at most every 6 hours, and only if something has changed. If iCloud Drive is off or you're not signed in to iCloud, backups are saved on the device instead, and those are deleted with the app. You can turn them off in Settings › Data & Backup › **Automatic backups**, and you can make one at any time with **Back Up Now**. The app also makes a backup of your current data before every restore.

- **iCloud Drive backups** are written to a folder for this app in **your own iCloud Drive**, under your own Apple Account. If you use the app on more than one device, iCloud Drive carries those backups between your devices using **iOS's built-in iCloud mechanism** — the same one that syncs your photos and documents. Nothing goes through the developer: there is no developer server, and the app connects to no server except Apple's iCloud. The folder is visible in the Files app, and you can delete any backup there at any time. Each device writes its own backups, from the data on that device, into its own folder there; backups are not made from iCloud Sync. Each folder is named by a random id the app makes for the device. A backup also records the app version, the device type (iOS or iPadOS) and **This Device's Name** (the name you set in Settings › Data & Backup, or else the device type and a short code such as "iPhone · 7F3A"), so you can tell backups apart in the restore list.
- **The Keychain.** The app keeps one item in the device's Keychain: the list of random backup-folder ids this device has used. iOS keeps Keychain items when an app is deleted, so after a reinstall the app can still find this device's older backups and keep only the newest 10. The item is marked "this device only": it is not synced through iCloud Keychain and not moved to another device by an iPhone backup. Because the item stays on this device, a new phone set up from this phone's iPhone backup knows those folders aren't its own and starts its own. It holds nothing but those random ids.
- **Exported files** are JSON files that **you** export to a location **you** choose. An exported file holds all your data, medications and journal included, and is not encrypted: anyone who gets the file, or can open the place you save it, can read it.
- **Your responsibility.** The backup folder holds a file named README.cronclock.txt with this notice, and **Export a Copy…** shows it before saving: You decide where these files are kept, who can access them, and whether they are copied, shared or sent to anyone. The app’s developer does not receive, store or have access to these files, and is not responsible for any disclosure, loss or misuse of them, by you or by anyone who gains access to them.
- **Backups are not encrypted by the app.** A backup is a plain JSON file plus a copy of the database, so anyone with access to that iCloud account, or to an exported file, can read it.
- **Erase All Data** removes your alarms, reminders, medications, journal, history, imported sounds and settings from this device, including any copy of the database the app set aside as damaged. It does not touch iCloud: your backups, from this device or any other, stay in your iCloud Drive until you delete them. It also keeps backups saved on the device, and the list of backup-folder ids (on the device and in the Keychain), so older backups are still found and pruned.
- **Deleting the app** deletes what it stored on the device, including backups saved on the device, except the Keychain list of backup-folder ids. Your iCloud Drive backups and the iCloud Sync copy also stay. You can delete the iCloud data in iOS Settings › your name › iCloud › Manage Storage.

Your iCloud data is protected by Apple's account security and iCloud encryption (including Advanced Data Protection, if you have turned it on). **Nobody but you, or someone with access to your iCloud account, can access these backups** — not the developer, and not any third party. **The developer never receives, stores, or has access to any of your data** — not your on-device data and not your backups — except what you choose to send in a support email (see Contacting support).

## iCloud Sync (on by default; you can turn it off)

**Sync with iCloud**, in the app's Settings › Data & Backup, is **on unless you turn it off**. If you turn it off it stays off, and so it does after **Erase All Data**. While it is off, the app makes no connection for sync. When it is on, your medications, reminders, categories, their history and readings, journal notes, imported sounds, and a record of which items you deleted permanently are kept in the **private database of your own iCloud account** (Apple's CloudKit), so your devices signed in to that account show the same data. The app exchanges changes with iCloud when you turn it on, when you open it, a few seconds after you change something, when you tap **Sync Now**, when iOS runs the app's background refresh, and when iCloud signals that another of your devices changed something. That signal is a silent notification sent by Apple's push service; it shows nothing and carries none of your data.

- Only your Apple Account can read that database. The developer cannot see it, and no data goes through the developer.
- Alarms and the app's settings are never synced; they stay on each device.
- The synced data is protected by Apple's account security and iCloud encryption, as for your backups. It is not additionally encrypted by the app.
- Turning sync off deletes nothing, on the device or in iCloud. **Erase All Data** turns sync off first and forgets this device's sync state, so your other devices keep their data, and the copy in iCloud is kept.
- If you sign out of iCloud or switch to another account, sync turns itself off and says why.

## No account required

There is no sign-up and no login. You can use every feature of the app without providing any identifying information.

## System integrations

The app does **not** offer anything to Siri, Shortcuts or Spotlight, and makes no activity donations. Its only App Intents are the **Stop** and **Snooze** buttons on a reminder or medication that rings until stopped: iOS runs them in the app so it can record the button press. They are hidden from Siri, Shortcuts and Spotlight. The app does not share your alarms, reminders, or medications with other parts of the operating system.

The app uses iOS notifications, because they are how it alerts you for reminders, medication doses, and alarms set to send a notification, and it uses iOS alarms (AlarmKit) for alarms, reminders and medications that ring full screen; you control whether each is allowed. It uses Background App Refresh to keep upcoming notifications scheduled and, if iCloud Sync is on, to sync, and it receives iCloud's silent notifications so a change from another device reaches this one sooner. The app does not ask for the microphone, camera, location, contacts, photos or Health data.

**Nothing is shared with the Health app.** The app does not use the Health app or Apple's HealthKit framework. Your medications, doses, readings and notes are never written to Health, and nothing is read from it.

## Children's privacy

CronClock is safe for all ages and is rated **4+**. Because the app collects no personal data and has no server, it does not knowingly collect information from children or anyone else.

## Changes to this policy

If this policy ever changes, the updated version will be posted on this page with a new effective date. Continued use of the app after an update means you accept the revised policy.

## Contacting support

**Contact Support** in the app (Settings › About, or the ☰ menu) opens your own Mail app with a message to the developer's support address, with the app's version and your device filled in. Nothing is sent unless you send it, and only what you send is received. Support email is received in an iCloud Mail mailbox (Apple). The developer uses it only to answer you, and doesn't share it.

## Questions

If you have a question about this policy or your privacy, see the [Support](support) page for where to ask.

---

[Back to home](index) · [User Guide](user-guide) · [Support](support)
