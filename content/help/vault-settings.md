---
title: "Vault Settings"
description: "Per-vault settings in PanicVault: database info, default username, entry history limits, Recycle Bin, changing your master password, and exporting a .kdbx file."
date: 2026-07-14
lastmod: 2026-12-12
draft: false
silo: "User Manual"
helpgroup: "Settings"
weight: 160
---

Vault settings (also called Database Settings) apply to a single vault rather than the whole app. This page covers the database info panel, general and history options, the Recycle Bin switch, changing your master password, and exporting your vault.

Access vault-specific settings by tapping the gear icon in the entry list toolbar (while a vault is unlocked).

## Database Info

Read-only information about your vault:

- **Generator** -- the application that created the database
- **Entries** -- total number of entries
- **Groups** -- total number of groups
- **Attachments** -- number of binary attachments in the vault
- **Custom Icons** -- number of custom icons stored in the vault
- **File** -- the name of the vault's .kdbx file, which can differ from the vault's name (for example `Personal 2.kdbx`). Not shown for a Google Drive vault
- **Location** -- where that file is: **On This Mac — PanicVault's folder** for a Local vault on a Mac (**On This iPhone — inside PanicVault** on iPhone and iPad), **iCloud Drive › PanicVault** and any subfolder for an iCloud Drive vault, **Google Drive**, or the folder of a vault you opened from elsewhere (for example `~/Dropbox/Vaults` on Mac). You can select the text to copy it
- **Show in Finder** (Mac) -- opens a Finder window with the vault's file selected. Not offered for a Google Drive vault

See [Finding Your Vault File](/help/getting-started/#finding-your-vault-file).

## General Settings

- **Database Name** -- the display name of the vault (also updates the vault card)
- **Description** -- a text description for your vault
- **Default Username** -- a default username for new entries. When set, a **Use default** button appears next to the username field when creating a new entry, letting you quickly fill in your usual username or email. This setting is also compatible with other KeePass applications.

See [Entries (Passwords)](/help/entries/) for how the **Use default** button behaves when you create an entry.

## History Settings

Control how [entry history](/help/entries/) is stored:

- **Unlimited History Items** -- when on, every previous version is kept, however many there are
- **Max History Items** -- the maximum number of previous versions kept per entry (default: 10)
- **Unlimited History Size** -- when on, history is never trimmed for size
- **Max History Size** -- the maximum total size of history data (default: 6 MB, options from 1 MB to 20 MB)

Both limits are applied when you save a change to an entry, and again after a sync merges two copies of the vault -- the same rules KeePassXC follows. PanicVault keeps the newest versions and drops the oldest ones until an entry's history fits both limits; attachments count towards the size once, even when several versions share the same file. Either limit can be set to unlimited, here or in another KeePass app, and PanicVault then keeps every version.

These limits also decide how far back you can [restore an entry](/help/entries/#entry-history): dropped versions are gone for good, and the history view shows the current window at the bottom of the list.

## Recycle Bin

- **Recycle Bin Enabled** -- when on, deleted entries are moved to the Recycle Bin instead of being permanently deleted. When off, deletions are permanent.

Deleting an entry that is already in the Recycle Bin always deletes it permanently, after you confirm (see [Deleting Entries](/help/entries/#deleting-entries)).

## Changing Your Master Password

You can change your vault's master password from Database Settings:

1. Unlock your vault and tap the gear icon in the entry list toolbar to open **Database Settings**
2. In the **Master Password** section, tap **Change Master Password**
3. Enter your current master password
4. Enter and confirm your new master password
5. Tap **Change Password**

PanicVault re-encrypts the entire vault with your new password and saves it. If your vault syncs with [iCloud Drive](/help/icloud-drive-sync/) or [Google Drive](/help/google-drive-sync/), the updated file is automatically uploaded so all your devices use the new password. If biometric unlock (Face ID / Touch ID) is enabled, the stored key is also updated automatically.

{{< callout type="important" >}}
After changing your master password, you must use the new password on all devices. If another device still has the vault open with the old password, it will need to be unlocked with the new password next time.
{{< /callout >}}

## Exporting Your Vault

You can export your vault as a .kdbx file at any time:

- **iOS**: Tap the share icon in the entry list toolbar
- **Mac**: Click the export icon in the toolbar, or use **Cmd+Shift+E**

The exported file is a standard .kdbx file that can be opened in any compatible KeePass application. See [KeePass Compatibility](/help/keepass-compatibility/) for the list of apps that read the format.

This is the safe export: the file stays encrypted and only your master password opens it. If another app specifically needs a plain-text list instead, see [Exporting Passwords to CSV](/help/exporting-passwords/) — that file is unencrypted and is not a backup.

To find the vault's own file instead of a copy, or to move a vault to a folder of your choice, see [Finding Your Vault File](/help/getting-started/#finding-your-vault-file).
