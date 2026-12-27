# Hi, I'm GyuHyeon Kim 👋

인천대학교 임베디드시스템공학과

## 🔌 Embedded · Robotics

코드는 대부분 AI(Claude)와 함께 작성했습니다. 카멜레온 무드등은 배선·조립·보드 시험·측정을, 해커톤은 주행 시험과 파라미터 조정을 직접 했습니다.

| 프로젝트 | 무엇을 | 핵심 문제와 해결 | 역할 |
|---|---|---|---|
| [🦎 카멜레온 무드등](https://github.com/k2hop1213/mc2026-chameleon-lamp) · [영상](https://youtu.be/sTPFpBV1els) (2026/12) | 색 센서 없이 NeoPixel 링 + 조도센서로 물체 색을 재서 그 색으로 켜지는 무드등. PC 제어판과 UART 자체 패킷 양방향 통신 | NeoPixel·DHT22가 인터럽트를 꺼서 서보 펄스가 늘어남 → Timer1 펄스 사이(6~8ms)에만 링 갱신<br>**결과:** 색종이 7색 × 10회 모두 일치 (보정에 쓴 색종이, 육안 판정) | 개인 · Arduino Uno, C++ |
| 🪴 Plantbot (졸졸이) · [영상](https://youtu.be/pjRcGC0hW-Y) · **INU MAKER 경진대회 우수상** (2026/09 ~ 2026/11) | 토양 수분으로 식물 상태를 파악해 주인을 찾아와 물을 달라고 하는 반려식물 로봇 | 흐린 얼굴까지 판정을 보류하자 멈춘 얼굴의 53%가 막힘 → 작은 얼굴만 보류하고, 등록 시 축소 증강으로 먼 거리 인식 보완 | 5인 팀 · 비전 노드 구현 (주인 인식 비교 벤치마크, 등록·호감도 서비스, 웹 대시보드) · Python, ROS 2 |
| 🚗 울산대 - 인천대 초광역 Physical AI 해커톤 · [연습 주행 영상 (12/23, 최종 코드 이전)](https://github.com/user-attachments/assets/97a12270-5669-4050-ab5a-feafe55e81c1) · **장려상** (2026/12/22 ~ 2026/12/24) | 주어진 트랙을 따라 미션을 차례대로 수행하는 비전 기반 자율주행 자동차 | 첫 코너에서 차선 이탈<br>→ **PD 제어 보강:** 커브 진입처럼 오차가 커질 때는 D항이 조향을 더 키우므로 끄고, 오차가 줄어들 때만 적용해 과조향 억제<br>→ **정지 후 재출발:** 멈추기 전 조향을 기억했다가 이어서 주행<br>**결과:** 1차 시험 이탈 → 2차 시험 전체 코스 완주 | 팀 · 코드 버전 관리, YOLO 화면으로 전후 비교하며 파라미터 조정, PD 제어 추가 · Raspberry Pi 5, Python |

## ⚡ AI 에이전트로 만든 팀 프로젝트

코드는 Claude Code가 작성했습니다. 저는 기획, 작업 쪼개기, AI 작업 흐름 설계, 결과 검토와 배포를 맡았습니다.

| 프로젝트 | 무엇을 | 내가 한 것 |
|---|---|---|
| [🎬 haru-reels](https://github.com/k2hop1213/vibe-coding-contest) (2026/11) | 사진·일기로 대학생활 릴스를 만드는 웹앱 (바이브코딩 대회) | PM · Claude Code 커맨드(`/kickoff` `/task` `/review`)로 팀 협업 흐름 설계 · 배포 |
| [🗺️ 안양 균형발전 내비게이터](https://github.com/AnyangNavigator/anyang_navigator) (2026/09) | 안양시 공공데이터로 동 단위 격차 진단, 시설 투입 효과 시뮬레이션 (2026 안양시 공공데이터·AI 경진대회) | PM · 깃허브 관리 |
| [🌫️ FogApp](https://github.com/FogMap2026/FogApp) (2026/05 ~ 2026/09) | 직접 방문해 지도를 밝혀 나가는 탐험형 여행 플랫폼 | 여행 성향 매칭 기능 담당 |

## 🛠 Tech

`C` `C++` `Python` `NumPy` `OpenCV` `YOLO` `Arduino / PlatformIO` `ROS 2` `Raspberry Pi` `Linux` `Git`

📫 k2hop68@inu.ac.kr · k2hop1213@naver.com
