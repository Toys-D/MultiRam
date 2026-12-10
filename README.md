# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#supported-languages)

**English** · [Русский](README.ru.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

A clipboard history manager for macOS. MultiRam keeps the texts, images and files you copy, finds any of them in a second and pastes it back where you are working.

**[Download MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 or later · Intel and Apple Silicon · 9 languages · free · **[User guide](docs/en/HELP.md)**

<img src="images/en/banner.jpg" alt="MultiRam History: your clipboard history, always at hand">

<img src="images/en/popup.jpg" alt="The history window: pinned items on top, then text, links, files and images">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="The Images filter shows only pictures"> | <img src="images/en/preview.jpg" alt="The side panel shows a picture in full, with buttons to open it in other apps"> |
| **Filters:** only text, only images or only files | **Preview:** Space or ⌘Y shows the whole item |
| <img src="images/en/note.jpg" alt="A note typed under a checklist in the side panel"> | <img src="images/en/note-popover.jpg" alt="The ⓘ in a row shows the note in a small popover"> |
| **Notes:** write a few words about any item | **ⓘ** shows the note without opening the panel |
| <img src="images/en/ocr.jpg" alt="Text recognized in a picture is copied and appears as a new item"> | <img src="images/en/merge.jpg" alt="Three items selected, numbered in the order they will be pasted"> |
| **Text from an image:** one click, no internet | **Paste several as one:** Shift-click, ⌘-click or Shift+↑/↓ |

## Always at hand

Press **Option + V** and the history opens right at the cursor. Type to search, press **Return** to paste the item into the app you were working in, press **Space** to see it in full. In a password field, where macOS blocks Option-only shortcuts, **Control + Option + V** opens it all the same.

New here? The **[user guide](docs/en/HELP.md)** walks through everything step by step, with pictures.

## New in 1.9.6

- **The arrow ▸ on every row.** Every item in the history now has the arrow that opens the side panel, so even a short one-line item can get a note in one click.

Version 1.9.5 brought notes:

- **Notes on items.** At the bottom of the side panel every item has a **Note…** field. Write why you kept it, where it came from or what to do with it. The note saves itself; **Return** or **Esc** finishes it, **⇧Return** starts a new line.
- **ⓘ in the row.** An item with a note shows **ⓘ** next to the pin. Click it or rest the pointer on it, and the note appears in a small popover; the side panel stays closed.
- **Search finds notes too** (in every mode except fuzzy). A note is never pasted with the item, stays when you copy the same text again and goes away with the item.
- **A steadier preview.** When the side panel follows the arrow keys, the window keeps its width, so the header and the filters stay in place.

Earlier in 1.9.x:

- **The preview follows the selection.** With the side panel open, ↑/↓, Home/End and Shift+arrows show each item as you reach it; a search moves it to the first match. Moving the mouse over other rows does not switch it, so you can reach the panel freely.
- **No more jumping window.** A filter no longer shrinks or stretches the window while it is open. A filter with nothing in it says so: *No files in the history yet* (and the same for text and images).
- **An hourglass the first time.** For up to a minute after launch macOS is still loading the text recognition models. The text button then shows an hourglass with a hint, and goes on to recognition by itself when the models are ready.
- **Text from narrow pictures.** A single line copied as a picture (from a terminal, say, 1200 × 62 pixels) is enlarged before recognition, so small letters, Cyrillic included, come out right.
- **Help inside the app:** Settings ▸ Help, or the menu bar icon ▸ Help (⌘?).

All versions and changes: [Releases](https://github.com/Toys-D/MultiRam/releases).

## What it does

- **Remembers everything you copy:** text, code, links, images and files, up to the number of items you choose. In Settings ▸ Storage you choose which of these to keep and how long.
- **Pastes for you.** Pick an item and it lands in the app you were working in; formatting can be stripped on the way.
- **Search** through the whole text of every item and its note, ignoring letter case; «ё» and «е» count as one letter. Four search modes: exact, fuzzy, regular expressions and mixed; matches are highlighted.
- **Filters** above the list: All, Text, Images, Files. They apply to pinned items too and go back to All when the window closes.
- **Preview.** Space or ⌘Y opens the item in a side panel: the full text, or the image at its natural size. The panel follows the arrow keys.
- **Notes.** A field under the preview holds your note for the item; **ⓘ** in the row shows it in a popover.
- **Open images in other apps.** Under a picture in the side panel are buttons for the editors found on your Mac: Preview, Photoshop, Illustrator and others, plus **More** with every suitable app and Show in Finder.
- **Copy text from images.** The text button next to the pin in a picture's row recognizes the text in it and copies it. Recognition runs on your Mac, without the internet, and finds the language by itself.
- **Pins.** Pin what you paste often; pinned rows stay on top with a light tint in a color of your choice. Each pin gets a letter: ⌘ + that letter in the history window pastes it. The letter, title and text of a pin can be changed in Settings ▸ Pins.
- **Paste several items as one.** Select them with Shift-click, ⌘-click or Shift+↑/↓ (numbers show the order) and press Return: their text is pasted as one block, one item per line.
- **Tidies itself up.** Items older than a day, a week, a month, three months or a year can be removed automatically; pinned ones stay. History can also be cleared when you quit MultiRam.
- **Exclusions.** Ignore chosen apps, data types or text that matches a pattern. ⌥-click the menu bar icon to pause recording; ⌥⇧-click skips only the next copy.
- **Works in password fields.** There macOS blocks shortcuts with only Option, so Control + Option + V opens the history instead. A hint under the menu bar icon names the app that turned on secure input.
- **Opens where you want:** at the cursor, at the menu bar icon, in the center of the window or the screen, or where you left it. The window always stays on the screen.
- **Set it up your way.** Sort by last copy, first copy or number of copies; pinned items on top or at the bottom; the latest copy next to the menu bar icon; app icons; tabs, line breaks and spaces shown as symbols; launch at login.
- **Updates.** Once a day MultiRam asks GitHub for the latest release and offers its download page. Your history never leaves your Mac.
- **Help inside the app.** Settings ▸ Help explains, in eight short topics, how to open the history, paste, find and look at items, take text from an image, use pins, paste several items at once and pause recording.
- **In your language:** English, Spanish, French, German, Portuguese, Chinese (Simplified and Traditional), Russian and Ukrainian.

## Supported languages

MultiRam and this page are fully translated into nine languages:

| Language | In English | User guide |
|---|---|---|
| English | English | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | Spanish | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | French | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | German | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | Portuguese (Brazil) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | Chinese (Simplified) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | Chinese (Traditional) | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.ru.md) | Russian | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | Ukrainian | [Довідка](docs/uk/HELP.md) |

It follows the language of macOS, or the one you pick in **Settings ▸ General ▸ Language**. If your Mac uses a language that is not listed here, MultiRam is in English.

## Install

1. Download [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg), open it and drag **MultiRam** into Applications.
2. Open MultiRam. The first time, macOS asks for your permission; see below. The icon appears in the menu bar.
3. To let MultiRam paste for you, turn it on in **System Settings ▸ Privacy & Security ▸ Device Control and Data Access** (on macOS 14–26: **Accessibility**). MultiRam restarts by itself as soon as access is on.

### Why macOS asks for permission on the first launch

My apps are not in the Mac App Store, and I don't pay Apple's yearly developer fee ($99), so Apple does not notarize them. macOS blocks every such app the first time it is opened; this says nothing bad about the app itself. Allow it once, and from then on it opens like any other app.

**macOS 15 and later:**

1. Double-click **MultiRam** in Applications. macOS says it cannot verify the app: press **Done**, not "Move to Trash".
2. Open **System Settings ▸ Privacy & Security**.
3. Scroll down to **Security**. Next to the message that MultiRam was blocked, press **Open Anyway** (the button stays there for about an hour after the attempt).
4. Confirm with your password or Touch ID and press **Open Anyway** once more.

macOS remembers the choice. Updates are signed the same way, so they keep both this choice and the paste permission.

**Or in Terminal**, on any version: `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` removes the "downloaded from the internet" mark, and MultiRam opens without the warning.

## How to use

The short version is below; the **[user guide](docs/en/HELP.md)** has every step with pictures, all the settings and answers to common questions.

- **Open:** Option + V, or Control + Option + V in password fields, or the MultiRam icon in the menu bar ▸ Show History. Hold Option and press V again to move down the list; release Option to paste the item.
- **Paste:** click an item or press Return. ⌥ copies without pasting, ⇧⌘ pastes without formatting.
- **Find:** just type. The filters above the list narrow it to text, images or files.
- **Look:** Space (with an empty search) or ⌘Y, or the arrow at the right edge of a row. ↑/↓ move the preview along the list.
- **Note:** open the preview and type in the **Note…** field at the bottom. Return or Esc finishes it.
- **Pin:** the pin button in a row or ⌥P. Delete an item with ⌥⌫. ⌘ + a pin's letter pastes it.
- **Several at once:** Shift-click one item, then Shift-click another to select everything between them; or ⌘-click, or Shift+↑/↓. Then press Return.
- **Text from an image:** the text button next to the pin in a picture's row. A checkmark means the text is on the clipboard; an hourglass means the recognition models are still loading.
- **Pause recording:** ⌥-click the menu bar icon; ⌥⇧-click skips only the next copy.
- **Help:** the menu bar icon ▸ Help (⌘?), or Settings ▸ Help.
- **Settings:** ⌘, in the history window or the menu bar icon ▸ Settings. Sections on the left: General, Shortcuts, History Window, Menu Bar, Storage, Pins, Ignore, Privacy, Help and About.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Settings with a sidebar and search: the History Window section"> | <img src="images/en/help.jpg" alt="The Help section in Settings: short topics on how to use MultiRam"> |
| **Settings:** a sidebar with search, changes apply at once | **Help** inside the app, in eight topics |

<img src="images/en/about.jpg" alt="The About section in Settings: developer, contacts and support">

## Support the project

MultiRam History is free. I build it alone, in my spare time, because copying and pasting on a Mac deserves a proper history. If it is useful to you and you can, support it with any amount: that is what lets me spend more of my time on it. I will be very grateful.

[![Support via PayPal](https://img.shields.io/badge/Support-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Support via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · Support is voluntary; nothing in the app depends on it.

## Get in touch

Bugs, questions, ideas: **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**, or open an [issue](https://github.com/Toys-D/MultiRam/issues). I'm open to talk and always glad to hear how to make the app better.

## License

MultiRam History is free: use it at home and at work and share the original DMG. Modifying, reverse engineering and selling it are not allowed. Parts of it are based on [Maccy](https://github.com/p0deje/Maccy) by Alex Rodionov, used under the MIT License. See [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
