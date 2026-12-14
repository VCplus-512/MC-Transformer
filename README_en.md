<p align="center">
  <img src="./assets/mc-transformer.svg" width="100%" alt="MC Transformer">
</p>

<p align="center"><a href="./README.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README_en.md" title="English"><img src="./assets/tabs/lang-en-active.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build.svg" width="556" alt="Minecraft 26.3 · Fabric · Alpha 7.5 · All rights reserved"></a>
</p>

<p align="center"><a href="#first-morph">First morph</a> &nbsp; · &nbsp; <a href="#controls">Controls</a> &nbsp; · &nbsp; <a href="#installation">Installation</a> &nbsp; · &nbsp; <a href="#field-notes">Field notes</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">Changelog</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">Issues</a></p>

**MC Transformer** is a mechanical morphing mod for Minecraft Java Edition. Scan a mob or block with the Morph Gear, then watch your own model split along its seams. Rigid panels fold inward while a second set swings out and locks into your new shape.

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="In-game footage of a sheep unfolding into panels that reassemble as a pig in a birch forest.">
  <br>
  <sub>Sheep → Pig &nbsp; · &nbsp; In-game footage with shaders</sub>
</p>

## First morph

**1. Craft the Morph Gear.** Place four End Crystals in the corners of a crafting table, four Netherite Scraps along the edges and one Nether Star in the center. Equip the result in your **chest slot**.

| End Crystal | Netherite Scrap | End Crystal |
| :---: | :---: | :---: |
| Netherite Scrap | **Nether Star** | Netherite Scrap |
| End Crystal | Netherite Scrap | End Crystal |

**2. Find a sheep.** Hold <kbd>V</kbd> to aim and release it to scan. The blue light marks the scan. Keep an eye on the HUD while the mod prepares the motion in both directions.

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="A blue scan sweeps over a sheep after the player releases V.">
</p>

**3. Wait for Ready, then press <kbd>Z</kbd>.** Once you're a sheep, scan a pig and press <kbd>Z</kbd> again when ready. You can go straight from one animal to the other, just like in the clip above.

> Try this in a clearing. A wild adult wolf can hunt you while you're a sheep.

## Controls

| Default | Action |
| :---: | --- |
| <kbd>V</kbd> | Hold to aim. Release to scan the selected entity or block. |
| <kbd>Z</kbd> | Switch between your current form and the alternate form. |
| <kbd>Y</kbd> | Return to your player form and keep the last form as your alternate. |

Open **Options → MC Transformer** to preview the motion, switch to an orbit camera or tune the sound and HUD. The settings shortcut starts unbound. If you upgraded from an earlier build, check **Controls → Key Binds** for your saved keys.

## Installation

Download the JAR from **Assets** on the [Alpha 7.5 release page](https://github.com/VCplus-512/MC-Transformer/releases/tag/v1.0.0-alpha.7.5). The ZIP archive contains the guide and media only.

| Component | Target for this guide |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` with Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

If you have the matching mod JAR, close the game and place it alongside Fabric API in your Fabric instance's `mods` folder. Keep only one version of MC Transformer there. For multiplayer, use matching versions on the server and each client.

## Field notes

- **Movement depends on the form.** Walk into a wall as a spider to climb it. Swim as a dolphin for extra propulsion.
- **Other mobs can recognize you.** An iron golem may defend you in villager form. A mob you just provoked can still remember you after a change.
- **Some blocks come in pairs.** A bed or a double chest can scan as one structure. Two unrelated blocks side by side stay separate.

<details>
<summary><strong>Why does the scan finish before I can transform?</strong></summary>

The scan captures a target. The mod then plans how to move the panels between the two shapes. Wait for <strong>Ready</strong> before switching. If the HUD says <strong>Not enough room</strong>, step into an open area and try again.

</details>

<details>
<summary><strong>What if a target cannot be prepared?</strong></summary>

Some models cannot be captured or animated in this alpha. A server can also exclude specific entity types. Try an ordinary sheep in an open area to check your setup.

</details>

### Report a problem

[Open an issue](https://github.com/VCplus-512/MC-Transformer/issues/new) with the two forms in order, the exact mod and Minecraft versions, singleplayer or multiplayer, and the steps that triggered the problem. A short clip showing the HUD helps. Remove private details from any logs or screenshots.

### License

© 2026 VCplus-512. All rights reserved. See [LICENSE](./LICENSE).

MC Transformer is an unofficial Minecraft mod. It is not approved by or associated with Mojang or Microsoft.
