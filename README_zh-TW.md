<p align="center">
  <img src="./assets/mc-transformer-zh-TW.svg" width="100%" alt="我的世界 機械變形">
</p>

<p align="center"><a href="./README.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README_en.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW-active.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-zh-TW.svg" width="556" alt="Minecraft · 26.3 · 載入器 · Fabric · 版本 · 預覽版 7.5 · 保留所有權利"></a>
</p>

<p align="center"><a href="#第一次變形">第一次變形</a> &nbsp; · &nbsp; <a href="#按鍵操作">按鍵操作</a> &nbsp; · &nbsp; <a href="#安裝方式">安裝方式</a> &nbsp; · &nbsp; <a href="#玩法提示">玩法提示</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">更新日誌</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">回報問題</a></p>

**MC Transformer** 是一款 Minecraft Java 版的機械變形模組。裝備變形齒輪（Morph Gear）並掃描生物或方塊後，你身上的外殼會沿著接縫打開。原本的板件向內摺疊，另一組板件從內側翻出，拼成新的外形。

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="綿羊 → 豬　·　遊戲實錄，已啟用光影">
  <br>
  <sub>綿羊 → 豬　·　遊戲實錄，已啟用光影</sub>
</p>

## 第一次變形

**1. 合成變形齒輪。** 在工作台的四個角各放一個終界水晶，四邊的中間各放一個獄髓碎片，正中央放一顆地獄之星。合成後，將變形齒輪裝備到胸甲欄位。

| 終界水晶 | 獄髓碎片 | 終界水晶 |
| :---: | :---: | :---: |
| 獄髓碎片 | **地獄之星** | 獄髓碎片 |
| 終界水晶 | 獄髓碎片 | 終界水晶 |

**2. 找一隻綿羊。** 按住 <kbd>V</kbd> 瞄準，放開後，藍色光束會掃過目標。接著模組會計算來回兩個方向的變形動作，你可以在狀態面板查看進度。

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="放開 V 後，藍色光束掃過綿羊。">
</p>

**3. 等面板顯示「雙向就緒」，再按 <kbd>Z</kbd>。** 變成綿羊後，接著掃描一隻豬。等動作準備好再按一次 <kbd>Z</kbd>，就能像上方的影片一樣，直接從綿羊變成豬。

> 第一次變形建議找塊空地。變成綿羊後，附近的成年野狼可能會追捕你。

## 按鍵操作

| 預設按鍵 | 操作 |
| --- | --- |
| <kbd>V</kbd> | 按住瞄準，放開後掃描選取的實體或方塊。 |
| <kbd>Z</kbd> | 在目前形態與備用形態之間切換。 |
| <kbd>Y</kbd> | 恢復玩家原形，並將先前的形態保留為備用。 |

開啟「選項 → MC Transformer」即可預覽變形、切換環繞鏡頭、調整音效及狀態面板。設定畫面的快捷鍵預設未綁定。從舊版升級後，可以到「按鍵設定 → 按鍵綁定」確認已儲存的按鍵。

## 安裝方式

在 [Alpha 7.5 發布頁](https://github.com/VCplus-512/MC-Transformer/releases/tag/v1.0.0-alpha.7.5) 的 **Assets** 中下載 JAR 檔案。GitHub 的 ZIP 壓縮檔只包含指南與展示素材。

| 元件 | 本指南對應版本 |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` · Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

取得對應版本的模組 JAR 後，關閉遊戲，將它和 Fabric API 一起放進 Fabric 遊戲實例的 `mods` 資料夾。請只保留一個版本的 MC Transformer。多人遊戲時，伺服器和每位玩家的用戶端都要安裝相同版本。

## 玩法提示

- **移動方式會隨形態改變。** 變成蜘蛛後，貼著牆向前走就能往上爬。變成海豚後，在水裡游動會獲得額外推力。
- **生物會辨認你的身分。** 變成村民時，鐵魔像可能會保護你。剛被你激怒的生物也可能在你變形後繼續認出你。
- **部分方塊可以成對掃描。** 床和大型儲物箱可以當作一個整體掃描。一般方塊並排放置，仍然各自獨立。

<details>
<summary><strong>為什麼掃描結束了還不能變形？</strong></summary>

掃描會記錄目標的外觀，接著模組才會計算板件如何移動。等面板顯示「雙向就緒」再切換。若顯示「空間不足」，請移到更開闊的地方再試一次。

</details>

<details>
<summary><strong>出現「準備失敗」時該怎麼辦？</strong></summary>

目前的 Alpha 版仍有部分模型無法擷取外觀或產生動作。伺服器也能禁止掃描特定實體。可以先在空地上掃描一隻普通的綿羊，確認基本操作是否正常。

</details>

### 回報問題

[建立 Issue](https://github.com/VCplus-512/MC-Transformer/issues/new) 時，請依順序列出變形前後的形態、模組與 Minecraft 版本、單人或多人環境，以及重現問題的步驟。如果方便，請附上看得到狀態面板的短片。分享紀錄檔或截圖前，記得遮住私人資訊。

### 版權聲明

© 2026 VCplus-512. 保留所有權利。 · [LICENSE](./LICENSE)

MC Transformer 是非官方 Minecraft 模組，與 Mojang 或 Microsoft 沒有關聯，也未獲其認可。
