<p align="center">
  <img src="./assets/mc-transformer-fr.svg" width="100%" alt="MC TRANSFORMEUR">
</p>

<p align="center"><a href="./README_cybertronian.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr-active.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-fr.svg" width="556" alt="Minecraft · 26.3 · Chargeur · Fabric · Version · Alpha 7.5 · Tous droits réservés"></a>
</p>

<p align="center"><a href="#première-transformation">Première transformation</a> &nbsp; · &nbsp; <a href="#commandes">Commandes</a> &nbsp; · &nbsp; <a href="#installation">Installation</a> &nbsp; · &nbsp; <a href="#conseils">Conseils</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">Nouveautés</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">Signaler un problème</a></p>

**MC Transformer** est un mod de métamorphose mécanique pour Minecraft Java Edition. Scannez une créature ou un bloc avec le **Morph Gear**. Les plaques de votre enveloppe s’écartent le long des jointures et se replient vers l’intérieur. Une seconde série de plaques se déploie et s’emboîte pour former votre nouvelle silhouette.

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="Mouton → Cochon · Séquence filmée en jeu avec des shaders">
  <br>
  <sub>Mouton → Cochon · Séquence filmée en jeu avec des shaders</sub>
</p>

## Première transformation

**1. Fabriquez le Morph Gear.** Sur l’établi, placez un cristal de l’End à chaque coin, des fragments de netherite au milieu de chacun des quatre côtés et une étoile du Nether au centre. Équipez le Morph Gear dans l’emplacement du plastron.

| Cristal de l’End | Fragments de netherite | Cristal de l’End |
| :---: | :---: | :---: |
| Fragments de netherite | **Étoile du Nether** | Fragments de netherite |
| Cristal de l’End | Fragments de netherite | Cristal de l’End |

**2. Trouvez un mouton.** Maintenez <kbd>V</kbd> pour viser, puis relâchez la touche pour lancer le scan. Le faisceau bleu balaie la cible. Suivez ensuite sur le HUD la préparation des mouvements dans les deux sens.

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="Le faisceau bleu parcourt le mouton quand vous relâchez V.">
</p>

**3. Attendez que le HUD affiche « Prêt », puis appuyez sur <kbd>Z</kbd>.** Une fois en mouton, scannez un cochon. Quand le mouvement est prêt, appuyez de nouveau sur <kbd>Z</kbd> pour passer directement d’un animal à l’autre.

> Faites votre premier essai dans une clairière. Sous forme de mouton, vous pouvez devenir la proie d’un loup adulte sauvage.

## Commandes

| Touche par défaut | Action |
| --- | --- |
| <kbd>V</kbd> | Maintenez la touche pour viser, puis relâchez-la pour scanner l’entité ou le bloc ciblé. |
| <kbd>Z</kbd> | Passez de votre forme actuelle à votre forme de réserve et inversement. |
| <kbd>Y</kbd> | Reprenez votre forme de joueur. La forme précédente devient votre forme de réserve. |

Ouvrez **Options → MC Transformer** pour prévisualiser la transformation, activer la caméra orbitale ou régler le son et le HUD. Aucun raccourci n’est attribué aux réglages par défaut. Après une mise à jour, vérifiez vos touches dans **Contrôles → Assignation des touches**.

## Installation

Ce dépôt contient le guide de jeu et permet de signaler des problèmes. Il ne contient ni le fichier JAR du mod ni son code source. Le bouton **Download ZIP** télécharge uniquement les documents et les médias.

| Composant | Version du guide |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` · Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

Si vous possédez le fichier JAR correspondant, fermez le jeu et placez-le avec Fabric API dans le dossier `mods` de votre instance Fabric. Ne gardez qu’une version de MC Transformer. En multijoueur, installez les mêmes versions sur le serveur et sur chaque client.

## Conseils

- **Déplacements.** Avancez contre un mur sous forme d’araignée pour l’escalader. Sous forme de dauphin, vous gagnez en propulsion dans l’eau.
- **Réactions des créatures.** Un golem de fer peut vous défendre si vous avez l’apparence d’un villageois. Une créature que vous venez de provoquer peut encore vous reconnaître après la transformation.
- **Blocs associés.** Un lit ou un double coffre peut être scanné en entier. Deux blocs ordinaires côte à côte restent distincts.

<details>
<summary><strong>Pourquoi faut-il attendre après le scan ?</strong></summary>

Le scan enregistre l’apparence de la cible. Le mod calcule ensuite le mouvement des plaques. Attendez le message « Prêt ». Si « Espace insuffisant » apparaît, réessayez dans un endroit plus dégagé.

</details>

<details>
<summary><strong>Que faire si le HUD affiche « Échec de la préparation » ?</strong></summary>

Cette version alpha ne peut pas encore capturer ou animer certains modèles. Le serveur peut aussi exclure certaines entités. Essayez de scanner un mouton ordinaire dans un espace dégagé.

</details>

### Signaler un problème

[Ouvrez un ticket](https://github.com/VCplus-512/MC-Transformer/issues/new) en indiquant les formes de départ et d’arrivée, les versions du mod et de Minecraft, le mode solo ou multijoueur et les étapes à reproduire. Une courte vidéo où le HUD est visible nous aidera. Masquez toute information privée avant de partager des captures ou des journaux.

### Licence

© 2026 VCplus-512. Tous droits réservés. · [LICENSE](./LICENSE)

MC Transformer est un mod Minecraft non officiel. Il n’est ni approuvé par Mojang ou Microsoft, ni affilié à ces sociétés.
