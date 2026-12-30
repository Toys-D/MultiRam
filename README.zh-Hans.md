# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#支持的语言)

[English](README.md) · [Русский](README.md#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · **简体中文** · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

一款 macOS 剪贴板历史记录管理器。MultiRam 会保存你复制的文本、图像和文件，一秒内就能找到其中任意一项，并把它粘贴回你正在工作的地方。

**[下载 MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 或更高版本 · Intel 和 Apple 芯片 · 9 种语言 · 免费 · **[使用指南](docs/zh-Hans/HELP.md)**

<img src="images/zh-Hans/banner.jpg" alt="MultiRam History：剪贴板历史记录，随时触手可及">

<img src="images/en/popup.jpg" alt="历史记录窗口：固定的项目位于顶部，下方是文本、链接、文件和图像">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="“图像”筛选器只显示图片"> | <img src="images/en/preview.jpg" alt="侧边面板完整显示图片，下方是在其他应用中打开它的按钮"> |
| **筛选**：只看文本、图像或文件 | **预览**：按空格键或 ⌘Y 查看完整项目 |
| <img src="images/en/note.jpg" alt="侧边面板中，一份清单下方写好的备注"> | <img src="images/en/note-popover.jpg" alt="行中的 ⓘ 会在小弹出框中显示备注"> |
| **备注**：为任意项目写上几句话 | **ⓘ** 无需打开面板即可显示备注 |
| <img src="images/en/ocr.jpg" alt="从图片中识别出的文字已复制，并作为新项目出现"> | <img src="images/en/merge.jpg" alt="已选中三个项目，按粘贴顺序编号"> |
| **图片中的文字**：点按一下，无需联网 | **多项合并粘贴**：Shift-点按、⌘-点按或 Shift+↑/↓ |

## 随时触手可及

按下 **Option + V**，历史记录就会在光标处打开。直接输入即可搜索，按 **Return** 键把项目粘贴到你正在使用的应用中，按**空格键**查看完整内容。在密码栏中，macOS 会屏蔽仅用 Option 的快捷键，这时按 **Control + Option + V** 同样可以打开。

第一次使用？**[使用指南](docs/zh-Hans/HELP.md)** 配有图片，一步一步介绍所有功能。

## 1.9.13 新功能

- **设置窗口左侧不再被截断。** 在较窄的窗口中，俄语界面的**设置 ▸ 忽略**会把左侧的栏目列表挤出窗口。现在所有栏目都能完整显示。

1.9.12：

- **MultiRam 占用的内存更少**。历史记录有 56 个项目时：约 40 MB，之前为 90 MB。释放的内存会归还给 macOS，文字识别模型只在你点按文字按钮时才加载，关闭的设置窗口也会从内存中卸载。
- **节省内存**。**设置 ▸ 存储** 中的新开关，让图片和文本只保存在磁盘上，需要时再读取。历史记录有数百个项目时效果最明显。默认关闭。

1.9.11：

- **从菜单栏更新**。点按菜单栏中的 MultiRam 图标，选择 **检查更新…**。如果有新版本，窗口中会提供 **更新** 按钮；如果没有，则会提示你使用的是最新版本。
- **文字识别不再需要长时间等待**。macOS 有时会删除已准备好的文字识别模型。现在 MultiRam 会保留一份备用副本（约 200 KB）并立即恢复，不再显示半分钟的沙漏。

1.9.10：

- **文字按钮可自行恢复**。MultiRam 运行期间，macOS 有时会从缓存中删除已准备好的文字识别模型。以前遇到这种情况，按钮对任何图片都会提示未找到文字，直到重新启动 MultiRam。现在 MultiRam 会重新加载模型并读取文字：按钮最多显示一分钟沙漏，之后识别又会立即完成。

1.9.8 和 1.9.9：

1.9.9 没有可见的变化：这是 1.9.8 第一次在应用内自行安装的版本。

- **在应用内安装更新。** 设置中新增了 **更新** 分区，显示已安装的版本，以及 MultiRam 上次检查新版本的时间。有新版本时，点按 **更新** 即可下载、检查并替换旧版本，然后 MultiRam 会以新版本重新启动。历史记录、备注、设置和粘贴权限都会保留。
- **自动安装。** 打开 **自动安装更新**（默认已打开）后，MultiRam 会在每天检查之后自行安装新版本，但只在历史记录窗口关闭时进行，因此绝不会在你使用时突然重新启动。
- **安装前先检查。** MultiRam 会从 GitHub 下载发布版本的压缩包及其 SHA-256 校验和，并进行比对。随后，一个内置的小助手只会在新应用使用相同的证书签名、标识符相同且构建版本号更高时才安装它，并且只替换它所属的那个 MultiRam.app。
- **1.9.8 是最后一个需要手动安装的版本。** 1.9.7 及更早的版本无法自行更新，所以请再下载一次 [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)。从 1.9.8 起，新版本都可以直接在应用内安装。

1.9.7 版：

- **翻译校对。** 八种译文都已对照英文逐条校对：修正了错别字、错误含义和不统一的用词，名称与各语言的 macOS 保持一致。

1.9.6 版：

- **每一行都有箭头 ▸**。历史记录中的每个项目现在都有用于打开侧边面板的箭头，因此即使是只有一行的短项目，点按一下也能添加备注。

1.9.5 版带来了备注功能：

- **项目备注**。侧边面板底部为每个项目都提供了一个 **备注…** 栏。可以写下你保存它的原因、它的来源，或者接下来要拿它做什么。备注会自动保存；按 **Return** 或 **Esc** 键结束输入，按 **⇧Return** 换行。
- **行中的 ⓘ**。有备注的项目会在固定按钮旁边显示 **ⓘ**。点按它或将指针停在上面，备注就会显示在一个小弹出框中，侧边面板不会打开。
- **搜索也会查找备注**（模糊模式除外）。备注绝不会随项目一起粘贴；再次复制相同的文本时，备注会保留；删除项目时，备注也会一并删除。
- **预览更稳定**。侧边面板跟随方向键切换时，窗口宽度保持不变，标题和筛选器都会停在原位。

1.9.x 早期版本中的更新：

- **预览跟随所选项目**。侧边面板打开时，用 ↑/↓、Home/End 和 Shift+方向键移动，面板会依次显示你移到的每个项目；搜索时会跳到第一个匹配项。鼠标划过其他行不会切换预览，因此你可以放心地把指针移到面板上。
- **窗口不再跳动**。窗口打开时切换筛选器，窗口不会再缩小或拉伸。没有内容的筛选器会直接告诉你：*历史记录中还没有文件*（文本和图像同理）。
- **首次使用时的沙漏**。启动后最多一分钟内，macOS 仍在加载文字识别模型。这时文字按钮会显示沙漏和提示，模型就绪后会自动继续识别。
- **窄图片中的文字**。作为图片复制的单行文字（例如从终端复制的 1200 × 62 像素图片）会先放大再识别，因此小号字母（包括西里尔字母）也能准确识别。
- **应用内帮助**：设置 ▸ 帮助，或者菜单栏图标 ▸ 帮助（⌘?）。

所有版本和更改：[发布版本](https://github.com/Toys-D/MultiRam/releases)。

## 功能

- **记住你复制的一切**：文本、代码、链接、图像和文件，保存数量由你决定。在 设置 ▸ 存储 中可以选择保存哪些类型、保留多久。
- **替你粘贴**。选择一个项目，它就会出现在你正在使用的应用中；还可以顺便去掉格式。
- **搜索**每个项目的全部文本及其备注，不区分大小写；在俄语中，«ё» 和 «е» 视为同一个字母。有四种搜索模式：精确、模糊、正则表达式和混合；匹配的内容会高亮显示。
- 列表上方的**筛选器**：全部、文本、图像、文件。筛选器同样作用于固定的项目，关闭窗口后会恢复为“全部”。
- **预览**。按空格键或 ⌘Y 会在侧边面板中打开项目：显示完整文本，或按原始尺寸显示图像。面板会跟随方向键切换。
- **备注**。预览下方有一个栏位，用来写下这个项目的备注；行中的 **ⓘ** 会在弹出框中显示它。
- **在其他应用中打开图像**。侧边面板中的图片下方有按钮，对应你 Mac 上找到的编辑器：预览、Photoshop、Illustrator 等；另有 **更多** 菜单，列出所有合适的应用以及“在访达中显示”。
- **复制图片中的文字**。图片所在行中固定按钮旁边的文字按钮会识别图片中的文字并复制。识别在你的 Mac 上完成，无需联网，并会自动判断语言。
- **固定**。把经常粘贴的内容固定起来；固定的行始终位于顶部，并带有你所选颜色的淡淡色调。每个固定项目都有一个字母：在历史记录窗口中按 ⌘ + 该字母即可粘贴它。字母、标题和文本可以在 设置 ▸ 固定 中更改。
- **多项合并粘贴**。用 Shift-点按、⌘-点按或 Shift+↑/↓ 选中它们（数字表示顺序），然后按 Return 键：它们的文本会作为一整块粘贴，每项一行。
- **自动整理**。超过一天、一周、一个月、三个月或一年的项目可以自动删除；已固定的项目会保留。也可以在退出 MultiRam 时清除历史记录。
- **排除与暂停**。忽略指定的应用、数据类型或匹配某个模式的文本。按住 ⌥ 点按菜单栏图标可暂停记录，按住 ⌥⇧ 点按则只跳过下一次复制。
- **在密码栏中也能用**。macOS 会在密码栏中屏蔽只带 Option 的快捷键，因此可以用 Control + Option + V 打开历史记录。菜单栏图标下方的提示会说明是哪个应用开启了安全输入。
- **在你想要的位置打开**：鼠标指针处、菜单栏图标处、窗口或屏幕中央，或者上次离开的位置。窗口始终不会超出屏幕。
- **按你的习惯设置**。按上次复制时间、首次复制时间或复制次数排序；固定项目放在顶部或底部；在菜单栏图标旁显示最新复制的内容；显示应用图标；用符号显示制表符、换行和空格；登录时启动。
- **自动更新**。MultiRam 每天向 GitHub 查询一次最新版本。在 设置 ▸ 更新 中点按 **更新** 即可安装并重新启动 MultiRam；也可以让 MultiRam 在历史记录窗口关闭时自行完成。你的历史记录绝不会离开你的 Mac。
- **内置帮助**。“设置 ▸ 帮助”用九个简短的主题说明如何打开历史记录、粘贴、查找和查看项目、提取图片中的文字、固定项目、一次粘贴多项、暂停记录以及更新 MultiRam。
- **使用你的语言**：英语、西班牙语、法语、德语、葡萄牙语、中文（简体和繁体）、俄语和乌克兰语。

## 支持的语言

MultiRam 和本页面都已完整翻译成九种语言：

| 语言 | 中文名称 | 使用指南 |
|---|---|---|
| [English](README.md) | 英语 | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | 西班牙语 | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | 法语 | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | 德语 | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | 葡萄牙语（巴西） | [Guia](docs/pt-BR/HELP.md) |
| 简体中文 | 中文（简体） | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | 中文（繁体） | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | 俄语 | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | 乌克兰语 | [Довідка](docs/uk/HELP.md) |

它会跟随 macOS 的语言，也可以使用你在 **设置 ▸ 通用 ▸ 语言** 中选择的语言。如果你的 Mac 使用的语言不在此列，MultiRam 会显示为英语。

## 安装

1. 下载 [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)，打开它，然后将 **MultiRam** 拖到“应用程序”文件夹。
2. 打开 MultiRam。首次打开时，macOS 会请求你的允许，详见下文。图标会出现在菜单栏中。
3. 要让 MultiRam 替你粘贴，请在 **系统设置 ▸ 隐私与安全性 ▸ 设备控制和数据访问**（macOS 14–26 上为 **辅助功能**）中打开它。访问权限一经开启，MultiRam 会自动重新启动。

### 为什么首次打开时 macOS 会请求允许

我的应用没有在 Mac App Store 上架，我也不支付 Apple 每年的开发者费用（99 美元），所以 Apple 不会对它们进行公证。macOS 会在首次打开时拦截所有这类应用，这并不说明应用本身有任何问题。只需允许一次，之后它就会像其他应用一样正常打开。

**macOS 15 及更高版本：**

1. 在“应用程序”文件夹中连按 **MultiRam**。macOS 提示无法验证该应用：请点按 **完成**，而不是“移到废纸篓”。
2. 打开 **系统设置 ▸ 隐私与安全性**。
3. 向下滚动到 **安全性** 部分。在 MultiRam 已被阻止的提示旁边，点按 **仍要打开**（尝试打开后，这个按钮会保留大约一小时）。
4. 用密码或触控 ID 确认，然后再点按一次 **仍要打开**。

macOS 会记住这个选择。更新版本使用同样的签名，因此这个选择和粘贴权限都会保留。

**或者在终端中**（适用于任何版本）：`xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` 会移除“从互联网下载”的标记，之后 MultiRam 打开时就不会再出现警告。

### 更新

打开 **设置 ▸ 更新** 并点按 **更新**；或者保持 **自动安装更新** 处于打开状态，MultiRam 会在历史记录窗口关闭时自行更新。如果更新无法安装，该分区会说明原因，并提供 **打开发布页面**：在那里下载 MultiRam.dmg，然后把 MultiRam 拖到“应用程序”文件夹中替换旧版本。

1.9.7 及更早的版本无法自行更新：请用 DMG 安装一次 1.9.8，之后的更新都会在应用内完成。

## 使用方法

下面是简要说明；**[使用指南](docs/zh-Hans/HELP.md)** 配有图片，包含每一个步骤、全部设置以及常见问题的解答。

- **打开**：Option + V，在密码栏中用 Control + Option + V，或者点按菜单栏中的 MultiRam 图标 ▸ 显示历史记录。按住 Option 并再次按 V 可在列表中向下移动；松开 Option 即粘贴该项目。
- **粘贴**：点按项目或按 Return 键。按住 ⌥ 只复制不粘贴，按住 ⇧⌘ 则粘贴时不带格式。
- **查找**：直接输入即可。列表上方的筛选器可以只显示文本、图像或文件。
- **查看**：按空格键（搜索框为空时）或 ⌘Y，或者点按行右侧的箭头。按 ↑/↓ 可让预览沿列表移动。
- **备注**：打开预览，在底部的 **备注…** 栏中输入。按 Return 或 Esc 键结束输入。
- **固定**：点按行中的固定按钮或按 ⌥P。按 ⌥⌫ 删除项目。按 ⌘ + 固定项目的字母即可粘贴它。
- **一次多项**：按住 Shift 点按一个项目，再按住 Shift 点按另一个，即可选中两者之间的所有项目；也可以用 ⌘-点按或 Shift+↑/↓。然后按 Return 键。
- **图片中的文字**：点按图片所在行中固定按钮旁边的文字按钮。出现对勾表示文字已在剪贴板中；出现沙漏表示识别模型仍在加载。
- **暂停记录**：按住 ⌥ 点按菜单栏图标；按住 ⌥⇧ 点按则只跳过下一次复制。
- **帮助**：点按菜单栏图标 ▸ 帮助（⌘?），或者打开“设置 ▸ 帮助”。
- **设置**：在历史记录窗口中按 ⌘,（逗号），或者点按菜单栏图标 ▸ 设置。左侧的分区：通用、快捷键、历史记录窗口、菜单栏、存储、固定、忽略、隐私、更新、帮助和关于。

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="带侧边栏和搜索的设置：“历史记录窗口”分区"> | <img src="images/en/help.jpg" alt="设置中的“帮助”分区：介绍 MultiRam 用法的简短主题"> |
| **设置**：带搜索的侧边栏，更改即时生效 | 应用内的**帮助**，共九个主题 |

<img src="images/en/about.jpg" alt="设置中的“关于”分区：开发者、联系方式和支持">

## 支持这个项目

MultiRam History 是免费的。我利用业余时间独自开发它，因为在 Mac 上复制和粘贴，值得拥有一份像样的历史记录。如果它对你有用，并且你力所能及，欢迎以任意金额支持：这样我就能为它投入更多时间。我将不胜感激。

[![通过 PayPal 支持](https://img.shields.io/badge/%E6%94%AF%E6%8C%81-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[通过 PayPal 支持](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · 支持完全自愿：应用的任何功能都不依赖于此。

## 联系我

错误、问题、想法：**[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**，或者在 GitHub 上提交 [issue](https://github.com/Toys-D/MultiRam/issues)。我乐于交流，也总是很高兴听到让应用变得更好的建议。

## 许可

MultiRam History 是免费的：可以在家中和工作中使用，也可以分享原始 DMG。不允许修改、逆向工程和出售。其中部分内容基于 Alex Rodionov 的 [Maccy](https://github.com/p0deje/Maccy)，依据 MIT 许可证使用。参见 [LICENSE](LICENSE)。

**Dmitry Kohan · Toys-D · Pixmap Labs**
