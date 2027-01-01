# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#unterstützte-sprachen)

[English](README.md) · [Русский](README.md#по-русски) · [Español](README.es.md) · [Français](README.fr.md) · **Deutsch** · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

Ein Verlaufsmanager für die Zwischenablage unter macOS. MultiRam merkt sich die Texte, Bilder und Dateien, die Sie kopieren, findet jeden Eintrag in Sekunden und setzt ihn dort ein, wo Sie gerade arbeiten.

**[MultiRam.dmg herunterladen](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 oder neuer · Intel und Apple Silicon · 9 Sprachen · kostenlos · **[Anleitung](docs/de/HELP.md)**

<img src="images/de/banner.jpg" alt="MultiRam History: Ihr Zwischenablage-Verlauf, immer griffbereit">

<img src="images/en/popup.jpg" alt="Das Verlaufsfenster: angeheftete Einträge oben, darunter Text, Links, Dateien und Bilder">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="Der Filter „Bilder“ zeigt nur Bilder an"> | <img src="images/en/preview.jpg" alt="Der Seitenbereich zeigt ein Bild in voller Größe, mit Tasten, die es in anderen Apps öffnen"> |
| **Filter:** nur Text, nur Bilder oder nur Dateien | **Vorschau:** Leertaste oder ⌘Y zeigt den ganzen Eintrag |
| <img src="images/en/note.jpg" alt="Eine Notiz unter einer Checkliste im Seitenbereich"> | <img src="images/en/note-popover.jpg" alt="Das ⓘ in einer Zeile zeigt die Notiz in einem kleinen Fenster"> |
| **Notizen:** ein paar Worte zu jedem Eintrag | **ⓘ** zeigt die Notiz, ohne den Seitenbereich zu öffnen |
| <img src="images/en/ocr.jpg" alt="Der in einem Bild erkannte Text wird kopiert und erscheint als neuer Eintrag"> | <img src="images/en/merge.jpg" alt="Drei Einträge ausgewählt, nummeriert in der Reihenfolge, in der sie eingesetzt werden"> |
| **Text aus einem Bild:** ein Klick, ohne Internet | **Mehrere als einen einsetzen:** Umschalt-Klick, ⌘-Klick oder Umschalt+↑/↓ |

## Immer griffbereit

Drücken Sie **Wahltaste + V**, und der Verlauf öffnet sich direkt am Cursor. Tippen Sie, um zu suchen, drücken Sie den **Zeilenschalter**, um den Eintrag in die App einzusetzen, in der Sie gerade gearbeitet haben, oder die **Leertaste**, um ihn vollständig zu sehen. In einem Passwortfeld, in dem macOS Kurzbefehle nur mit der Wahltaste blockiert, öffnet **Control + Wahltaste + V** den Verlauf trotzdem.

Neu hier? Die **[Anleitung](docs/de/HELP.md)** erklärt alles Schritt für Schritt, mit Bildern.

## Neu in 1.9.14

- **Keine Speichersprünge mehr beim Kopieren.** Jedes Mal, wenn Sie einen Text kopierten, den Verlauf öffneten oder in der Suche tippten, belegte MultiRam für ein bis zwei Sekunden zusätzlich 250–280 MB. Jetzt sind es 2–20 MB (gemessen auf einem M1-Mac mit macOS 27). Unter macOS 26 arbeitet dieser Teil wie bisher.
- **Eine wiederholte Kopie bleibt nicht mehr im Arbeitsspeicher.** Bisher blieb alles, was Sie erneut kopierten oder aus dem Verlauf einsetzten, im Arbeitsspeicher, bis Sie MultiRam beendeten. Ein Bild, das Sie erneut kopieren, wird nicht noch einmal nach Text durchsucht; ein neues Bild belegt weiterhin für einen Moment etwa 200 MB, während MultiRam den Text darin liest.

In 1.9.13:

- **Das Einstellungsfenster wird links nicht mehr abgeschnitten.** In einem schmalen Fenster schob **Einstellungen ▸ Ignorieren** auf Russisch die Liste der Bereiche aus dem Fenster. Jetzt passen alle Bereiche hinein.

In 1.9.12:

- **MultiRam braucht weniger Arbeitsspeicher.** Bei einem Verlauf mit 56 Einträgen: etwa 40 MB statt 90 MB. Freigegebener Speicher geht an macOS zurück, die Modelle für die Texterkennung werden erst geladen, wenn Sie auf die Text-Taste klicken, und das geschlossene Einstellungsfenster wird entladen.
- **Arbeitsspeicher sparen.** Ein neuer Schalter unter **Einstellungen ▸ Speicher** lässt Bilder und Texte nur auf der Festplatte und liest sie bei Bedarf. Am meisten hilft das bei einem Verlauf mit Hunderten von Einträgen. Standardmäßig ausgeschaltet.

In 1.9.11:

- **Aktualisieren über die Menüleiste.** Klicken Sie auf das MultiRam-Symbol in der Menüleiste und wählen Sie **Nach Updates suchen …**. Gibt es eine neue Version, bietet ein Fenster **Aktualisieren** an; wenn nicht, erfahren Sie, dass Sie die neueste Version haben.
- **Kein langes Warten mehr bei der Texterkennung.** macOS löscht manchmal das vorbereitete Modell für die Texterkennung. MultiRam bewahrt jetzt eine Reservekopie auf (etwa 200 KB) und stellt sie sofort wieder her, statt eine halbe Minute lang eine Sanduhr zu zeigen.

In 1.9.10:

- **Die Text-Taste erholt sich von selbst.** Während MultiRam läuft, löscht macOS manchmal das vorbereitete Modell für die Texterkennung aus dem Cache. Danach meldete die Taste bei jedem Bild, es sei kein Text gefunden worden, bis MultiRam neu gestartet wurde. Jetzt lädt MultiRam das Modell erneut und liest den Text: Die Taste zeigt bis zu einer Minute lang eine Sanduhr, danach geht die Erkennung wieder sofort.

In 1.9.8 und 1.9.9:

1.9.9 ändert nichts Sichtbares: Es ist die erste Version, die 1.9.8 aus der App heraus installiert.

- **Updates direkt aus der App.** Der neue Bereich **Updates** in den Einstellungen zeigt die installierte Version und wann MultiRam zuletzt nach einer neuen gesucht hat. Ist eine neue Version erschienen, lädt **Aktualisieren** sie, prüft sie und setzt sie an die Stelle der alten; danach startet MultiRam in der neuen Version neu. Verlauf, Notizen, Einstellungen und die Berechtigung zum Einsetzen bleiben erhalten.
- **Automatische Installation.** Ist **Updates automatisch installieren** eingeschaltet (das ist die Voreinstellung), installiert MultiRam eine neue Version nach der täglichen Prüfung selbst, aber nur, während das Verlaufsfenster geschlossen ist. So startet es nie neu, während Sie damit arbeiten.
- **Vor der Installation geprüft.** MultiRam lädt das Archiv der Version und seine SHA-256-Prüfsumme von GitHub und gleicht beide ab. Ein kleines eingebautes Hilfsprogramm installiert die neue App dann nur, wenn sie mit demselben Zertifikat signiert ist, dieselbe Kennung und eine höhere Build-Nummer hat, und ersetzt nur die MultiRam.app, zu der es gehört.
- **1.9.8 ist die letzte Version, die Sie von Hand installieren.** Versionen 1.9.7 und älter können sich nicht selbst aktualisieren, laden Sie also [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) noch einmal herunter. Ab 1.9.8 kommen neue Versionen aus der App.

In 1.9.7:

- **Übersetzungen überarbeitet.** Alle acht Übersetzungen wurden mit dem englischen Text abgeglichen: Tippfehler, falsche Bedeutungen und uneinheitliche Begriffe sind korrigiert, und die Namen folgen macOS in jeder Sprache.

In 1.9.6:

- **Der Pfeil ▸ in jeder Zeile.** Jeder Eintrag im Verlauf hat jetzt den Pfeil, der den Seitenbereich öffnet. So bekommt auch ein kurzer einzeiliger Eintrag mit einem Klick eine Notiz.

Version 1.9.5 brachte Notizen:

- **Notizen zu Einträgen.** Unten im Seitenbereich hat jeder Eintrag ein Feld **Notiz …**. Schreiben Sie hinein, warum Sie ihn aufbewahren, woher er stammt oder was damit zu tun ist. Die Notiz speichert sich von selbst; **Zeilenschalter** oder **Esc** beendet sie, **Umschalt-Zeilenschalter** beginnt eine neue Zeile.
- **ⓘ in der Zeile.** Ein Eintrag mit Notiz zeigt **ⓘ** neben der Stecknadel. Klicken Sie darauf oder halten Sie den Zeiger darüber, und die Notiz erscheint in einem kleinen Fenster; der Seitenbereich bleibt geschlossen.
- **Die Suche findet auch Notizen** (in jedem Modus außer „Unscharf“). Eine Notiz wird nie zusammen mit dem Eintrag eingesetzt, bleibt erhalten, wenn Sie denselben Text erneut kopieren, und verschwindet mit dem Eintrag.
- **Eine ruhigere Vorschau.** Wenn der Seitenbereich den Pfeiltasten folgt, behält das Fenster seine Breite, sodass Kopfzeile und Filter an ihrem Platz bleiben.

Bereits in früheren 1.9.x-Versionen:

- **Die Vorschau folgt der Auswahl.** Bei geöffnetem Seitenbereich zeigen ↑/↓, Home/End und Umschalt+Pfeiltasten jeden Eintrag, sobald Sie ihn erreichen; eine Suche springt zum ersten Treffer. Fährt die Maus über andere Zeilen, wechselt die Vorschau nicht, sodass Sie den Seitenbereich ungehindert erreichen.
- **Kein springendes Fenster mehr.** Ein Filter lässt das geöffnete Fenster nicht mehr schrumpfen oder wachsen. Ein Filter ohne Inhalt sagt das auch: *Noch keine Dateien im Verlauf* (ebenso für Text und Bilder).
- **Eine Sanduhr beim ersten Mal.** Bis zu einer Minute nach dem Start lädt macOS noch die Modelle für die Texterkennung. Die Text-Taste zeigt dann eine Sanduhr mit einem Hinweis und beginnt die Erkennung von selbst, sobald die Modelle bereit sind.
- **Text aus schmalen Bildern.** Eine einzelne Zeile, die als Bild kopiert wurde (etwa aus dem Terminal, 1200 × 62 Pixel), wird vor der Erkennung vergrößert, sodass auch kleine Buchstaben, Kyrillisch eingeschlossen, richtig gelesen werden.
- **Hilfe in der App:** Einstellungen ▸ Hilfe oder das Symbol in der Menüleiste ▸ Hilfe (⌘?).

Alle Versionen und Änderungen: [Releases](https://github.com/Toys-D/MultiRam/releases).

## Funktionen

- **Merkt sich alles, was Sie kopieren:** Text, Code, Links, Bilder und Dateien, bis zu der Anzahl an Einträgen, die Sie festlegen. Unter Einstellungen ▸ Speicher legen Sie fest, was davon gespeichert wird und wie lange.
- **Setzt für Sie ein.** Wählen Sie einen Eintrag, und er landet in der App, in der Sie gearbeitet haben; die Formatierung lässt sich dabei entfernen.
- **Suche** im gesamten Text jedes Eintrags und in seiner Notiz, ohne Unterscheidung von Groß- und Kleinschreibung; im Russischen gelten „ё“ und „е“ als ein Buchstabe. Vier Suchmodi: exakt, unscharf, reguläre Ausdrücke und gemischt; Treffer werden hervorgehoben.
- **Filter** über der Liste: Alle, Text, Bilder, Dateien. Sie gelten auch für angeheftete Einträge und springen beim Schließen des Fensters auf „Alle“ zurück.
- **Vorschau.** Leertaste oder ⌘Y öffnet den Eintrag im Seitenbereich: den vollständigen Text oder das Bild in Originalgröße. Der Seitenbereich folgt den Pfeiltasten.
- **Notizen.** Ein Feld unter der Vorschau nimmt Ihre Notiz zum Eintrag auf; **ⓘ** in der Zeile zeigt sie in einem kleinen Fenster.
- **Bilder in anderen Apps öffnen.** Unter einem Bild im Seitenbereich finden Sie Tasten für die Editoren auf Ihrem Mac: Vorschau, Photoshop, Illustrator und weitere, dazu **Mehr** mit allen passenden Apps und „Im Finder zeigen“.
- **Text aus Bildern kopieren.** Die Text-Taste neben der Stecknadel in der Zeile eines Bildes erkennt den Text darin und kopiert ihn. Die Erkennung läuft auf Ihrem Mac, ohne Internet, und bestimmt die Sprache selbst.
- **Anheften.** Heften Sie an, was Sie oft einsetzen; angeheftete Zeilen bleiben oben und sind dezent in einer Farbe Ihrer Wahl getönt. Jeder angeheftete Eintrag bekommt einen Buchstaben: ⌘ + dieser Buchstabe im Verlaufsfenster setzt ihn ein. Buchstabe, Titel und Text ändern Sie unter Einstellungen ▸ Angeheftet.
- **Mehrere Einträge als einen einsetzen.** Wählen Sie sie mit Umschalt-Klick, ⌘-Klick oder Umschalt+↑/↓ aus (Nummern zeigen die Reihenfolge) und drücken Sie den Zeilenschalter: Ihr Text wird als ein Block eingesetzt, ein Eintrag pro Zeile.
- **Räumt selbst auf.** Einträge, die älter als einen Tag, eine Woche, einen Monat, drei Monate oder ein Jahr sind, können automatisch entfernt werden; angeheftete bleiben. Der Verlauf lässt sich auch beim Beenden von MultiRam leeren.
- **Ausnahmen.** Ignorieren Sie bestimmte Apps, Datentypen oder Text, der einem Muster entspricht. ⌥-Klick auf das Symbol in der Menüleiste pausiert die Aufzeichnung, ⌥⇧-Klick überspringt nur die nächste Kopie.
- **Funktioniert in Passwortfeldern.** Dort blockiert macOS Kurzbefehle nur mit der Wahltaste, deshalb öffnet Control + Wahltaste + V den Verlauf. Ein Hinweis unter dem Symbol in der Menüleiste nennt die App, die die sichere Eingabe eingeschaltet hat.
- **Öffnet sich, wo Sie möchten:** am Zeiger, am Symbol in der Menüleiste, in der Mitte des Fensters oder des Bildschirms oder dort, wo Sie es zuletzt gelassen haben. Das Fenster bleibt immer auf dem Bildschirm.
- **Nach Ihren Wünschen.** Sortierung nach letzter oder erster Kopie oder nach Anzahl der Kopien; angeheftete Einträge oben oder unten; die letzte Kopie neben dem Symbol in der Menüleiste; App-Symbole; Tabulatoren, Zeilenumbrüche und Leerzeichen als Symbole; Start bei der Anmeldung.
- **Aktualisiert sich selbst.** Einmal am Tag fragt MultiRam bei GitHub nach der neuesten Version. **Aktualisieren** unter Einstellungen ▸ Updates installiert sie und startet MultiRam neu, oder MultiRam erledigt das selbst, während das Verlaufsfenster geschlossen ist. Ihr Verlauf verlässt Ihren Mac nie.
- **Hilfe in der App.** Einstellungen ▸ Hilfe erklärt in neun kurzen Themen, wie Sie den Verlauf öffnen, Einträge einsetzen, suchen und ansehen, Text aus einem Bild übernehmen, Einträge anheften, mehrere Einträge auf einmal einsetzen, die Aufzeichnung pausieren und MultiRam aktualisieren.
- **In Ihrer Sprache:** Englisch, Spanisch, Französisch, Deutsch, Portugiesisch, Chinesisch (vereinfacht und traditionell), Russisch und Ukrainisch.

## Unterstützte Sprachen

MultiRam und diese Seite sind vollständig in neun Sprachen übersetzt:

| Sprache | Auf Deutsch | Anleitung |
|---|---|---|
| [English](README.md) | Englisch | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | Spanisch | [Guía](docs/es/HELP.md) |
| [Français](README.fr.md) | Französisch | [Guide](docs/fr/HELP.md) |
| Deutsch | Deutsch | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | Portugiesisch (Brasilien) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | Chinesisch (vereinfacht) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | Chinesisch (traditionell) | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | Russisch | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | Ukrainisch | [Довідка](docs/uk/HELP.md) |

MultiRam folgt der Sprache von macOS oder der, die Sie unter **Einstellungen ▸ Allgemein ▸ Sprache** wählen. Verwendet Ihr Mac eine Sprache, die hier nicht aufgeführt ist, erscheint MultiRam auf Englisch.

## Installation

1. Laden Sie [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) herunter, öffnen Sie es und ziehen Sie **MultiRam** in den Ordner „Programme“.
2. Öffnen Sie MultiRam. Beim ersten Mal bittet macOS um Ihre Erlaubnis; siehe unten. Das Symbol erscheint in der Menüleiste.
3. Damit MultiRam für Sie einsetzen kann, aktivieren Sie es unter **Systemeinstellungen ▸ Datenschutz & Sicherheit ▸ Gerätesteuerung und Datenzugriff** (unter macOS 14–26: **Bedienungshilfen**). Sobald der Zugriff aktiv ist, startet MultiRam von selbst neu.

### Warum macOS beim ersten Start um Erlaubnis bittet

Meine Apps gibt es nicht im Mac App Store, und ich zahle Apple nicht die jährliche Entwicklergebühr (99 $), deshalb werden sie von Apple nicht notarisiert. macOS blockiert jede solche App beim ersten Öffnen; über die App selbst sagt das nichts Schlechtes aus. Erlauben Sie sie einmal, danach öffnet sie sich wie jede andere App.

**macOS 15 und neuer:**

1. Doppelklicken Sie im Ordner „Programme“ auf **MultiRam**. macOS meldet, dass die App nicht überprüft werden kann: Klicken Sie auf **Fertig**, nicht auf „In den Papierkorb legen“.
2. Öffnen Sie **Systemeinstellungen ▸ Datenschutz & Sicherheit**.
3. Scrollen Sie nach unten zu **Sicherheit**. Klicken Sie neben der Meldung, dass MultiRam blockiert wurde, auf **Dennoch öffnen** (die Taste bleibt nach dem Versuch etwa eine Stunde lang dort).
4. Bestätigen Sie mit Ihrem Passwort oder Touch ID und klicken Sie noch einmal auf **Dennoch öffnen**.

macOS merkt sich diese Entscheidung. Updates sind auf dieselbe Weise signiert und behalten daher sowohl diese Entscheidung als auch die Berechtigung zum Einsetzen.

**Oder im Terminal**, unter jeder Version: `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` entfernt die Markierung „aus dem Internet geladen“, und MultiRam öffnet sich ohne Warnung.

### Aktualisieren

Öffnen Sie **Einstellungen ▸ Updates** und klicken Sie auf **Aktualisieren**, oder lassen Sie **Updates automatisch installieren** eingeschaltet, dann aktualisiert sich MultiRam selbst, während das Verlaufsfenster geschlossen ist. Lässt sich ein Update nicht installieren, nennt der Bereich den Grund und bietet **Versionsseite öffnen** an: Laden Sie dort MultiRam.dmg herunter und ziehen Sie MultiRam in den Ordner „Programme“, wobei Sie die alte Version ersetzen.

Versionen 1.9.7 und älter können sich nicht selbst aktualisieren: Installieren Sie 1.9.8 einmal aus dem DMG, danach kommen Updates aus der App.

## Bedienung

Hier die Kurzfassung; die **[Anleitung](docs/de/HELP.md)** zeigt jeden Schritt mit Bildern und erklärt alle Einstellungen und Antworten auf häufige Fragen.

- **Öffnen:** Wahltaste + V, in Passwortfeldern Control + Wahltaste + V, oder das MultiRam-Symbol in der Menüleiste ▸ Verlauf anzeigen. Halten Sie die Wahltaste gedrückt und drücken Sie erneut V, um in der Liste nach unten zu gehen; lassen Sie die Wahltaste los, um den Eintrag einzusetzen.
- **Einsetzen:** Klicken Sie auf einen Eintrag oder drücken Sie den Zeilenschalter. ⌥ kopiert nur, ohne einzusetzen, ⇧⌘ setzt ohne Formatierung ein.
- **Finden:** Einfach lostippen. Die Filter über der Liste beschränken sie auf Text, Bilder oder Dateien.
- **Ansehen:** Leertaste (bei leerem Suchfeld) oder ⌘Y, oder der Pfeil am rechten Rand einer Zeile. ↑/↓ bewegen die Vorschau durch die Liste.
- **Notiz:** Öffnen Sie die Vorschau und tippen Sie unten in das Feld **Notiz …**. Zeilenschalter oder Esc beendet sie.
- **Anheften:** die Stecknadel-Taste in einer Zeile oder ⌥P. Einen Eintrag löschen Sie mit ⌥⌫. ⌘ + Buchstabe eines angehefteten Eintrags setzt ihn ein.
- **Mehrere auf einmal:** Umschalt-Klick auf einen Eintrag, dann Umschalt-Klick auf einen anderen wählt alles dazwischen aus; oder ⌘-Klick, oder Umschalt+↑/↓. Dann der Zeilenschalter.
- **Text aus einem Bild:** die Text-Taste neben der Stecknadel in der Zeile eines Bildes. Ein Häkchen bedeutet, dass der Text in der Zwischenablage ist; eine Sanduhr, dass die Erkennungsmodelle noch geladen werden.
- **Aufzeichnung pausieren:** ⌥-Klick auf das Symbol in der Menüleiste; ⌥⇧-Klick überspringt nur die nächste Kopie.
- **Hilfe:** das Symbol in der Menüleiste ▸ Hilfe (⌘?) oder Einstellungen ▸ Hilfe.
- **Einstellungen:** ⌘, im Verlaufsfenster oder das Symbol in der Menüleiste ▸ Einstellungen. Die Bereiche links: Allgemein, Tastaturkurzbefehle, Verlaufsfenster, Menüleiste, Speicher, Angeheftet, Ignorieren, Datenschutz, Updates, Hilfe und Über.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Einstellungen mit Seitenleiste und Suche: der Bereich „Verlaufsfenster“"> | <img src="images/en/help.jpg" alt="Der Bereich „Hilfe“ in den Einstellungen: kurze Themen zur Bedienung von MultiRam"> |
| **Einstellungen:** Seitenleiste mit Suche, Änderungen wirken sofort | **Hilfe** in der App, in neun Themen |

<img src="images/en/about.jpg" alt="Der Bereich „Über“ in den Einstellungen: Entwickler, Kontakt und Unterstützung">

## Projekt unterstützen

MultiRam History ist kostenlos. Ich entwickle es allein, in meiner Freizeit, weil Kopieren und Einsetzen auf dem Mac einen ordentlichen Verlauf verdient. Wenn es Ihnen nützt und Sie es sich leisten können, unterstützen Sie es mit einem beliebigen Betrag: So kann ich mehr Zeit hineinstecken. Ich wäre Ihnen sehr dankbar.

[![Über PayPal unterstützen](https://img.shields.io/badge/Unterst%C3%BCtzen-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Über PayPal unterstützen](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · Die Unterstützung ist freiwillig; in der App hängt nichts davon ab.

## Kontakt

Fehler, Fragen, Ideen: **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**, oder eröffnen Sie ein [Issue](https://github.com/Toys-D/MultiRam/issues). Ich freue mich über jedes Gespräch und jeden Hinweis, wie sich die App verbessern lässt.

## Lizenz

MultiRam History ist kostenlos: Sie dürfen es zu Hause und bei der Arbeit nutzen und das Original-DMG weitergeben. Ändern, Reverse Engineering und Verkaufen sind nicht erlaubt. Teile davon basieren auf [Maccy](https://github.com/p0deje/Maccy) von Alex Rodionov und werden unter der MIT-Lizenz verwendet. Siehe [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
