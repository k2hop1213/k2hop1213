# Hi, I'm k2hop1213 👋

---

## 🔌 Embedded

| 프로젝트 | 설명 | 스택 | 내 역할 |
|---|---|---|---|
| [🦎 카멜레온 무드등](https://github.com/k2hop1213/mc2026-chameleon-lamp) | 마이크로컨트롤러응용 강의 기말 프로젝트. 물건을 올리면 색을 재서 그 색으로 켜지는 무드등. 색 센서 없이 NeoPixel + 조도센서로 측정, PC 제어판과 UART 패킷 양방향 통신 · [시연 영상](https://youtu.be/sTPFpBV1els) | Arduino Uno, PlatformIO, C++, Web Serial | 개인 프로젝트 |
| 🪴 Plantbot (졸졸이) | 토양 수분 센서로 식물의 갈증 상태를 파악하고 주인에게 물 달라고 찾아오는 반려식물로봇 · **INU MAKER 경진대회 우수상** | Raspberry Pi 5, ROS 2 Jazzy, C++, Python | 비전 노드 담당 (얼굴 인식, 흐린·작은 얼굴 판정 보류, 등록 시 축소 증강) |

---

## 🧠 AI

> 딥러닝 프레임워크 없이 **NumPy로 신경망을 직접 구현**하고, 데이터 분석 → 기본 모델 → 개선 → 검증까지 실험 과정을 기록했습니다.

| 프로젝트 | 설명 | 결과 |
|---|---|---|
| [🛡️ Web Attack Detection](https://github.com/k2hop1213/web-attack-detection) | 웹 요청을 문자 2-gram으로 바꿔 정상 / SQL / XSS / SHELL 분류. 정상이 91.7%인 불균형 데이터라 정확도 대신 공격 재현율을 기준으로 삼음 | 공격 재현율 0.53 → **0.85**, 실제 요청 형태 오탐률 73.5% → **0.5%** |
| [✏️ Quick, Draw! Object Recognition](https://github.com/k2hop1213/quickdraw-object-recognition) | 28x28 낙서 15종 분류 + 마우스로 그려서 바로 인식하는 UI | test 정확도 77.9% → **88.4%** |
| [🎵 Spotify Popularity Prediction](https://github.com/k2hop1213/spotify-popularity-prediction) | 오디오 특성 13개로 인기도 회귀. 선형 회귀 기준선, seed 10회 반복으로 개선 검증 | R² 0.076 → **0.12**, 예측 상위 10%의 인기곡 비율 28.5% (하위 10%는 1.2%) |

---
## ⚡ AI-assisted Web/App

> AI 코딩 에이전트(Claude Code)를 팀 개발 흐름에 넣어 기획 → 이슈 → 구현 → 리뷰를 운영했습니다.

| 프로젝트 | 설명 | 스택 | 내 역할 |
|---|---|---|---|
| [🎬 haru-reels](https://github.com/k2hop1213/vibe-coding-contest) | 바이브코딩 대회 출품작 (주제: AI로 다시 쓰는 대학생활). Claude Code 커스텀 커맨드(`/kickoff` `/task` `/review`)로 팀 협업 워크플로 설계 · [배포](https://haru-reels.vercel.app) | TypeScript(React), Python | PM & Infra |
| [🗺️ 안양 균형발전 내비게이터](https://github.com/AnyangNavigator/anyang_navigator) | 안양시 공공데이터로 구·동 단위 격차를 진단하고 시설 투입 효과를 시뮬레이션 · 2026 안양시 공공데이터·AI 경진대회 출품 · [배포](https://anyang-navigator.onrender.com) | Python | PM, 깃허브 관리, 백엔드 |
| [🌫️ FogApp](https://github.com/FogMap2026/FogApp) | 안개 낀 지도를 직접 방문해 밝혀 나가는 탐험형 여행 플랫폼. 관광공사 OpenAPI, 위치 인증, 여행 성향 매칭 | Flutter(Dart), Java(Spring) | 매칭 시스템 담당 |

---

## 🛠 Tech

`C` `C++` `Python` `MATLAB` `Arduino/PlatformIO` `ROS 2` `Git` `Linux`

## 📫 Contact

k2hop68@inu.ac.kr  
k2hop1213@naver.com
