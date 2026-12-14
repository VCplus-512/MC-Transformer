<p align="center">
  <img src="./assets/mc-transformer-de.svg" width="100%" alt="MC FORMWANDLER">
</p>

<p align="center"><a href="./README_cybertronian.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de-active.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-de.svg" width="556" alt="Minecraft · 26.3 · Loader · Fabric · Version · Alpha 7.5 · Alle Rechte vorbehalten"></a>
</p>

<p align="center"><a href="#erste-verwandlung">Erste Verwandlung</a> &nbsp; · &nbsp; <a href="#steuerung">Steuerung</a> &nbsp; · &nbsp; <a href="#installation">Installation</a> &nbsp; · &nbsp; <a href="#spieltipps">Spieltipps</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">Änderungen</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">Fehler melden</a></p>

**MC Transformer** ist eine Fabric-Mod für die Minecraft Java Edition, mit der du dich mechanisch verwandeln kannst. Scanne mit dem **Morph Gear** eine Kreatur oder einen Block. Die Platten deiner Hülle öffnen sich entlang der Fugen und klappen nach innen. Ein zweiter Satz Platten schwenkt nach außen und setzt sich zu deiner neuen Gestalt zusammen.

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="Schaf → Schwein · Im Spiel mit Shadern aufgenommen">
  <br>
  <sub>Schaf → Schwein · Im Spiel mit Shadern aufgenommen</sub>
</p>

## Erste Verwandlung

**1. Stelle das Morph Gear her.** Lege je einen Enderkristall in die vier Ecken der Werkbank und je eine Netheritplatte in die Mitte jeder Kante. In die Mitte des Rasters kommt ein Netherstern. Lege das fertige Morph Gear im Brustpanzerplatz an.

| Enderkristall | Netheritplatten | Enderkristall |
| :---: | :---: | :---: |
| Netheritplatten | **Netherstern** | Netheritplatten |
| Enderkristall | Netheritplatten | Enderkristall |

**2. Suche ein Schaf.** Halte <kbd>V</kbd> zum Zielen gedrückt. Lass die Taste los, um das Schaf mit dem blauen Lichtstrahl zu scannen. Im HUD siehst du, wie die Mod die Bewegungen für beide Richtungen vorbereitet.

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="Beim Loslassen von V wandert der blaue Lichtstrahl über das Schaf.">
</p>

**3. Warte auf „Bereit“ und drücke <kbd>Z</kbd>.** Scanne als Schaf ein Schwein. Sobald die nächste Bewegung bereit ist, drücke erneut <kbd>Z</kbd>. Wie im Video kannst du direkt von einer Tiergestalt zur anderen wechseln.

> Probiere es zuerst auf einer Lichtung aus. Als Schaf kannst du von ausgewachsenen, wilden Wölfen gejagt werden.

## Steuerung

| Standardtaste | Aktion |
| --- | --- |
| <kbd>V</kbd> | Halte die Taste zum Zielen gedrückt. Lass sie los, um das anvisierte Wesen oder den Block zu scannen. |
| <kbd>Z</kbd> | Wechsle zwischen deiner aktuellen und deiner zweiten Gestalt. |
| <kbd>Y</kbd> | Kehre zur Spielergestalt zurück. Deine vorige Gestalt bleibt als zweite Gestalt verfügbar. |

Unter **Optionen → MC Transformer** kannst du die Verwandlung in der Vorschau ansehen, zur kreisenden Kamera wechseln sowie Ton und HUD anpassen. Die Taste für die Mod-Einstellungen ist anfangs nicht belegt. Prüfe nach einem Update unter **Steuerung → Tastenbelegung** deine gespeicherten Tasten.

## Installation

Dieses Repository enthält die Spielanleitung und den Bereich für Fehlermeldungen. Die JAR-Datei der Mod und der Quellcode sind hier nicht enthalten. Über **Download ZIP** erhältst du nur die Dokumentation und die Medien.

| Komponente | Version für diese Anleitung |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` · Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

Wenn du die passende JAR-Datei hast, beende das Spiel und lege die Datei zusammen mit Fabric API in den Ordner `mods` deiner Fabric-Instanz. Behalte nur eine Version von MC Transformer. Im Mehrspielermodus müssen auf dem Server und allen Clients dieselben Versionen installiert sein.

## Spieltipps

- **Fortbewegung.** Lauf als Spinne gegen eine Wand, um daran hochzuklettern. Als Delfin hast du beim Schwimmen mehr Vortrieb.
- **Reaktionen der Kreaturen.** Als Dorfbewohner wirst du unter Umständen von einem Eisengolem beschützt. Eine Kreatur, die du gerade provoziert hast, kann dich nach einer Verwandlung wiedererkennen.
- **Zusammengehörige Blöcke.** Ein Bett oder eine Doppeltruhe lässt sich als Ganzes scannen. Zwei unabhängige Blöcke bleiben auch nebeneinander getrennt.

<details>
<summary><strong>Warum kann ich mich nach dem Scan noch nicht verwandeln?</strong></summary>

Der Scan erfasst das Aussehen des Ziels. Anschließend berechnet die Mod die Bewegungen der Platten. Warte, bis „Bereit“ erscheint. Bei „Zu wenig Platz“ versuche es an einer freien Stelle erneut.

</details>

<details>
<summary><strong>Was bedeutet „Vorbereitung fehlgeschlagen“?</strong></summary>

Bei manchen Modellen kann die Alpha-Version das Aussehen oder die Bewegung noch nicht erfassen. Außerdem kann der Server bestimmte Wesen vom Scan ausschließen. Teste den Ablauf mit einem gewöhnlichen Schaf auf einer freien Fläche.

</details>

### Fehler melden

[Erstelle ein Issue](https://github.com/VCplus-512/MC-Transformer/issues/new) und nenne die Ausgangs- und Zielgestalt, die Versionen von Minecraft und der Mod, den Spielmodus (Einzel- oder Mehrspieler) und die Schritte zum Nachstellen. Ein kurzes Video mit sichtbarem HUD hilft uns. Entferne private Angaben aus Protokollen und Screenshots.

### Lizenz

© 2026 VCplus-512. Alle Rechte vorbehalten. · [LICENSE](./LICENSE)

MC Transformer ist eine inoffizielle Minecraft-Mod. Sie steht in keiner Verbindung zu Mojang oder Microsoft und wurde von keinem der beiden Unternehmen genehmigt.
