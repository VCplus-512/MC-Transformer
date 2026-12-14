<p align="center">
  <img src="./assets/mc-transformer-ko.svg" width="100%" alt="마인크래프트 기계 변신">
</p>

<p align="center"><a href="./README.md" title="Cybertronian"><img src="./assets/tabs/lang-cyber.svg" width="11%" alt="Cybertronian"></a><a href="./README_en.md" title="English"><img src="./assets/tabs/lang-en.svg" width="11%" alt="English"></a><a href="./README_zh.md" title="简体中文"><img src="./assets/tabs/lang-zh.svg" width="11%" alt="简体中文"></a><a href="./README_zh-TW.md" title="繁體中文"><img src="./assets/tabs/lang-zh-TW.svg" width="11%" alt="繁體中文"></a><a href="./README_ja.md" title="日本語"><img src="./assets/tabs/lang-ja.svg" width="11%" alt="日本語"></a><a href="./README_ko.md" title="한국어"><img src="./assets/tabs/lang-ko-active.svg" width="11%" alt="한국어"></a><a href="./README_fr.md" title="Français"><img src="./assets/tabs/lang-fr.svg" width="11%" alt="Français"></a><a href="./README_de.md" title="Deutsch"><img src="./assets/tabs/lang-de.svg" width="11%" alt="Deutsch"></a><a href="./README_ru.md" title="Русский"><img src="./assets/tabs/lang-ru.svg" width="11%" alt="Русский"></a></p>
<p align="center">
  <a href="./LICENSE"><img src="./assets/build-ko.svg" width="556" alt="Minecraft · 26.3 · 로더 · Fabric · 버전 · 알파 7.5 · 모든 권리 보유"></a>
</p>

<p align="center"><a href="#첫-변신">첫 변신</a> &nbsp; · &nbsp; <a href="#조작법">조작법</a> &nbsp; · &nbsp; <a href="#설치-방법">설치 방법</a> &nbsp; · &nbsp; <a href="#플레이-팁">플레이 팁</a> &nbsp; · &nbsp; <a href="./CHANGELOG.md">변경 내역</a> &nbsp; · &nbsp; <a href="https://github.com/VCplus-512/MC-Transformer/issues">문제 신고</a></p>

**MC Transformer**는 마인크래프트 자바 에디션에서 기계식 변신을 구현한 Fabric 모드입니다. 변신 기어(Morph Gear)로 몹이나 블록을 스캔하면 몸을 감싼 패널이 이음새를 따라 열립니다. 기존 패널이 안쪽으로 접히면서 다른 패널이 밖으로 펼쳐져 새로운 모습을 완성합니다.

<p align="center">
  <img src="./assets/sheep-to-pig.webp" width="768" alt="양 → 돼지 · 셰이더를 적용한 실제 게임 화면">
  <br>
  <sub>양 → 돼지 · 셰이더를 적용한 실제 게임 화면</sub>
</p>

## 첫 변신

**1. 변신 기어를 만드세요.** 제작대의 네 모서리에 엔드 수정을 하나씩 놓고, 위아래와 양옆의 가운데 칸에 네더라이트 파편을 하나씩 놓으세요. 정중앙에 네더의 별을 놓아 제작한 뒤 갑옷의 흉갑 슬롯에 장착하세요.

| 엔드 수정 | 네더라이트 파편 | 엔드 수정 |
| :---: | :---: | :---: |
| 네더라이트 파편 | **네더의 별** | 네더라이트 파편 |
| 엔드 수정 | 네더라이트 파편 | 엔드 수정 |

**2. 양을 찾으세요.** <kbd>V</kbd> 키를 누른 채 조준하고 키를 놓으면 파란빛이 대상을 스캔합니다. 이어서 모드가 양방향 변신 동작을 계산합니다. 진행 상황은 HUD에서 확인할 수 있습니다.

<p align="center">
  <img src="./assets/scan.webp" width="544" alt="V 키를 놓으면 파란빛이 양을 스캔합니다.">
</p>

**3. ‘변신 가능’이 표시되면 <kbd>Z</kbd> 키를 누르세요.** 양으로 변신한 상태에서 돼지를 스캔하세요. 준비가 끝나면 <kbd>Z</kbd> 키를 다시 눌러 위 영상처럼 양에서 돼지로 곧바로 변신할 수 있습니다.

