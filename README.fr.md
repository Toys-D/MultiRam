# MultiRam History

[![Latest release](https://img.shields.io/github/v/release/Toys-D/MultiRam?label=release)](https://github.com/Toys-D/MultiRam/releases/latest)
![macOS 14+](https://img.shields.io/badge/macOS-14%2B-informational)
![Intel and Apple Silicon](https://img.shields.io/badge/Intel%20%26%20Apple%20Silicon-universal-informational)
[![Downloads](https://img.shields.io/github/downloads/Toys-D/MultiRam/total?color=informational)](https://github.com/Toys-D/MultiRam/releases)
[![License: freeware](https://img.shields.io/badge/license-freeware-green)](LICENSE)
[![Languages: 9](https://img.shields.io/badge/languages-9-informational)](#langues-disponibles)

[English](README.md) · [Русский](README.md#по-русски) · [Español](README.es.md) · **Français** · [Deutsch](README.de.md) · [Português](README.pt-BR.md) · [简体中文](README.zh-Hans.md) · [繁體中文](README.zh-Hant.md) · [Українська](README.uk.md)

Un gestionnaire d’historique du presse-papiers pour macOS. MultiRam garde les textes, les images et les fichiers que vous copiez, retrouve n’importe lequel en une seconde et le colle là où vous travaillez.

**[Télécharger MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg)** · macOS 14 ou ultérieur · Intel et Apple Silicon · 9 langues · gratuit · **[Guide d’utilisation](docs/fr/HELP.md)**

<img src="images/fr/banner.jpg" alt="MultiRam History : l’historique de votre presse-papiers, toujours sous la main">

<img src="images/en/popup.jpg" alt="La fenêtre d’historique : les éléments épinglés en haut, puis du texte, des liens, des fichiers et des images">

| | |
|:---:|:---:|
| <img src="images/en/images.jpg" alt="Le filtre Images n’affiche que les images"> | <img src="images/en/preview.jpg" alt="Le panneau latéral affiche une image en entier, avec des boutons pour l’ouvrir dans d’autres apps"> |
| **Filtres :** seulement le texte, les images ou les fichiers | **Aperçu :** Espace ou ⌘Y affiche l’élément en entier |
| <img src="images/en/note.jpg" alt="Une note saisie sous une liste à cocher, dans le panneau latéral"> | <img src="images/en/note-popover.jpg" alt="Le ⓘ d’une ligne affiche la note dans une petite bulle"> |
| **Notes :** quelques mots sur n’importe quel élément | **ⓘ** affiche la note sans ouvrir le panneau |
| <img src="images/en/ocr.jpg" alt="Le texte reconnu dans une image est copié et apparaît comme un nouvel élément"> | <img src="images/en/merge.jpg" alt="Trois éléments sélectionnés, numérotés dans l’ordre où ils seront collés"> |
| **Texte d’une image :** un clic, sans Internet | **Coller plusieurs éléments en un :** Maj-clic, ⌘-clic ou Maj+↑/↓ |

## Toujours sous la main

Appuyez sur **Option + V** et l’historique s’ouvre juste à côté du curseur. Tapez pour chercher, appuyez sur **Retour** pour coller l’élément dans l’app où vous travailliez, ou sur **Espace** pour le voir en entier. Dans un champ de mot de passe, où macOS bloque les raccourcis utilisant uniquement Option, **Contrôle + Option + V** l’ouvre quand même.

Vous découvrez MultiRam ? Le **[guide d’utilisation](docs/fr/HELP.md)** explique tout pas à pas, avec des images.

## Nouveautés de la version 1.9.14

- **Plus de pics de mémoire lors de la copie.** Chaque fois que vous copiiez un texte, ouvriez l’historique ou tapiez dans la recherche, MultiRam occupait 250 à 280 Mo de plus pendant une ou deux secondes. Désormais, c’est 2 à 20 Mo (mesuré sur un Mac M1 sous macOS 27). Sous macOS 26, cette partie fonctionne comme avant.
- **Une copie répétée ne reste plus en mémoire.** Auparavant, tout ce que vous copiiez à nouveau ou colliez depuis l’historique restait en mémoire jusqu’à la fermeture de MultiRam. Une image copiée à nouveau n’est plus relue pour y chercher du texte ; une nouvelle image occupe toujours environ 200 Mo pendant un instant, le temps que MultiRam lise le texte qu’elle contient.

Dans la version 1.9.13 :

- **La fenêtre des réglages n’est plus coupée à gauche.** Dans une fenêtre étroite, **Réglages ▸ Ignorer** en russe poussait la liste des sections hors de la fenêtre. Désormais, toutes les sections tiennent.

Dans la version 1.9.12 :

- **MultiRam occupe moins de mémoire.** Avec un historique de 56 éléments : environ 40 Mo au lieu de 90 Mo. La mémoire libérée est rendue à macOS, les modèles de reconnaissance de texte ne se chargent que lorsque vous cliquez sur le bouton de texte, et la fenêtre des réglages est déchargée à sa fermeture.
- **Économiser la mémoire.** Une nouvelle option dans **Réglages ▸ Stockage** garde les images et les textes uniquement sur le disque et les lit au besoin. Elle aide surtout avec un historique de centaines d’éléments. Désactivée par défaut.

Dans la version 1.9.11 :

- **Mise à jour depuis la barre des menus.** Cliquez sur l’icône MultiRam dans la barre des menus et choisissez **Rechercher les mises à jour…**. S’il existe une nouvelle version, une fenêtre propose **Mettre à jour** ; sinon, elle indique que vous avez la dernière version.
- **Fini la longue attente pour la reconnaissance de texte.** macOS supprime parfois le modèle de reconnaissance déjà préparé. MultiRam en garde désormais une copie de secours (environ 200 Ko) et la remet aussitôt en place, au lieu d’afficher un sablier pendant une demi-minute.

Dans la version 1.9.10 :

- **Le bouton de texte se rétablit tout seul.** Pendant que MultiRam fonctionne, macOS supprime parfois de son cache le modèle de reconnaissance de texte déjà préparé. Le bouton répondait alors qu’il n’y avait pas de texte, quelle que soit l’image, jusqu’au redémarrage de MultiRam. Désormais, MultiRam recharge le modèle et lit le texte : le bouton affiche un sablier pendant une minute au plus, puis la reconnaissance redevient instantanée.

Dans les versions 1.9.8 et 1.9.9 :

La 1.9.9 ne change rien de visible : c’est la première version que la 1.9.8 installe depuis l’app.

- **Les mises à jour s’installent depuis l’app.** La nouvelle section **Mises à jour** des réglages indique la version installée et quand MultiRam a cherché une nouvelle version pour la dernière fois. Quand une nouvelle version sort, **Mettre à jour** la télécharge, la vérifie et la met en place, puis MultiRam redémarre dans la nouvelle version. L’historique, les notes, les réglages et l’autorisation de coller sont conservés.
- **Installation automatique.** Avec **Installer les mises à jour automatiquement** activé (c’est le cas par défaut), MultiRam installe seul une nouvelle version après la vérification quotidienne, mais seulement pendant que la fenêtre d’historique est fermée : il ne redémarre donc jamais pendant que vous l’utilisez.
- **Vérifiée avant d’être installée.** MultiRam télécharge depuis GitHub l’archive de la version et sa somme de contrôle SHA-256, puis les compare. Un petit utilitaire intégré n’installe ensuite la nouvelle app que si elle est signée avec le même certificat, porte le même identifiant et un numéro de build plus élevé ; il ne remplace que le MultiRam.app auquel il appartient.
- **La 1.9.8 est la dernière version à installer à la main.** Les versions 1.9.7 et antérieures ne savent pas se mettre à jour : téléchargez une dernière fois [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg). À partir de la 1.9.8, les nouvelles versions arrivent par l’app.

Dans la version 1.9.7 :

- **Traductions relues.** Les huit traductions ont été relues d’après le texte anglais : coquilles, contresens et termes mélangés sont corrigés, et les noms suivent ceux de macOS dans chaque langue.

Dans la version 1.9.6 :

- **La flèche ▸ sur chaque ligne.** Chaque élément de l’historique a désormais la flèche qui ouvre le panneau latéral : même un court élément d’une seule ligne peut recevoir une note en un clic.

La version 1.9.5 a apporté les notes :

- **Des notes sur les éléments.** En bas du panneau latéral, chaque élément a un champ **Note…**. Écrivez pourquoi vous l’avez gardé, d’où il vient ou ce qu’il faut en faire. La note s’enregistre toute seule ; **Retour** ou **Échap** la termine, **⇧Retour** commence une nouvelle ligne.
- **ⓘ sur la ligne.** Un élément avec une note affiche **ⓘ** à côté de l’épingle. Cliquez dessus ou laissez le pointeur dessus : la note apparaît dans une petite bulle, et le panneau latéral reste fermé.
- **La recherche trouve aussi les notes** (dans tous les modes sauf Approximative). Une note n’est jamais collée avec l’élément ; elle reste quand vous recopiez le même texte et disparaît avec l’élément.
- **Un aperçu plus stable.** Quand le panneau latéral suit les flèches, la fenêtre garde sa largeur : l’en-tête et les filtres restent en place.

Plus tôt dans la 1.9.x :

- **L’aperçu suit la sélection.** Panneau latéral ouvert, ↑/↓, Début/Fin et Maj+flèches affichent chaque élément dès que vous l’atteignez ; une recherche le place sur la première correspondance. Passer la souris sur d’autres lignes ne le change pas : vous pouvez atteindre le panneau librement.
- **Fini la fenêtre qui saute.** Un filtre ne rétrécit plus et n’étire plus la fenêtre quand elle est ouverte. Un filtre vide le dit : *Pas encore de fichiers dans l’historique* (de même pour le texte et les images).
- **Un sablier la première fois.** Jusqu’à une minute après le lancement, macOS charge encore les modèles de reconnaissance de texte. Le bouton de texte affiche alors un sablier avec une indication, puis lance la reconnaissance tout seul dès que les modèles sont prêts.
- **Le texte des images étroites.** Une seule ligne copiée comme image (depuis un terminal, par exemple, 1 200 × 62 pixels) est agrandie avant la reconnaissance : les petites lettres, cyrillique compris, sont bien lues.
- **L’aide dans l’app :** Réglages ▸ Aide, ou l’icône de la barre des menus ▸ Aide (⌘?).

Toutes les versions et leurs changements : [Releases](https://github.com/Toys-D/MultiRam/releases).

## Ce qu’il fait

- **Retient tout ce que vous copiez :** texte, code, liens, images et fichiers, jusqu’au nombre d’éléments que vous choisissez. Dans Réglages ▸ Stockage, vous choisissez lesquels conserver et pendant combien de temps.
- **Colle à votre place.** Choisissez un élément et il arrive dans l’app où vous travailliez ; la mise en forme peut être retirée au passage.
- **Recherche** dans le texte entier de chaque élément et dans sa note, sans tenir compte de la casse ; en russe, « ё » et « е » comptent comme une seule lettre. Quatre modes de recherche : exacte, approximative, expressions régulières et mixte ; les correspondances sont mises en évidence.
- **Filtres** au-dessus de la liste : Tout, Texte, Images, Fichiers. Ils s’appliquent aussi aux éléments épinglés et reviennent à Tout quand la fenêtre se ferme.
- **Aperçu.** Espace ou ⌘Y ouvre l’élément dans un panneau latéral : le texte entier, ou l’image à sa taille réelle. Le panneau suit les flèches.
- **Notes.** Un champ sous l’aperçu accueille votre note sur l’élément ; **ⓘ** sur la ligne l’affiche dans une petite bulle.
- **Ouvrir les images dans d’autres apps.** Sous une image, dans le panneau latéral, des boutons ouvrent les éditeurs présents sur votre Mac : Aperçu, Photoshop, Illustrator et d’autres, ainsi que **Plus**, avec toutes les apps adaptées et Afficher dans le Finder.
- **Copier le texte des images.** Le bouton de texte à côté de l’épingle, sur la ligne d’une image, reconnaît le texte qu’elle contient et le copie. La reconnaissance se fait sur votre Mac, sans Internet, et détecte la langue toute seule.
- **Épingles.** Épinglez ce que vous collez souvent ; les lignes épinglées restent en haut, légèrement teintées de la couleur de votre choix. Chaque élément épinglé reçoit une lettre : ⌘ + cette lettre dans la fenêtre d’historique le colle. La lettre, le titre et le texte se modifient dans Réglages ▸ Épingles.
- **Coller plusieurs éléments en un.** Sélectionnez-les avec Maj-clic, ⌘-clic ou Maj+↑/↓ (des numéros indiquent l’ordre) et appuyez sur Retour : leur texte est collé en un seul bloc, un élément par ligne.
- **Fait le ménage tout seul.** Les éléments de plus d’un jour, d’une semaine, d’un mois, de trois mois ou d’un an peuvent être supprimés automatiquement ; les éléments épinglés restent. L’historique peut aussi être effacé quand vous quittez MultiRam.
- **Exclusions.** Ignorez les apps, les types de données ou le texte correspondant à un motif de votre choix. ⌥-clic sur l’icône de la barre des menus met l’enregistrement en pause ; ⌥⇧-clic ignore seulement la copie suivante.
- **Fonctionne dans les champs de mot de passe.** macOS y bloque les raccourcis avec Option seule, alors Contrôle + Option + V ouvre l’historique. Une indication sous l’icône de la barre des menus nomme l’app qui a activé la saisie sécurisée.
- **S’ouvre où vous voulez :** au pointeur, à l’icône de la barre des menus, au centre de la fenêtre ou de l’écran, ou là où vous l’avez laissé. La fenêtre ne sort jamais de l’écran.
- **À votre façon.** Tri par dernière copie, première copie ou nombre de copies ; éléments épinglés en haut ou en bas ; la dernière copie à côté de l’icône de la barre des menus ; icônes des apps ; tabulations, retours à la ligne et espaces affichés par des symboles ; ouverture à la connexion.
- **Se met à jour tout seul.** Une fois par jour, MultiRam demande à GitHub la dernière version publiée. **Mettre à jour** dans Réglages ▸ Mises à jour l’installe et redémarre MultiRam, ou MultiRam s’en charge seul pendant que la fenêtre d’historique est fermée. Votre historique ne quitte jamais votre Mac.
- **Aide dans l’app.** Réglages ▸ Aide explique, en neuf thèmes courts, comment ouvrir l’historique, coller, chercher et voir les éléments, récupérer le texte d’une image, épingler, coller plusieurs éléments à la fois, mettre l’enregistrement en pause et mettre à jour MultiRam.
- **Dans votre langue :** anglais, espagnol, français, allemand, portugais, chinois (simplifié et traditionnel), russe et ukrainien.

## Langues disponibles

MultiRam et cette page sont entièrement traduits en neuf langues :

| Langue | En français | Guide d’utilisation |
|---|---|---|
| [English](README.md) | Anglais | [Guide](docs/en/HELP.md) |
| [Español](README.es.md) | Espagnol | [Guía](docs/es/HELP.md) |
| Français | Français | [Guide](docs/fr/HELP.md) |
| [Deutsch](README.de.md) | Allemand | [Anleitung](docs/de/HELP.md) |
| [Português (Brasil)](README.pt-BR.md) | Portugais (Brésil) | [Guia](docs/pt-BR/HELP.md) |
| [简体中文](README.zh-Hans.md) | Chinois (simplifié) | [使用指南](docs/zh-Hans/HELP.md) |
| [繁體中文](README.zh-Hant.md) | Chinois (traditionnel) | [使用指南](docs/zh-Hant/HELP.md) |
| [Русский](README.md#по-русски) | Russe | [Справка](docs/ru/HELP.md) |
| [Українська](README.uk.md) | Ukrainien | [Довідка](docs/uk/HELP.md) |

Il suit la langue de macOS, ou celle que vous choisissez dans **Réglages ▸ Général ▸ Langue**. Si votre Mac utilise une langue absente de cette liste, MultiRam s’affiche en anglais.

## Installation

1. Téléchargez [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg), ouvrez-le et faites glisser **MultiRam** dans Applications.
2. Ouvrez MultiRam. La première fois, macOS vous demande votre autorisation (voir plus bas). L’icône apparaît dans la barre des menus.
3. Pour que MultiRam puisse coller à votre place, activez-le dans **Réglages Système ▸ Confidentialité et sécurité ▸ Contrôle de l’appareil et accès aux données** (sous macOS 14–26 : **Accessibilité**). MultiRam redémarre tout seul dès que l’accès est activé.

### Pourquoi macOS demande une autorisation au premier lancement

Mes apps ne sont pas sur le Mac App Store, et je ne paie pas la cotisation annuelle de développeur d’Apple (99 $), donc Apple ne les notarie pas. macOS bloque toutes les apps de ce type à leur première ouverture ; cela ne dit rien de mal sur l’app elle-même. Autorisez-la une fois, et elle s’ouvrira ensuite comme n’importe quelle autre app.

**macOS 15 et ultérieur :**

1. Double-cliquez sur **MultiRam** dans Applications. macOS indique qu’il ne peut pas vérifier l’app : cliquez sur **Terminé**, pas sur « Placer dans la corbeille ».
2. Ouvrez **Réglages Système ▸ Confidentialité et sécurité**.
3. Faites défiler jusqu’à **Sécurité**. À côté du message indiquant que MultiRam a été bloqué, cliquez sur **Ouvrir quand même** (le bouton reste affiché environ une heure après la tentative).
4. Confirmez avec votre mot de passe ou Touch ID, puis cliquez encore une fois sur **Ouvrir quand même**.

macOS retient ce choix. Les mises à jour sont signées de la même façon : elles conservent donc ce choix et l’autorisation de coller.

**Ou dans Terminal**, sur n’importe quelle version : `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"` retire la marque « téléchargé depuis Internet », et MultiRam s’ouvre sans avertissement.

### Mise à jour

Ouvrez **Réglages ▸ Mises à jour** et cliquez sur **Mettre à jour**, ou laissez **Installer les mises à jour automatiquement** activé : MultiRam se met alors à jour tout seul pendant que la fenêtre d’historique est fermée. Si une mise à jour ne peut pas être installée, la section en indique la raison et propose **Ouvrir la page de la version** : téléchargez-y MultiRam.dmg et faites glisser MultiRam dans Applications, en remplaçant l’ancien.

Les versions 1.9.7 et antérieures ne savent pas se mettre à jour elles-mêmes : installez une fois la 1.9.8 depuis le DMG, et les mises à jour arriveront ensuite par l’app.

## Utilisation

Voici l’essentiel ; le **[guide d’utilisation](docs/fr/HELP.md)** détaille chaque étape avec des images, tous les réglages et les réponses aux questions fréquentes.

- **Ouvrir :** Option + V, ou Contrôle + Option + V dans les champs de mot de passe, ou l’icône MultiRam dans la barre des menus ▸ Afficher l’historique. Gardez Option enfoncée et appuyez de nouveau sur V pour descendre dans la liste ; relâchez Option pour coller l’élément.
- **Coller :** cliquez sur un élément ou appuyez sur Retour. ⌥ copie sans coller, ⇧⌘ colle sans mise en forme.
- **Chercher :** tapez, tout simplement. Les filtres au-dessus de la liste la limitent au texte, aux images ou aux fichiers.
- **Voir :** Espace (avec une recherche vide) ou ⌘Y, ou la flèche au bord droit d’une ligne. ↑/↓ déplacent l’aperçu le long de la liste.
- **Note :** ouvrez l’aperçu et tapez dans le champ **Note…** en bas. Retour ou Échap la termine.
- **Épingler :** le bouton d’épingle d’une ligne ou ⌥P. Supprimez un élément avec ⌥⌫. ⌘ + la lettre d’un élément épinglé le colle.
- **Plusieurs à la fois :** Maj-clic sur un élément, puis Maj-clic sur un autre sélectionne tout ce qui se trouve entre les deux ; ou ⌘-clic, ou Maj+↑/↓. Puis Retour.
- **Texte d’une image :** le bouton de texte à côté de l’épingle, sur la ligne de l’image. Une coche indique que le texte est dans le presse-papiers ; un sablier, que les modèles de reconnaissance sont encore en cours de chargement.
- **Mettre l’enregistrement en pause :** ⌥-clic sur l’icône de la barre des menus ; ⌥⇧-clic ignore seulement la copie suivante.
- **Aide :** l’icône de la barre des menus ▸ Aide (⌘?), ou Réglages ▸ Aide.
- **Réglages :** ⌘, dans la fenêtre d’historique, ou l’icône de la barre des menus ▸ Réglages. Sections à gauche : Général, Raccourcis, Fenêtre d’historique, Barre des menus, Stockage, Épingles, Ignorer, Confidentialité, Mises à jour, Aide et À propos.

| | |
|:---:|:---:|
| <img src="images/en/settings.jpg" alt="Les réglages, avec une barre latérale et une recherche : la section Fenêtre d’historique"> | <img src="images/en/help.jpg" alt="La section Aide des réglages : de courts thèmes sur l’utilisation de MultiRam"> |
| **Réglages :** une barre latérale avec recherche, changements immédiats | **Aide** dans l’app, en neuf thèmes |

<img src="images/en/about.jpg" alt="La section À propos des réglages : développeur, contacts et soutien">

## Soutenir le projet

MultiRam History est gratuit. Je le développe seul, sur mon temps libre, parce que copier-coller sur un Mac mérite un vrai historique. S’il vous est utile et que vous le pouvez, soutenez-le du montant de votre choix : c’est ce qui me permet d’y consacrer davantage de temps. Je vous en serai très reconnaissant.

[![Soutenir via PayPal](https://img.shields.io/badge/Soutenir-PayPal-0070ba?logo=paypal&logoColor=white&style=for-the-badge)](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)

**[Soutenir via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD)** · pixmap1981@gmail.com · Le soutien est facultatif ; rien dans l’app n’en dépend.

## Me contacter

Bugs, questions, idées : **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)**, ou ouvrez une [issue](https://github.com/Toys-D/MultiRam/issues). Je suis ouvert à la discussion et toujours content d’apprendre comment améliorer l’app.

## Licence

MultiRam History est gratuit : utilisez-le à la maison comme au travail, et partagez le DMG original. Il est interdit de le modifier, d’en faire l’ingénierie inverse et de le vendre. Certaines parties s’appuient sur [Maccy](https://github.com/p0deje/Maccy) d’Alex Rodionov, utilisé sous licence MIT. Voir [LICENSE](LICENSE).

**Dmitry Kohan · Toys-D · Pixmap Labs**
