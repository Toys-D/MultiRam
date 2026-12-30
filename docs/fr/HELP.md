# MultiRam History : guide d’utilisation

[English](../en/HELP.md) · [Русский](../ru/HELP.md) · [Español](../es/HELP.md) · **Français** · [Deutsch](../de/HELP.md) · [Português](../pt-BR/HELP.md) · [简体中文](../zh-Hans/HELP.md) · [繁體中文](../zh-Hant/HELP.md) · [Українська](../uk/HELP.md)

MultiRam History retient ce que vous copiez sur votre Mac : texte, liens, code, images et fichiers. Ensuite, vous ouvrez l’historique avec un seul raccourci, trouvez ce qu’il vous faut et le collez là où vous travaillez. Ce guide porte sur la version 1.9.13. ← [Retour à la page principale](../../README.fr.md)

## Sommaire

1. [Installation et premier lancement](#1-installation-et-premier-lancement)
2. [Autoriser MultiRam à coller](#2-autoriser-multiram-à-coller)
3. [Ouvrir l’historique](#3-ouvrir-lhistorique)
4. [Coller un élément](#4-coller-un-élément)
5. [Rechercher](#5-rechercher)
6. [Filtres](#6-filtres)
7. [Voir un élément dans le panneau latéral](#7-voir-un-élément-dans-le-panneau-latéral)
8. [Notes](#8-notes)
9. [Texte d’une image](#9-texte-dune-image)
10. [Épingles](#10-épingles)
11. [Plusieurs éléments à la fois](#11-plusieurs-éléments-à-la-fois)
12. [Supprimer des éléments et effacer l’historique](#12-supprimer-des-éléments-et-effacer-lhistorique)
13. [Mettre en pause et exclure de l’historique](#13-mettre-en-pause-et-exclure-de-lhistorique)
14. [L’icône de la barre des menus](#14-licône-de-la-barre-des-menus)
15. [Les réglages, section par section](#15-les-réglages-section-par-section)
16. [Mises à jour](#16-mises-à-jour)
17. [Raccourcis clavier](#17-raccourcis-clavier)
18. [Questions et réponses](#18-questions-et-réponses)

## 1. Installation et premier lancement

1. Téléchargez [MultiRam.dmg](https://github.com/Toys-D/MultiRam/releases/latest/download/MultiRam.dmg).
2. Ouvrez-le et faites glisser **MultiRam** dans le dossier **Applications**.
3. Ouvrez MultiRam depuis Applications. L’icône MultiRam apparaît dans la barre des menus, en haut de l’écran ; il n’y a ni icône dans le Dock ni fenêtre principale.

**Si macOS indique qu’il ne peut pas vérifier l’app.** MultiRam n’est pas sur le Mac App Store : Apple ne l’a donc pas notarié, et macOS le bloque au premier lancement. Cela ne dit rien de mal sur l’app. Autorisez-la une fois :

1. Dans l’avertissement, cliquez sur **Terminé** (pas sur « Placer dans la corbeille »).
2. Ouvrez **Réglages Système ▸ Confidentialité et sécurité** et faites défiler jusqu’à **Sécurité**.
3. À côté du message concernant MultiRam, cliquez sur **Ouvrir quand même**. Le bouton reste affiché environ une heure après la tentative.
4. Confirmez avec votre mot de passe ou Touch ID, puis cliquez encore une fois sur **Ouvrir quand même**.

Ou, dans Terminal, exécutez `xattr -dr com.apple.quarantine "/Applications/MultiRam.app"`. macOS retient ce choix, et les mises à jour le conservent.

**Pour lancer MultiRam avec votre Mac**, activez **Lancer au démarrage** dans Réglages ▸ Général.

## 2. Autoriser MultiRam à coller

MultiRam colle en appuyant sur ⌘V à votre place dans l’app où vous travailliez. macOS ne le permet qu’aux apps que vous avez ajoutées à une section spéciale de la confidentialité. Sans cette autorisation, MultiRam copie quand même l’élément, et vous le collez vous-même avec ⌘V.

1. Ouvrez **Réglages ▸ Général** dans MultiRam. La première carte, **Coller dans les applications**, indique **Autorisé** ou **Non autorisé**.
2. Cliquez sur **Autoriser…**. MultiRam ouvre le bon endroit dans Réglages Système :
   - macOS 27 : **Réglages Système ▸ Confidentialité et sécurité ▸ Contrôle de l’appareil et accès aux données** ;
   - macOS 14–26 : **Réglages Système ▸ Confidentialité et sécurité ▸ Accessibilité**.
3. Activez l’interrupteur à côté de **MultiRam**. S’il n’est pas dans la liste, cliquez sur **+**, choisissez **MultiRam** dans Applications et activez-le.
4. MultiRam redémarre tout seul et commence à coller. Si la carte indique **Relance nécessaire**, cliquez sur **Relancer**.

<img src="../../images/en/settings-general.jpg" alt="Réglages ▸ Général : Coller dans les applications, Lancer au démarrage, Langue, comportement et mode de recherche" width="800">

**Après une mise à jour, l’interrupteur est activé, mais le collage ne fonctionne toujours pas ?** Sélectionnez MultiRam dans la liste, retirez-le avec **−**, ajoutez-le de nouveau avec **+** et activez-le. C’est rarement nécessaire : les mises à jour sont signées de la même façon et conservent l’autorisation.

## 3. Ouvrir l’historique

- Appuyez sur **Option + V** (⌥V). La fenêtre d’historique s’ouvre au pointeur.
- Dans un **champ de mot de passe**, macOS bloque les raccourcis avec Option seule. Appuyez-y sur **Contrôle + Option + V** (⌃⌥V). Tant que ⌥V est bloqué, un petit cadenas apparaît sur l’icône de la barre des menus, et pendant quelques secondes une indication en dessous nomme l’app qui a activé la saisie sécurisée.
- Ou cliquez sur l’**icône MultiRam** dans la barre des menus et choisissez **Afficher l’historique**.
- **Sélection rapide :** gardez Option enfoncée et appuyez plusieurs fois sur V pour descendre dans la liste ; relâchez Option pour coller l’élément sélectionné.

Les deux raccourcis se modifient dans Réglages ▸ Raccourcis. L’endroit où la fenêtre s’ouvre (au curseur, à l’icône de la barre des menus, au centre de la fenêtre ou de l’écran, ou là où vous l’avez laissée) se choisit dans Réglages ▸ Fenêtre d’historique. La fenêtre ne sort jamais de l’écran.

<img src="../../images/en/popup.jpg" alt="La fenêtre d’historique : le champ de recherche et les filtres en haut, les éléments épinglés, puis les copies les plus récentes" width="700">

Ce que vous voyez, de haut en bas :

- le **champ de recherche** et le bouton **corbeille**, qui efface l’historique ;
- les **filtres** : Tout, Texte, Images, Fichiers ;
- les éléments **épinglés**, légèrement teintés ;
- tout le reste, la copie la plus récente en haut. Le texte s’affiche sur quatre lignes au plus ; les images, en vignette ; les fichiers, par leur chemin.

À droite de chaque ligne se trouvent ses boutons : **Copier le texte de l’image** (images seulement), l’**épingle** et la **flèche ▸** qui ouvre le panneau latéral. Un élément avec une note a aussi **ⓘ**.

Pour fermer la fenêtre, appuyez sur **Échap** ou cliquez n’importe où en dehors.

## 4. Coller un élément

1. Ouvrez l’historique.
2. Cliquez sur l’élément, ou sélectionnez-le avec ↑/↓ et appuyez sur **Retour**.
3. La fenêtre se ferme, et l’élément est collé dans l’app où vous travailliez.

Avec les touches de modification :

- **⌥ + clic ou ⌥Retour** copie seulement l’élément ; collez-le vous-même avec ⌘V.
- **⇧⌘ + clic ou ⇧⌘Retour** le colle **sans mise en forme** (texte brut, sans polices ni couleurs).
- **⌘ + la lettre d’une épingle** colle tout de suite cet élément épinglé (voir [Épingles](#10-épingles)).

Vous pouvez inverser ces rôles dans Réglages ▸ Général ▸ Comportement : désactivez **Coller automatiquement** pour qu’un clic ne fasse que copier, ou activez **Coller sans mise en forme** pour toujours coller du texte brut.

Si rien n’est collé, voir [Autoriser MultiRam à coller](#2-autoriser-multiram-à-coller).

## 5. Rechercher

Commencez à taper dès que la fenêtre s’ouvre : le texte va dans le champ de recherche, et la liste se réduit aux éléments correspondants.

<img src="../../images/en/search.jpg" alt="Recherche : les correspondances sont mises en évidence dans les éléments trouvés" width="700">

- La recherche parcourt le **texte entier** de chaque élément (jusqu’à 100 000 caractères), pas seulement les lignes visibles. Si le mot se trouve plus bas que ce qu’affiche la ligne, l’élément est trouvé sans mise en évidence.
- Elle parcourt aussi les **notes**.
- La casse ne compte pas, et en russe « ё » et « е » comptent comme une seule lettre.
- Le texte reconnu dans les images est aussi pris en compte : une capture d’écran se retrouve par les mots qu’elle contient.
- Pour effacer la recherche, supprimez son texte. **Échap** ferme la fenêtre.

**Modes de recherche** (Réglages ▸ Général ▸ Recherche) :

| Mode | Ce qu’il trouve |
|---|---|
| **Exacte** | le texte tel que vous l’avez tapé, n’importe où dans l’élément. Mode par défaut. |
| **Approximative** | des correspondances proches, même avec une faute de frappe ou des lettres manquantes. Les notes ne sont pas parcourues dans ce mode. |
| **Expressions régulières** | un motif, par exemple `^https?://` pour les liens ou `\d{4}` pour quatre chiffres d’affilée. |
| **Mixte** | d’abord exacte, puis expressions régulières, puis approximative, jusqu’à trouver quelque chose. |

La façon de mettre en évidence les correspondances (gras, couleur, italique ou souligné) se choisit dans Réglages ▸ Fenêtre d’historique ▸ Format des termes trouvés.

## 6. Filtres

Les boutons au-dessus de la liste n’affichent qu’un type d’élément :

- **Tout** : tout ;
- **Texte** : texte, liens et code ;
- **Images** : images et captures d’écran ;
- **Fichiers** : fichiers copiés dans le Finder.

<img src="../../images/en/images.jpg" alt="Le filtre Images : seules les images sont listées" width="700">

Les filtres s’appliquent aussi aux éléments épinglés et fonctionnent avec la recherche. Quand la fenêtre se ferme, le filtre revient à Tout.

S’il n’y a encore rien de ce type, le filtre le dit, par exemple **Pas encore de fichiers dans l’historique**. La fenêtre garde sa taille quand vous changez de filtre : l’en-tête et les boutons restent sous la souris.

<img src="../../images/en/empty-filter.jpg" alt="Un filtre vide : Pas encore de fichiers dans l’historique" width="700">

## 7. Voir un élément dans le panneau latéral

Dans la liste, un texte long est coupé à quatre lignes et les images sont petites. Pour voir l’élément en entier :

- appuyez sur **Espace** (quand le champ de recherche est vide) ou **⌘Y**, ou
- cliquez sur la **flèche ▸** au bord droit de la ligne.

Le panneau latéral s’ouvre à côté de la liste, avec le texte entier ou l’image à sa taille réelle. Appuyez de nouveau sur Espace, ⌘Y ou la flèche (devenue ◂) pour le fermer.

<img src="../../images/en/preview.jpg" alt="Le panneau latéral avec une image et les boutons des apps qui peuvent l’ouvrir" width="900">

- **Le panneau suit la sélection.** Déplacez-vous avec ↑/↓, Début/Fin ou Maj+flèches : il affiche chaque élément atteint. Quand vous tapez une recherche, il passe à la première correspondance.
- **La souris ne le change pas.** Passer le pointeur sur d’autres lignes laisse le panneau tel quel : vous pouvez l’atteindre librement.
- **La fenêtre reste stable.** Le panneau garde la largeur qu’il avait à l’ouverture ; chaque élément s’y adapte.

**Ouvrir une image dans une autre app.** Sous une image se trouvent des boutons pour les éditeurs et les visionneuses présents sur votre Mac : d’abord votre app par défaut, puis celles utilisées récemment (Aperçu, Photoshop, Illustrator et d’autres). Le menu **Plus** liste les autres éditeurs, **Toutes les applications** adaptées, **Autre application…** pour choisir n’importe quelle app, et **Afficher dans le Finder**. L’app reçoit une copie de l’image en lecture seule, avec ses octets d’origine ; la copie est supprimée au bout d’un jour et quand l’historique est effacé.

## 8. Notes

Une note est votre propre texte attaché à un élément : pourquoi vous l’avez gardé, d’où il vient, ce qu’il faut en faire. C’est utile pour les mots de passe Wi-Fi, les commandes, les adresses et les captures d’écran difficiles à distinguer plus tard.

**Écrire une note**

1. Ouvrez l’élément dans le panneau latéral (Espace, ⌘Y ou la flèche ▸). Chaque élément a la flèche, même un court élément d’une seule ligne.
2. Cliquez sur le champ **Note…** en bas du panneau.
3. Tapez. La note s’enregistre au fur et à mesure.
4. Appuyez sur **Retour** ou **Échap** pour terminer. La fenêtre reste ouverte et rien n’est collé. Pour aller à la ligne dans la note, appuyez sur **⇧Retour**.

<img src="../../images/en/note.jpg" alt="Une note saisie dans le champ Note… sous une liste à cocher" width="900">

**Lire une note**

Un élément avec une note affiche **ⓘ** sur sa ligne. Cliquez dessus ou laissez le pointeur dessus : la note apparaît dans une petite bulle, sans ouvrir le panneau latéral. Éloignez le pointeur, et elle disparaît.

<img src="../../images/en/note-popover.jpg" alt="Le ⓘ de la ligne affiche la note dans une petite bulle" width="700">

**Bon à savoir**

- La recherche trouve les éléments par leurs notes (dans tous les modes sauf Approximative).
- Une note n’est **pas collée** avec l’élément : vous obtenez exactement ce que vous avez copié.
- Si vous copiez de nouveau le même texte, l’élément garde sa note.
- Pour modifier une note, ouvrez le panneau et modifiez-la ; pour la retirer, supprimez son texte. Quand un élément est supprimé, sa note disparaît avec lui.

## 9. Texte d’une image

MultiRam sait lire le texte d’une image : une capture d’écran d’erreur, la photo d’un document, une ligne d’un terminal.

1. Trouvez l’image dans l’historique (le filtre **Images** aide).
2. Cliquez sur le **bouton de texte** à gauche de l’épingle, sur sa ligne.
3. Quand une **coche** apparaît, le texte est dans le presse-papiers et dans l’historique, comme nouvel élément. Collez-le où vous voulez avec ⌘V.

<img src="../../images/en/ocr.jpg" alt="Le texte reconnu est copié et apparaît en haut comme un nouvel élément" width="700">

Ce qu’affiche le bouton :

| Icône | Signification |
|---|---|
| un indicateur qui tourne | le texte est en cours de reconnaissance |
| une coche | terminé : le texte est copié |
| une icône de texte avec une petite croix | aucun texte trouvé dans l’image |
| un **sablier** | macOS charge encore les modèles de reconnaissance : voir ci-dessous |

**Le sablier.** Après une mise à jour de MultiRam ou de macOS, le système prépare une fois ses modèles de reconnaissance de texte ; cela prend jusqu’à une minute après le démarrage de MultiRam. Si vous cliquez sur le bouton pendant ce temps, il affiche un sablier avec l’indication *Chargement des modèles de reconnaissance…* et attend ; quand les modèles sont prêts, il lance la reconnaissance tout seul. Ensuite, la reconnaissance ne prend qu’une fraction de seconde. Si macOS supprime les modèles de son cache, MultiRam les remet en place depuis sa propre copie, sans attente.

Bon à savoir :

- La reconnaissance se fait **sur votre Mac**, sans Internet. Rien n’est envoyé nulle part.
- La langue est détectée automatiquement : alphabet latin, cyrillique, chinois et les autres écritures prises en charge par macOS.
- Les lignes sortent dans l’ordre de lecture, et les symboles comme `@`, `/` ou `_` sont conservés tels quels : le code et les commandes de terminal restent utilisables.
- Les images petites et **étroites**, comme une seule ligne copiée depuis un terminal, sont agrandies avant la reconnaissance : les petites lettres sont lues plus précisément.
- Des combinaisons de lettres sans signification dans une police à chasse fixe peuvent encore être lues avec des erreurs : vérifiez un mot de passe avant de l’utiliser.

## 10. Épingles

Épinglez ce que vous collez souvent : une adresse, une signature, une réponse type. Les éléments épinglés restent en haut (ou en bas, si vous le choisissez), ne sont jamais supprimés automatiquement et sont légèrement teintés.

- **Épingler ou désépingler :** cliquez sur l’**épingle** de la ligne, ou sélectionnez l’élément et appuyez sur **⌥P**.
- **Coller tout de suite un élément épinglé :** chaque épingle reçoit une lettre ; dans la fenêtre d’historique, appuyez sur **⌘ + cette lettre**.
- **Changer son titre, sa lettre ou son texte :** Réglages ▸ Épingles. Double-cliquez sur une cellule, tapez la nouvelle valeur et appuyez sur Retour. Seul le texte brut peut être modifié ; pour les images et les fichiers, le contenu reste tel quel.

<img src="../../images/en/settings-pins.jpg" alt="Réglages ▸ Épingles : la touche, le titre et le contenu de chaque élément épinglé" width="800">

L’emplacement des épingles et leur couleur se règlent dans Réglages ▸ Fenêtre d’historique.

## 11. Plusieurs éléments à la fois

Plusieurs éléments de texte peuvent être collés en un seul bloc, un élément par ligne : par exemple un nom, un numéro de téléphone et une adresse copiés séparément.

**Sélectionner une plage avec Maj-clic**

1. **Maj-clic** sur le premier élément. Seul cet élément est sélectionné ; il devient le point de départ.
2. **Maj-clic** sur un autre élément plus haut ou plus bas. Tout ce qui se trouve entre les deux est sélectionné et numéroté de haut en bas.
3. Appuyez sur **Retour** : leur texte est collé en un seul bloc.

<img src="../../images/en/merge.jpg" alt="Trois éléments sélectionnés avec Maj-clic, numérotés 1, 2 et 3" width="700">

**Autres façons**

- **⌘-clic** ajoute ou retire des éléments un par un, dans n’importe quel ordre ; les numéros indiquent l’ordre de collage.
- **Maj + ↑/↓** étend la sélection à partir de l’élément actuel.
- Une plage commencée avec ⌘-clic ou Maj+flèches peut être prolongée avec Maj-clic.

Maj-clic ne colle rien et ne ferme pas la fenêtre. Les images et les fichiers de la sélection sont ignorés au collage.

## 12. Supprimer des éléments et effacer l’historique

- **Supprimer un élément :** sélectionnez-le et appuyez sur **⌥⌫** (Option + Supprimer).
- **Effacer l’historique :** cliquez sur le bouton **corbeille** à côté du champ de recherche et confirmez. Les éléments épinglés restent. Maintenez **⇧** en cliquant pour tout effacer, éléments épinglés compris.
- **Effacer automatiquement :** Réglages ▸ Stockage ▸ **Conserver les éléments** : Toujours, 1 jour, 1 semaine, 1 mois, 3 mois ou 1 an. Les éléments non épinglés plus anciens sont supprimés au lancement, toutes les heures et quand vous changez ce réglage.
- **Effacer en quittant :** Réglages ▸ Confidentialité ▸ **Effacer l’historique en quittant**. **Effacer également le presse-papiers du système** vide aussi le presse-papiers actuel quand l’historique est effacé.

La suppression est irréversible.

## 13. Mettre en pause et exclure de l’historique

**Pause.** **⌥-clic** (Option-clic) sur l’icône MultiRam de la barre des menus : l’enregistrement s’arrête jusqu’au prochain ⌥-clic. **⌥⇧-clic** ignore seulement la copie suivante, pratique avant de copier un mot de passe.

**Exclusions** (Réglages ▸ Ignorer), pour ce qui ne doit jamais être enregistré :

- **Applications :** les copies faites dans les apps de la liste sont ignorées. Ou activez **Ignorer toutes les applications sauf celles listées**.
- **Types :** certaines apps, dont les gestionnaires de mots de passe, marquent leurs copies avec des types spéciaux. Quelques-uns sont listés par défaut ; vous pouvez ajouter les vôtres ou cliquer sur **Réinitialiser**.
- **Expressions régulières :** le texte qui correspond à un motif n’est pas enregistré, par exemple des numéros de carte bancaire.

**Choisissez ce qui est conservé** dans Réglages ▸ Stockage ▸ **Enregistrer** : Fichiers, Images, Textes.

Votre historique est stocké uniquement sur votre Mac et n’est jamais envoyé nulle part.

## 14. L’icône de la barre des menus

Cliquez sur l’icône MultiRam dans la barre des menus pour ouvrir son menu :

- **Afficher l’historique** : ouvre la fenêtre d’historique ;
- **Réglages…** (⌘,) ;
- **Aide** (⌘?) : ouvre Réglages ▸ Aide ;
- **Rechercher les mises à jour…** : demande à GitHub s’il existe une nouvelle version. Si oui, une fenêtre propose **Mettre à jour** ; sinon, elle indique que vous avez la dernière version ;
- **À propos**, **Quitter**.

<img src="../../images/en/menu.jpg" alt="Le menu de l’icône MultiRam dans la barre des menus" width="500">

⌥-clic met l’enregistrement en pause (voir plus haut). Un petit cadenas sur l’icône signifie que la saisie sécurisée est activée et que ⌥V est bloqué ; utilisez ⌃⌥V ou cliquez sur l’icône. L’apparence de l’icône, ou son masquage, se règle dans Réglages ▸ Barre des menus.

## 15. Les réglages, section par section

Ouvrez les réglages avec **⌘,** dans la fenêtre d’historique, ou par l’icône de la barre des menus ▸ **Réglages…**. Les sections sont à gauche ; le champ de **recherche** au-dessus trouve une section par le nom de n’importe lequel de ses réglages. Les changements s’appliquent immédiatement.

### Général

<img src="../../images/en/settings-general.jpg" alt="Réglages ▸ Général" width="800">

- **Coller dans les applications :** si MultiRam peut coller, avec un bouton pour l’autoriser ([détails](#2-autoriser-multiram-à-coller)).
- **Lancer au démarrage.**
- **Langue :** Comme macOS, ou l’une des neuf langues. La nouvelle langue s’applique après un redémarrage ; cliquez sur **Relancer maintenant**.
- **Comportement :** **Coller automatiquement** et **Coller sans mise en forme**. La note en dessous indique quelle touche de modification copie, colle ou colle sans mise en forme.
- **Recherche :** Exacte, Approximative, Expressions régulières ou Mixte ([Rechercher](#5-rechercher)).
- **Notifications et sons :** ouvre les réglages macOS des notifications de MultiRam.

### Raccourcis

<img src="../../images/en/settings-shortcuts.jpg" alt="Réglages ▸ Raccourcis" width="800">

- **Ouvrir :** ouvre l’historique ; ⌥V par défaut.
- **Secours :** un second raccourci qui fonctionne aussi dans les champs de mot de passe ; ⌃⌥V par défaut.
- **Épingler :** ⌥P. **Supprimer :** ⌥⌫.

Cliquez sur un champ et appuyez sur la nouvelle combinaison. Un raccourci avec ⌥ seul déclenche un avertissement, car il ne fonctionnera pas dans les champs de mot de passe.

### Fenêtre d’historique

<img src="../../images/en/settings.jpg" alt="Réglages ▸ Fenêtre d’historique" width="800">

- **Emplacement :** Curseur, Icône du menu, Centre de la fenêtre, Centre de l’écran ou Dernière position (avec **Réinitialiser la position**), ainsi que l’écran.
- **Épingler à :** Haut ou Bas.
- **Hauteur de l’image :** la hauteur des vignettes d’images dans la liste.
- **Format des termes trouvés :** Gras, Couleur, Italique ou Souligné.
- **Afficher le champ de recherche :** Toujours ou seulement Pendant la recherche. **Afficher le titre avant le champ de recherche.**
- **Afficher les icônes des applications :** l’icône de l’app d’où chaque élément a été copié.
- **Afficher les symboles spéciaux :** les retours à la ligne, les tabulations et les espaces de début et de fin s’affichent sous la forme ⏎, ⇥ et ·.
- **Mettre en évidence les éléments épinglés :** la teinte des lignes épinglées ; le bouton flèche rétablit la couleur du logo.

### Barre des menus

<img src="../../images/en/settings-menu-bar.jpg" alt="Réglages ▸ Barre des menus" width="800">

- **Afficher l’icône du menu :** l’apparence de l’icône, ou aucune icône. Quand l’icône est masquée, ouvrez l’historique avec le raccourci, puis les réglages avec ⌘, dans l’historique.
- **Afficher la copie récente à côté de l’icône du menu.**

### Stockage

<img src="../../images/en/settings-storage.jpg" alt="Réglages ▸ Stockage" width="800">

- **Enregistrer :** Fichiers, Images, Textes : les types de copies à conserver.
- **Taille :** le nombre d’éléments à conserver, et la place qu’occupe actuellement l’historique.
- **Trier par :** Date de dernière copie, Date de première copie ou Nombre de copies.
- **Conserver les éléments :** Toujours, ou de 1 jour à 1 an ; les éléments non épinglés plus anciens sont supprimés automatiquement.
- **Économiser la mémoire :** les images et les textes restent sur le disque et sont lus au besoin, si bien que MultiRam occupe moins de mémoire. Surtout utile avec des centaines d’éléments. Désactivé par défaut.

### Épingles

Un tableau des éléments épinglés : **Touche** (la lettre pour ⌘ + lettre), **Titre** et **Contenu**. Double-cliquez sur une cellule pour la modifier ([Épingles](#10-épingles)).

### Ignorer

<img src="../../images/en/settings-ignore.jpg" alt="Réglages ▸ Ignorer" width="800">

Trois onglets : **Applications**, **Types**, **Expressions régulières** ([détails](#13-mettre-en-pause-et-exclure-de-lhistorique)).

### Confidentialité

<img src="../../images/en/settings-privacy.jpg" alt="Réglages ▸ Confidentialité" width="800">

- **Désactiver :** met l’enregistrement en pause. Les commandes en dessous font la même chose depuis un script : `defaults write local.multiram.MultiRam ignoreEvents true` met en pause, `false` reprend ; `ignoreOnlyNextEvent true` ignore une copie.
- **Effacer l’historique en quittant** et **Effacer également le presse-papiers du système.**

### Mises à jour

<img src="../../images/en/settings-updates.jpg" alt="Réglages ▸ Mises à jour" width="800">

- La version et le build installés, et **Dernière vérification** avec l’heure de la dernière vérification. **Vérifier maintenant** interroge GitHub tout de suite.
- Quand une nouvelle version sort : **MultiRam … est disponible**, avec **Nouveautés** (la page de la version) et **Mettre à jour**. Pendant l’opération, la section affiche **Téléchargement…** avec le pourcentage, puis **Vérification du téléchargement…** et **Installation…** ; MultiRam redémarre ensuite dans la nouvelle version.
- En cas d’échec : **La mise à jour n’a pas été installée**, la raison, et **Ouvrir la page de la version**. Si la nouvelle version est en place mais que MultiRam n’a pas pu redémarrer : **Redémarrer MultiRam**.
- **Vérifier les mises à jour automatiquement :** une fois par jour.
- **Installer les mises à jour automatiquement** (activé par défaut) : après la vérification quotidienne, MultiRam installe seul une nouvelle version, uniquement pendant que la fenêtre d’historique est fermée.

Plus de détails dans [Mises à jour](#16-mises-à-jour).

### Aide

Neuf thèmes courts sur les tâches principales ; l’icône de la barre des menus ▸ Aide (⌘?) ouvre cette section.

<img src="../../images/en/help.jpg" alt="Réglages ▸ Aide" width="800">

### À propos

La version, le développeur, la licence, les liens vers le dépôt et les versions, les contacts et la carte de soutien.

<img src="../../images/en/about.jpg" alt="Réglages ▸ À propos" width="800">

## 16. Mises à jour

Une fois par jour, MultiRam demande à GitHub le numéro de la dernière version publiée. Seul le numéro de version est demandé ; votre historique ne quitte jamais votre Mac. Pour vérifier tout de suite, cliquez sur l’icône MultiRam dans la barre des menus et choisissez **Rechercher les mises à jour…**, ou ouvrez Réglages ▸ Mises à jour et cliquez sur **Vérifier maintenant**. Pour arrêter la vérification quotidienne, désactivez **Vérifier les mises à jour automatiquement**.

**Installer une mise à jour.** Ouvrez Réglages ▸ Mises à jour et cliquez sur **Mettre à jour**. Quand la vérification quotidienne trouve une nouvelle version, une fenêtre propose aussi **Mettre à jour**, **Plus tard** et **Ignorer cette version** ; **Mettre à jour** ouvre Réglages ▸ Mises à jour, où vous suivez la progression. MultiRam télécharge la nouvelle version, la vérifie, la met à la place de l’ancienne et redémarre. L’historique, les notes, les réglages et l’autorisation de coller sont conservés.

**Automatiquement.** Avec **Installer les mises à jour automatiquement** activé (c’est le cas par défaut), MultiRam fait tout cela seul après la vérification quotidienne. Il attend que la fenêtre d’historique soit fermée : il ne redémarre donc jamais pendant que vous l’utilisez. Un échec qui se reproduirait forcément (MultiRam ne peut pas écrire dans son dossier, la nouvelle version a une autre signature, le build est le même) est mémorisé pour cette version : MultiRam ne la retélécharge pas chaque jour.

**Comment MultiRam vérifie une mise à jour.** Il télécharge `MultiRam-<version>.app.zip` et `SHA256SUMS.txt` depuis la version publiée sur GitHub et compare la somme de contrôle SHA-256. Ensuite, un petit utilitaire intégré à MultiRam, `MultiRamUpdater`, n’installe la nouvelle app que si elle est signée avec le même certificat, porte le même identifiant et un numéro de build plus élevé. Il ne remplace que le MultiRam.app dont il fait partie.

**À la main.** Si une mise à jour ne peut pas être installée, Réglages ▸ Mises à jour en indique la raison et propose **Ouvrir la page de la version**. Téléchargez-y MultiRam.dmg, ouvrez-le et faites glisser MultiRam dans Applications, en remplaçant l’ancien.

**Depuis la 1.9.7 ou une version antérieure.** Ces versions ne savent pas se mettre à jour elles-mêmes : installez une fois la 1.9.8 depuis le DMG. Ensuite, les mises à jour arrivent par l’app.

## 17. Raccourcis clavier

**Partout sur le Mac**

| Touches | Action |
|---|---|
| ⌥V | ouvrir l’historique (modifiable) |
| ⌃⌥V | ouvrir l’historique, aussi dans les champs de mot de passe (modifiable) |
| ⌥V, puis de nouveau V en gardant ⌥ enfoncée | descendre dans la liste ; relâcher ⌥ pour coller |

**Dans la fenêtre d’historique**

| Touches | Action |
|---|---|
| saisie | rechercher |
| ↑ / ↓ | élément précédent / suivant |
| ⌘↑ / ⌘↓, Début / Fin | premier / dernier élément |
| Retour ou clic | coller |
| ⌥Retour ou ⌥-clic | copier seulement |
| ⇧⌘Retour ou ⇧⌘-clic | coller sans mise en forme |
| ⌘ + lettre | coller l’élément épinglé qui a cette lettre |
| Espace (recherche vide) ou ⌘Y | ouvrir ou fermer le panneau latéral |
| Maj + ↑ / ↓ | sélectionner plusieurs éléments |
| Maj-clic, ⌘-clic | sélectionner une plage, ajouter ou retirer un élément |
| ⌥P | épingler ou désépingler |
| ⌥⌫ | supprimer l’élément |
| ⌘, | Réglages |
| Échap | fermer la fenêtre |

**Dans une note :** Retour ou Échap la termine, ⇧Retour commence une nouvelle ligne.

**L’icône de la barre des menus :** clic pour le menu, ⌥-clic pour mettre en pause ou reprendre l’enregistrement, ⌥⇧-clic pour ignorer la copie suivante.

## 18. Questions et réponses

**Option + V n’ouvre pas l’historique.**
Si le curseur est dans un champ de mot de passe, macOS bloque les raccourcis avec Option seule : utilisez ⌃⌥V ou cliquez sur l’icône. Sinon, vérifiez qu’aucune autre app n’utilise ⌥V et que le raccourci est bien défini dans Réglages ▸ Raccourcis.

**L’élément est sélectionné, mais rien n’est collé.**
MultiRam a besoin de l’autorisation de coller ([section 2](#2-autoriser-multiram-à-coller)). En attendant, l’élément est copié, et ⌘V le colle.

**Où est stocké mon historique ? Est-il envoyé quelque part ?**
Uniquement sur votre Mac, dans le conteneur propre à MultiRam. La seule requête réseau est la vérification quotidienne du numéro de la dernière version sur GitHub, et vous pouvez la désactiver.

**Comment garder les mots de passe hors de l’historique ?**
La plupart des gestionnaires de mots de passe marquent leurs copies, et MultiRam les ignore (Réglages ▸ Ignorer ▸ Types). Vous pouvez aussi ajouter l’app dans Réglages ▸ Ignorer ▸ Applications, ou faire ⌥⇧-clic sur l’icône avant de copier pour ignorer une copie.

**Le bouton de texte affiche un sablier.**
macOS prépare les modèles de reconnaissance ; cela arrive une fois après une mise à jour de MultiRam ou de macOS et prend jusqu’à une minute. La reconnaissance reprend toute seule.

**Le texte reconnu contient des erreurs.**
Si possible, prenez une image plus grande ou plus nette. Les combinaisons de lettres aléatoires (mots de passe, clés) dans une police à chasse fixe sont les plus difficiles : vérifiez-les.

**Une note peut-elle être collée avec l’élément ?**
Non. Une note est pour vous seul ; l’élément est collé exactement tel qu’il a été copié.

**Comment changer de langue ?**
Réglages ▸ Général ▸ Langue, puis **Relancer maintenant**.

**Comment supprimer MultiRam ?**
Quittez-le (icône de la barre des menus ▸ Quitter) et placez MultiRam, depuis Applications, dans la corbeille. Pour supprimer aussi l’historique, supprimez le dossier `~/Library/Containers/local.multiram.MultiRam`.

**J’ai trouvé un bug ou j’ai une idée.**
Écrivez à **[pixmap1981@gmail.com](mailto:pixmap1981@gmail.com?subject=MultiRam%20History)** ou ouvrez une [issue](https://github.com/Toys-D/MultiRam/issues).

---

MultiRam History est gratuit. S’il vous aide, vous pouvez [le soutenir via PayPal](https://www.paypal.com/cgi-bin/webscr?cmd=_xclick&business=pixmap1981%40gmail.com&item_name=MultiRam+History&currency_code=USD). ← [Retour à la page principale](../../README.fr.md)
