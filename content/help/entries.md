---
title: "Entries (Passwords)"
description: "Create, edit, and delete PanicVault entries, and use custom fields, tags, expiry dates, history, attachments, icons, and colors."
date: 2026-07-14
lastmod: 2026-12-12
draft: false
silo: "User Manual"
helpgroup: "Passwords & Entries"
weight: 30
---

Entries are the individual items in your vault — each one stores a username, password, URL, and other details for a single account or service. This page covers everything you can do with an entry, from creating or duplicating it to attaching files and tracking its history.

## Creating a New Entry

1. Tap the **+** button in the toolbar (or use **Cmd+N** on Mac)
2. Fill in the entry fields:
   - **Title** (required) — the name of the account (for example, "GitHub" or "Netflix")
   - **Username** — your login name or email. If you have set a default username in [Vault Settings](/help/vault-settings/), a **Use default** button appears next to the field — tap it to auto-fill the default username.
   - **Password** — your password for this account (tap the dice icon to generate one with the [Password Generator](/help/password-generator/))
   - **URL** — the website address
   - **Notes** — any additional information
3. Optionally choose a group to organize the entry
4. Tap **Save**

If a tag is selected in the entry list when you start, the new entry already has that tag (see [Tags](#tags)).

## Viewing Entry Details

Tap an entry to see its full details. The detail view shows:

- Title and icon
- Username (with copy button)
- Password (hidden by default — tap "Reveal" to show it, and "Copy" to copy it)
- URL (with a button to open it in your browser)
- Notes
- Custom fields
- Attachments
- One-time password (TOTP) if configured
- Metadata: created date, modified date, last accessed, usage count, and expiry date

PanicVault keeps two of those up to date as you use the entry: copying its username, password or one-time code, or opening its URL sets **Last Accessed** to now and adds one to **Usage Count** — the same bookkeeping KeePassXC does, so the counters stay meaningful when you move a vault between the two apps. Using an entry is not an edit: it does not change the entry's modification date, does not create a history version, and does not save the vault by itself. The new counts are written the next time the vault is saved for a real change; if you lock the vault before that happens, they are simply not recorded.

## Editing an Entry

1. Open the entry detail view
2. Tap **Edit** in the toolbar
3. Make your changes
4. Tap **Save**

When you save a change to an entry, PanicVault automatically keeps the previous version in the entry's history, so you can always look back at what the entry looked like before — not just its old passwords.

## Duplicating an Entry

When several accounts share most of their details — the same webmail URL, the same custom fields, the same tags — duplicate an existing entry instead of typing everything again:

- **iOS**: Touch and hold the entry in the list and tap **Duplicate**, or open the entry and choose **Duplicate** from the overflow menu (three dots)
- **Mac**: Right-click the entry and choose **Duplicate**, choose **Vault > Duplicate Entry**, or press **Cmd+D**. You can also choose **Duplicate** from the overflow menu of the selected entry.

The entry editor opens on the copy, titled "*original title* - Copy". Change what differs — usually the title, username and password — and tap **Save**. Tap **Cancel** to add nothing.

The copy gets the original's username, password, URL, override URL, notes, custom fields (protected ones stay protected), tags, icon, colors, expiry date and auto-type settings. It is saved in the same group as the original unless you pick another one, and it syncs like any new entry.

A few things are not copied, because they belong to the original alone:

- **History** — the copy starts with an empty history
- **Dates and usage** — the copy's created and modified dates are the moment you save it, and its usage count starts at zero
- **Passkey** — a passkey is registered by a website for one account, so it stays with the original entry
- **One-time password (TOTP)** — a one-time password is set up by a website for one account, so it stays with the original entry. If the new account has one, set it up in the copy (see [Setting Up TOTP for an Entry](/help/two-factor-authentication/#setting-up-totp-for-an-entry))
- **Attachments** — files attached to an entry belong to its account, so they stay with the original entry

{{< callout type="note" >}}
Entries in the Recycle Bin cannot be duplicated. Move the entry out of the Recycle Bin first, then duplicate it.
{{< /callout >}}

## Deleting Entries

Deleted entries are moved to the Recycle Bin, not permanently erased. To delete an entry:

- **iOS**: Swipe left on the entry in the list and tap Delete (or touch and hold it and tap Delete), or open the entry and choose Delete from the overflow menu
- **Mac**: Right-click the entry and choose Delete, or select it and choose **Vault > Delete Entry** (**Cmd+Delete**). Either way PanicVault asks before moving the entry — or all the selected entries — to the Recycle Bin: click **Move to Recycle Bin** to go ahead, or **Cancel** to keep them

Deleting an entry that is already in the Recycle Bin — or in a group inside it — deletes it permanently. You delete it the same ways (in the Recycle Bin, right-click, touch and hold, and the entry's overflow menu say **Delete Permanently**), and PanicVault asks first: **Delete Permanently** erases the entry, with its history and any attachment no other entry uses, and cannot be undone; **Cancel** keeps it. If your selection holds entries both inside and outside the Recycle Bin, one confirmation says what happens to each: **Delete** moves the ones outside it to the Recycle Bin and permanently deletes the ones already there.

To permanently delete everything at once, go to the Recycle Bin group and choose **Empty Recycle Bin**. This erases everything the Recycle Bin holds — including any groups another KeePass app moved there, and everything inside them — and cannot be undone.

Either way, a permanent delete reaches your other devices and other KeePass apps: when a copy of the vault that still has the entry syncs, the entry is deleted there too instead of coming back — unless it was changed in that copy after you deleted it.

{{< callout type="tip" >}}
You can find the Recycle Bin in the group filter chips (iOS) or in the sidebar (Mac). It shows as "Trash" on iOS.
{{< /callout >}}

## Entry Fields

Every entry supports these standard fields:

- **Title** — the display name for the entry
- **Username** — your login name, email, or account identifier
- **Password** — your secret password (always stored encrypted)
- **URL** — the website address for this account
- **Override URL** — an alternate URL used for [AutoFill](/help/autofill/) credential matching in addition to the primary URL. This is useful for sites that have a different login URL than their main domain (for example, a site where you log in at accounts.example.com but the main site is example.com). The Override URL is also used for AutoType in other KeePass applications.
- **Notes** — free-form text for any additional information

## Custom Fields

You can add custom fields to any entry for storing extra pieces of information:

1. Edit the entry
2. Scroll to the Custom Fields section
3. Tap **Add Field**
4. Type the field's name where it says **Field name**, and its content where it says **Value** — tap anywhere on either line to start typing
5. Toggle the lock icon to mark a field as **protected** (the value is hidden by default and stored with encryption, just like passwords)

Protected custom fields appear with bullet characters in the detail view. Tap the eye icon to reveal them.

## Tags

Tags help you categorize entries across groups. To add tags:

1. Edit the entry
2. Find the Tags field
3. Enter your tags separated by semicolons (for example: "work; finance; important")

Tags appear as colored badges on the entry detail view. Upper and lower case don't make a different tag: "Work" and "work" are the same tag, and a tag entered twice on one entry is shown once.

### Reusing a tag

To reuse a tag you already have, pick it instead of typing it again. Under the Tags field, PanicVault suggests the tags your other entries carry, the most used first:

- Tap or click a suggestion to add it. PanicVault adds the semicolon for you, so you can pick another one or type the next tag straight away.
- As you type, the suggestions narrow to the tags that contain what you've typed after the last semicolon, and picking one completes it with the tag's existing spelling.
- Tags already on the entry aren't suggested.
- When there are more tags than fit, "+N more" ends the list — type a few letters to find the one you want.

A tag that doesn't exist yet is simply typed: it's created when you save the entry.

### Browsing entries by tag

To see every entry with a tag, pick the tag:

- **Mac**: Your vault's tags are listed in the **TAGS** section at the bottom of the sidebar, each with the number of entries that have it. Click a tag to list those entries. A bar above the list shows the selected tag: click the **x** at its end, or click **All Items**, to see every entry again.
- **iOS**: Your tags appear as a row of chips under the group chips, each with its number of entries. Tap a tag to list those entries: its chip is highlighted with an **x**, and the list's heading shows **TAG:** and the tag's name. Tap the tag again, or tap **All** or a group, to see every entry again.
- **From an entry**: Tap or click a tag badge on the entry detail view to list every entry with that tag. On iPhone and iPad you go back to the entry list, showing that tag's entries; on Mac the entry stays selected.

A tag lists its entries from every group and subgroup, sorted by title like the rest of the list. Entries in the Recycle Bin are left out, and the tags of an entry in the Recycle Bin can't be tapped. The Tags section and the tag chips appear only once at least one entry outside the Recycle Bin has a tag.

While a tag is selected, the search bar looks only through that tag's entries, so you can type to narrow them down. Tapping or clicking a tag on an entry clears the search, so you see all of the tag's entries.

If you create an entry while a tag is selected, the new entry starts with that tag, so it shows up in the list you are looking at — remove the tag from the Tags field if you don't want it. The entry goes to the same group as it would with **All** (or **All Items**) selected, unless you choose another one.

When no entry has the selected tag any more — you removed the tag from its last entry, deleted that entry, or a sync from another device changed it — the tag leaves the list of tags, and PanicVault shows all your entries again. Locking the vault clears the selected tag too.

You can also type a tag in the search bar: search matches tags as well as titles, usernames, URLs, and notes, and part of a tag is enough (see [Searching for Entries](/help/managing-your-vault/#searching-for-entries)).

## Entry Expiration

You can set an expiry date on entries to remind yourself to update passwords:

1. Edit the entry
2. Toggle **Entry expires** on
3. Choose an expiry date

Expired entries show a red "EXPIRED" badge in the detail view, and in the entry list their title is greyed out and struck through. Groups can expire too — see [Group Expiration](/help/groups/#group-expiration).

## Entry History

PanicVault keeps a history of changes to each entry. Every time you save an entry with any field changed — password, username, title, URL, notes, custom fields, one-time password, attachments, icon, tags, colors, override URL, auto-type or expiry — the previous version is saved automatically, the same rule KeePassXC follows. Saving an entry you did not actually change adds nothing to its history.

To view history:

1. Open the entry detail view
2. Tap the overflow menu (three dots)
3. Choose **Entry History**

### What the history view shows

The list opens with a **Current** row — the version in the vault right now — followed by every kept version, newest first. Each version shows:

- The date and time it was recorded
- Chips naming what is different between that version and the one above it in the list ("Differs from the version above", or "Differs from the current version" for the newest one) — for example Password, Icon or Attachments
- The values themselves: only the fields that changed by default, with **Show all fields** expanding the row to everything that version held — title, username, password, URL, notes, custom fields, whether a one-time password was configured, attachments with their file sizes, the icon drawn as it was (built-in or custom), tags, colors, override URL, auto-type and expiry

Every kind of change the chips can name has a matching row in the details, so a chip never points at something you cannot then look at.

Passwords in history are masked. Tap **Reveal** to read one, or **Copy** to put it on the clipboard — this is how you get back a password you changed and then needed again. The mask is a fixed row of dots and does not indicate the password's length. Custom fields marked as protected stay masked too, and a one-time password's secret is never shown — history only records whether one was configured.

### Restoring a version

Tap **Restore** on any version to put the entry back to exactly what it held then: password, custom fields, attachments, custom icon, colors, expiry, everything. A confirmation names the version's date and lists what will change before anything is written.

A restore is an ordinary edit, so the version you were on is itself kept in the entry's history — restore the wrong one and you can simply restore back. The entry keeps its identity, stays in its group, keeps the rest of its history, and is saved and synced like any other edit.

Two limits are worth knowing:

- **History does not reach back forever.** The bottom of the history view spells out the window — for example "Keeps up to 10 versions or 6 MB of history" — which you set in [History Settings](/help/vault-settings/#history-settings). Anything older was dropped when those limits were applied, permanently, and cannot be restored. When an entry's history is already full, the version a restore pushes in displaces the oldest one for good; the confirmation says so in as many words and names the version you are about to lose.
- **An entry in the Recycle Bin cannot have a version restored.** Move the entry out of the Recycle Bin first, then restore.

## Attachments

You can attach files to any entry (for example, recovery codes, certificates, or documents).

### Adding attachments

1. Edit the entry
2. Scroll to the Attachments section
3. Tap **Add Attachment**
4. Select one or more files

### Viewing and exporting attachments

1. Open the entry detail view
2. Scroll to the Attachments section
3. Each attachment shows its name and file size
4. Tap the share/export button to save the attachment to your device

## Custom Colors and Icons

You can personalize entries with custom colors and icons.

### Colors

1. Edit the entry
2. Scroll to the Colors section
3. Set a text color and/or background color using the color pickers

### Icons

1. Edit the entry
2. Scroll to the Icon section
3. Choose from the 69 built-in KeePass icons, or
4. Select a custom icon that was previously uploaded to the vault
5. Tap **Upload Custom Icon** to add a new icon from a PNG or JPEG image (automatically resized to 128x128)
6. If the entry has a URL, tap the **globe icon** to automatically fetch the website's favicon and set it as the entry's custom icon — this is the quickest way to give an entry a recognizable icon

Changing an entry's colors or icon is a change like any other, so the previous ones are kept in the entry's [history](#entry-history) — the history view draws each version's icon as it was, and restoring that version brings the icon back.

{{< callout type="tip" >}}
Favicon auto-fetch downloads the site's icon, resizes it, and saves it as a custom icon in your vault. It works best when the URL field contains a valid website address.
{{< /callout >}}

## Moving Entries Between Groups

You can move an entry to a different group:

1. Open the entry detail view
2. Tap the overflow menu (three dots)
3. Choose **Move to Group...**
4. Select the target group

On Mac, you can also drag and drop entries from the entry list onto a group in the sidebar. To move multiple entries at once, see [Bulk Operations](/help/bulk-operations/) and [Drag and Drop on Mac](/help/drag-and-drop/).
