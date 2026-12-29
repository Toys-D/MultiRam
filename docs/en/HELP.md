# MultiRam History: user guide

**English** · [Русский](../ru/HELP.md) · [Español](../es/HELP.md) · [Français](../fr/HELP.md) · [Deutsch](../de/HELP.md) · [Português](../pt-BR/HELP.md) · [简体中文](../zh-Hans/HELP.md) · [繁體中文](../zh-Hant/HELP.md) · [Українська](../uk/HELP.md)

MultiRam History remembers what you copy on your Mac: text, links, code, pictures and files. Later you open the history with one shortcut, find what you need and paste it where you are working. This guide covers version 1.9.12. ← [Back to the main page](../../README.md)

## Contents

1. [Install and first launch](#1-install-and-first-launch)
2. [Allow MultiRam to paste](#2-allow-multiram-to-paste)
3. [Open the history](#3-open-the-history)
4. [Paste an item](#4-paste-an-item)
5. [Search](#5-search)
6. [Filters](#6-filters)
7. [Look at an item in the side panel](#7-look-at-an-item-in-the-side-panel)
8. [Notes](#8-notes)
9. [Text from an image](#9-text-from-an-image)
10. [Pins](#10-pins)
11. [Several items at once](#11-several-items-at-once)
12. [Delete items and clear the history](#12-delete-items-and-clear-the-history)
13. [Pause recording and keep things out of the history](#13-pause-recording-and-keep-things-out-of-the-history)
14. [The menu bar icon](#14-the-menu-bar-icon)
15. [Settings, section by section](#15-settings-section-by-section)
16. [Updates](#16-updates)
17. [Keyboard shortcuts](#17-keyboard-shortcuts)
18. [Questions and answers](#18-questions-and-answers)

## 1. Install and first launch

1. Download [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg).
2. Open it and drag **MultiRam** into the **Applications** folder.
3. Open MultiRam from Applications. The MultiRam icon appears in the menu bar at the top of the screen; there is no Dock icon and no main window.

**If macOS says it cannot verify the app.** MultiRam is not in the Mac App Store, so Apple has not notarized it, and macOS stops it on the first launch. This says nothing bad about the app. Allow it once:

1. In the warning, press **Done** (not "Move to Trash").
2. Open **System Settings ▸ Privacy & Security** and scroll down to **Security**.
3. Next to the message about MultiRam, press **Open Anyway**. The button is there for about an hour after the attempt.
4. Confirm with your password or Touch ID and press **Open Anyway** once more.

Or, in Terminal, run `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"`. macOS remembers the choice, and updates keep it.

**To start MultiRam with your Mac**, turn on **Launch at login** in Settings ▸ General.

## 2. Allow MultiRam to paste

MultiRam pastes by pressing ⌘V for you in the app you were working in. macOS allows that only to apps you have listed in a special privacy section. Without the permission MultiRam still copies the item, and you paste it yourself with ⌘V.

1. Open MultiRam's **Settings ▸ General**. The first card, **Paste into apps**, says **Allowed** or **Not allowed**.
2. Press **Allow…**. MultiRam opens the right place in System Settings:
   - macOS 27: **System Settings ▸ Privacy & Security ▸ Device Control and Data Access**;
   - macOS 14–26: **System Settings ▸ Privacy & Security ▸ Accessibility**.
3. Turn on the switch next to **MultiRam**. If it is not in the list, press **+**, choose **MultiRam** in Applications and turn it on.
4. MultiRam restarts by itself and starts pasting. If the card says **Restart needed**, press **Restart**.

<img src="../../images/en/settings-general.jpg" alt="Settings ▸ General: Paste into apps, Launch at login, Language, behavior and search mode" width="800">

**After an update the switch is on, but pasting still doesn't work?** Select MultiRam in the list, remove it with **−**, add it again with **+** and turn it on. This is rarely needed: updates are signed the same way and keep the permission.

## 3. Open the history

- Press **Option + V** (⌥V). The history window opens at the cursor.
- In a **password field** macOS blocks shortcuts that use only Option. There, press **Control + Option + V** (⌃⌥V). While ⌥V is blocked, a small lock appears on the menu bar icon, and for a few seconds a hint under it names the app that turned on secure input.
- Or click the **MultiRam icon** in the menu bar and choose **Show History**.
- **Quick pick:** hold Option and press V again and again to move down the list; release Option to paste the selected item.

Both shortcuts can be changed in Settings ▸ Shortcuts. Where the window opens (at the cursor, at the menu bar icon, in the center of the window or the screen, or where you left it) is chosen in Settings ▸ History Window. The window always stays on the screen.

<img src="../../images/en/popup.jpg" alt="The history window: search field and filters on top, pinned items, then the newest copies" width="700">

What you see, from top to bottom:

- the **search field** and the **trash** button, which clears the history;
- the **filters**: All, Text, Images, Files;
- **pinned** items, lightly tinted;
- everything else, the newest copy on top. Text shows up to four lines; pictures show a thumbnail; files show their path.

At the right of each row are its buttons: **text from image** (pictures only), the **pin**, and the **arrow ▸** that opens the side panel. An item with a note also has **ⓘ**.

To close the window, press **Esc** or click anywhere outside it.

## 4. Paste an item

1. Open the history.
2. Click the item, or select it with ↑/↓ and press **Return**.
3. The window closes, and the item is pasted into the app you were working in.

With modifier keys:

- **⌥ + click or ⌥Return** only copies the item; paste it yourself with ⌘V.
- **⇧⌘ + click or ⇧⌘Return** pastes it **without formatting** (plain text, without fonts and colors).
- **⌘ + a pin's letter** pastes that pinned item right away (see [Pins](#10-pins)).

You can swap these roles in Settings ▸ General ▸ Behavior: turn off **Paste automatically** to make a click only copy, or turn on **Paste without formatting** to always paste plain text.

If nothing is pasted, see [Allow MultiRam to paste](#2-allow-multiram-to-paste).

## 5. Search

Just start typing as soon as the window opens: the text goes into the search field, and the list shrinks to the matching items.

<img src="../../images/en/search.jpg" alt="Search: the matches are highlighted in the found items" width="700">

- The search looks through the **whole text** of every item (up to 100,000 characters), not only the visible lines. If the word is further down than the row shows, the item is found without a highlight.
- It looks through **notes** too.
- Letter case doesn't matter, and in Russian «ё» and «е» count as one letter.
- Text recognized in pictures is searched as well, so a screenshot can be found by the words on it.
- To clear the search, delete its text. **Esc** closes the window.

**Search modes** (Settings ▸ General ▸ Search):

| Mode | What it finds |
|---|---|
| **Exact** | the text exactly as typed, anywhere in the item. The default. |
| **Fuzzy** | close matches, even with a typo or missing letters. Notes are not searched in this mode. |
| **Regular expressions** | a pattern, for example `^https?://` for links or `\d{4}` for four digits in a row. |
| **Mixed** | exact first, then regular expressions, then fuzzy, until something is found. |

How the matches are highlighted (bold, color, italic or underline) is chosen in Settings ▸ History Window.

## 6. Filters

The buttons above the list show only one kind of item:

- **All**: everything;
- **Text**: text, links and code;
- **Images**: pictures and screenshots;
- **Files**: files copied in Finder.

<img src="../../images/en/images.jpg" alt="The Images filter: only pictures are listed" width="700">

Filters apply to pinned items too and work together with the search. When the window closes, the filter goes back to All.

If there is nothing of that kind yet, the filter says so, for example **No files in the history yet**. The window keeps its size while you switch filters, so the header and the buttons stay under the mouse.

<img src="../../images/en/empty-filter.jpg" alt="An empty filter: No files in the history yet" width="700">

## 7. Look at an item in the side panel

Long text is cut to four lines in the list and pictures are small. To see the whole item:

- press **Space** (when the search field is empty) or **⌘Y**, or
- click the **arrow ▸** at the right edge of the row.

The side panel opens next to the list, with the whole text or the picture at its natural size. Press Space, ⌘Y or the arrow (now ◂) again to close it.

<img src="../../images/en/preview.jpg" alt="The side panel with a picture and buttons of the apps that can open it" width="900">

- **The panel follows the selection.** Move with ↑/↓, Home/End or Shift+arrows, and it shows each item you reach. When you type a search, it jumps to the first match.
- **The mouse doesn't switch it.** Moving the pointer across other rows leaves the panel as it is, so you can reach it freely.
- **The window stays steady.** The panel keeps the width it opened with; each item fits into it.

**Open a picture in another app.** Under a picture are buttons for the editors and viewers found on your Mac: your default app first, then the ones you used recently (Preview, Photoshop, Illustrator and others). The **More** menu lists the other editors, all suitable apps, **Other Application…** to choose any app, and **Show in Finder**. The app gets a read-only copy of the picture with its original bytes; the copy is deleted after a day and when the history is cleared.

## 8. Notes

A note is your own text attached to an item: why you kept it, where it came from, what to do with it. It is useful for passwords to Wi-Fi networks, commands, addresses and screenshots that are hard to tell apart later.

**Write a note**

1. Open the item in the side panel (Space, ⌘Y or the arrow ▸). Every item has the arrow, even a short one-line one.
2. Click the **Note…** field at the bottom of the panel.
3. Type. The note saves itself as you type.
4. Press **Return** or **Esc** to finish. The window stays open and nothing is pasted. For a new line in the note, press **⇧Return**.

<img src="../../images/en/note.jpg" alt="A note typed in the Note… field under a checklist" width="900">

**Read a note**

An item with a note shows **ⓘ** in its row. Click it or rest the pointer on it: the note appears in a small popover, without opening the side panel. Move the pointer away, and it hides.

<img src="../../images/en/note-popover.jpg" alt="The ⓘ in the row shows the note in a popover" width="700">

**Good to know**

- The search finds items by their notes (in every mode except fuzzy).
- A note is **not pasted** with the item: you get exactly what you copied.
- If you copy the same text again, the item keeps its note.
- To change a note, open the panel and edit it; to remove it, delete its text. When an item is deleted, its note goes with it.

## 9. Text from an image

MultiRam can read the text in a picture: a screenshot of an error, a photo of a document, a line from a terminal.

1. Find the picture in the history (the **Images** filter helps).
2. Click the **text button** to the left of the pin in its row.
3. When a **checkmark** appears, the text is on the clipboard and in the history as a new item. Paste it anywhere with ⌘V.

<img src="../../images/en/ocr.jpg" alt="The recognized text is copied and shows up as a new item at the top" width="700">

What the button shows:

| Icon | Meaning |
|---|---|
| a spinning indicator | the text is being recognized |
| a checkmark | done: the text is copied |
| a text icon with a small cross | no text found in the picture |
| an **hourglass** | macOS is still loading the recognition models: see below |

**The hourglass.** After an update of MultiRam or macOS, macOS prepares its text recognition models once; this takes up to a minute after MultiRam starts. If you press the button during that time, it shows an hourglass with the hint *Loading text recognition models…* and waits; when the models are ready, it goes on to recognize the text by itself. After that, recognition takes a fraction of a second. If macOS clears the models from its cache, MultiRam puts them back from its own copy, without a wait.

Good to know:

- Recognition runs **on your Mac**, without the internet. Nothing is sent anywhere.
- The language is found automatically: Latin, Cyrillic, Chinese and other scripts that macOS supports.
- Lines come out in reading order, and symbols such as `@`, `/` or `_` are kept as they are, so code and terminal commands stay usable.
- Small and **narrow** pictures, such as a single line copied from a terminal, are enlarged before recognition, so small letters are read more accurately.
- Meaningless letter combinations in a monospaced font can still be read with mistakes: check a password before you use it.

## 10. Pins

Pin what you paste often: an address, a signature, a template answer. Pinned items stay on top (or at the bottom, if you choose), are never deleted automatically and are lightly tinted.

- **Pin or unpin:** click the **pin** in the row, or select the item and press **⌥P**.
- **Paste a pinned item at once:** each pin gets a letter; in the history window press **⌘ + that letter**.
- **Rename it, change its letter or its text:** Settings ▸ Pins. Double-click a cell, type the new value and press Return. Only plain text can be edited; for pictures and files the content stays as it is.

<img src="../../images/en/settings-pins.jpg" alt="Settings ▸ Pins: the key, title and content of each pinned item" width="800">

Where pins are placed and their tint color are set in Settings ▸ History Window.

## 11. Several items at once

Several text items can be pasted as one block, one item per line: for example, a name, a phone number and an address copied separately.

**Select a range with Shift-click**

1. **Shift-click** the first item. Only that item is selected; it becomes the start.
2. **Shift-click** another item above or below. Everything between them is selected, numbered from top to bottom.
3. Press **Return**: their text is pasted as one block.

<img src="../../images/en/merge.jpg" alt="Three items selected with Shift-click, numbered 1, 2 and 3" width="700">

**Other ways**

- **⌘-click** adds or removes single items, in any order; the numbers show the order of pasting.
- **Shift + ↑/↓** extends the selection from the current item.
- A range started with ⌘-click or Shift+arrows can be continued with Shift-click.

Shift-click doesn't paste or close the window. Pictures and files in the selection are skipped when pasting.

## 12. Delete items and clear the history

- **Delete one item:** select it and press **⌥⌫** (Option + Delete).
- **Clear the history:** click the **trash** button next to the search field and confirm. Pinned items stay. Hold **⇧** while clicking to clear everything, pinned items included.
- **Clear automatically:** Settings ▸ Storage ▸ **Keep items**: forever, 1 day, 1 week, 1 month, 3 months or 1 year. Older unpinned items are deleted at launch, every hour and when you change this setting.
- **Clear on quit:** Settings ▸ Privacy ▸ **Clear history on quit**. **Clear the system clipboard too** also empties the current clipboard when the history is cleared.

Deleting can't be undone.

## 13. Pause recording and keep things out of the history

**Pause.** **⌥-click** (Option-click) the MultiRam icon in the menu bar: recording stops until you ⌥-click it again. **⌥⇧-click** skips only the next copy, which is handy before copying a password.

**Exclusions** (Settings ▸ Ignore), for things that should never be recorded:

- **Applications:** copies from the listed apps are ignored. Or turn on **Ignore all applications except listed**.
- **Pasteboard types:** some apps, password managers among them, mark their copies with special types. A few are listed by default; you can add your own or press **Reset**.
- **Regular expressions:** text that matches a pattern is not recorded, for example card numbers.

**Choose what to keep** in Settings ▸ Storage ▸ **Save**: Files, Images, Text.

Your history is stored only on your Mac and is never sent anywhere.

## 14. The menu bar icon

Click the MultiRam icon in the menu bar for its menu:

- **Show History**: opens the history window;
- **Settings…** (⌘,);
- **Help** (⌘?): opens Settings ▸ Help;
- **Check for Updates…**: asks GitHub for a new version. If there is one, a window offers **Update**; if not, it says that you have the latest version;
- **About**, **Quit**.

<img src="../../images/en/menu.jpg" alt="The menu of the MultiRam icon in the menu bar" width="500">

⌥-click pauses recording (see above). A small lock on the icon means that secure input is on and ⌥V is blocked; use ⌃⌥V or click the icon. The icon's look, or hiding it, is set in Settings ▸ Menu Bar.

## 15. Settings, section by section

Open Settings with **⌘,** in the history window, or the menu bar icon ▸ **Settings…**. Sections are on the left; the **search** field above them finds a section by the name of any setting in it. Changes apply at once.

### General

<img src="../../images/en/settings-general.jpg" alt="Settings ▸ General" width="800">

- **Paste into apps:** whether MultiRam may paste, with a button to allow it ([details](#2-allow-multiram-to-paste)).
- **Launch at login.**
- **Language:** Same as macOS, or one of nine languages. The new language applies after a restart; press **Restart Now**.
- **Behavior:** **Paste automatically** and **Paste without formatting**. The note below them shows which modifier key copies, pastes or pastes without formatting.
- **Search:** Exact, Fuzzy, Regular expressions or Mixed ([Search](#5-search)).
- **Notifications and sounds:** opens the macOS settings for MultiRam's notifications.

### Shortcuts

<img src="../../images/en/settings-shortcuts.jpg" alt="Settings ▸ Shortcuts" width="800">

- **Open:** opens the history; ⌥V by default.
- **Fallback:** a second shortcut that also works in password fields; ⌃⌥V by default.
- **Pin:** ⌥P. **Delete:** ⌥⌫.

Click a field and press the new combination. A shortcut with only ⌥ triggers a warning, because it won't work in password fields.

### History Window

<img src="../../images/en/settings.jpg" alt="Settings ▸ History Window" width="800">

- **Popup at:** Cursor, Menu icon, Window center, Screen center or Last position (with **Reset position**), and which screen.
- **Pin to:** Top or Bottom.
- **Image height:** the height of picture thumbnails in the list.
- **Highlight matches:** Bold, Color, Italic or Underline.
- **Show search field:** Always or only During search. **Show title before search field.**
- **Show application icons:** the icon of the app each item was copied from.
- **Show special symbols:** line breaks, tabs and spaces at the start and end are shown as ⏎, ⇥ and ·.
- **Highlight pinned items:** the tint of pinned rows; the arrow button returns the logo color.

### Menu Bar

<img src="../../images/en/settings-menu-bar.jpg" alt="Settings ▸ Menu Bar" width="800">

- **Show menu icon:** the look of the icon, or no icon at all. With the icon hidden, open the history with the shortcut and Settings with ⌘, in it.
- **Show recent copy next to menu icon.**

### Storage

<img src="../../images/en/settings-storage.jpg" alt="Settings ▸ Storage" width="800">

- **Save:** Files, Images, Text: what kinds of copies to keep.
- **Size:** how many items to keep, and how much space the history takes now.
- **Sort by:** time of last copy, time of first copy or number of copies.
- **Keep items:** forever or 1 day … 1 year; older unpinned items are deleted automatically.
- **Save memory:** pictures and texts stay on the disk and are read when needed, so MultiRam takes less memory. Most useful with a history of hundreds of items. Off by default.

### Pins

A table of pinned items: **Key** (the letter for ⌘ + letter), **Title** and **Content**. Double-click a cell to edit it ([Pins](#10-pins)).

### Ignore

<img src="../../images/en/settings-ignore.jpg" alt="Settings ▸ Ignore" width="800">

Three tabs: **Applications**, **Pasteboard types**, **Regular expressions** ([details](#13-pause-recording-and-keep-things-out-of-the-history)).

### Privacy

<img src="../../images/en/settings-privacy.jpg" alt="Settings ▸ Privacy" width="800">

- **Turn off:** pause recording. The commands below it do the same from a script: `defaults write local.multiram.MultiRam ignoreEvents true` pauses, `false` resumes; `ignoreOnlyNextEvent true` skips one copy.
- **Clear history on quit** and **Clear the system clipboard too.**

### Updates

<img src="../../images/en/settings-updates.jpg" alt="Settings ▸ Updates" width="800">

- The installed version and build, and **Last checked** with the time of the last check. **Check now** asks GitHub right away.
- When a new version is out: **MultiRam … is available**, with **What’s New** (the release page) and **Update**. While it works, the section shows **Downloading… %**, **Checking the download…** and **Installing…**; then MultiRam restarts in the new version.
- If it fails: **The update was not installed**, the reason, and **Open Release Page**. If the new version is in place but MultiRam could not restart: **Restart MultiRam**.
- **Check for updates automatically:** once a day.
- **Install updates automatically** (on by default): after the daily check MultiRam installs a new version by itself, only while the history window is closed.

More in [Updates](#16-updates).

### Help

Nine short topics on the main tasks; the menu bar icon ▸ Help (⌘?) opens this section.

<img src="../../images/en/help.jpg" alt="Settings ▸ Help" width="800">

### About

The version, the developer, the license, links to the repository and the releases, contacts and the support card.

<img src="../../images/en/about.jpg" alt="Settings ▸ About" width="800">

## 16. Updates

Once a day MultiRam asks GitHub for the number of the latest release. Only the version number is requested; your history never leaves your Mac. To check right now, click the MultiRam icon in the menu bar and choose **Check for Updates…**, or open Settings ▸ Updates and press **Check now**. To stop the daily check, turn off **Check for updates automatically**.

**Install an update.** Open Settings ▸ Updates and press **Update**. When the daily check finds a new version, a window also offers **Update**, **Later** and **Skip This Version**; **Update** opens Settings ▸ Updates, where you see the progress. MultiRam downloads the new version, checks it, puts it in place of the old one and restarts. History, notes, settings and the paste permission are kept.

**Automatically.** With **Install updates automatically** on (it is by default), MultiRam does all this by itself after the daily check. It waits until the history window is closed, so it never restarts while you are using it. A failure that would only happen again (MultiRam can't write to its folder, the new version has a different signature, the build is the same) is remembered for that version, so MultiRam doesn't download it again every day.

**How MultiRam checks an update.** It downloads `MultiRam-<version>.app.zip` and `SHA256SUMS.txt` from the GitHub release and compares the SHA-256 checksum. Then a small helper built into MultiRam, `MultiRamUpdater`, installs the new app only if it is signed with the same certificate, has the same identifier and a higher build number. It replaces only the MultiRam.app it is part of.

**By hand.** If an update can't be installed, Settings ▸ Updates says why and offers **Open Release Page**. Download MultiRam.dmg there, open it and drag MultiRam into Applications, replacing the old one.

**From 1.9.7 or older.** These versions can't update themselves: install 1.9.8 from the DMG once. From then on, updates come from the app.

## 17. Keyboard shortcuts

**Anywhere on the Mac**

| Keys | Action |
|---|---|
| ⌥V | open the history (changeable) |
| ⌃⌥V | open the history, also in password fields (changeable) |
| ⌥V, then V again with ⌥ held | move down the list; release ⌥ to paste |

**In the history window**

| Keys | Action |
|---|---|
| typing | search |
| ↑ / ↓ | previous / next item |
| ⌘↑ / ⌘↓, Home / End | first / last item |
| Return or click | paste |
| ⌥Return or ⌥-click | copy only |
| ⇧⌘Return or ⇧⌘-click | paste without formatting |
| ⌘ + letter | paste the pinned item with that letter |
| Space (empty search) or ⌘Y | open or close the side panel |
| Shift + ↑ / ↓ | select several items |
| Shift-click, ⌘-click | select a range, add or remove one item |
| ⌥P | pin or unpin |
| ⌥⌫ | delete the item |
| ⌘, | Settings |
| Esc | close the window |

**In a note:** Return or Esc finishes it, ⇧Return starts a new line.

**The menu bar icon:** click for the menu, ⌥-click to pause or resume recording, ⌥⇧-click to skip the next copy.

## 18. Questions and answers

**Option + V doesn't open the history.**
If the cursor is in a password field, macOS blocks shortcuts with only Option: use ⌃⌥V or click the icon. Otherwise, check that another app doesn't use ⌥V, and that the shortcut in Settings ▸ Shortcuts is set.

**The item is selected, but nothing is pasted.**
MultiRam needs the paste permission ([section 2](#2-allow-multiram-to-paste)). Until then the item is copied, and ⌘V pastes it.

**Where is my history stored? Is it sent anywhere?**
Only on your Mac, inside MultiRam's own container. The only network request is the daily check of the latest version number on GitHub, and you can turn it off.

**How do I keep passwords out of the history?**
Most password managers mark their copies, and MultiRam skips them (Settings ▸ Ignore ▸ Pasteboard types). You can also add the app to Settings ▸ Ignore ▸ Applications, or ⌥⇧-click the icon before copying to skip one copy.

**The text button shows an hourglass.**
macOS is preparing the recognition models; this happens once after an update of MultiRam or macOS and takes up to a minute. Recognition continues by itself.

**Recognized text has mistakes.**
Make the picture larger or clearer if you can. Random combinations of letters (passwords, keys) in a monospaced font are the hardest; check them.

**Can a note be pasted together with the item?**
No. A note is only for you; the item is pasted exactly as it was copied.

**How do I change the language?**
Settings ▸ General ▸ Language, then **Restart Now**.

**How do I remove MultiRam?**
Quit it (menu bar icon ▸ Quit) and move MultiRam from Applications to the Trash. To remove the history as well, delete the folder `~/Library/Containers/local.multiram.MultiRam`.

**I found a bug or have an idea.**
Write to **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** or open an [issue](https://github.com/Toys-D/MultiRam/issues).

---

MultiRam History is free. If it helps you, you can [support it via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD). ← [Back to the main page](../../README.md)
