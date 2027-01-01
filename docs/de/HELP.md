# MultiRam History: Anleitung

[English](../en/HELP.md) · [Русский](../ru/HELP.md) · [Español](../es/HELP.md) · [Français](../fr/HELP.md) · **Deutsch** · [Português](../pt-BR/HELP.md) · [简体中文](../zh-Hans/HELP.md) · [繁體中文](../zh-Hant/HELP.md) · [Українська](../uk/HELP.md)

MultiRam History merkt sich, was Sie auf Ihrem Mac kopieren: Text, Links, Code, Bilder und Dateien. Später öffnen Sie den Verlauf mit einem Kurzbefehl, finden, was Sie brauchen, und setzen es dort ein, wo Sie gerade arbeiten. Diese Anleitung beschreibt Version 1.9.14. ← [Zurück zur Hauptseite](../../README.de.md)

## Inhalt

1. [Installation und erster Start](#1-installation-und-erster-start)
2. [MultiRam das Einsetzen erlauben](#2-multiram-das-einsetzen-erlauben)
3. [Den Verlauf öffnen](#3-den-verlauf-öffnen)
4. [Einen Eintrag einsetzen](#4-einen-eintrag-einsetzen)
5. [Suchen](#5-suchen)
6. [Filter](#6-filter)
7. [Einen Eintrag im Seitenbereich ansehen](#7-einen-eintrag-im-seitenbereich-ansehen)
8. [Notizen](#8-notizen)
9. [Text aus einem Bild](#9-text-aus-einem-bild)
10. [Angeheftete Einträge](#10-angeheftete-einträge)
11. [Mehrere Einträge auf einmal](#11-mehrere-einträge-auf-einmal)
12. [Einträge löschen und den Verlauf leeren](#12-einträge-löschen-und-den-verlauf-leeren)
13. [Aufzeichnung pausieren und Dinge aus dem Verlauf heraushalten](#13-aufzeichnung-pausieren-und-dinge-aus-dem-verlauf-heraushalten)
14. [Das Symbol in der Menüleiste](#14-das-symbol-in-der-menüleiste)
15. [Die Einstellungen, Bereich für Bereich](#15-die-einstellungen-bereich-für-bereich)
16. [Updates](#16-updates)
17. [Tastaturkurzbefehle](#17-tastaturkurzbefehle)
18. [Fragen und Antworten](#18-fragen-und-antworten)

## 1. Installation und erster Start

1. Laden Sie [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg) herunter.
2. Öffnen Sie es und ziehen Sie **MultiRam** in den Ordner **Programme**.
3. Öffnen Sie MultiRam im Ordner „Programme“. Das MultiRam-Symbol erscheint oben in der Menüleiste; es gibt kein Symbol im Dock und kein Hauptfenster.

**Wenn macOS meldet, dass die App nicht überprüft werden kann.** MultiRam gibt es nicht im Mac App Store, daher hat Apple die App nicht notarisiert, und macOS hält sie beim ersten Start an. Über die App selbst sagt das nichts Schlechtes aus. Erlauben Sie sie einmal:

1. Klicken Sie in der Warnung auf **Fertig** (nicht auf „In den Papierkorb legen“).
2. Öffnen Sie **Systemeinstellungen ▸ Datenschutz & Sicherheit** und scrollen Sie nach unten zu **Sicherheit**.
3. Klicken Sie neben der Meldung zu MultiRam auf **Dennoch öffnen**. Die Taste bleibt nach dem Versuch etwa eine Stunde lang dort.
4. Bestätigen Sie mit Ihrem Passwort oder Touch ID und klicken Sie noch einmal auf **Dennoch öffnen**.

Oder führen Sie im Terminal `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` aus. macOS merkt sich die Entscheidung, und Updates behalten sie.

**Damit MultiRam mit Ihrem Mac startet**, aktivieren Sie **Beim Anmelden starten** unter Einstellungen ▸ Allgemein.

## 2. MultiRam das Einsetzen erlauben

MultiRam setzt ein, indem es für Sie ⌘V in der App drückt, in der Sie gearbeitet haben. macOS erlaubt das nur Apps, die Sie in einem eigenen Datenschutzbereich freigegeben haben. Ohne diese Berechtigung kopiert MultiRam den Eintrag trotzdem, und Sie setzen ihn selbst mit ⌘V ein.

1. Öffnen Sie in MultiRam **Einstellungen ▸ Allgemein**. Die erste Karte, **In Apps einsetzen**, zeigt **Erlaubt** oder **Nicht erlaubt**.
2. Klicken Sie auf **Erlauben …**. MultiRam öffnet die richtige Stelle in den Systemeinstellungen:
   - macOS 27: **Systemeinstellungen ▸ Datenschutz & Sicherheit ▸ Gerätesteuerung und Datenzugriff**;
   - macOS 14–26: **Systemeinstellungen ▸ Datenschutz & Sicherheit ▸ Bedienungshilfen**.
3. Schalten Sie den Schalter neben **MultiRam** ein. Steht MultiRam nicht in der Liste, klicken Sie auf **+**, wählen Sie **MultiRam** im Ordner „Programme“ aus und schalten Sie es ein.
4. MultiRam startet von selbst neu und beginnt einzusetzen. Zeigt die Karte **Neustart nötig**, klicken Sie auf **Neu starten**.

<img src="../../images/en/settings-general.jpg" alt="Einstellungen ▸ Allgemein: In Apps einsetzen, Beim Anmelden starten, Sprache, Verhalten und Suchmodus" width="800">

**Nach einem Update ist der Schalter an, aber das Einsetzen funktioniert nicht?** Wählen Sie MultiRam in der Liste aus, entfernen Sie es mit **−**, fügen Sie es mit **+** wieder hinzu und schalten Sie es ein. Das ist selten nötig: Updates sind auf dieselbe Weise signiert und behalten die Berechtigung.

## 3. Den Verlauf öffnen

- Drücken Sie **Wahltaste + V** (⌥V). Das Verlaufsfenster öffnet sich am Cursor.
- In einem **Passwortfeld** blockiert macOS Kurzbefehle nur mit der Wahltaste. Drücken Sie dort **Control + Wahltaste + V** (⌃⌥V). Solange ⌥V blockiert ist, erscheint ein kleines Schloss auf dem Symbol in der Menüleiste, und ein paar Sekunden lang nennt ein Hinweis darunter die App, die die sichere Eingabe eingeschaltet hat.
- Oder klicken Sie auf das **MultiRam-Symbol** in der Menüleiste und wählen Sie **Verlauf anzeigen**.
- **Schnellauswahl:** Halten Sie die Wahltaste gedrückt und drücken Sie immer wieder V, um in der Liste nach unten zu gehen; lassen Sie die Wahltaste los, um den ausgewählten Eintrag einzusetzen.

Beide Kurzbefehle lassen sich unter Einstellungen ▸ Tastaturkurzbefehle ändern. Wo sich das Fenster öffnet (am Cursor, am Symbol in der Menüleiste, in der Mitte des Fensters oder des Bildschirms oder dort, wo Sie es zuletzt gelassen haben), legen Sie unter Einstellungen ▸ Verlaufsfenster fest. Das Fenster bleibt immer auf dem Bildschirm.

<img src="../../images/en/popup.jpg" alt="Das Verlaufsfenster: oben Suchfeld und Filter, dann angeheftete Einträge, dann die neuesten Kopien" width="700">

Was Sie von oben nach unten sehen:

- das **Suchfeld** und die **Papierkorb**-Taste, die den Verlauf leert;
- die **Filter**: Alle, Text, Bilder, Dateien;
- **angeheftete** Einträge, dezent getönt;
- alles Übrige, die neueste Kopie oben. Text zeigt bis zu vier Zeilen, Bilder eine Miniatur, Dateien ihren Pfad.

Rechts in jeder Zeile stehen ihre Tasten: **Text aus Bild** (nur bei Bildern), die **Stecknadel** und der **Pfeil ▸**, der den Seitenbereich öffnet. Ein Eintrag mit Notiz hat außerdem **ⓘ**.

Zum Schließen des Fensters drücken Sie **Esc** oder klicken irgendwo daneben.

## 4. Einen Eintrag einsetzen

1. Öffnen Sie den Verlauf.
2. Klicken Sie auf den Eintrag, oder wählen Sie ihn mit ↑/↓ aus und drücken Sie den **Zeilenschalter**.
3. Das Fenster schließt sich, und der Eintrag wird in die App eingesetzt, in der Sie gearbeitet haben.

Mit Sondertasten:

- **⌥ + Klick oder ⌥-Zeilenschalter** kopiert den Eintrag nur; setzen Sie ihn selbst mit ⌘V ein.
- **⇧⌘ + Klick oder ⇧⌘-Zeilenschalter** setzt ihn **ohne Formatierung** ein (reiner Text, ohne Schriften und Farben).
- **⌘ + Buchstabe eines angehefteten Eintrags** setzt diesen Eintrag sofort ein (siehe [Angeheftete Einträge](#10-angeheftete-einträge)).

Diese Rollen lassen sich unter Einstellungen ▸ Allgemein ▸ Verhalten tauschen: Schalten Sie **Automatisch einsetzen** aus, damit ein Klick nur kopiert, oder schalten Sie **Ohne Formatierung einsetzen** ein, um immer reinen Text einzusetzen.

Wenn nichts eingesetzt wird, lesen Sie [MultiRam das Einsetzen erlauben](#2-multiram-das-einsetzen-erlauben).

## 5. Suchen

Tippen Sie einfach los, sobald sich das Fenster öffnet: Der Text landet im Suchfeld, und die Liste schrumpft auf die passenden Einträge.

<img src="../../images/en/search.jpg" alt="Suche: Die Treffer sind in den gefundenen Einträgen hervorgehoben" width="700">

- Die Suche durchsucht den **gesamten Text** jedes Eintrags (bis zu 100.000 Zeichen), nicht nur die sichtbaren Zeilen. Steht das Wort weiter unten, als die Zeile zeigt, wird der Eintrag ohne Hervorhebung gefunden.
- Sie durchsucht auch die **Notizen**.
- Groß- und Kleinschreibung spielen keine Rolle, und im Russischen gelten „ё“ und „е“ als ein Buchstabe.
- Auch in Bildern erkannter Text wird durchsucht, sodass sich ein Bildschirmfoto über die Wörter darauf finden lässt.
- Um die Suche zu leeren, löschen Sie ihren Text. **Esc** schließt das Fenster.

**Suchmodi** (Einstellungen ▸ Allgemein ▸ Suche):

| Modus | Was er findet |
|---|---|
| **Exakt** | den Text genau so, wie er getippt wurde, an beliebiger Stelle im Eintrag. Die Standardeinstellung. |
| **Unscharf** | ähnliche Treffer, auch mit Tippfehler oder fehlenden Buchstaben. Notizen werden in diesem Modus nicht durchsucht. |
| **Reguläre Ausdrücke** | ein Muster, zum Beispiel `^https?://` für Links oder `\d{4}` für vier Ziffern hintereinander. |
| **Gemischt** | erst exakt, dann reguläre Ausdrücke, dann unscharf, bis etwas gefunden wird. |

Wie Treffer hervorgehoben werden (Fett, Farbe, Kursiv oder Unterstrichen), legen Sie unter Einstellungen ▸ Verlaufsfenster fest.

## 6. Filter

Die Tasten über der Liste zeigen nur eine Art von Einträgen:

- **Alle**: alles;
- **Text**: Text, Links und Code;
- **Bilder**: Bilder und Bildschirmfotos;
- **Dateien**: im Finder kopierte Dateien.

<img src="../../images/en/images.jpg" alt="Der Filter „Bilder“: Nur Bilder werden aufgelistet" width="700">

Filter gelten auch für angeheftete Einträge und lassen sich mit der Suche kombinieren. Wenn sich das Fenster schließt, springt der Filter auf „Alle“ zurück.

Gibt es von einer Art noch nichts, sagt der Filter das, zum Beispiel **Noch keine Dateien im Verlauf**. Das Fenster behält beim Wechseln der Filter seine Größe, sodass Kopfzeile und Tasten unter der Maus bleiben.

<img src="../../images/en/empty-filter.jpg" alt="Ein leerer Filter: Noch keine Dateien im Verlauf" width="700">

## 7. Einen Eintrag im Seitenbereich ansehen

Langer Text wird in der Liste auf vier Zeilen gekürzt, und Bilder sind klein. So sehen Sie den ganzen Eintrag:

- Drücken Sie die **Leertaste** (bei leerem Suchfeld) oder **⌘Y**, oder
- klicken Sie auf den **Pfeil ▸** am rechten Rand der Zeile.

Neben der Liste öffnet sich der Seitenbereich mit dem ganzen Text oder dem Bild in Originalgröße. Drücken Sie erneut die Leertaste, ⌘Y oder den Pfeil (jetzt ◂), um ihn zu schließen.

<img src="../../images/en/preview.jpg" alt="Der Seitenbereich mit einem Bild und Tasten der Apps, die es öffnen können" width="900">

- **Der Seitenbereich folgt der Auswahl.** Bewegen Sie sich mit ↑/↓, Home/End oder Umschalt+Pfeiltasten, und er zeigt jeden Eintrag, den Sie erreichen. Wenn Sie eine Suche tippen, springt er zum ersten Treffer.
- **Die Maus wechselt ihn nicht.** Fährt der Zeiger über andere Zeilen, bleibt der Seitenbereich, wie er ist, sodass Sie ihn ungehindert erreichen.
- **Das Fenster bleibt ruhig.** Der Seitenbereich behält die Breite, mit der er sich geöffnet hat; jeder Eintrag wird darin eingepasst.

**Ein Bild in einer anderen App öffnen.** Unter einem Bild finden Sie Tasten für die Editoren und Betrachter auf Ihrem Mac: zuerst Ihre Standard-App, dann die zuletzt verwendeten (Vorschau, Photoshop, Illustrator und weitere). Das Menü **Mehr** listet die übrigen Editoren, **Alle Anwendungen**, **Andere Anwendung …** zur Wahl einer beliebigen App und **Im Finder zeigen**. Die App erhält eine schreibgeschützte Kopie des Bildes mit den Originaldaten; die Kopie wird nach einem Tag und beim Leeren des Verlaufs gelöscht.

## 8. Notizen

Eine Notiz ist Ihr eigener Text zu einem Eintrag: warum Sie ihn aufbewahren, woher er stammt, was damit zu tun ist. Das hilft bei WLAN-Passwörtern, Befehlen, Adressen und Bildschirmfotos, die sich später schwer auseinanderhalten lassen.

**Eine Notiz schreiben**

1. Öffnen Sie den Eintrag im Seitenbereich (Leertaste, ⌘Y oder der Pfeil ▸). Jeder Eintrag hat den Pfeil, auch ein kurzer einzeiliger.
2. Klicken Sie unten im Seitenbereich in das Feld **Notiz …**.
3. Tippen Sie. Die Notiz speichert sich beim Tippen von selbst.
4. Drücken Sie den **Zeilenschalter** oder **Esc**, um sie zu beenden. Das Fenster bleibt offen, und nichts wird eingesetzt. Für eine neue Zeile in der Notiz drücken Sie **Umschalt-Zeilenschalter**.

<img src="../../images/en/note.jpg" alt="Eine Notiz im Feld „Notiz …“ unter einer Checkliste" width="900">

**Eine Notiz lesen**

Ein Eintrag mit Notiz zeigt **ⓘ** in seiner Zeile. Klicken Sie darauf oder halten Sie den Zeiger darüber: Die Notiz erscheint in einem kleinen Fenster, ohne dass sich der Seitenbereich öffnet. Bewegen Sie den Zeiger weg, verschwindet sie wieder.

<img src="../../images/en/note-popover.jpg" alt="Das ⓘ in der Zeile zeigt die Notiz in einem kleinen Fenster" width="700">

**Gut zu wissen**

- Die Suche findet Einträge über ihre Notizen (in jedem Modus außer „Unscharf“).
- Eine Notiz wird **nicht** mit dem Eintrag **eingesetzt**: Sie erhalten genau das, was Sie kopiert haben.
- Kopieren Sie denselben Text erneut, behält der Eintrag seine Notiz.
- Um eine Notiz zu ändern, öffnen Sie den Seitenbereich und bearbeiten sie; um sie zu entfernen, löschen Sie ihren Text. Wird ein Eintrag gelöscht, verschwindet seine Notiz mit ihm.

## 9. Text aus einem Bild

MultiRam kann den Text in einem Bild lesen: ein Bildschirmfoto einer Fehlermeldung, ein Foto eines Dokuments, eine Zeile aus dem Terminal.

1. Suchen Sie das Bild im Verlauf (der Filter **Bilder** hilft dabei).
2. Klicken Sie in seiner Zeile auf die **Text-Taste** links neben der Stecknadel.
3. Erscheint ein **Häkchen**, ist der Text in der Zwischenablage und als neuer Eintrag im Verlauf. Setzen Sie ihn mit ⌘V ein, wo Sie möchten.

<img src="../../images/en/ocr.jpg" alt="Der erkannte Text wird kopiert und erscheint oben als neuer Eintrag" width="700">

Was die Taste zeigt:

| Symbol | Bedeutung |
|---|---|
| ein drehender Indikator | der Text wird erkannt |
| ein Häkchen | fertig: Der Text ist kopiert |
| ein Textsymbol mit kleinem Kreuz | im Bild wurde kein Text gefunden |
| eine **Sanduhr** | macOS lädt noch die Erkennungsmodelle: siehe unten |

**Die Sanduhr.** Nach einem Update von MultiRam oder macOS bereitet macOS seine Modelle für die Texterkennung einmal vor; das dauert nach dem Start von MultiRam bis zu einer Minute. Klicken Sie in dieser Zeit auf die Taste, zeigt sie eine Sanduhr mit dem Hinweis *Modelle für die Texterkennung werden geladen …* und wartet; sobald die Modelle bereit sind, erkennt sie den Text von selbst. Danach dauert die Erkennung nur einen Sekundenbruchteil. Löscht macOS die Modelle aus dem Cache, stellt MultiRam sie ohne Wartezeit aus der eigenen Kopie wieder her.

Gut zu wissen:

- Die Erkennung läuft **auf Ihrem Mac**, ohne Internet. Nichts wird irgendwohin gesendet.
- Die Sprache wird automatisch erkannt: lateinische, kyrillische, chinesische und weitere Schriften, die macOS unterstützt.
- Die Zeilen kommen in Lesereihenfolge heraus, und Zeichen wie `@`, `/` oder `_` bleiben, wie sie sind, sodass Code und Terminalbefehle brauchbar bleiben.
- Kleine und **schmale** Bilder, etwa eine einzelne Zeile aus dem Terminal, werden vor der Erkennung vergrößert, damit kleine Buchstaben genauer gelesen werden.
- Sinnlose Buchstabenfolgen in einer Schrift mit fester Zeichenbreite können trotzdem fehlerhaft gelesen werden: Prüfen Sie ein Passwort, bevor Sie es verwenden.

## 10. Angeheftete Einträge

Heften Sie an, was Sie oft einsetzen: eine Adresse, eine Signatur, eine Antwortvorlage. Angeheftete Einträge bleiben oben (oder unten, wenn Sie das wählen), werden nie automatisch gelöscht und sind dezent getönt.

- **Anheften oder lösen:** Klicken Sie auf die **Stecknadel** in der Zeile, oder wählen Sie den Eintrag aus und drücken Sie **⌥P**.
- **Einen angehefteten Eintrag sofort einsetzen:** Jeder angeheftete Eintrag bekommt einen Buchstaben; drücken Sie im Verlaufsfenster **⌘ + diesen Buchstaben**.
- **Umbenennen, Buchstaben oder Text ändern:** Einstellungen ▸ Angeheftet. Doppelklicken Sie auf eine Zelle, tippen Sie den neuen Wert und drücken Sie den Zeilenschalter. Nur einfacher Text lässt sich bearbeiten; bei Bildern und Dateien bleibt der Inhalt, wie er ist.

<img src="../../images/en/settings-pins.jpg" alt="Einstellungen ▸ Angeheftet: Taste, Titel und Inhalt jedes angehefteten Eintrags" width="800">

Wo angeheftete Einträge stehen und in welcher Farbe sie getönt sind, legen Sie unter Einstellungen ▸ Verlaufsfenster fest.

## 11. Mehrere Einträge auf einmal

Mehrere Texteinträge lassen sich als ein Block einsetzen, ein Eintrag pro Zeile: zum Beispiel ein Name, eine Telefonnummer und eine Adresse, die Sie einzeln kopiert haben.

**Einen Bereich mit Umschalt-Klick auswählen**

1. **Umschalt-Klick** auf den ersten Eintrag. Nur dieser Eintrag ist ausgewählt; er wird zum Anfang.
2. **Umschalt-Klick** auf einen anderen Eintrag darüber oder darunter. Alles dazwischen wird ausgewählt und von oben nach unten nummeriert.
3. Drücken Sie den **Zeilenschalter**: Ihr Text wird als ein Block eingesetzt.

<img src="../../images/en/merge.jpg" alt="Drei Einträge mit Umschalt-Klick ausgewählt, nummeriert mit 1, 2 und 3" width="700">

**Andere Wege**

- **⌘-Klick** fügt einzelne Einträge in beliebiger Reihenfolge hinzu oder entfernt sie; die Nummern zeigen die Reihenfolge beim Einsetzen.
- **Umschalt + ↑/↓** erweitert die Auswahl vom aktuellen Eintrag aus.
- Ein Bereich, der mit ⌘-Klick oder Umschalt+Pfeiltasten begonnen wurde, lässt sich mit Umschalt-Klick fortsetzen.

Umschalt-Klick setzt nichts ein und schließt das Fenster nicht. Bilder und Dateien in der Auswahl werden beim Einsetzen übersprungen.

## 12. Einträge löschen und den Verlauf leeren

- **Einen Eintrag löschen:** Wählen Sie ihn aus und drücken Sie **⌥⌫** (Wahltaste + Rückschritttaste).
- **Den Verlauf leeren:** Klicken Sie auf die **Papierkorb**-Taste neben dem Suchfeld und bestätigen Sie. Angeheftete Einträge bleiben. Halten Sie beim Klicken **⇧** gedrückt, um alles zu leeren, angeheftete Einträge eingeschlossen.
- **Automatisch leeren:** Einstellungen ▸ Speicher ▸ **Einträge behalten**: für immer, 1 Tag, 1 Woche, 1 Monat, 3 Monate oder 1 Jahr. Ältere, nicht angeheftete Einträge werden beim Start, jede Stunde und beim Ändern dieser Einstellung gelöscht.
- **Beim Beenden leeren:** Einstellungen ▸ Datenschutz ▸ **Verlauf beim Beenden leeren**. Ist **Auch die Systemzwischenablage leeren** eingeschaltet, wird beim Leeren des Verlaufs zusätzlich die aktuelle Zwischenablage geleert.

Löschen lässt sich nicht rückgängig machen.

## 13. Aufzeichnung pausieren und Dinge aus dem Verlauf heraushalten

**Pausieren.** **⌥-Klick** (Klick mit gedrückter Wahltaste) auf das MultiRam-Symbol in der Menüleiste: Die Aufzeichnung stoppt, bis Sie erneut mit ⌥ darauf klicken. **⌥⇧-Klick** überspringt nur die nächste Kopie, praktisch, bevor Sie ein Passwort kopieren.

**Ausnahmen** (Einstellungen ▸ Ignorieren), für alles, was nie aufgezeichnet werden soll:

- **Anwendungen:** Kopien aus den aufgeführten Apps werden ignoriert. Oder aktivieren Sie **Alle Anwendungen außer den aufgelisteten ignorieren**.
- **Pasteboard-Typen:** Manche Apps, darunter Passwortmanager, kennzeichnen ihre Kopien mit besonderen Typen. Einige sind schon voreingestellt; Sie können eigene hinzufügen oder auf **Zurücksetzen** klicken.
- **Reguläre Ausdrücke:** Text, der einem Muster entspricht, wird nicht aufgezeichnet, zum Beispiel Kartennummern.

**Was gespeichert wird**, wählen Sie unter Einstellungen ▸ Speicher ▸ **Sichern**: Dateien, Bilder, Text.

Ihr Verlauf wird nur auf Ihrem Mac gespeichert und nie irgendwohin gesendet.

## 14. Das Symbol in der Menüleiste

Klicken Sie auf das MultiRam-Symbol in der Menüleiste, um sein Menü zu öffnen:

- **Verlauf anzeigen**: öffnet das Verlaufsfenster;
- **Einstellungen …** (⌘,);
- **Hilfe** (⌘?): öffnet Einstellungen ▸ Hilfe;
- **Nach Updates suchen …**: fragt bei GitHub nach einer neuen Version. Gibt es eine, bietet ein Fenster **Aktualisieren** an; wenn nicht, erfahren Sie, dass Sie die neueste Version haben;
- **Über**, **Beenden**.

<img src="../../images/en/menu.jpg" alt="Das Menü des MultiRam-Symbols in der Menüleiste" width="500">

⌥-Klick pausiert die Aufzeichnung (siehe oben). Ein kleines Schloss auf dem Symbol bedeutet, dass die sichere Eingabe aktiv und ⌥V blockiert ist; verwenden Sie dann ⌃⌥V oder klicken Sie auf das Symbol. Wie das Symbol aussieht oder ob es ausgeblendet wird, legen Sie unter Einstellungen ▸ Menüleiste fest.

## 15. Die Einstellungen, Bereich für Bereich

Öffnen Sie die Einstellungen mit **⌘,** im Verlaufsfenster oder über das Symbol in der Menüleiste ▸ **Einstellungen …**. Die Bereiche stehen links; das **Suchfeld** darüber findet einen Bereich über den Namen jeder Einstellung darin. Änderungen wirken sofort.

### Allgemein

<img src="../../images/en/settings-general.jpg" alt="Einstellungen ▸ Allgemein" width="800">

- **In Apps einsetzen:** ob MultiRam einsetzen darf, mit einer Taste, um es zu erlauben ([Details](#2-multiram-das-einsetzen-erlauben)).
- **Beim Anmelden starten.**
- **Sprache:** Wie macOS oder eine von neun Sprachen. Die neue Sprache gilt nach einem Neustart; klicken Sie auf **Jetzt neu starten**.
- **Verhalten:** **Automatisch einsetzen** und **Ohne Formatierung einsetzen**. Der Hinweis darunter zeigt, welche Sondertaste kopiert, einsetzt oder ohne Formatierung einsetzt.
- **Suche:** Exakt, Unscharf, Reguläre Ausdrücke oder Gemischt ([Suchen](#5-suchen)).
- **Mitteilungen und Töne:** öffnet die macOS-Einstellungen für die Mitteilungen von MultiRam.

### Tastaturkurzbefehle

<img src="../../images/en/settings-shortcuts.jpg" alt="Einstellungen ▸ Tastaturkurzbefehle" width="800">

- **Öffnen:** öffnet den Verlauf; standardmäßig ⌥V.
- **Ersatz:** ein zweiter Kurzbefehl, der auch in Passwortfeldern funktioniert; standardmäßig ⌃⌥V.
- **Anheften:** ⌥P. **Löschen:** ⌥⌫.

Klicken Sie in ein Feld und drücken Sie die neue Kombination. Bei einem Kurzbefehl nur mit ⌥ erscheint eine Warnung, weil er in Passwortfeldern nicht funktioniert.

### Verlaufsfenster

<img src="../../images/en/settings.jpg" alt="Einstellungen ▸ Verlaufsfenster" width="800">

- **Position des Popup-Fensters:** Mauszeiger, Menüleistensymbol, Fenstermitte, Bildschirmmitte oder Letzte Position (mit **Position zurücksetzen**) sowie der Bildschirm.
- **Angeheftete Einträge:** Oben oder Unten.
- **Bildhöhe:** die Höhe der Bildminiaturen in der Liste.
- **Übereinstimmungen hervorheben:** Fett, Farbe, Kursiv oder Unterstrichen.
- **Suchfeld anzeigen:** Immer oder nur Während der Suche. **Titel neben dem Suchfeld anzeigen.**
- **Anwendungssymbole anzeigen:** das Symbol der App, aus der ein Eintrag kopiert wurde.
- **Sondersymbole anzeigen:** Zeilenumbrüche, Tabulatoren sowie Leerzeichen am Anfang und Ende werden als ⏎, ⇥ und · angezeigt.
- **Angeheftete Einträge hervorheben:** die Tönung angehefteter Zeilen; die Pfeiltaste stellt die Logofarbe wieder her.

### Menüleiste

<img src="../../images/en/settings-menu-bar.jpg" alt="Einstellungen ▸ Menüleiste" width="800">

- **In Menüleiste anzeigen:** das Aussehen des Symbols oder gar kein Symbol. Ist das Symbol ausgeblendet, öffnen Sie den Verlauf mit dem Kurzbefehl und darin die Einstellungen mit ⌘,.
- **Letzten Eintrag neben Menüleistensymbol anzeigen.**

### Speicher

<img src="../../images/en/settings-storage.jpg" alt="Einstellungen ▸ Speicher" width="800">

- **Sichern:** Dateien, Bilder, Text: welche Arten von Kopien gespeichert werden.
- **Verlauf:** wie viele Einträge behalten werden und wie viel Platz der Verlauf gerade belegt.
- **Sortieren:** Zeitpunkt der letzten Kopie, Zeitpunkt der ersten Kopie oder Anzahl der Kopien.
- **Einträge behalten:** für immer oder 1 Tag … 1 Jahr; ältere, nicht angeheftete Einträge werden automatisch gelöscht.
- **Arbeitsspeicher sparen:** Bilder und Texte bleiben auf der Festplatte und werden bei Bedarf gelesen, sodass MultiRam weniger Arbeitsspeicher braucht. Am nützlichsten bei Hunderten von Einträgen. Standardmäßig ausgeschaltet.

### Angeheftet

Eine Tabelle der angehefteten Einträge: **Taste** (der Buchstabe für ⌘ + Buchstabe), **Titel** und **Inhalt**. Doppelklicken Sie auf eine Zelle, um sie zu bearbeiten ([Angeheftete Einträge](#10-angeheftete-einträge)).

### Ignorieren

<img src="../../images/en/settings-ignore.jpg" alt="Einstellungen ▸ Ignorieren" width="800">

Drei Tabs: **Anwendungen**, **Pasteboard-Typen**, **Reguläre Ausdrücke** ([Details](#13-aufzeichnung-pausieren-und-dinge-aus-dem-verlauf-heraushalten)).

### Datenschutz

<img src="../../images/en/settings-privacy.jpg" alt="Einstellungen ▸ Datenschutz" width="800">

- **Deaktivieren:** pausiert die Aufzeichnung. Die Befehle darunter tun dasselbe aus einem Skript: `defaults write local.multiram.MultiRam ignoreEvents true` pausiert, `false` setzt fort; `ignoreOnlyNextEvent true` überspringt eine Kopie.
- **Verlauf beim Beenden leeren** und **Auch die Systemzwischenablage leeren.**

### Updates

<img src="../../images/en/settings-updates.jpg" alt="Einstellungen ▸ Updates" width="800">

- Die installierte Version mit Build-Nummer und **Zuletzt geprüft** mit dem Zeitpunkt der letzten Prüfung. **Jetzt prüfen** fragt sofort bei GitHub nach.
- Ist eine neue Version erschienen: **MultiRam … ist verfügbar**, dazu **Neuerungen** (die Versionsseite) und **Aktualisieren**. Während der Arbeit zeigt der Bereich **Wird geladen … %**, **Download wird geprüft …** und **Wird installiert …**; danach startet MultiRam in der neuen Version neu.
- Schlägt es fehl: **Das Update wurde nicht installiert**, der Grund und **Versionsseite öffnen**. Ist die neue Version installiert, aber MultiRam konnte nicht neu starten: **MultiRam neu starten**.
- **Automatisch nach Updates suchen:** einmal am Tag.
- **Updates automatisch installieren** (standardmäßig an): Nach der täglichen Prüfung installiert MultiRam eine neue Version selbst, aber nur, während das Verlaufsfenster geschlossen ist.

Mehr unter [Updates](#16-updates).

### Hilfe

Neun kurze Themen zu den wichtigsten Aufgaben; das Symbol in der Menüleiste ▸ Hilfe (⌘?) öffnet diesen Bereich.

<img src="../../images/en/help.jpg" alt="Einstellungen ▸ Hilfe" width="800">

### Über

Version, Entwickler, Lizenz, Links zum Repository und zu den Versionen, Kontakt und die Karte zur Unterstützung.

<img src="../../images/en/about.jpg" alt="Einstellungen ▸ Über" width="800">

## 16. Updates

Einmal am Tag fragt MultiRam bei GitHub nach der Nummer der neuesten Version. Abgefragt wird nur die Versionsnummer; Ihr Verlauf verlässt Ihren Mac nie. Um sofort zu prüfen, klicken Sie auf das MultiRam-Symbol in der Menüleiste und wählen Sie **Nach Updates suchen …**, oder öffnen Sie Einstellungen ▸ Updates und klicken Sie auf **Jetzt prüfen**. Um die tägliche Prüfung abzustellen, schalten Sie **Automatisch nach Updates suchen** aus.

**Ein Update installieren.** Öffnen Sie Einstellungen ▸ Updates und klicken Sie auf **Aktualisieren**. Findet die tägliche Prüfung eine neue Version, bietet zusätzlich ein Fenster **Aktualisieren**, **Später** und **Diese Version überspringen** an; **Aktualisieren** öffnet Einstellungen ▸ Updates, wo Sie den Fortschritt sehen. MultiRam lädt die neue Version, prüft sie, setzt sie an die Stelle der alten und startet neu. Verlauf, Notizen, Einstellungen und die Berechtigung zum Einsetzen bleiben erhalten.

**Automatisch.** Ist **Updates automatisch installieren** eingeschaltet (das ist die Voreinstellung), erledigt MultiRam das alles nach der täglichen Prüfung selbst. Es wartet, bis das Verlaufsfenster geschlossen ist, und startet daher nie neu, während Sie damit arbeiten. Ein Fehler, der sich nur wiederholen würde (MultiRam kann nicht in seinen Ordner schreiben, die neue Version hat eine andere Signatur, der Build ist derselbe), wird für diese Version gemerkt, damit MultiRam sie nicht jeden Tag erneut lädt.

**Wie MultiRam ein Update prüft.** Es lädt `MultiRam-<version>.app.zip` und `SHA256SUMS.txt` aus der Version auf GitHub und vergleicht die SHA-256-Prüfsumme. Dann installiert ein kleines, in MultiRam eingebautes Hilfsprogramm, `MultiRamUpdater`, die neue App nur, wenn sie mit demselben Zertifikat signiert ist, dieselbe Kennung und eine höhere Build-Nummer hat. Es ersetzt nur die MultiRam.app, zu der es gehört.

**Von Hand.** Lässt sich ein Update nicht installieren, nennt Einstellungen ▸ Updates den Grund und bietet **Versionsseite öffnen** an. Laden Sie dort MultiRam.dmg herunter, öffnen Sie es und ziehen Sie MultiRam in den Ordner „Programme“, wobei Sie die alte Version ersetzen.

**Von 1.9.7 oder älter.** Diese Versionen können sich nicht selbst aktualisieren: Installieren Sie 1.9.8 einmal aus dem DMG. Danach kommen Updates aus der App.

## 17. Tastaturkurzbefehle

**Überall auf dem Mac**

| Tasten | Aktion |
|---|---|
| ⌥V | Verlauf öffnen (änderbar) |
| ⌃⌥V | Verlauf öffnen, auch in Passwortfeldern (änderbar) |
| ⌥V, dann bei gehaltenem ⌥ erneut V | in der Liste nach unten gehen; ⌥ loslassen zum Einsetzen |

**Im Verlaufsfenster**

| Tasten | Aktion |
|---|---|
| Tippen | suchen |
| ↑ / ↓ | vorheriger / nächster Eintrag |
| ⌘↑ / ⌘↓, Home / End | erster / letzter Eintrag |
| Zeilenschalter oder Klick | einsetzen |
| ⌥-Zeilenschalter oder ⌥-Klick | nur kopieren |
| ⇧⌘-Zeilenschalter oder ⇧⌘-Klick | ohne Formatierung einsetzen |
| ⌘ + Buchstabe | den angehefteten Eintrag mit diesem Buchstaben einsetzen |
| Leertaste (leeres Suchfeld) oder ⌘Y | Seitenbereich öffnen oder schließen |
| Umschalt + ↑ / ↓ | mehrere Einträge auswählen |
| Umschalt-Klick, ⌘-Klick | Bereich auswählen, einzelnen Eintrag hinzufügen oder entfernen |
| ⌥P | anheften oder lösen |
| ⌥⌫ | Eintrag löschen |
| ⌘, | Einstellungen |
| Esc | Fenster schließen |

**In einer Notiz:** Zeilenschalter oder Esc beendet sie, Umschalt-Zeilenschalter beginnt eine neue Zeile.

**Das Symbol in der Menüleiste:** Klick öffnet das Menü, ⌥-Klick pausiert die Aufzeichnung oder setzt sie fort, ⌥⇧-Klick überspringt die nächste Kopie.

## 18. Fragen und Antworten

**Wahltaste + V öffnet den Verlauf nicht.**
Steht der Cursor in einem Passwortfeld, blockiert macOS Kurzbefehle nur mit der Wahltaste: Verwenden Sie ⌃⌥V oder klicken Sie auf das Symbol. Andernfalls prüfen Sie, ob eine andere App ⌥V verwendet und ob der Kurzbefehl unter Einstellungen ▸ Tastaturkurzbefehle festgelegt ist.

**Der Eintrag ist ausgewählt, aber nichts wird eingesetzt.**
MultiRam braucht die Berechtigung zum Einsetzen ([Abschnitt 2](#2-multiram-das-einsetzen-erlauben)). Bis dahin wird der Eintrag kopiert, und ⌘V setzt ihn ein.

**Wo wird mein Verlauf gespeichert? Wird er irgendwohin gesendet?**
Nur auf Ihrem Mac, im eigenen Container von MultiRam. Die einzige Netzwerkanfrage ist die tägliche Abfrage der neuesten Versionsnummer bei GitHub, und die können Sie abschalten.

**Wie halte ich Passwörter aus dem Verlauf heraus?**
Die meisten Passwortmanager kennzeichnen ihre Kopien, und MultiRam überspringt sie (Einstellungen ▸ Ignorieren ▸ Pasteboard-Typen). Sie können die App auch unter Einstellungen ▸ Ignorieren ▸ Anwendungen hinzufügen oder vor dem Kopieren mit ⌥⇧ auf das Symbol klicken, um eine Kopie zu überspringen.

**Die Text-Taste zeigt eine Sanduhr.**
macOS bereitet die Erkennungsmodelle vor; das passiert einmal nach einem Update von MultiRam oder macOS und dauert bis zu einer Minute. Die Erkennung läuft danach von selbst weiter.

**Der erkannte Text enthält Fehler.**
Machen Sie das Bild nach Möglichkeit größer oder schärfer. Zufällige Buchstabenfolgen (Passwörter, Schlüssel) in einer Schrift mit fester Zeichenbreite sind am schwierigsten; prüfen Sie sie.

**Lässt sich eine Notiz zusammen mit dem Eintrag einsetzen?**
Nein. Eine Notiz ist nur für Sie; der Eintrag wird genau so eingesetzt, wie er kopiert wurde.

**Wie ändere ich die Sprache?**
Einstellungen ▸ Allgemein ▸ Sprache, dann **Jetzt neu starten**.

**Wie entferne ich MultiRam?**
Beenden Sie es (Symbol in der Menüleiste ▸ Beenden) und bewegen Sie MultiRam aus dem Ordner „Programme“ in den Papierkorb. Um auch den Verlauf zu entfernen, löschen Sie den Ordner `~/Library/Containers/local.multiram.MultiRam`.

**Ich habe einen Fehler gefunden oder eine Idee.**
Schreiben Sie an **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** oder eröffnen Sie ein [Issue](https://github.com/Toys-D/MultiRam/issues).

---

MultiRam History ist kostenlos. Wenn es Ihnen hilft, können Sie es [über PayPal unterstützen](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD). ← [Zurück zur Hauptseite](../../README.de.md)
