# 얽힌 숲 | Forest Relay

**[브라우저에서 플레이](https://sigco3111.github.io/forest-relay/)** · 미리보기 v0.120

한 그루를 키우면 그늘, 바람막이, 낙엽이 남습니다. 다음 나무는 그 숲에서 시작합니다. 첫 자생 관찰을 통과한 뒤에도 같은 숲을 계속 돌보는 브라우저 전략 게임입니다.

![안개골의 첫 세대, 봄비 속 은자작나무](forest-relay-care.webp)

## 어떻게 플레이하나요?

1. **자리를 고릅니다.** 계곡 지도에서 빛, 흙 수분, 선대의 그늘과 바람막이를 보고 수종을 고릅니다. 심기 전에는 손질 없이 보낼 첫 철이나 이어지는 네 철을 미리 볼 수 있습니다.
2. **한 철씩 보냅니다.** 날씨를 읽고 손길 두 번을 어디에 쓸지 정합니다. 큰 피해를 입으면 수관 일부를 내주고 회복하거나, 건강을 더 잃는 대신 같은 시련을 견디는 힘을 남길 수 있습니다. 그 내성은 거둔 종자에 이어질 수 있습니다.
3. **다음 세대로 넘깁니다.** 세 세대를 마친 뒤 자연 묘목을 관찰하세요. 첫 자생 관찰을 통과하면 바람등성이가 열립니다. 이후 보전과 선택 도전을 진행하거나 내 속도로 숲을 계속 키울 수 있습니다. 도전 실패로 숲이 초기화되지는 않습니다.

### 무엇을 남길 것인가

- **3개 구역, 22자리, 42수종.** 안개골, 바람등성이, 물안개 습지에서 자리마다 빛·바람·수분 조건이 다릅니다. 계절, 날씨, 피해 효과는 총 12종입니다.
- **선대가 남기는 조건.** 그늘과 방풍이 어린 나무를 돕지만 숲이 빽빽해지면 솎거나 빈터를 찾아야 합니다. 가을에 거둔 종자는 다음 묘목에 쓸 수 있습니다.
- **선택 도전.** 빈터에서는 두 손질을 하는 철과 남겨야 할 낙엽이 충돌합니다. 혼합 숲에서는 해충을 막되 다음 세대의 그늘을 보전하고, 습지에서는 물길을 내되 흙을 너무 말리지 않아야 합니다.
- **숲 기록.** 세대별 건강, 손질과 시련, 수종 가족, 자연 성목, 종자와 도전 결과를 봅니다. 지나간 돌봄 철의 나무 연출도 다시 볼 수 있습니다.

## 실행과 저장

- **설치 없이:** [플레이 페이지](https://sigco3111.github.io/forest-relay/)를 엽니다. 기본 보기에서는 카메라가 움직이지 않습니다. 나무 돌봄의 `3D` 버튼을 누르면 드래그로 돌리고 휠이나 두 손가락으로 확대할 수 있습니다.
- **오프라인:** 게임의 ‘숲 기록 → 게임 파일 받기 (.html)’ 또는 저장소의 [index.html](index.html)을 내려받고 브라우저에서 엽니다. 내려받은 HTML에는 지금 돌보는 숲이 포함되지 않습니다.
- **이어 하기:** 같은 브라우저에서 자동으로 이어집니다. 탭을 닫아 둬도 계절은 흐르지 않습니다. 기기나 브라우저를 바꾸기 전에는 ‘숲 기록’에서 JSON 백업을 받아 새 기기에서 불러오세요. 저장하지 못한다는 안내가 뜨면 탭을 닫기 전에 수동 백업을 받으세요.
- **화면 설정:** WebGL2를 사용할 수 없거나 가볍게 보려면 ‘숲 기록’에서 `정지 3D` 또는 `그림만`을 사용하세요. 지도의 자리 버튼은 키보드 방향키, Home, End로도 이동할 수 있습니다.

## 실제 플레이 화면

### 계곡 지도

![안개골 지도, 선대의 그늘과 방풍이 표시된 자리](forest-relay-map.webp)

### 시련의 결과와 숲 기록

| 빈터 도전 | 모바일 숲 기록 |
| --- | --- |
| ![두 손질을 하고 낙엽 3을 남겨 빈터 도전 성공](forest-relay-trial.webp) | ![여러 세대, 손질 횟수, 시련과 수종 가족이 표시된 숲 기록](forest-relay-log.webp) |

스크린샷은 공개 v0.120에서 캡처했습니다. 도전과 숲 기록에는 예시 저장을 사용했습니다.

## 소스와 기술

TreeGen 기반 나무를 Three.js로 렌더링하고, 플레이 규칙과 브라우저의 저장은 렌더링 코드와 분리합니다. 배포본은 별도 서버 없이 열 수 있는 단일 HTML입니다. 생장과 피해 수치는 게임 규칙이며 실제 수종의 생존 예측에 쓸 수 없습니다.

[편집 가능한 소스 ZIP](forest-relay-source.zip)을 내려받으세요. Node.js 22 이상, npm, Python 3가 필요합니다. ZIP의 `SOURCE-REBUILD.md`에 전체 절차와 검증 명령이 들어 있습니다.

```sh
git clone https://github.com/sigco3111/ProcThreeTree.git ProcThreeTree
git -C ProcThreeTree checkout --detach 9088195477bc2b2c9dbefb3a943f3c9565ecc545
unzip forest-relay-source.zip -d ProcThreeTree
cd ProcThreeTree
npm ci --ignore-scripts
node node_modules/vite/bin/vite.js build --config game.vite.mjs
python3 standalone.py
python3 -m http.server 8000 --bind 127.0.0.1 --directory game-dist
```

`http://127.0.0.1:8000/`을 엽니다. 규칙·저장 호환성은 `node verify-state.mjs`, `node verify-regressions.mjs`, `node verify-stress.mjs`로 검사할 수 있습니다. 공개판은 Chrome 데스크톱과 모바일 화면 에뮬레이션에서 확인했습니다. 이 확인이 모든 실기기에서의 동작을 보장하지는 않습니다.

## 원작과 라이선스

- [ProcThreeTree](https://github.com/SamG-Coder/ProcThreeTree) · SamG-Coder 및 기여자 · MIT. [한국어 포크](https://github.com/sigco3111/ProcThreeTree)의 공개 커밋 `9088195477bc2b2c9dbefb3a943f3c9565ecc545`에서 나무, 지면, 바위와 Studio 표면 효과를 가져와 사용했습니다. 참고 사진과 연구 데이터 표는 포함하지 않았습니다.
- [Three.js](https://github.com/mrdoob/three.js) · MIT. [Lucide](https://lucide.dev) · ISC/MIT 고지. Noto Sans KR와 Noto Serif KR 글꼴 부분집합 · SIL OFL 1.1.
- [제3자 라이선스 전문](THIRD-PARTY-NOTICES.txt)과 게임의 ‘숲 기록 → 만든 곳과 라이선스’에 포함된 고지를 확인할 수 있습니다. 위 고지는 해당 제3자 구성 요소에 적용됩니다.
