# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#supported-languages)

**English** · [Русский](#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

A clipboard history manager for macOS. MultiRam keeps the texts, images and files you copy, finds any of them in a second and pastes it back where you are working.

**[Download MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 or later · Intel and Apple Silicon · 9 languages · free · **[User guide](docs/en/HELP.md)** · *[Russian version below](#по-русски)*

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

## New in 1.9.14

- **No more memory jumps when you copy.** Each time you copied a text, opened the history or typed in the search, MultiRam took an extra 250–280 MB for a second or two. Now it takes 2–20 MB (measured on an M1 Mac with macOS 27). On macOS 26 this part works as before.
- **A repeated copy no longer stays in memory.** Before, everything you copied again or pasted from the history stayed in memory until you quit MultiRam. A picture you copy again is no longer read for text a second time; a new picture still takes about 200 MB for a moment, while MultiRam reads the text in it.

In 1.9.13:

- **The settings window is no longer cut off on the left.** In a narrow window, **Settings ▸ Ignore** in Russian pushed the list of sections out of the window. Now every section fits.

In 1.9.12:

- **MultiRam takes less memory.** With a history of 56 items: about 40 MB instead of 90 MB. Freed memory goes back to macOS, the text recognition models load only when you press the text button, and the closed settings window is unloaded.
- **Save memory.** A new switch in **Settings ▸ Storage** keeps pictures and texts only on the disk and reads them when needed. It helps most with a history of hundreds of items. Off by default.

In 1.9.11:

- **Update from the menu bar.** Click the MultiRam icon in the menu bar and choose **Check for Updates…**. If a new version is out, a window offers **Update**; if not, it says that you have the latest version.
- **No more long wait in text recognition.** macOS sometimes deletes the prepared text recognition model. MultiRam now keeps a spare copy (about 200 KB) and puts it back at once, instead of showing an hourglass for half a minute.

In 1.9.10:

- **The text button recovers by itself.** While MultiRam runs, macOS sometimes deletes the prepared text recognition model from its cache. The button then answered “no text found” for every picture until MultiRam was restarted. Now MultiRam loads the model again and reads the text: the button shows an hourglass for up to a minute, and after that recognition is instant again.

In 1.9.8 and 1.9.9:

1.9.9 changes nothing you can see: it is the first version that 1.9.8 installs from the app.

- **Updates install from the app.** The new **Updates** section in Settings shows the installed version and when MultiRam last checked for a new one. When a new version is out, **Update** downloads it, checks it and puts it in place, and MultiRam restarts in the new version. History, notes, settings and the paste permission stay.
- **Automatic installation.** With **Install updates automatically** on (it is by default), MultiRam installs a new version by itself after the daily check, but only while the history window is closed, so it never restarts while you are using it.
- **Checked before it is installed.** MultiRam downloads the release archive and its SHA-256 checksum from GitHub and compares them. A small built-in helper then installs the new app only if it is signed with the same certificate, has the same identifier and a higher build number, and replaces only the MultiRam.app it belongs to.
- **1.9.8 is the last version to install by hand.** Versions 1.9.7 and older can't update themselves, so download [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) once more. From 1.9.8 on, new versions come from the app.

In 1.9.7:

- **Proofread translations.** All eight translations were checked against the English text: typos, wrong meanings and mixed terms are fixed, and the names follow macOS in each language.

In 1.9.6:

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
- **Updates itself.** Once a day MultiRam asks GitHub for the latest release. **Update** in Settings ▸ Updates installs it and restarts MultiRam, or MultiRam does it by itself while the history window is closed. Your history never leaves your Mac.
- **Help inside the app.** Settings ▸ Help explains, in nine short topics, how to open the history, paste, find and look at items, take text from an image, use pins, paste several items at once, pause recording and update MultiRam.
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
| [Русский](#по-русски) | Russian | [Справка](docs/ru/HELP.md) |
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

### Update

Open **Settings ▸ Updates** and press **Update**, or leave **Install updates automatically** on and MultiRam updates itself while the history window is closed. If an update can't be installed, the section says why and offers **Open Release Page**: download MultiRam.dmg there and drag MultiRam into Applications, replacing the old one.

Versions 1.9.7 and older can't update themselves: install 1.9.8 from the DMG once, and from then on updates come from the app.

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
- **Settings:** ⌘, in the history window or the menu bar icon ▸ Settings. Sections on the left: General, Shortcuts, History Window, Menu Bar, Storage, Pins, Ignore, Privacy, Updates, Help and About.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Settings with a sidebar and search: the History Window section"> | <img src="images/en/help.jpg" alt="The Help section in Settings: short topics on how to use MultiRam"> |
| **Settings:** a sidebar with search, changes apply at once | **Help** inside the app, in nine topics |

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

---

## По-русски

[English](#multiram-history) · **Русский** · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

Менеджер истории буфера обмена для macOS. MultiRam хранит скопированные тексты, картинки и файлы, находит любую запись за секунду и вставляет её туда, где вы работаете.

**[Скачать MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 и новее · Intel и Apple Silicon · 9 языков · бесплатно · **[Подробная справка](docs/ru/HELP.md)**

<img src="images/ru/banner.jpg" alt="MultiRam History — история буфера обмена всегда под рукой">

<img src="images/ru/popup.jpg" alt="Окно истории: закреплённые записи сверху, ниже текст, ссылки, файлы и картинки">

| | |
|:---:|:---:|
| <img src="images/ru/images.jpg" alt="Фильтр «Картинки» показывает только изображения"> | <img src="images/ru/preview.jpg" alt="Боковая панель показывает картинку целиком и кнопки программ, которые её откроют"> |
| **Фильтры:** только текст, только картинки или только файлы | **Просмотр:** пробел или ⌘Y показывает запись целиком |
| <img src="images/ru/note.jpg" alt="Заметка к списку дел, написанная внизу боковой панели"> | <img src="images/ru/note-popover.jpg" alt="Значок ⓘ в строке показывает заметку во всплывающем окошке"> |
| **Заметки:** пара слов о любой записи | **ⓘ** показывает заметку, не открывая панель |
| <img src="images/ru/ocr.jpg" alt="Текст с картинки скопирован и появился новой записью"> | <img src="images/ru/merge.jpg" alt="Выделены три записи, номера показывают порядок вставки"> |
| **Текст с картинки:** один щелчок, без интернета | **Несколько записей одним блоком:** Shift-щелчок, ⌘-щелчок или Shift+↑/↓ |

### Всегда под рукой

Нажмите **Option + V**, и история откроется прямо у курсора. Набирайте для поиска; **Return** вставит запись в программу, где вы работали, **пробел** покажет её целиком. В поле пароля, где macOS не пропускает сочетания только с Option, историю откроет **Control + Option + V**.

Впервые с MultiRam? В **[подробной справке](docs/ru/HELP.md)** всё описано по шагам и с картинками.

### Новое в 1.9.14

- **Больше нет скачков памяти при копировании.** Раньше каждый раз, когда вы копировали текст, открывали историю или набирали в поиске, MultiRam на секунду-две занимал лишние 250–280 МБ. Теперь — 2–20 МБ (замер на Mac с M1, macOS 27). На macOS 26 эта часть работает по-прежнему.
- **Повторная копия больше не остаётся в памяти.** Раньше всё, что вы копировали повторно или вставляли из истории, оставалось в памяти до выхода из MultiRam. Картинка, скопированная повторно, больше не читается заново; новая картинка по-прежнему на мгновение занимает около 200 МБ, пока MultiRam читает с неё текст.

В версии 1.9.13:

- **Окно настроек больше не обрезается слева.** В узком окне раздел **«Настройки ▸ Исключения»** на русском выталкивал список разделов за край. Теперь помещаются все разделы.

В версии 1.9.12:

- **MultiRam занимает меньше памяти.** На истории из 56 записей — около 40 МБ вместо 90 МБ. Освобождённая память возвращается macOS, модели распознавания загружаются, только когда вы нажимаете кнопку текста, а закрытое окно настроек выгружается.
- **«Экономить оперативную память».** Новый переключатель в **«Настройки ▸ Хранение»**: картинки и тексты хранятся только на диске и читаются, когда нужны. Заметнее всего помогает, если в истории сотни записей. По умолчанию выключен.

В версии 1.9.11:

- **Обновление из строки меню.** Щёлкните значок MultiRam в строке меню и выберите **«Обновить…»**. Если есть новая версия, появится окно с кнопкой **«Обновить»**; если нет — сообщение, что у вас последняя версия.
- **Распознавание текста больше не заставляет долго ждать.** macOS иногда удаляет подготовленную модель распознавания. Теперь MultiRam хранит запасную копию (около 200 КБ) и сразу возвращает её, а не показывает полминуты песочные часы.

В версии 1.9.10:

- **Кнопка текста чинится сама.** Пока MultiRam работает, macOS иногда удаляет из кэша подготовленную модель распознавания. Раньше после этого кнопка на любой картинке отвечала «текст не найден», пока не перезапустишь MultiRam. Теперь MultiRam сам загружает модель заново и читает текст: до минуты на кнопке видны песочные часы, а дальше распознавание снова мгновенное.

В версиях 1.9.8 и 1.9.9:

В 1.9.9 видимых изменений нет: это первая версия, которую 1.9.8 ставит сама, из программы.

- **Обновления ставятся из программы.** В настройках появился раздел **«Обновления»**: в нём видна установленная версия и когда MultiRam последний раз проверял, нет ли новой. Когда выходит новая версия, **«Обновить»** скачивает её, проверяет и ставит на место старой, и MultiRam перезапускается уже новой версией. История, заметки, настройки и разрешение на вставку сохраняются.
- **Автоматическая установка.** Если включено **«Устанавливать обновления автоматически»** (так по умолчанию), MultiRam сам ставит новую версию после ежедневной проверки, но только пока окно истории закрыто, поэтому он никогда не перезапускается у вас на глазах.
- **Проверка перед установкой.** MultiRam скачивает с GitHub архив выпуска и его контрольную сумму SHA-256 и сверяет их. Затем маленький встроенный помощник ставит новую программу, только если она подписана тем же сертификатом, у неё тот же идентификатор и номер сборки больше, и заменяет только ту MultiRam.app, частью которой является.
- **1.9.8 ставится вручную в последний раз.** Версии 1.9.7 и старше сами обновляться не умеют, поэтому скачайте [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) ещё раз. Начиная с 1.9.8 новые версии ставятся из программы.

В версии 1.9.7:

- **Вычитаны переводы.** Все восемь переводов сверены с английским текстом: исправлены опечатки, неверный смысл и разнобой в терминах, названия совпадают с macOS на каждом языке.

В версии 1.9.6:

- **Стрелка ▸ у каждой строки.** Теперь стрелка, открывающая боковую панель, есть у каждой записи истории, поэтому заметку можно одним щелчком написать и к короткой однострочной записи.

В версии 1.9.5 появились заметки:

- **Заметки к записям.** Внизу боковой панели у каждой записи есть поле **«Заметка…»**. Напишите, зачем вы её сохранили, откуда она или что с ней сделать. Заметка сохраняется сама; **Return** или **Esc** заканчивают ввод, **⇧Return** начинает новую строку.
- **ⓘ в строке.** У записи с заметкой рядом с булавкой появляется **ⓘ**. Щёлкните по ней или задержите на ней указатель, и заметка покажется во всплывающем окошке; боковая панель при этом не открывается.
- **Поиск находит и заметки** (во всех режимах, кроме нечёткого). Заметка никогда не вставляется вместе с записью, остаётся, если тот же текст скопировать снова, и исчезает вместе с записью.
- **Спокойный просмотр.** Когда боковая панель следует за стрелками, окно больше не меняет ширину, и шапка с фильтрами стоят на месте.

Раньше в 1.9.x:

- **Просмотр следует за выделением.** Пока боковая панель открыта, ↑/↓, Home/End и Shift + стрелки сразу показывают запись, до которой вы дошли; при поиске панель переходит на первую найденную запись. Движение мыши по другим строкам панель не переключает, так что до неё легко добраться.
- **Окно больше не прыгает.** Пока окно открыто, фильтр не сжимает и не растягивает его. Пустой фильтр так и пишет: *В истории пока нет файлов* (и так же для текста и картинок).
- **Песочные часы в первый раз.** До минуты после запуска macOS ещё загружает модели распознавания текста. В это время кнопка текста показывает песочные часы с подсказкой и сама переходит к распознаванию, как только модели готовы.
- **Текст с узких картинок.** Строка, скопированная картинкой (например, из терминала, 1200 × 62 пикселя), увеличивается перед распознаванием, поэтому мелкие буквы, в том числе кириллица, читаются верно.
- **Справка внутри программы:** «Настройки ▸ Справка» или значок в строке меню ▸ «Справка» (⌘?).

Все версии и изменения: [Выпуски](https://github.com/Toys-D/MultiRam/releases).

### Возможности

- **Запоминает всё, что вы копируете:** текст, код, ссылки, картинки и файлы — столько записей, сколько вы выберете. В «Настройки ▸ Хранение» можно выбрать, что из этого хранить и как долго.
- **Вставляет сама.** Выберите запись, и она окажется в программе, где вы работали; форматирование можно убрать по пути.
- **Поиск** по всему тексту каждой записи и по её заметке, без учёта регистра; «ё» и «е» — одна буква. Четыре режима: точный, нечёткий, регулярные выражения и смешанный; совпадения подсвечиваются.
- **Фильтры** над списком: Всё, Текст, Картинки, Файлы. Они действуют и на закреплённые записи и сбрасываются на «Всё», когда окно закрывается.
- **Просмотр.** Пробел или ⌘Y открывает запись в боковой панели: весь текст или картинку в натуральную величину. Панель следует за стрелками.
- **Заметки.** Поле под просмотром хранит вашу заметку к записи; **ⓘ** в строке показывает её во всплывающем окошке.
- **Открыть картинку в другой программе.** Под картинкой в боковой панели — кнопки редакторов, найденных на Mac: Просмотр, Photoshop, Illustrator и другие, а в меню **«Ещё»** — все подходящие программы и «Показать в Finder».
- **Текст с картинки.** Кнопка рядом с булавкой у картинки распознаёт на ней текст и копирует его. Распознавание идёт на вашем Mac, без интернета, язык определяется сам.
- **Закрепление.** Закрепите то, что вставляете часто; закреплённые строки остаются сверху и слегка подкрашены цветом на ваш выбор. У каждой закреплённой записи есть буква: ⌘ + эта буква в окне истории вставляет запись. Букву, название и текст можно изменить в «Настройки ▸ Прикреплённые».
- **Несколько записей одним блоком.** Выделите их Shift-щелчком, ⌘-щелчком или Shift+↑/↓ (номера показывают порядок) и нажмите Return: текст вставится одним блоком, каждая запись с новой строки.
- **Порядок сам собой.** Записи старше дня, недели, месяца, трёх месяцев или года могут удаляться автоматически; закреплённые остаются. Историю можно очищать и при выходе из MultiRam.
- **Исключения.** Не записывать выбранные программы, типы данных или текст по шаблону. ⌥-щелчок по значку в строке меню приостанавливает запись, ⌥⇧-щелчок пропускает только следующее копирование.
- **Работает в полях паролей.** Там macOS блокирует сочетания только с Option, поэтому историю открывает Control + Option + V. Подсказка под значком в строке меню называет программу, включившую защищённый ввод.
- **Открывается, где удобно:** у курсора, у значка в строке меню, в центре окна или экрана или там, где вы её оставили. Окно всегда остаётся в пределах экрана.
- **Настраивается под вас.** Сортировка по последнему или первому копированию или по числу копирований; закреплённые сверху или снизу; последняя запись рядом со значком в строке меню; значки программ; табуляции, переносы строк и пробелы символами; запуск при входе в систему.
- **Обновляется сам.** Раз в сутки MultiRam спрашивает у GitHub номер последнего выпуска. **«Обновить»** в «Настройки ▸ Обновления» ставит новую версию и перезапускает MultiRam, или он делает это сам, пока окно истории закрыто. История никогда не покидает Mac.
- **Справка внутри программы.** «Настройки ▸ Справка» в девяти коротких темах объясняет, как открыть историю, вставлять, искать и просматривать записи, брать текст с картинки, закреплять записи, вставлять несколько записей сразу, ставить запись на паузу и обновлять MultiRam.
- **На вашем языке:** английский, испанский, французский, немецкий, португальский, китайский (упрощённый и традиционный), русский и украинский.

### Поддерживаемые языки

MultiRam и эта страница полностью переведены на девять языков:

| Язык | По-русски | Справка |
|---|---|---|
| [English](#multiram-history) | английский | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | испанский | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | французский | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | немецкий | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | португальский (Бразилия) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | китайский (упрощённый) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | китайский (традиционный) | [使用指南](docs/zh-Hant/HELP.md) |
| Русский | русский | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | украинский | [Довідка](docs/uk/HELP.md) |

Программа выбирает язык по системе или тот, что вы укажете в **«Настройки ▸ Основные ▸ Язык»**. Если язык вашего Mac не из этого списка, MultiRam будет на английском.

### Установка

1. Скачайте [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg), откройте его и перетащите **MultiRam** в «Программы».
2. Откройте MultiRam. В первый раз macOS спросит разрешение — как его дать, написано ниже. Значок появится в строке меню.
3. Чтобы MultiRam вставлял сам, включите его в **Системные настройки ▸ Конфиденциальность и безопасность ▸ Управление устройством и доступ к данным** (в macOS 14–26 — **Универсальный доступ**). Как только доступ включится, MultiRam перезапустится сам.

#### Почему macOS спрашивает разрешение при первом запуске

Моих программ нет в Mac App Store, и я не плачу Apple ежегодный взнос разработчика ($99), поэтому Apple их не заверяет. Любую такую программу macOS при первом запуске блокирует — о самой программе это ничего плохого не говорит. Разрешите её один раз, и дальше она открывается как любая другая.

**macOS 15 и новее:**

1. Дважды щёлкните **MultiRam** в «Программах». macOS скажет, что не может проверить программу, — нажмите **«Готово»**, а не «Переместить в Корзину».
2. Откройте **Системные настройки ▸ Конфиденциальность и безопасность**.
3. Пролистайте вниз до раздела **«Безопасность»**. Рядом с сообщением, что программа «MultiRam» заблокирована, нажмите **«Всё равно открыть»** (кнопка держится там около часа после попытки).
4. Подтвердите паролем или Touch ID и ещё раз нажмите **«Всё равно открыть»**.

macOS запомнит выбор. Обновления подписаны так же, поэтому сохраняют и этот выбор, и разрешение на вставку.

**Или в Терминале**, на любой версии: `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` — команда убирает пометку «загружено из интернета», и MultiRam открывается без предупреждения.

#### Обновление

Откройте **«Настройки ▸ Обновления»** и нажмите **«Обновить»** — или оставьте включённым **«Устанавливать обновления автоматически»**, и MultiRam обновится сам, пока окно истории закрыто. Если обновление не удалось установить, раздел скажет почему и предложит **«Открыть страницу релиза»**: скачайте там MultiRam.dmg и перетащите MultiRam в «Программы» с заменой.

Версии 1.9.7 и старше сами обновляться не умеют: один раз поставьте 1.9.8 из DMG, а дальше обновления будут приходить из программы.

### Как пользоваться

Ниже — коротко; в **[подробной справке](docs/ru/HELP.md)** каждый шаг с картинками, все настройки и ответы на частые вопросы.

- **Открыть:** Option + V, в полях паролей — Control + Option + V, или значок MultiRam в строке меню ▸ «Показать историю». Удерживайте Option и снова нажимайте V, чтобы идти вниз по списку; отпустите Option — запись вставится.
- **Вставить:** щёлкните запись или нажмите Return. С ⌥ — только скопировать, с ⇧⌘ — вставить без форматирования.
- **Найти:** просто набирайте. Фильтры над списком оставят только текст, картинки или файлы.
- **Посмотреть:** пробел (когда поле поиска пустое) или ⌘Y, или стрелка у правого края строки. ↑/↓ ведут просмотр по списку.
- **Заметка:** откройте просмотр и пишите в поле **«Заметка…»** внизу. Return или Esc заканчивают ввод.
- **Закрепить:** кнопка-булавка в строке или ⌥P. Удалить запись — ⌥⌫. ⌘ + буква закреплённой записи вставляет её.
- **Несколько сразу:** Shift-щелчок по одной записи, затем Shift-щелчок по другой выделит всё между ними; или ⌘-щелчок, или Shift+↑/↓. Затем Return.
- **Текст с картинки:** кнопка рядом с булавкой у картинки. Галочка значит, что текст уже в буфере обмена; песочные часы — что модели распознавания ещё загружаются.
- **Пауза записи:** ⌥-щелчок по значку в строке меню; ⌥⇧-щелчок пропускает только следующее копирование.
- **Справка:** значок в строке меню ▸ «Справка» (⌘?) или «Настройки ▸ Справка».
- **Настройки:** ⌘, в окне истории или значок в строке меню ▸ «Настройки…». Разделы слева: «Основные», «Клавиши», «Окно истории», «Строка меню», «Хранение», «Прикреплённые», «Исключения», «Конфиденциальность», «Обновления», «Справка» и «О программе».

| | |
|:---:|:---:|
| <img src="images/ru/settings.jpg" alt="Настройки с боковой панелью и поиском: раздел «Окно истории»"> | <img src="images/ru/help.jpg" alt="Раздел «Справка» в настройках: короткие темы о том, как пользоваться MultiRam"> |
| **Настройки:** боковая панель с поиском, изменения действуют сразу | **Справка** внутри программы, девять тем |

<img src="images/ru/about.jpg" alt="Раздел «О программе» в настройках: разработчик, контакты и поддержка">

### Поддержать проект

MultiRam History — бесплатная программа. Я делаю её один, в свободное время, потому что копирование и вставка на Mac заслуживают нормальной истории. Если программа вам пригодилась и есть возможность — поддержите любой суммой: так я смогу уделять ей больше времени. Буду очень благодарен.

[![Поддержать через PayPal](https://img.shields.io/badge/%D0%9F%D0%BE%D0%B4%D0%B4%D0%B5%D1%80%D0%B6%D0%B0%D1%82%D1%8C-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Поддержать через PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · Поддержка добровольная, ничего в программе от неё не зависит.

### Связь

Ошибки, вопросы, идеи — пишите: **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** или откройте [issue на GitHub](https://github.com/Toys-D/MultiRam/issues). Открыт к общению и всегда рад подсказкам, как сделать программу лучше.

### Лицензия

MultiRam History бесплатна: ею можно пользоваться дома и на работе и передавать оригинальный DMG. Изменять, разбирать и продавать её нельзя. Часть кода основана на [Maccy](https://github.com/p0deje/Maccy) Алексея Родионова и используется по лицензии MIT. Подробно — в [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
