# Hi, I'm KyuHyun Kim 👋

인천대학교 2학년. 마이크로컨트롤러와 ROS 2로 하드웨어를 움직이고, 생기는 문제를 타이밍·신호 단위까지 따라가 고칩니다.

## 🔌 Embedded · Robotics

| 프로젝트 | 무엇을 | 핵심 문제와 해결 | 역할 |
|---|---|---|---|
| [🦎 카멜레온 무드등](https://github.com/k2hop1213/mc2026-chameleon-lamp) · [영상](https://youtu.be/sTPFpBV1els) | 색 센서 없이 NeoPixel 링 + 조도센서로 물체 색을 재서 그 색으로 켜지는 무드등. PC 제어판과 UART 자체 패킷 양방향 통신 | NeoPixel·DHT22가 인터럽트를 꺼서 서보 펄스가 늘어남 → Timer1 펄스 사이(6~8ms)에만 링 갱신 | 개인 · Arduino Uno, C++ |
| 🪴 Plantbot (졸졸이) · **INU MAKER 경진대회 우수상** | 토양 수분으로 식물 상태를 파악해 주인을 찾아와 물을 달라고 하는 반려식물 로봇 | 흐리거나 작은 얼굴은 판정 보류, 등록 시 축소 증강으로 먼 거리 인식 보완 | 비전 노드 · Raspberry Pi 5, ROS 2 Jazzy |

## 🧠 AI (NumPy로 직접 구현)

딥러닝 프레임워크 없이 순전파·역전파를 직접 짜고, 데이터 분석 → 기준 모델 → 개선 → 검증 과정을 기록했습니다.

| 프로젝트 | 핵심 문제와 해결 | 결과 |
|---|---|---|
| [🛡️ 웹 공격 탐지](https://github.com/k2hop1213/web-attack-detection) | 실제 요청 형태에서 정상 파라미터까지 공격으로 판정 → 파라미터별로 나눠 판단 | 오탐률 73.5% → **0.5%** · 공격 재현율 0.85 |
| [✏️ Quick, Draw! 낙서 인식](https://github.com/k2hop1213/quickdraw-object-recognition) | 28×28 낙서 15종 분류, 마우스로 그리면 바로 인식하는 UI | test 정확도 77.9% → **88.4%** |
| [🎵 Spotify 인기도 예측](https://github.com/k2hop1213/spotify-popularity-prediction) | 오디오 특성만으로는 설명력이 낮음 → 순위 관점으로 평가, seed 10회 반복 | 예측 상위 10% 중 인기곡 **28.5%** (하위 10%는 1.2%) |

## ⚡ AI 에이전트로 만든 팀 프로젝트

코드는 Claude Code가 작성했습니다. 저는 기획, 작업 쪼개기, AI 작업 흐름 설계, 결과 검토와 배포를 맡았습니다.

| 프로젝트 | 무엇을 | 내가 한 것 |
|---|---|---|
| [🎬 haru-reels](https://github.com/k2hop1213/vibe-coding-contest) | 사진·일기로 대학생활 릴스를 만드는 웹앱 (바이브코딩 대회) | PM · Claude Code 커맨드(`/kickoff` `/task` `/review`)로 팀 협업 흐름 설계 · 배포 |
| [🗺️ 안양 균형발전 내비게이터](https://github.com/AnyangNavigator/anyang_navigator) | 안양시 공공데이터로 동 단위 격차 진단, 시설 투입 효과 시뮬레이션 (2026 안양시 공공데이터·AI 경진대회) | PM · 깃허브 관리 |
| [🌫️ FogApp](https://github.com/FogMap2026/FogApp) | 직접 방문해 지도를 밝혀 나가는 탐험형 여행 플랫폼 | 여행 성향 매칭 기능 담당 |

## 🛠 Tech

`C` `C++` `Python` `NumPy` `Arduino / PlatformIO` `ROS 2` `Raspberry Pi` `Linux` `Git`

📫 k2hop68@inu.ac.kr · k2hop1213@naver.com
