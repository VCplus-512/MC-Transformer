<p align="center">
  <img src="./assets/mc-transformer-ja.svg" width="100%" alt="マイクラ 機械変形">
</p>

<p align="center"><a href="./README.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README_en.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja-active.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-ja.svg" width="556" alt="Minecraft · 26.3 · ローダー · Fabric · バージョン · α 7.5 · 無断転載禁止"></a>
</p>

<p align="center"><a href="#初めての変形">初めての変形</a> &nbsp; · &nbsp; <a href="#操作方法">操作方法</a> &nbsp; · &nbsp; <a href="#導入方法">導入方法</a> &nbsp; · &nbsp; <a href="#遊び方のヒント">遊び方のヒント</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">更新履歴</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">不具合の報告</a></p>

**MC Transformer** は、Minecraft Java 版で機械仕掛けの変形を楽しめる Fabric 用 Mod です。変形ギア（Morph Gear）でモブやブロックをスキャンすると、体を覆うパネルが継ぎ目から開きます。元のパネルが内側に折りたたまれ、別のパネルがせり出して新しい姿を形作ります。

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="ヒツジ → ブタ　·　シェーダーを使用したゲーム内映像">
  <br>
  <sub>ヒツジ → ブタ　·　シェーダーを使用したゲーム内映像</sub>
</p>

## 初めての変形

**1. 変形ギアを作る。** 作業台の四隅にエンドクリスタルを、上下左右の辺の中央にネザライトの欠片を1個ずつ置きます。真ん中にネザースターを置いてクラフトし、チェストプレートのスロットに装備してください。

| エンドクリスタル | ネザライトの欠片 | エンドクリスタル |
| :---: | :---: | :---: |
| ネザライトの欠片 | **ネザースター** | ネザライトの欠片 |
| エンドクリスタル | ネザライトの欠片 | エンドクリスタル |

**2. ヒツジを探す。** <kbd>V</kbd> を押しながら狙いを定め、離すと青い光がヒツジをスキャンします。その後、行きと帰りの両方の動きを計算します。進み具合は HUD で確認できます。

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="V キーを離すと、青い光がヒツジをスキャンします。">
</p>

**3. 「変形可能」と表示されたら <kbd>Z</kbd> を押す。** ヒツジになったら、次はブタをスキャンしてみましょう。準備ができたらもう一度 <kbd>Z</kbd> を押すと、上の映像のようにヒツジから直接ブタに変形できます。

> 最初は広い場所で試してみましょう。ヒツジの姿でいると、大人の野生のオオカミに狙われることがあります。

## 操作方法

| 初期設定 | 操作 |
| --- | --- |
| <kbd>V</kbd> | 長押しで狙いを定め、離すと対象のエンティティやブロックをスキャンします。 |
| <kbd>Z</kbd> | 現在の姿と控えの姿を切り替えます。 |
| <kbd>Y</kbd> | プレイヤーの姿に戻ります。直前の姿は控えとして残ります。 |

「設定 → MC Transformer」で変形のプレビュー、周回カメラへの切り替え、音量や HUD の調整ができます。設定画面のショートカットは初期状態では未割り当てです。以前のバージョンから更新した場合は「操作設定 → キー割り当て」で現在の設定をご確認ください。

## 導入方法

[Alpha 7.5](https://github.com/VCplus-512/MC-Transformer/releases/tag/v1.0.0-alpha.7.5) の **Assets** から JAR ファイルをダウンロードしてください。ZIP にはガイドと画像のみが含まれます。

| 項目 | このガイドの対象バージョン |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` · Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

対応する Mod の JAR ファイルを入手したら、ゲームを終了し、Fabric API と一緒に Fabric のゲームディレクトリ内の `mods` フォルダーに入れてください。MC Transformer は1バージョンだけ残します。マルチプレイでは、サーバーとすべてのクライアントでバージョンをそろえてください。

## 遊び方のヒント

- **姿によって移動方法が変わります。** クモの姿で壁に向かって歩くと壁を登れます。イルカになると水中での推進力が増します。
- **モブは姿を見分けます。** 村人の姿ならアイアンゴーレムが守ってくれることがあります。ただし、直前に怒らせたモブは、変形してもあなたのことを覚えている場合があります。
- **一組のブロックもスキャンできます。** ベッドやラージチェストはひとまとまりとして扱えます。無関係なブロックは隣り合わせでも別々に扱われます。

<details>
<summary><strong>スキャンが終わってもすぐに変形できないのはなぜですか？</strong></summary>

スキャンで対象の外見を記録してから、パネルの動きを計算します。「変形可能」と表示されるまでお待ちください。「空間不足」と表示されたら、広い場所に移動して再度お試しください。

</details>

<details>
<summary><strong>「準備失敗」と表示されたらどうすればいいですか？</strong></summary>

アルファ版では、外見を取得できないモデルや動きを生成できないモデルがあります。サーバー側で特定のエンティティを除外することもできます。まずは広い場所で普通のヒツジをスキャンしてみてください。

</details>

### 不具合の報告

[Issue を作成](https://github.com/VCplus-512/MC-Transformer/issues/new)し、変形前と変形後の姿、Mod と Minecraft のバージョン、シングルプレイかマルチプレイか、再現手順を記載してください。HUD が見える短い動画も役に立ちます。ログやスクリーンショットを共有する前に個人情報を隠してください。

### ライセンス

© 2026 VCplus-512. すべての権利を留保します。 · [LICENSE](./LICENSE)

MC Transformer は非公式の Minecraft Mod です。Mojang および Microsoft とは関係がなく、両社の承認を受けていません。
