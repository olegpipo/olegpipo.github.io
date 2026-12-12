---
title: "Getting Started"
description: "Create your first PanicVault vault, open an existing .kdbx file, set a default vault, and choose a strong master password."
date: 2026-07-14
lastmod: 2026-12-12
draft: false
silo: "User Manual"
helpgroup: "Getting Started"
weight: 10
---

This page walks you through your first minutes with PanicVault: the home screen, creating a new vault, opening a .kdbx file you already have, keeping it safe alongside the apps and sync tools that also change it, finding where its file is kept, picking a master password that will actually protect it, and searching the manual inside the app.

## The Home Screen

When you open PanicVault, you see the home screen. This shows all your saved vaults as cards. Each card displays the vault name, number of entries, storage type (local, iCloud Drive, or Google Drive), and the last sync time for cloud vaults.

From here you can:

- Tap a vault card to open and unlock it
- Tap the "+" card to create or import a vault
- Long-press a vault card (right-click on Mac) to set it as default or delete it — on Mac also to show its file in the Finder
- Tap the gear icon to open Settings (on Mac you can also choose **PanicVault > Settings...** or press **Cmd+,** at any time, even with a vault open)

## Default Vault

You can designate one vault as your default vault. Long-press a vault card on the home screen and choose **Set as Default**. The default vault is marked with a star on its card and opens automatically when you launch PanicVault, saving you a tap every time you open the app. To clear the default, long-press the default vault again and choose **Remove Default**.

## Creating Your First Vault

1. Tap the "+" card on the home screen
2. Choose **Create New Vault**
3. Enter a name for your vault (for example, "Personal" or "Work")
4. Choose a strong master password and confirm it — a strength meter shows you how strong your password is
5. Choose a storage location:
   - **Local** — the vault is stored on your device only, as a .kdbx file in PanicVault's own folder (see [Finding Your Vault File](#finding-your-vault-file))
   - **iCloud Drive** — the vault is synced via iCloud Drive across your Apple devices (requires iCloud sign-in in system settings)
   - **Google Drive** — the vault is stored locally and synced to your Google Drive (you must sign in to Google first in Settings)
6. For iCloud Drive, you can optionally choose a folder within your iCloud Drive using the folder picker. You can also create new folders from the picker.
7. Optionally, in the **Hardware Key (Optional)** section, turn on **Protect with a YubiKey** to require a physical YubiKey in addition to your master password. Be sure you have a backup key first — see [Hardware Keys (YubiKey)](/help/hardware-keys/).
8. Tap **Create Vault**

Your new vault opens automatically and you can start adding entries right away.

For more on the two cloud options, see [iCloud Drive Sync](/help/icloud-drive-sync/) and [Google Drive Sync](/help/google-drive-sync/).

## Opening an Existing Vault

If you already have a .kdbx file (from KeePass, KeePassXC, or another compatible app):

1. Tap the "+" card on the home screen
2. Choose **Open Existing Vault**
3. Browse to your .kdbx file and select it
4. The vault appears on your home screen — tap it to unlock with your master password

This is the system file browser, so it reaches everywhere your device can see: iCloud Drive, "On My iPhone", folders on your Mac, an external drive, or another storage app such as Dropbox. When you are signed in to iCloud it opens in your **PanicVault** folder in iCloud Drive — where vaults you create on iCloud Drive are kept — and you can navigate anywhere else from there.

