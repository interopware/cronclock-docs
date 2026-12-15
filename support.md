---
title: Support
description: Get help with CronClock: Alarms & Reminders — where to look, and a short FAQ.
---

# Support

Need a hand? I'm happy to help.

## Contact

The **User's Guide is built into the app**: tap the **?** on any screen and it opens at the part that explains that screen, and it is searchable. The same guide is [here on the web](user-guide).

Found a problem, have a question or a suggestion? In the app, **Contact Support** (in Settings under About, or in the ☰ menu) opens your Mail app with a message to support, with the app's version, your device and its iOS version filled in; you write it and send it yourself. The support address is given only there, in the app. Please describe what you were doing. Leave out medication names or other health details unless they help explain the problem.

You can also [open an issue](https://github.com/interopware/cronclock-docs/issues) on this site's repository, which needs a GitHub account. Issues are public, so don't post anything about your health there.

There's no account and no support portal to sign into.

## Frequently asked questions

### My alarms (or reminders/medications) aren't firing

Reminders, medication doses and notification alarms arrive as notifications, so **notifications must be allowed**. Open the iOS **Settings** app, go to **CronClock**, tap **Notifications**, and make sure they're turned on. A full-screen alarm instead needs the app to be allowed to use alarms (iOS **Settings** › **CronClock**); it rings even in silent mode. Without that permission the alarm can't ring and arrives as a notification instead, which follows silent mode; the alarm's editor says so. If a red **Notifications are off** bar shows at the top of the app, tap it. Medication reminders are Time Sensitive, so they can break through a Focus, but they still need notifications to be allowed.

### Where are my backups?

Automatic backups are **on by default**: the app backs up to **your own iCloud Drive** when you leave the app, at most every 6 hours, and only if your data has changed. If iCloud Drive is off or you're not signed in to iCloud, backups are saved on the device instead (the **Backups go to** row in Settings › Data & Backup says which), and are lost if you delete the app. You can turn this off in Settings › Data & Backup › **Automatic backups**, and you can tap **Back Up Now** any time. These backups live in your iCloud account — the developer has no access to them. After each backup, automatic or Back Up Now, the app deletes this device's older backups so the newest 10 remain, whether or not Automatic backups is on. A backup you keep with **Save This Backup**, on its page, is never deleted by the app and doesn't count toward the 10. Each backup is a readable JSON file plus a copy of the database; restore from the JSON (**Restore This Backup**), and use **Restore Full Database (advanced)** only if the JSON turns out to be missing something. You can also **export a JSON file** to a location you choose. Imported sounds are not in backups or exported files, only their names.

### Can my iPhone and iPad show the same data?

Yes, with **iCloud Sync**: sign in to the same iCloud account on each device. **Sync with iCloud** (Settings › Data & Backup) is on by default; if you turned it off on a device, turn it on there again. Medications, reminders, categories, their history, journal notes and imported sounds are kept the same; alarms and settings stay on each device. Turning it off deletes nothing.

When changes arrive on your other devices, what happens when two devices change the same item, and what to check if your devices don't match are all in the guide's [iCloud Sync, Backup &amp; Restore](user-guide#icloud-sync-backup--restore) chapter.

### My backup won't restore

A backup or imported file is checked completely before anything changes. If it is damaged, or was edited into something the app can't use, the app says what is wrong and changes nothing. Fix what it names, or restore a different backup. A single setting outside what its control allows is skipped, and the rest still restores.

### How do I move my data to a new phone?

If both phones are signed in to the same iCloud account, **iCloud Sync** (on by default) brings medications, reminders, categories, their history, journal notes and imported sounds across on its own; alarms and settings don't. To move everything, use **export and import**:

1. On your old phone, open **Settings › Data & Backup** in the app and tap **Export a Copy…** to save your data as a JSON file (for example, to iCloud Drive).
2. On your new phone, install CronClock, open **Settings › Data & Backup**, and tap **Import from a File…**.

Sounds you imported are not in the file; import them again on the new phone. With iCloud Sync on (the default), **Import from a File…** asks where the file applies: **Replace on This Device Only** or **Replace Everywhere**, which replaces the data on every device, the old phone included.

If both phones use the same iCloud account, you can also **restore** from your automatic iCloud Drive backup. Restoring **replaces all current data**, but the app snapshots first so you can undo. To bring your alarms and settings across while keeping sync's newer data, see **Set up a new device** under [Common tasks](user-guide#common-tasks) in the guide.

### How do I reduce battery use at night?

- Use **red** text: dark red is the most power-efficient color, and brick red, the default, is next.
- **Avoid blue and white.** White uses the most power; blue is close behind and is the most sleep-disrupting.
- Turn off **Show seconds**, so the clock updates every 15 seconds instead of every second.
- **Lower the brightness** (it goes as low as 15%).
- Use a **smaller font**.
- Tap **Use Lowest-Power Motion** in Clock Settings. It sets the quickest move and the longest pause between moves; it does not change color or brightness.
- Keep the phone plugged in for all-night use.

See the [Power-Saving Tips](user-guide#power-saving-tips) section of the guide for more.

### Can I erase everything?

Yes. In Settings › Data & Backup, **Erase All Data…** removes your alarms, reminders, medications, journal, history, imported sounds and settings from this device after you type **ERASE**. Only this device is erased. If iCloud Sync is on, it is turned off first, so your other devices keep their data, and so does the copy in iCloud; turning Sync back on brings it back. Backups are not deleted, from this device or any other (including those saved on the device itself), and exported files are not touched. To remove a backup, open it in the Restore list and tap **Delete This Backup**, or delete it in the Files app. To remove everything the app keeps in iCloud, including the synced copy, use iOS **Settings** › your name › **iCloud** › **Manage Storage**.

## More help

The [User Guide](user-guide) covers every feature in depth. If it doesn't answer your question, email support (see [Contact](#contact)).

---

[Back to home](index) · [User Guide](user-guide) · [Privacy Policy](privacy)
