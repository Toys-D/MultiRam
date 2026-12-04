# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#supported-languages)

**English** · [Русский](#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

A clipboard history manager for macOS. MultiRam keeps the texts, images and files you copy, finds any of them in a second and pastes it back where you are working.

**[Download MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 or later · Intel and Apple Silicon · 9 languages · free · *[Russian version below](#по-русски)*

<img src="images/en/banner.jpg" alt="MultiRam History: your clipboard history, always at hand">

<img src="images/en/popup.jpg" alt="The history window: pinned items on top, text, code and images below">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="The Images filter shows only pictures"> | <img src="images/en/preview.jpg" alt="Space opens the whole item in the side panel"> |
| **Filters:** only text, only images or only files | **Preview:** Space or ⌘Y shows the whole item |
| <img src="images/en/merge.jpg" alt="Three items selected, numbered in the order of choice"> | <img src="images/en/settings.jpg" alt="Settings with a sidebar and search"> |
| **Paste several as one:** Shift-click or ⌘-click, then Return | **Settings:** a sidebar with search, live changes |

## Always at hand

Press **Option + V** and the history opens right at the cursor. Type to search, press **Return** to paste the item into the app you were working in, press **Space** to see it in full. In a password field, where macOS blocks Option-only shortcuts, **Control + Option + V** opens it all the same.

## What it does

- **Remembers everything you copy:** text, code, links, images and files, up to the number of items you choose. In Settings ▸ Storage you choose which of these to keep.
- **Pastes for you.** Pick an item and it lands in the app you were working in; formatting can be stripped on the way.
- **Search** through the whole text of every item, ignoring letter case; «ё» and «е» count as one letter. Four search modes: exact, fuzzy, regular expressions and mixed; matches are highlighted.
- **Filters** above the list: All, Text, Images, Files.
- **Preview.** Space or ⌘Y opens the item in a side panel: the full text, or the image at its natural size.
- **Open images in other apps.** Under a picture in the side panel are buttons for the editors found on your Mac: Preview, Photoshop, Illustrator and others.
- **Copy text from images.** The text button next to the pin in a picture's row recognizes the text in it and copies it. Recognition runs on your Mac, without the internet, and finds the language by itself.
- **Pins.** Pin what you paste often; pinned rows stay on top with a light tint in a color of your choice. Each pin gets a letter: ⌘ + that letter in the history window pastes it. The letter, title and text of a pin can be changed in Settings ▸ Pins.
- **Paste several items as one.** Select them with Shift-click, ⌘-click or Shift+↑/↓ (numbers show the order) and press Return: their text is pasted as one block, one item per line. Shift-click one item, then another above or below, and everything between them is selected.
- **Tidies itself up.** Items older than a day, a week, a month, three months or a year can be removed automatically; pinned ones stay. History can also be cleared when you quit MultiRam.
- **Exclusions.** Ignore chosen apps, data types or text that matches a pattern. ⌥-click the menu bar icon to pause recording; ⌥⇧-click skips only the next copy.
- **Works in password fields.** There macOS blocks shortcuts with only Option, so Control + Option + V opens the history instead. A hint under the menu bar icon names the app that turned on secure input.
- **Opens where you want:** at the cursor, at the menu bar icon, in the center of the window or the screen, or where you left it.
- **Set it up your way.** Sort by last copy, first copy or number of copies; pinned items on top or at the bottom; the latest copy next to the menu bar icon; app icons; tabs, line breaks and spaces shown as symbols; launch at login.
- **Updates.** Once a day MultiRam asks GitHub for the latest release and offers its download page. Your history never leaves your Mac.
- **Help inside the app.** Settings ▸ Help explains, in eight short topics, how to open the history, paste, find and look at items, take text from an image, use pins, paste several items at once and pause recording. The menu bar icon ▸ Help (⌘?) opens it.
- **In your language:** English, Spanish, French, German, Portuguese, Chinese (Simplified and Traditional), Russian and Ukrainian. MultiRam follows the system language, or the one you pick in Settings ▸ General; if it doesn't have yours, it uses English.

## Supported languages

MultiRam is fully translated into nine languages:

| Language | In English |
|---|---|
| English | English |
| [Español](README.es.md) | Spanish |
| [Français](README.fr.md) | French |
| [Deutsch](README.de.md) | German |
| [Português (Brasil)](README.pt-BR.md) | Portuguese (Brazil) |
| [简体中文](README.zh-Hans.md) | Chinese (Simplified) |
| [繁體中文](README.zh-Hant.md) | Chinese (Traditional) |
| Русский | Russian |
| [Українська](README.uk.md) | Ukrainian |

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

- **Open:** Option + V, or Control + Option + V in password fields, or the MultiRam icon in the menu bar ▸ Show History. Both shortcuts can be changed in Settings ▸ Shortcuts. Hold Option and press V again to move down the list; release Option to paste the item.
- **Paste:** click an item or press Return. ⌥ copies without pasting, ⇧⌘ pastes without formatting.
- **Find:** just type. The filters above the list narrow it to text, images or files.
- **Look:** Space (with an empty search) or ⌘Y, or the arrow at the right edge of a row.
- **Pin:** the pin button in a row or ⌥P. Delete an item with ⌥⌫. ⌘ + a pin's letter pastes it.
- **Several at once:** Shift-click one item, then Shift-click another to select everything between them; or ⌘-click, or Shift+↑/↓. Then press Return.
- **Text from an image:** the text button next to the pin in a picture's row. A checkmark means the text is on the clipboard.
- **Pause recording:** ⌥-click the menu bar icon; ⌥⇧-click skips only the next copy.
- **Help:** the menu bar icon ▸ Help (⌘?), or Settings ▸ Help.
- **Settings:** ⌘, in the history window or the menu bar icon ▸ Settings. Sections on the left: General, Shortcuts, History Window, Menu Bar, Storage, Pins, Ignore, Privacy, Help and About.

<img src="images/en/help.jpg" alt="The Help section in Settings: short topics on how to use MultiRam">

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

**MultiRam History** — менеджер истории буфера обмена для macOS. Хранит скопированные тексты, картинки и файлы, находит любую запись за секунду и вставляет её туда, где вы работаете.

**[Скачать MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 и новее · Intel и Apple Silicon · 9 языков · бесплатно

<img src="images/ru/banner.jpg" alt="MultiRam History — история буфера обмена всегда под рукой">

<img src="images/ru/popup.jpg" alt="Окно истории: закреплённые записи сверху, ниже текст, код и картинки">

| | |
|:---:|:---:|
| <img src="images/ru/images.jpg" alt="Фильтр «Картинки» показывает только изображения"> | <img src="images/ru/preview.jpg" alt="Пробел открывает запись целиком в боковой панели"> |
| **Фильтры:** только текст, только картинки или только файлы | **Предпросмотр:** пробел или ⌘Y показывает запись целиком |
| <img src="images/ru/merge.jpg" alt="Три записи выделены, номера показывают порядок"> | <img src="images/ru/settings.jpg" alt="Настройки с боковой панелью и поиском"> |
| **Несколько записей одним блоком:** Shift-щелчок или ⌘-щелчок, затем Return | **Настройки:** боковая панель с поиском, изменения сразу |

### Всегда под рукой

Нажмите **Option + V** — история откроется прямо у курсора. Набирайте для поиска, **Return** вставит запись в программу, где вы работали, **пробел** покажет её целиком. В поле пароля, где macOS не пропускает сочетания только с Option, историю откроет **Control + Option + V**.

### Возможности

- **Запоминает всё, что вы копируете:** текст, код, ссылки, картинки и файлы — столько записей, сколько вы выберете. В «Настройки ▸ Хранение» можно выбрать, что из этого хранить.
- **Вставляет сама.** Выберите запись — и она окажется в программе, где вы работали; форматирование можно убрать по пути.
- **Поиск** по всему тексту каждой записи, без учёта регистра; «ё» и «е» — одна буква. Четыре режима: точный, нечёткий, регулярные выражения и смешанный; совпадения подсвечиваются.
- **Фильтры** над списком: Всё, Текст, Картинки, Файлы.
- **Предпросмотр.** Пробел или ⌘Y открывает запись в боковой панели: весь текст или картинку в натуральную величину.
- **Открыть картинку в другой программе.** Под картинкой в боковой панели — кнопки редакторов, найденных на Mac: Просмотр, Photoshop, Illustrator и другие.
- **Текст с картинки.** Кнопка рядом с булавкой у картинки распознаёт на ней текст и копирует его. Распознавание идёт на вашем Mac, без интернета, язык определяется сам.
- **Закрепление.** Закрепите то, что вставляете часто; закреплённые строки остаются сверху и слегка подкрашены цветом на ваш выбор. У каждой закреплённой записи есть буква: ⌘ + эта буква в окне истории вставляет запись. Букву, название и текст можно изменить в «Настройки ▸ Прикреплённые».
- **Несколько записей одним блоком.** Выделите их Shift-щелчком, ⌘-щелчком или Shift+↑/↓ (номера показывают порядок) и нажмите Return: текст вставится одним блоком, каждая запись с новой строки. Shift-щелчок по одной записи, затем по другой выше или ниже — и выделится всё между ними.
- **Порядок сам собой.** Записи старше дня, недели, месяца, трёх месяцев или года могут удаляться автоматически; закреплённые остаются. Историю можно очищать и при выходе из MultiRam.
- **Исключения.** Не записывать выбранные программы, типы данных или текст по шаблону. ⌥-щелчок по значку в строке меню приостанавливает запись, ⌥⇧-щелчок пропускает только следующее копирование.
- **Работает в полях паролей.** Там macOS блокирует сочетания только с Option, поэтому историю открывает Control + Option + V. Подсказка под значком в строке меню называет программу, включившую защищённый ввод.
- **Открывается, где удобно:** у курсора, у значка в строке меню, в центре окна или экрана или там, где вы её оставили.
- **Настраивается под вас.** Сортировка по последнему или первому копированию или по числу копирований; закреплённые сверху или снизу; последняя запись рядом со значком в строке меню; значки программ; табуляции, переносы строк и пробелы символами; запуск при входе в систему.
- **Обновления.** Раз в сутки MultiRam спрашивает у GitHub номер последнего релиза и предлагает страницу загрузки. История никогда не покидает Mac.
- **Справка внутри программы.** «Настройки ▸ Справка» в восьми коротких темах объясняет, как открыть историю, вставлять, искать и просматривать записи, брать текст с картинки, закреплять записи, вставлять несколько записей сразу и ставить запись на паузу. Открывается и из меню значка ▸ «Справка» (⌘?).
- **На вашем языке:** английский, испанский, французский, немецкий, португальский, китайский (упрощённый и традиционный), русский и украинский. MultiRam выбирает язык по системе или тот, что вы укажете в «Настройки ▸ Основные»; если вашего языка нет, программа будет на английском.

### Поддерживаемые языки

MultiRam полностью переведён на девять языков:

| Язык | По-русски |
|---|---|
| English | английский |
| [Español](README.es.md) | испанский |
| [Français](README.fr.md) | французский |
| [Deutsch](README.de.md) | немецкий |
| [Português (Brasil)](README.pt-BR.md) | португальский (Бразилия) |
| [简体中文](README.zh-Hans.md) | китайский (упрощённый) |
| [繁體中文](README.zh-Hant.md) | китайский (традиционный) |
| Русский | русский |
| [Українська](README.uk.md) | украинский |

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

### Как пользоваться

- **Открыть:** Option + V, в полях паролей — Control + Option + V, или значок MultiRam в строке меню ▸ «Показать историю». Оба сочетания меняются в «Настройки ▸ Клавиши». Удерживайте Option и снова нажимайте V, чтобы идти вниз по списку; отпустите Option — запись вставится.
- **Вставить:** щёлкните запись или нажмите Return. С ⌥ — только скопировать, с ⇧⌘ — вставить без форматирования.
- **Найти:** просто набирайте. Фильтры над списком оставят только текст, картинки или файлы.
- **Посмотреть:** пробел (когда поле поиска пустое) или ⌘Y, или стрелка у правого края строки.
- **Закрепить:** кнопка-булавка в строке или ⌥P. Удалить запись — ⌥⌫. ⌘ + буква закреплённой записи вставляет её.
- **Несколько сразу:** Shift-щелчок по одной записи, затем Shift-щелчок по другой выделит всё между ними; или ⌘-щелчок, или Shift+↑/↓. Затем Return.
- **Текст с картинки:** кнопка рядом с булавкой у картинки. Галочка значит, что текст уже в буфере обмена.
- **Пауза записи:** ⌥-щелчок по значку в строке меню; ⌥⇧-щелчок пропускает только следующее копирование.
- **Справка:** значок в строке меню ▸ «Справка» (⌘?) или «Настройки ▸ Справка».
- **Настройки:** ⌘, в окне истории или значок в строке меню ▸ «Настройки». Разделы слева: «Основные», «Клавиши», «Окно истории», «Строка меню», «Хранение», «Прикреплённые», «Исключения», «Конфиденциальность», «Справка» и «О программе».

<img src="images/ru/help.jpg" alt="Раздел «Справка» в настройках: короткие темы о том, как пользоваться MultiRam">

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