PanicVault works with the file where it already lives instead of copying it, and a .kdbx it finds anywhere in your iCloud Drive is recorded as an iCloud vault with full sync handling. See [Vaults Kept Elsewhere in iCloud Drive](/help/icloud-drive-sync/#vaults-kept-elsewhere-in-icloud-drive).

If the vault is one iCloud has moved off the device to save space, PanicVault fetches it before adding it; should that take longer than a moment it tells you the vault **hasn't finished downloading from iCloud** — let the download finish in Files or the Finder, then open it again.

If you are signed in to Google Drive, the same menu also offers **Open from Google Drive**, which downloads a copy of a vault from your Google Drive.

{{< callout type="note" >}}
If the file is already one of your vaults, PanicVault opens the vault you already have rather than adding a second card for the same file.
{{< /callout >}}

Coming from another password manager without a .kdbx file? See [Importing Passwords](/help/importing-passwords/) to bring your logins in from a CSV export instead.

## Opening a .kdbx File Directly

You do not have to start in PanicVault. PanicVault registers itself with the system as a KeePass database handler, so a .kdbx file you find anywhere on your device can be opened straight into the app:

- **Files app (iPhone, iPad)** — tap the file, or press and hold it and choose **Share**, then **PanicVault**
- **Finder (Mac)** — double-click the file, or Control-click it and choose **Open With**, then **PanicVault**
- **Mail, Messages, or AirDrop** — tap or click the attachment and choose PanicVault

The vault is added to your home screen and its lock screen appears right away, ready for your master password. Vaults PanicVault created show the PanicVault document icon; a .kdbx written by another KeePass app keeps that app's icon, but PanicVault is still offered under Open With.

The same iCloud wait applies here: if you tap a file in Files or double-click one in the Finder that iCloud has moved off the device to save space, PanicVault fetches it first, and should that take longer than a moment it tells you the vault **hasn't finished downloading from iCloud** — let the download finish, then open the file again.

{{< callout type="note" >}}
PanicVault opens the file in place. It works with the original file where it already lives — in iCloud Drive, in a folder on your Mac, in another app's storage — rather than making a copy, so nothing gets out of step with the vault you sync elsewhere. When another app, a sync tool or another device changes the file while you have the vault open, PanicVault merges those changes into yours before it saves, instead of overwriting them — see [Vaults Synced by Another App](#vaults-synced-by-another-app), or [iCloud Drive Sync](/help/icloud-drive-sync/) for a file in iCloud Drive.
{{< /callout >}}

If the file is already one of your vaults, PanicVault opens that vault instead of adding a second copy of it to your home screen. If a different vault is unlocked at the time, it is locked first, exactly as when you tap another vault on the home screen.

## Vaults Synced by Another App

A vault that is not on [iCloud Drive](/help/icloud-drive-sync/) or [Google Drive](/help/google-drive-sync/) — one in "On My iPhone", in a folder on your Mac, on an external drive, or in a folder kept in step by Dropbox, Nextcloud, Syncthing or your own SSH or rsync setup — is synced by whatever manages that folder, not by PanicVault. You can also keep the same file open in KeePassXC on the same Mac.

PanicVault makes sure it never overwrites what those tools write:

- **Before every save**, PanicVault checks whether the file is still the one it opened or last saved. If it is, the save goes ahead as usual.
- **If another app changed the file**, PanicVault opens the new version with the password and key file you unlocked with, merges its changes into yours entry by entry, and saves the result. When entries were added or changed, a message such as **Merged 2 changes from another app** tells you so. This works even when KeePassXC has re-encrypted the file with a new random seed, as it does on every save, and when you have just changed the master password in PanicVault: the other app's version, still under the old password, is merged, and the result is saved under the new one.
- **If the same entry changed in both places**, PanicVault saves both versions straight away — yours, and the other app's as a "(conflicted copy)" — and then shows the conflict screen so you can choose which to keep: **Keep All from PanicVault**, **Keep All from File**, or **Keep Both**, or entry by entry. Both versions are kept until you choose, so if you cancel, lock the vault, or PanicVault is closed before you answer, nothing is lost. If the other app changes the file again while PanicVault is saving, PanicVault starts over with the file as it is then, so the conflict screen always compares your version with the latest one. (If the other app has meanwhile undone its change to that entry, both versions are simply kept, without the conflict screen: delete the one you don't want.) If it keeps changing the same entries while PanicVault saves, PanicVault stops after a few tries without overwriting the file, keeps your changes on screen and shows the **Changes not saved to the vault file** banner; your changes are saved with your next change, or tap **Try Again** once the other app has finished. If you edited the vault before choosing, or another conflict came up while your choice waited its turn, the choice is not applied and PanicVault says **Both versions kept: the vault changed before your choice** — delete the version you don't want. Using an entry meanwhile, such as copying its password, does not count as a change.
- **If PanicVault cannot open the new file** — its master password or key file was changed in the other app, or the file has not finished arriving from another device — PanicVault does not overwrite it. A **Changes not saved to the vault file** banner stays above your entries. Tap **Try Again** once the sync has finished. If the password really was changed, use **Export Vault** to keep a copy of your latest changes (it opens with the password you unlocked with), then lock the vault and unlock it with its current password.
- **If PanicVault cannot read the file at all** — for example, PanicVault no longer has permission to open it, or the disk it is on is not responding — PanicVault does not save over it either, and says **Not saved: PanicVault couldn't read this vault's file**. The **Changes not saved to the vault file** banner then says that PanicVault couldn't read the file: this is not a problem with your password. Your changes stay on screen until you lock the vault; they are saved with your next change, or tap **Try Again** — locking the vault or quitting PanicVault also tries once more (see [Locking Your Vault](/help/managing-your-vault/#locking-your-vault)). If it keeps happening, use **Export Vault** to keep a copy of your changes before you lock the vault.
- **For a vault protected by a YubiKey**, a file saved in KeePassXC needs a fresh answer from your key before it can be merged. If PanicVault notices it when you switch back, before you have changed anything, the banner says **Sync paused — YubiKey needed**. Once a save of yours has to wait for the key, it says **Changes not saved to the vault file — YubiKey needed**: until you touch the key, changes you make are not saved to the file. Don't lock the vault before then, or use **Export Vault** first. See [Hardware Keys: Syncing and Other Devices](/help/hardware-keys/#syncing-and-other-devices).

Changes another app makes appear in PanicVault as soon as you switch back to it, and in any case the next time you save. Switching back only reads them in: PanicVault writes the file when you save, or when PanicVault has changes of its own the file does not have yet (for example the same entry changed in both places).

Syncthing and Dropbox sometimes keep a separate copy of the file when two devices change it at the same moment (Syncthing names it like `Vault.sync-conflict-20260925-101500-ABCDEFG.kdbx`, Dropbox like `Vault (Anna's conflicted copy 2026-09-25).kdbx`). Those copies are separate files, and PanicVault does not merge them into your vault. You can open one with **Open Existing Vault** to check whether it holds anything you need.

