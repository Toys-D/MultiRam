# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#支援的語言)

[English](README.md) · [Русский](README.md#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · **繁體中文** · [Українська](README.uk.md)

一款 macOS 剪貼簿歷史記錄管理工具。MultiRam 會保存你拷貝的文字、影像和檔案，一秒內就能找到其中任何一項，並將它貼回你正在工作的地方。

**[下載 MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 或以上版本 · Intel 和 Apple 晶片 · 9 種語言 · 免費 · **[使用指南](docs/zh-Hant/HELP.md)**

<img src="images/zh-Hant/banner.jpg" alt="MultiRam History：剪貼簿歷史記錄，隨時觸手可及">

<img src="images/en/popup.jpg" alt="歷史記錄視窗：釘選項目在最上方，下方是文字、連結、檔案和影像">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="「影像」篩選器只顯示圖片"> | <img src="images/en/preview.jpg" alt="側邊面板完整顯示圖片，並有按鈕可在其他 App 中打開它"> |
| **篩選**：只看文字、只看影像或只看檔案 | **預覽**：按空白鍵或 ⌘Y 查看完整項目 |
| <img src="images/en/note.jpg" alt="在側邊面板的待辦清單下方輸入的備註"> | <img src="images/en/note-popover.jpg" alt="列中的 ⓘ 會在小型彈出視窗中顯示備註"> |
| **備註**：為任何項目寫幾句話 | **ⓘ** 不必打開面板就能顯示備註 |
| <img src="images/en/ocr.jpg" alt="從圖片中辨識出的文字已拷貝，並成為一個新項目"> | <img src="images/en/merge.jpg" alt="已選取三個項目，依貼上順序編號"> |
| **影像中的文字**：按一下即可，不需要網路 | **多個項目合併貼上**：Shift-按一下、⌘-按一下或 Shift+↑/↓ |

## 隨時觸手可及

按下 **Option + V**，歷史記錄就會在游標處打開。直接輸入即可搜尋，按 **Return** 鍵將項目貼到你正在使用的 App 中，按**空白鍵**查看完整內容。在密碼欄位中，macOS 會擋下只用 Option 的快速鍵，這時按 **Control + Option + V** 一樣可以打開。

第一次使用？**[使用指南](docs/zh-Hant/HELP.md)** 會搭配圖片，一步步介紹所有功能。

## 1.9.14 版的新功能

- **拷貝時記憶體不再暴增**。以前每次拷貝文字、打開歷史記錄或在搜尋欄中輸入時，MultiRam 都會在一兩秒內多佔用 250–280 MB。現在只多佔用 2–20 MB（在搭載 M1 的 Mac、macOS 27 上測得）。在 macOS 26 上，這一部分與以前相同。
- **重複拷貝的內容不再留在記憶體中**。以前，再次拷貝或從歷史記錄貼上的內容會一直留在記憶體中，直到結束 MultiRam。再次拷貝的圖片不會重新辨識文字；新圖片在 MultiRam 辨識其中文字的瞬間，仍會佔用約 200 MB。

1.9.13 版：

- **設定視窗左側不再被截斷。** 在較窄的視窗中，俄文介面的**設定 ▸ 忽略**會把左側的項目列表擠出視窗。現在所有項目都能完整顯示。

1.9.12 版：

- **MultiRam 佔用的記憶體更少**。歷史記錄有 56 個項目時：約 40 MB，之前為 90 MB。釋放的記憶體會歸還給 macOS，文字辨識模型只在你按下文字按鈕時才載入，關閉的設定視窗也會從記憶體中卸載。
- **節省記憶體**。**設定 ▸ 儲存空間** 中的新開關，讓圖片和文字只儲存在磁碟上，需要時才讀取。歷史記錄有數百個項目時效果最明顯。預設為關閉。

1.9.11 版：

- **從選單列更新**。按一下選單列中的 MultiRam 圖像，選擇 **檢查更新…**。如果有新版本，視窗中會提供 **更新** 按鈕；如果沒有，則會告訴你目前已是最新版本。
- **文字辨識不再需要長時間等待**。macOS 有時會刪除已準備好的文字辨識模型。現在 MultiRam 會保留一份備用副本（約 200 KB）並立即還原，不再顯示半分鐘的沙漏。

1.9.10 版：

- **文字按鈕可自行恢復**。MultiRam 執行期間，macOS 有時會從快取中刪除已準備好的文字辨識模型。以前遇到這種情況，按鈕對任何圖片都會顯示找不到文字，直到重新啟動 MultiRam。現在 MultiRam 會重新載入模型並讀取文字：按鈕最多顯示一分鐘沙漏，之後辨識又會立即完成。

1.9.8 和 1.9.9 版：

1.9.9 沒有可見的變化：這是 1.9.8 第一次直接透過 App 自行安裝的版本。

- **直接在 App 中安裝更新。** 設定中新增了 **更新** 部分，會顯示已安裝的版本，以及 MultiRam 上次檢查新版本的時間。有新版本時，按一下 **更新**，MultiRam 就會下載並檢查新版本、取代舊版本，然後以新版本重新啟動。歷史記錄、備註、設定和貼上權限都會保留。
- **自動安裝。** 開啟 **自動安裝更新** 後（預設為開啟），MultiRam 會在每日檢查後自行安裝新版本，但只會在歷史記錄視窗關閉時進行，因此絕不會在你使用時重新啟動。
- **先檢查，再安裝。** MultiRam 會從 GitHub 下載版本發佈的壓縮檔及其 SHA-256 檢查碼，並比對兩者。接著，一個內建的小型輔助程式只會在新 App 使用相同憑證簽署、識別碼相同且建置編號更高時才安裝它，而且只會取代它所屬的那個 MultiRam.app。
- **1.9.8 是最後一個需要手動安裝的版本。** 1.9.7 及更早的版本無法自行更新，因此請再下載一次 [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)。從 1.9.8 開始，新版本都會直接透過 App 安裝。

1.9.7 版：

- **翻譯校對。** 八種譯文都已對照英文逐條校對：修正了錯字、錯誤含義和不一致的用詞，名稱與各語言的 macOS 保持一致。

1.9.6 版：

- **每一列都有箭頭 ▸**。歷史記錄中的每個項目現在都有打開側邊面板的箭頭，即使是只有一行的短項目，也只要按一下就能加上備註。

1.9.5 版帶來了備註功能：

- **項目備註**。側邊面板底部，每個項目都有一個 **備註…** 欄位。寫下你保留它的原因、它的來源，或接下來要怎麼處理。備註會自動儲存；按 **Return** 或 **Esc** 鍵結束輸入，按 **⇧Return** 換行。
- **列中的 ⓘ**。有備註的項目會在釘選按鈕旁顯示 **ⓘ**。按一下它或將指標停在上面，備註就會出現在小型彈出視窗中；側邊面板維持關閉。
- **搜尋也會尋找備註**（模糊模式以外的所有模式）。備註永遠不會跟著項目一起貼上；再次拷貝相同的文字時，備註會保留；項目刪除時，備註也會一併刪除。
- **更穩定的預覽**。側邊面板跟著方向鍵切換時，視窗寬度保持不變，標題列和篩選器都會留在原位。

1.9.x 先前版本的更新：

- **預覽跟隨選取項目**。側邊面板打開時，用 ↑/↓、Home/End 和 Shift+方向鍵移動，面板就會依序顯示你移到的每個項目；搜尋時會跳到第一個符合的項目。滑鼠移過其他列不會切換預覽，因此可以自由移到面板上。
- **視窗不再跳動**。視窗打開時，篩選器不會再把它縮小或拉大。篩選器中沒有任何內容時會直接說明：*歷史記錄中還沒有檔案*（文字和影像也一樣）。
- **第一次會顯示沙漏**。App 啟動後最多一分鐘內，macOS 仍在載入文字辨識模型。這時文字按鈕會顯示沙漏和提示，等模型準備好後就會自動開始辨識。
- **細長圖片中的文字**。以圖片形式拷貝的單行文字（例如從終端機拷貝的 1200 × 62 像素圖片）會先放大再辨識，因此小字（包括西里爾字母）也能正確辨識。
- **App 內建輔助說明**：「設定 ▸ 輔助說明」，或選單列圖像 ▸ 輔助說明（⌘?）。

所有版本與變更：[版本發佈](https://github.com/Toys-D/MultiRam/releases)。

## 功能

- **記住你拷貝的所有內容**：文字、程式碼、連結、影像和檔案，保存數量由你決定。在「設定 ▸ 儲存空間」中，可以選擇要保存哪些類型，以及要保存多久。
- **幫你貼上**。選取一個項目，它就會出現在你正在使用的 App 中；也可以順便移除格式。
- **搜尋**每個項目的完整文字和它的備註，不分大小寫；在俄文中，«ё» 和 «е» 視為同一個字母。有四種搜尋模式：精確、模糊、正規表示式和混合；符合的內容會反白顯示。
- 列表上方的**篩選器**：全部、文字、影像、檔案。篩選器也會套用到釘選項目，視窗關閉時會回到「全部」。
- **預覽**。按空白鍵或 ⌘Y 會在側邊面板中打開項目：顯示完整文字，或以原始尺寸顯示影像。面板會跟著方向鍵切換。
- **備註**。預覽下方的欄位可以保存你為項目寫的備註；列中的 **ⓘ** 會在彈出視窗中顯示它。
- **在其他 App 中打開影像**。側邊面板中的圖片下方有按鈕，對應你 Mac 上找到的編輯器：預覽程式、Photoshop、Illustrator 等，另外還有 **更多** 選單，列出所有適用的 App 和「在 Finder 中顯示」。
- **拷貝影像中的文字**。圖片所在列中釘選按鈕旁的文字按鈕會辨識圖片中的文字並拷貝。辨識在你的 Mac 上完成，不需要網路，並會自動判斷語言。
- **釘選**。把常貼上的內容釘選起來；釘選的列會固定在最上方，並帶有你所選顏色的淡淡色調。每個釘選項目都有一個字母：在歷史記錄視窗中按 ⌘ + 該字母即可貼上它。釘選項目的字母、標題和文字可以在「設定 ▸ 釘選項目」中更改。
- **多個項目合併貼上**。用 Shift-按一下、⌘-按一下或 Shift+↑/↓ 選取它們（數字代表順序），然後按 Return 鍵：它們的文字會合成一整段貼上，每個項目一行。
- **自動整理**。超過一天、一週、一個月、三個月或一年的項目可以自動移除；釘選的項目會保留。也可以在結束 MultiRam 時清除歷史記錄。
- **排除**。忽略指定的 App、資料類型或符合某個模式的文字。按住 ⌥ 按一下選單列圖像可暫停記錄；按住 ⌥⇧ 按一下則只略過下一次拷貝。
- **在密碼欄位中也能用**。macOS 會在密碼欄位中封鎖只帶 Option 的快速鍵，因此可以改用 Control + Option + V 打開歷史記錄。選單列圖像下方的提示會說明是哪個 App 開啟了安全輸入。
- **在你想要的位置打開**：指標處、選單列圖像處、視窗或螢幕中央，或上次離開的位置。視窗一定會留在螢幕範圍內。
- **依你的習慣設定**。依最近拷貝、首次拷貝或拷貝次數排序；釘選項目放在最上方或最下方；在選單列圖像旁顯示最新拷貝；顯示 App 圖像；以符號顯示定位字元、換行和空格；登入時啟動。
- **自行更新**。MultiRam 每天會向 GitHub 查詢一次最新版本。在「設定 ▸ 更新」中按一下 **更新** 即可安裝並重新啟動 MultiRam；MultiRam 也會在歷史記錄視窗關閉時自行完成。你的歷史記錄絕不會離開你的 Mac。
- **內建輔助說明**。「設定 ▸ 輔助說明」用九個簡短的主題說明如何打開歷史記錄、貼上、尋找和查看項目、擷取影像中的文字、使用釘選、一次貼上多個項目、暫停記錄以及更新 MultiRam。
- **使用你的語言**：英文、西班牙文、法文、德文、葡萄牙文、中文（簡體和繁體）、俄文和烏克蘭文。

## 支援的語言

MultiRam 和本頁面都已完整翻譯成九種語言：

| 語言 | 中文名稱 | 使用指南 |
|---|---|---|
| [English](README.md) | 英文 | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | 西班牙文 | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | 法文 | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | 德文 | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | 葡萄牙文（巴西） | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | 中文（簡體） | [使用指南](docs/zh-Hans/HELP.md) |
| 繁體中文 | 中文（繁體） | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | 俄文 | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | 烏克蘭文 | [Довідка](docs/uk/HELP.md) |

它會跟隨 macOS 的語言，或使用你在 **設定 ▸ 一般 ▸ 語言** 中選擇的語言。如果你的 Mac 使用的語言不在此列，MultiRam 會以英文顯示。

## 安裝

1. 下載 [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)，打開它，然後將 **MultiRam** 拖到「應用程式」檔案夾。
2. 打開 MultiRam。第一次打開時，macOS 會請你允許，詳見下文。圖像會出現在選單列中。
3. 若要讓 MultiRam 幫你貼上，請在 **系統設定 ▸ 隱私權與安全性 ▸ 裝置控制和資料取用**（macOS 14–26：**輔助使用**）中開啟它。取用權限一開啟，MultiRam 就會自動重新啟動。

### 為什麼第一次打開時 macOS 會要求允許

我的 App 沒有在 Mac App Store 上架，我也不支付 Apple 每年的開發者費用（99 美元），所以 Apple 不會對它們進行公證。macOS 會在第一次打開時擋下所有這類 App，這並不代表 App 本身有任何問題。只要允許一次，之後它就會像其他 App 一樣正常打開。

**macOS 15 及以上版本：**

1. 在「應用程式」檔案夾中按兩下 **MultiRam**。macOS 會提示無法驗證此 App：請按一下 **完成**，不要按「丟到垃圾桶」。
2. 打開 **系統設定 ▸ 隱私權與安全性**。
3. 向下捲動到 **安全性** 部分。在 MultiRam 已被阻擋的訊息旁，按一下 **強制打開**（嘗試打開後，這個按鈕會保留大約一小時）。
4. 使用密碼或 Touch ID 確認，然後再按一次 **強制打開**。

macOS 會記住這個選擇。更新版本使用相同的簽署，因此這個選擇和貼上權限都會保留。

**或使用「終端機」**（適用於任何版本）：`xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` 會移除「從網際網路下載」的標記，之後 MultiRam 打開時就不會再出現警告。

### 更新

打開 **設定 ▸ 更新** 並按一下 **更新**；或保持 **自動安裝更新** 開啟，MultiRam 就會在歷史記錄視窗關閉時自行更新。如果無法安裝更新，這個部分會說明原因，並提供 **打開版本發佈頁面**：在那裡下載 MultiRam.dmg，然後將 MultiRam 拖到「應用程式」檔案夾並取代舊版本。

1.9.7 及更早的版本無法自行更新：請從 DMG 安裝一次 1.9.8，之後的更新都會直接透過 App 進行。

## 使用方式

以下是簡短版本；**[使用指南](docs/zh-Hant/HELP.md)** 搭配圖片介紹每個步驟、所有設定，以及常見問題的解答。

- **打開**：Option + V，在密碼欄位中用 Control + Option + V，或按一下選單列中的 MultiRam 圖像 ▸ 顯示歷史記錄。按住 Option 並再按一次 V 可在列表中往下移動；放開 Option 即貼上該項目。
- **貼上**：按一下項目或按 Return 鍵。按住 ⌥ 只拷貝不貼上，按住 ⇧⌘ 則貼上時不帶格式。
- **尋找**：直接輸入即可。列表上方的篩選器可以只顯示文字、影像或檔案。
- **查看**：按空白鍵（搜尋欄位為空時）或 ⌘Y，或按一下列右側的箭頭。用 ↑/↓ 可讓預覽沿著列表移動。
- **備註**：打開預覽，在底部的 **備註…** 欄位中輸入。按 Return 或 Esc 鍵結束輸入。
- **釘選**：按一下列中的釘選按鈕或按 ⌥P。按 ⌥⌫ 刪除項目。按 ⌘ + 釘選項目的字母即可貼上它。
- **一次多個**：按住 Shift 按一下某個項目，再按住 Shift 按一下另一個，即可選取兩者之間的所有項目；也可以用 ⌘-按一下或 Shift+↑/↓。然後按 Return 鍵。
- **影像中的文字**：按一下圖片所在列中釘選按鈕旁的文字按鈕。出現勾號表示文字已在剪貼簿中；出現沙漏表示辨識模型仍在載入。
- **暫停記錄**：按住 ⌥ 按一下選單列圖像；按住 ⌥⇧ 按一下則只略過下一次拷貝。
- **輔助說明**：按一下選單列圖像 ▸ 輔助說明（⌘?），或打開「設定 ▸ 輔助說明」。
- **設定**：在歷史記錄視窗中按 ⌘,（逗號），或按一下選單列圖像 ▸ 設定…。左側的部分：一般、快速鍵、歷史記錄視窗、選單列、儲存空間、釘選項目、忽略、隱私權、更新、輔助說明和關於。

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="具備側邊欄和搜尋功能的設定：「歷史記錄視窗」部分"> | <img src="images/en/help.jpg" alt="設定中的「輔助說明」部分：介紹 MultiRam 用法的簡短主題"> |
| **設定**：可搜尋的側邊欄，變更立即生效 | App 內建的**輔助說明**，共九個主題 |

<img src="images/en/about.jpg" alt="設定中的「關於」部分：開發者、聯絡方式和支持">

## 支持這個專案

MultiRam History 是免費的。我利用空閒時間獨自開發它，因為在 Mac 上拷貝和貼上，值得擁有一份像樣的歷史記錄。如果它對你有幫助，且你也有能力，歡迎以任何金額支持：這樣我就能為它投入更多時間。我會非常感激。

[![透過 PayPal 支持](https://img.shields.io/badge/%E6%94%AF%E6%8C%81-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[透過 PayPal 支持](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · 支持純屬自願：App 的任何功能都不受影響。

## 聯絡我

錯誤、問題、想法：**[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**，或在 GitHub 上提交 [issue](https://github.com/Toys-D/MultiRam/issues)。我很樂意交流，也總是很高興聽到讓 App 變得更好的建議。

## 授權

MultiRam History 是免費的：可以在家裡和工作中使用，也可以分享原始的 DMG。不得修改、逆向工程或販售。其中部分內容以 Alex Rodionov 的 [Maccy](https://github.com/p0deje/Maccy) 為基礎，依 MIT 授權條款使用。請參閱 [LICENSE](LICENSE)。

**Dmitry Kohan · Toys-D · Pixmap Labs**
