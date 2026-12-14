<p align="center">
  <img src="./assets/mc-transformer-zh.svg" width="100%" alt="我的世界 机械变形">
</p>

<p align="center"><a href="./README.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README_en.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh-active.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-zh.svg" width="556" alt="我的世界 26.3 · Fabric · 预览版 7.5 · 保留所有权利"></a>
</p>

<p align="center"><a href="#第一次变形">第一次变形</a> &nbsp; · &nbsp; <a href="#按键">按键</a> &nbsp; · &nbsp; <a href="#安装">安装</a> &nbsp; · &nbsp; <a href="#玩法细节">玩法细节</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">更新日志</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">问题反馈</a></p>

**MC Transformer** 是一款 Minecraft Java 版机械变形模组。装备变形齿轮，扫描生物或方块，你身上的外壳就会沿接缝打开。原来的板件向内折叠，藏在里面的另一套板件随之翻出，拼成新的形态。

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="实机演示。一只羊的白色外壳分离，粉色板件翻出并闭合成猪。">
  <br>
  <sub>羊 → 猪　·　实机录制，使用光影</sub>
</p>

## 第一次变形

**1. 合成变形齿轮。** 工作台四角放 4 个末影水晶，四边中间放 4 个下界合金碎片，正中放 1 颗下界之星。合成后装备到**胸部槽**。

| 末影水晶 | 下界合金碎片 | 末影水晶 |
| :---: | :---: | :---: |
| 下界合金碎片 | **下界之星** | 下界合金碎片 |
| 末影水晶 | 下界合金碎片 | 末影水晶 |

**2. 找一只羊。** 按住 <kbd>V</kbd> 瞄准，松开后蓝色光束会扫过目标。扫描结束后，模组还要计算往返两个方向的变形动作，可以在游戏界面上查看进度。

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="松开 V，蓝色光束扫过羊的身体。">
</p>

**3. 等待「双向就绪」，再按 <kbd>Z</kbd>。** 变成羊以后，接着扫描一只猪。准备好后再按 <kbd>Z</kbd>，就能像上面的实机演示一样，从羊直接变成猪。

> 建议找块空地练习。变成羊以后，附近的成年野狼可能会来追你。

## 按键

| 默认按键 | 操作 |
| :---: | --- |
| <kbd>V</kbd> | 按住瞄准，松开扫描选中的实体或方块。 |
| <kbd>Z</kbd> | 在当前形态和备用形态之间切换。 |
| <kbd>Y</kbd> | 回归玩家形态，并将回归前的形态保留为备用。 |

打开**选项 → MC Transformer**，可以预览变形、切换环绕镜头、调整声音和界面。设置快捷键默认未绑定。从旧版本升级的玩家可在「控制 → 按键绑定」中查看已保存的按键。

## 安装

在 [Alpha 7.5 发布页](https://github.com/VCplus-512/MC-Transformer/releases/tag/v1.0.0-alpha.7.5) 的 **Assets** 下下载 JAR 文件。GitHub 的 ZIP 压缩包只包含指南和展示素材。

| 组件 | 本指南对应版本 |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java 版 | `26.3`，使用 Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

拿到对应版本的模组 JAR 后，关闭游戏，将它和 Fabric API 一起放进 Fabric 实例的 `mods` 文件夹。只保留一个版本的 MC Transformer。联机时，服务端和每位玩家的客户端都应安装相同版本。

## 玩法细节

- **不同形态有各自的移动方式。** 变成蜘蛛，贴着墙往前走就能向上爬。变成海豚，在水里游动会获得额外推力。
- **生物会辨认你的身份。** 变成村民后，铁傀儡可能会保护你。刚被你惹怒的生物也可能在变形后继续认出你。
- **部分方块可以成对扫描。** 床和大型箱子可以作为一个整体扫描。普通方块紧挨着放，仍然各自独立。

<details>
<summary><strong>为什么扫描结束了还不能变形？</strong></summary>

扫描负责记录目标外观，之后还要计算两种形态之间的板件运动。等界面显示「双向就绪」再切换。如果看到「空间不足」，请先移到更开阔的位置。

</details>

<details>
<summary><strong>遇到「准备失败」怎么办？</strong></summary>

当前 Alpha 版本对部分模型的外观采集和动作生成仍有限制。服务器也可以禁用特定实体的扫描。可以先在空地上扫描一只普通的羊，检查基本操作是否正常。

</details>

### 问题反馈

[提交 Issue](https://github.com/VCplus-512/MC-Transformer/issues/new) 时，请写明变形前后的形态及顺序、模组与 Minecraft 版本、单人或联机环境，以及复现步骤。如果方便，附上能看到状态面板的短视频。分享日志或截图前，请先遮掉私人信息。

### 版权声明

© 2026 VCplus-512。保留所有权利。详见 [LICENSE](./LICENSE)。

MC Transformer 是独立制作的非官方 Minecraft 模组，与 Mojang 或 Microsoft 没有关联，也未获其认可。