If unlocking says the vault file **was moved into a sync tool's versions folder or the Trash**, the sync tool has put the old file aside (Syncthing into `.stversions`) and nothing is at its place yet: wait for the sync to finish, or select the file again with **Open Existing Vault**.

## Finding Your Vault File

Each vault is a single .kdbx file. Where that file is depends on how the vault was added. With the vault unlocked, **Database Settings > Database Info** shows the file's name and its **Location** (see [Database Info](/help/vault-settings/#database-info)).

- **Local vault on a Mac** — the file is in PanicVault's own folder. Because PanicVault runs in the macOS App Sandbox, that folder is inside the hidden Library folder of your home folder:

  `~/Library/Containers/com.pms.PanicVault/Data/Documents/`

  The quickest way there is **Show in Finder**: right-click the vault's card on the home screen and choose **Show in Finder**, or, with the vault unlocked, choose **Vault > Show in Finder** in the menu bar or click **Show in Finder** in Database Settings. A Finder window opens with the file selected. To go there yourself, choose **Go > Go to Folder...** in the Finder (**Cmd+Shift+G**), paste the path above and press Return; the Finder shows the `com.pms.PanicVault` folder as **PanicVault**. The file is named after the vault when it was created, such as `Personal.kdbx` — or `Personal 2.kdbx` when a file of that name was already there.
- **Local vault on iPhone or iPad** — the file is kept inside PanicVault, where only PanicVault can reach it: there is no "On My iPhone > PanicVault" folder in the Files app, and the vault does not appear in the Finder's file sharing when the device is connected to a Mac. To get a copy of the file, use **Export Vault** (see [Exporting Your Vault](/help/vault-settings/#exporting-your-vault)).
- **iCloud Drive vault** — a vault created on iCloud Drive is in the **PanicVault** folder of your iCloud Drive (or the subfolder you chose), which you can open in the Files app and in the Finder. See [iCloud Drive and the Files App](/help/icloud-drive-sync/#icloud-drive-and-the-files-app). On Mac, **Show in Finder** works for it too.
- **A vault you opened from elsewhere** — with **Open Existing Vault**, from the Files app or with a double-click in the Finder — is used where it is: the file stays in the folder you opened it from, and PanicVault saves to it there. Database Info shows that folder, and on Mac **Show in Finder** opens it.
- **Google Drive vault** — the vault is the file in your Google Drive. PanicVault keeps a working copy of it inside its own folder, so the vault opens offline, and keeps that copy in step with Google Drive. The copy is not meant to be opened, edited or moved, so **Show in Finder** is not offered for a Google Drive vault. For a .kdbx of it, use **Export Vault** or download the file from Google Drive.

{{< callout type="warning" >}}
Don't move, rename or delete a vault's file in PanicVault's folder. PanicVault may then no longer find the vault and says **Vault file not found.** when you unlock it. To keep a vault somewhere else, follow the steps below instead.
{{< /callout >}}

**Keeping a vault in a folder of your choice.** PanicVault works with a file you open where it already is, so to keep a vault in a folder you choose — your Documents folder, a Dropbox folder, an external drive:

1. Unlock the vault and use **Export Vault** to save a copy in that folder
2. On the home screen, tap the "+" card, choose **Open Existing Vault** and select the exported file. It appears as a new vault card, and PanicVault uses that file where it is from now on
3. Unlock the new card to check that it opens, then remove the old card: long-press it (right-click on Mac), choose **Delete**, then **Remove from App** — or **Delete File Too** if you no longer want the old file

Until you remove one of them, both cards may carry the same name; the **Location** in Database Info tells them apart. Settings that belong to a card — the default-vault star, Face ID / Touch ID unlock, a remembered key file — start afresh on the new one.

## Choosing a Strong Master Password

Your master password is the single key that protects all your other passwords. Choose it carefully:

- Use at least 12 characters, ideally more
- Mix uppercase letters, lowercase letters, numbers, and symbols
- Consider using a passphrase — several random words joined together (for example, "correct-horse-battery-staple")
- Never reuse your master password for any other account
- The strength meter on the create screen shows you whether your password is Weak, Fair, Strong, or Excellent

{{< callout type="tip" >}}
You can use PanicVault's built-in [password generator](/help/password-generator/) to create a strong passphrase for your master password. Write it down and store it somewhere physically safe until you have it memorized.
{{< /callout >}}

## Searching This Manual

This manual is also built into PanicVault: it opens from **Settings > Help**, and on Mac also from **Help > PanicVault Help** (**Cmd+?**). To find a topic there, type a word or two in its **Search Help** field; on Mac, press **Cmd+F** to jump to the field.

The results list every section that contains all the words you typed, in any order, with the matching words in bold and the chapter each section belongs to. Sections whose title matches come first. Upper and lower case and accents don't matter, and the start of a word is enough: "yubi" finds every section about YubiKeys. Tap a result to jump to that section of the manual.
