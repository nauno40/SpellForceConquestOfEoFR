# Traduction Française pour SpellForce: Conquest of Eo

Ce mod fournit une traduction française complète et corrigée pour **SpellForce: Conquest of Eo**.

## Description

Ce projet vise à offrir une localisation française intégrale et soignée pour le jeu. Tous les textes, y compris les dialogues, les descriptions de sorts, d'objets, de quêtes et l'interface utilisateur, ont été traduits. Une attention particulière a été portée à la cohérence du lore et à la correction des bugs de traduction présents dans les versions précédentes.

## Contenu et Extensions

Cette traduction a été réalisée avec l'assistance de l'IA **Gemini 3** (Google) pour garantir une haute qualité contextuelle.

Elle couvre le jeu de base ainsi que toutes les extensions sorties à ce jour :
- **Demon Scourge**
- **Weaver's Realms**
- **Children of Nor**

## Installation

1. Assurez-vous que le jeu **SpellForce: Conquest of Eo** est installé.
2. Localisez votre dossier de documents du jeu. Il se trouve généralement ici :
   `C:\Users\[VotreNom]\Documents\My Games\Spellforce - Conquest of Eo\content\`
   *(Si le dossier `content` n'existe pas, créez-le).*
3. Copiez le dossier `translation.FR` de ce mod à l'intérieur du dossier `content`.
   - Le chemin final devrait être : `...\Spellforce - Conquest of Eo\content\translation.FR\`
4. Lancez le jeu. Si la traduction n'est pas détectée automatiquement, vérifiez les options de langue dans le menu principal.

## Steam Deck

Sur Steam Deck, le jeu tourne avec Proton : son dossier « Documents » se trouve donc dans le préfixe Proton du jeu (identifiant Steam : `1581770`).

1. Lancez le jeu au moins une fois pour que le préfixe soit créé.
2. Passez en **mode Bureau** et ouvrez le gestionnaire de fichiers. Affichez les fichiers cachés (`Ctrl+H`), car le dossier `.local` est masqué.
3. Copiez le dossier `translation.FR` dans :
   `/home/deck/.local/share/Steam/steamapps/compatdata/1581770/pfx/drive_c/users/steamuser/Documents/My Games/Spellforce - Conquest of Eo/content/`
   *(Si le dossier `content` n'existe pas, créez-le).*
4. Relancez le jeu et choisissez le français dans les options de langue.

Si le dossier `compatdata/1581770` est absent à cet endroit (jeu installé sur carte SD, par exemple), cherchez-le dans le dossier `steamapps/compatdata/` de la bibliothèque Steam où le jeu est installé.

## Régénérer la Version Anglaise

Après une mise à jour du jeu, on peut lui faire régénérer le fichier des textes anglais, afin de repérer les lignes nouvelles ou modifiées à traduire.

1. Dans Steam, ouvrez les **Propriétés** du jeu → **Général** → **Options de lancement** et ajoutez : `--moddeveloper`
2. Lancez le jeu : le mode développeur de mods est actif. Créez un nouveau mod à partir de la langue `EN`, en lui donnant un nom différent de `FR` (par exemple `FRA`) pour ne pas écraser la traduction installée.
3. Le jeu crée le dossier `translation.FRA` dans `content`, à côté de `translation.FR`. Le fichier `translation.FRA\Localization\localization.FRA.csv` contient tous les textes anglais de la version installée, dont le numéro figure sur la première ligne (ex. `Id;Text;01.11.32090`).
4. Dans ce dépôt, ce fichier sert de référence anglaise sous le nom `translation.FR/Localization/localization.FR_OLD.csv` : remplacez-le par le fichier généré, puis utilisez `git diff` pour voir ce qui a changé depuis la version précédente.

## État de la Traduction

- **Textes** : 100% traduits.
- **Version** : 1.0 (Février 2026)
- **Corrections** :
  - Traduction intégrale des textes manquants ("In Zarach's Name", etc.).
  - Correction des erreurs de formatage et des doublons (ex: `Rune_Copper_A`).
  - Amélioration de la clarté et du style.
  - Vérification complète de l'intégrité du fichier.

## Crédits

Traduction réalisée par **Nauno40**.

## Avertissement

Ceci est un mod non officiel créé par un fan. Il n'est pas associé à Owned by Gravity ou THQ Nordic.
