# EA35 NORTHERN WATCH : préparer DCS pour rejoindre le serveur (TEST 001)

Serveur : **EA35 NORTHERN WATCH**. Le mot de passe vous est donné en privé par EA35 : il n'est écrit nulle part ici.

Tout se fait dans votre dossier **Saved Games\DCS** (exemple : `C:\Users\<vous>\Saved Games\DCS`). Le dossier d'installation de DCS n'est jamais modifié.

---

## 1. OBLIGATOIRE : sans ces éléments, DCS refuse l'accès au serveur

| Élément | Où l'obtenir | Installation |
|---|---|---|
| Carte **Kola** (Eagle Dynamics, payant) | [Boutique ED](https://www.digitalcombatsimulator.com/en/shop/terrains/) | Module Manager de DCS |
| **F/A-18C Hornet** (Eagle Dynamics, payant) | [Boutique ED](https://www.digitalcombatsimulator.com/en/shop/modules/) | Module Manager de DCS |
| **SRS** (radio) | [Page officielle (GitHub Ciribob)](https://github.com/ciribob/DCS-SimpleRadioStandalone/releases) | Installeur officiel |
| **VSN F-35** | [Page officielle VSN (forum ED)](https://forum.dcs.world/topic/147247-vsn-flyable-aircraft-mods) | Dossier `VSN_F35` dans `Saved Games\DCS\Mods\aircraft` |
| **UH-60L Black Hawk** | [Page officielle de l'auteur](https://www.patreon.com/posts/uh60l-mod-2-0-138859868) | Dossier `uh60l` dans `Saved Games\DCS\Mods\aircraft` |
| **Civil Aircraft Mod** | [Site officiel CAM](https://cam.em-key.de/) | Extraire le .7z, dossier `Civil Aircraft Mod` dans `Saved Games\DCS\Mods\aircraft` |
| **GrinnelliDesigns Air Show Assets** | [ED User Files](https://www.digitalcombatsimulator.com/en/files/3302379/) | Dossier dans `Saved Games\DCS\Mods\tech` |
| **SAM Sites Asset Pack** | [Page officielle (forum ED)](https://forum.dcs.world/topic/275571-sam-sites-asset-pack) | Dossier `SAMSitesAssetPack` dans `Saved Games\DCS\Mods\tech` |
| **Military Assets Pack Switzerland** | Transmis en privé par EA35 aux membres EA11 autorisés (diffusion publique interdite par ses auteurs). Demandez-le sur le Discord EA11. | Archive prête pour OvGME, ou dossier `SPTR - Military Assets Pack SWITZERLAND_1K910` dans `Saved Games\DCS\Mods\tech` |

Ces mods appartiennent à leurs auteurs. EA35 n'a pas le droit de les redistribuer : téléchargez-les à leur source officielle.
Vous pouvez les installer **avec OvGME** (racine `Saved Games\DCS`) ou **à la main** (copie des dossiers aux emplacements indiqués).
Si vous les avez déjà, rien à refaire.

## 2. HORNET D BIPLACE (seulement pour les deux places F/A-18D EA35)

1. Cellule **EA35 Hornet D** : installeur EA35 HORNET D CLIENT R3, transmis par EA35 (il contient des éléments VSN non redistribuables publiquement).
2. Mods EA35 ci-dessous : **[téléchargement (dernière version)](https://github.com/EA35-Development/NW-MODS/releases/latest)**, sans compte GitHub.

| Archive | Contenu | Version |
|---|---|---|
| `EA35_ea35-hornet-d-v2_3.4.0-CB01.zip` | cockpit arrière et OBSERVER SYNC | 3.4.0-CB01 |
| `EA35_ea35-hornet-d-v2_3.4.0-CB01_REGLAGES_INITIAUX.zip` | réglages initiaux (une seule fois) | 3.4.0-CB01 |
| `EA35_ea35-hornet-d-srs-fix_1.0.0-TEST.zip` | correctif radio SRS du Hornet D | 1.0.0-TEST |

**Avec OvGME** : copiez les deux archives `..._3.4.0-CB01.zip` et `..._srs-fix_...zip` **sans les décompresser** dans le dossier des mods de votre configuration OvGME (racine `Saved Games\DCS`), puis activez-les. Pour revenir en arrière, désactivez-les.

**Sans OvGME** : décompressez chaque archive et copiez le contenu du dossier obtenu (`Mods`, `Scripts`) dans `Saved Games\DCS`. Pour revenir en arrière, supprimez les dossiers copiés.

**Réglages initiaux** : seulement si `Saved Games\DCS\Scripts\EA35_Sync\EA35_Sync_config.lua` n'existe pas. Décompressez l'archive, puis copiez son dossier `Scripts` dans `Saved Games\DCS`. Ne la confiez pas à OvGME.

## 3. OPTIONNEL

Aucun élément optionnel n'est publié pour l'instant. Les livrées EA35 attendent l'accord de leurs auteurs.

## 4. Rejoindre

1. Lancez **SRS**, puis **DCS**.
2. **MULTIJOUEUR** : recherchez `EA35`, choisissez **EA35 NORTHERN WATCH**, puis **REJOINDRE**.
3. Saisissez le mot de passe transmis par EA35.

## Vérifier les fichiers

`certutil -hashfile <archive>.zip SHA256` doit donner la valeur de `SHA256SUMS.txt`. Le contenu exact de chaque archive est listé dans `INVENTAIRE_OVGME.txt`.

Version TEST. Un problème : signalez-le à EA35 sur Discord.
