# EA35 NORTHERN WATCH — Téléchargements

**CLOSED BETA · 13 décembre 2026**

Retrouvez ici les modules et mods nécessaires pour rejoindre notre serveur DCS **EA35 NORTHERN WATCH**. OvGME est facultatif. Les versions compatibles et les packs EA35 sont confirmés par le staff sur Discord.

## 1. Prérequis

| Élément | Téléchargement |
|---|---|
| DCS World et carte Kola | [Digital Combat Simulator](https://www.digitalcombatsimulator.com/) / gestionnaire de modules |
| F/A-18C Hornet officiel (pour voler en Hornet C ou D) | [Boutique Eagle Dynamics](https://www.digitalcombatsimulator.com/en/shop/modules/) / gestionnaire de modules |
| SRS (radio, référence testée 2.4.1.0) | [Télécharger SRS](https://github.com/ciribob/DCS-SimpleRadioStandalone/releases) |

## 2. Mods communautaires

Téléchargez les mods depuis les sources des auteurs. **La dernière version disponible n'est pas nécessairement celle du serveur** : confirmez la version avec le staff EA35. Si vous disposez déjà des bonnes versions, ne les réinstallez pas.

| Mod | Source / accès | Installation |
|---|---|---|
| UH-60L Black Hawk | [Téléchargements officiels](https://github.com/Kinkkujuustovoileipa/uh-60l/releases) (archive du mod, pas le ZIP Source code) | Saved Games, selon notice auteur |
| Civil Aircraft Mod | [Site auteur](https://cam.em-key.de/) · [Forum](https://forum.dcs.world/topic/339882-civil-aircraft-mod-cam/) | Mods/aircraft |
| VSN F-35 | [Catalogue VSN](https://filedn.eu/ldmvNCjOtAfkbhMFc1BTA2f/VSN_html_Links/VSN_MODS.html) · [Forum VSN](https://forum.dcs.world/topic/147247-vsn-flyable-aircraft-mods) | Mods/aircraft ; confirmer la version avec le staff, éviter les doublons avec Alpine Lightning |
| GrinnelliDesigns Air Show Assets | [Fiche DCS référencée](https://www.digitalcombatsimulator.com/en/files/3302379/) (disponibilité à confirmer) | Mods/tech, selon notice auteur |
| SAM Sites Asset Pack (2SAP) | [Forum auteur / téléchargement](https://forum.dcs.world/topic/275571-sam-sites-asset-pack-a-3d-assets-mod-to-populate-you-sam-sites-farp-and-other-bases/) | Mods/tech |
| Military Assets Pack Switzerland (SPTR) | Demander au staff EA35 ; accès réservé aux membres EA11 autorisés | Mods/tech, selon notice du pack |

Le pack suisse est une dépendance des missions actuelles. Contactez le staff avant de vous connecter si vous ne disposez pas de ce pack.

## 3. Avions EA35

### F/A-18D — Northern Watch 3.4.0-NW-CB01 (TEST)

> **Important : les trois anciens ZIP de la release TEST-001 ne sont plus la procédure d'installation actuelle. Ne pas les installer par-dessus la nouvelle version.**

- Pack actuel : demander au staff EA35. Le pack assemblé incluant la cellule V10 a été contrôlé techniquement ; aucun téléchargement public de ce pack complet n'est ouvert ici.
- [Cellule originale Josh-109 V10 autonome — forum auteur](https://forum.dcs.world/topic/276799-vsn-fa-18d-hornet-with-fa-18c-cockpit/) (si nécessaire ; ne pas prendre la variante CJS).
- Cockpit arrière 3.4.0, OBSERVER SYNC 3.4.0 et correctif SRS 1.0.0-TEST.
- Le module officiel F/A-18C est indispensable.
- Radio observateur et synchronisation des deux postes : validation multijoueur en cours.

#### Installation du pack complet assemblé

1. Fermer DCS. Sauvegarder les anciens fichiers EA35 concernés, les réglages personnels et Scripts/Export.lua. Mettre les anciennes versions incompatibles de côté.
2. Extraire le ZIP. Dans le dossier extrait, repérer Mods et Scripts. Copier ces deux dossiers dans le profil DCS actif (Saved Games/DCS), en acceptant la fusion des dossiers. Ne pas copier dans le répertoire principal d'installation de DCS.
3. Ouvrir Saved Games/DCS/Scripts/Export.lua avec le Bloc-notes. Créer ce fichier s'il n'existe pas. Ajouter le bloc suivant à la fin, uniquement s'il n'est pas déjà présent. Ne supprimer aucune ligne SRS ou Tacview.

~~~lua
-- ===== EA35 SYNC BEGIN =====
pcall(function() local lfs = require('lfs'); dofile(lfs.writedir()..[[Scripts\EA35_Sync\EA35_Sync.lua]]) end)
-- ===== EA35 SYNC END =====
~~~

4. Enregistrer. Lancer DCS et SRS.

Pour un pack complet déjà assemblé, aucun téléchargement séparé de la cellule n'est nécessaire. Si le staff vous fournit un pack de compléments sans cellule, suivre ses instructions spécifiques.

**Synchronisation des écrans :** dans Scripts/EA35_Sync/EA35_Sync_config.lua, le paramètre peer doit désigner l'adresse de l'autre PC sur au moins un des deux postes. Utiliser une liaison VPN commune déjà configurée et autorisée ; demander au staff en cas de doute. Ne pas publier vos adresses personnelles. Le partage des écrans n'est pas automatique via le serveur DCS avec cette version.

### F-35A EA35 — Alpine Lightning

Version identifiée : EA35_ALPINE_LIGHTNING_V0_4_2. Demander au staff le pack compatible. Le catalogue VSN de la section 2 n'est pas un téléchargement de la version EA35.

## 4. Installation manuelle ou OvGME

- **Manuelle :** extraire les archives et copier Mods et, le cas échéant, Scripts dans Saved Games/DCS. Suivre la notice de chaque auteur lorsque son arborescence diffère.
- **OvGME (facultatif) :** utiliser une configuration dont la racine est Saved Games/DCS, et importer uniquement les packs dont l'arborescence est compatible. Ne pas installer le même mod simultanément à la main et via OvGME. L'activation/désactivation du dernier pack Hornet D via OvGME reste à valider.
- Dans les deux cas, le branchement Export.lua du F/A-18D reste manuel, pour préserver SRS et Tacview.

## 5. Rejoindre Northern Watch

1. Lancer SRS et DCS.
2. Dans MULTIJOUEUR, rechercher **EA35 NORTHERN WATCH**.
3. Saisir le mot de passe transmis en privé par EA35.

Les livrées seront mises à disposition selon les autorisations des auteurs. En cas de difficulté, communiquer une capture et la version installée dans le salon assistance du Discord EA35.

**Crédits :** Eagle Dynamics, VSN, Josh-109, Strider32 et les auteurs de chaque mod communautaire. Les fichiers tiers restent soumis à leurs conditions de distribution.