> 첫 변신은 탁 트인 곳에서 시도해 보세요. 양으로 변신하면 다 자란 야생 늑대가 쫓아올 수 있습니다.

## 조작법

| 기본 키 | 동작 |
| --- | --- |
| <kbd>V</kbd> | 누른 채 조준하고 놓으면 선택한 개체나 블록을 스캔합니다. |
| <kbd>Z</kbd> | 현재 모습과 예비 모습 사이를 전환합니다. |
| <kbd>Y</kbd> | 플레이어의 모습으로 돌아갑니다. 직전 모습은 예비로 저장됩니다. |

**설정 → MC Transformer**에서 변신 미리 보기를 실행하거나 회전 카메라로 전환하고 소리와 HUD를 조절할 수 있습니다. 설정 화면의 단축키는 기본적으로 지정되어 있지 않습니다. 이전 버전에서 업데이트했다면 **조작 → 키 지정**에서 저장된 키를 확인하세요.

## 설치 방법

[Alpha 7.5](https://github.com/VCplus-512/MC-Transformer/releases/tag/v1.0.0-alpha.7.5)의 **Assets**에서 JAR 파일을 다운로드하세요. ZIP 파일에는 안내서와 이미지만 들어 있습니다.

| 구성 요소 | 안내서 기준 버전 |
| --- | --- |
| MC Transformer | `1.0.0-alpha.7.5` |
| Minecraft Java Edition | `26.3` · Java `25` |
| [Fabric Loader](https://fabricmc.net/use/installer/) | `0.20.1` |
| [Fabric API](https://modrinth.com/mod/fabric-api) | `0.169.0+26.3` |

해당 버전의 모드 JAR 파일을 받았다면 게임을 종료하세요. Fabric 게임 폴더 안의 `mods` 폴더에 JAR 파일과 Fabric API를 함께 넣으세요. MC Transformer는 한 버전만 남겨 두세요. 멀티플레이에서는 서버와 모든 클라이언트의 버전을 맞춰 주세요.

## 플레이 팁

- **모습에 따라 이동 방식이 바뀝니다.** 거미로 변신해 벽을 향해 걸으면 벽을 타고 올라갑니다. 돌고래로 변신하면 물속에서 추진력이 커집니다.
- **몹이 여러분의 모습을 알아봅니다.** 주민으로 변신하면 철 골렘이 지켜 줄 수 있습니다. 방금 화나게 한 몹은 변신한 뒤에도 여러분을 기억할 수 있습니다.
- **한 쌍으로 이루어진 블록도 스캔할 수 있습니다.** 침대나 큰 상자는 하나의 구조물로 인식합니다. 서로 관계없는 블록은 나란히 놓아도 따로 인식합니다.

<details>
<summary><strong>스캔이 끝났는데 왜 바로 변신할 수 없나요?</strong></summary>

스캔으로 대상의 외형을 기록한 다음 패널의 움직임을 계산합니다. ‘변신 가능’이 표시될 때까지 기다려 주세요. ‘공간 부족’이 표시되면 더 넓은 곳에서 다시 시도하세요.

</details>

<details>
<summary><strong>‘준비 실패’가 표시되면 어떻게 해야 하나요?</strong></summary>

현재 알파 버전에서는 외형을 가져오거나 동작을 만들 수 없는 모델이 있습니다. 서버에서 특정 개체의 스캔을 막을 수도 있습니다. 먼저 넓은 곳에서 일반 양을 스캔해 보세요.

</details>

### 문제 신고

[이슈를 작성](https://github.com/VCplus-512/MC-Transformer/issues/new)할 때 변신 전후의 모습, 모드와 마인크래프트 버전, 싱글플레이 또는 멀티플레이 여부, 재현 순서를 알려 주세요. HUD가 보이는 짧은 영상도 도움이 됩니다. 로그나 스크린샷을 공유하기 전에 개인 정보를 가려 주세요.

### 라이선스

© 2026 VCplus-512. 모든 권리 보유. · [LICENSE](./LICENSE)

MC Transformer는 비공식 마인크래프트 모드입니다. Mojang 또는 Microsoft와 관련이 없으며 두 회사의 승인을 받지 않았습니다.
