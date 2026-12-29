## 👋 백승민 · ROS 2 로봇 SW 엔지니어

ROS 2 기반 협동로봇 힘제어·AMR 자율주행·Isaac Sim 시뮬레이션을 개발합니다.
기계공학 전공 후 AI 헬스케어 스타트업 필드 엔지니어(현장 솔루션 배포·서버 장애 해결)를 거쳐, 현재 **두산로보틱스 ROKEY 부트캠프 교육센터 (SparkX) ROS 2 TA 인턴**으로 일하고 있습니다.

🇺🇸 [English](README.en.md) · 📫 [Email](mailto:alekdi8gm30@gmail.com)

## 🚀 Projects

프로젝트를 누르면 30초 요약, 데모 GIF, 핵심 트러블슈팅 과정을 볼 수 있습니다.

| 프로젝트   | 결론 및 핵심 수치 | 내 담당 | 링크 |
|---|---|---|---|
| **[위성 수명연장 도킹](projects/satellite-mission-extension-system.ko.md)**   | Isaac Sim 5.0 · 정지 도킹 **20/20**, 3,000 kg 진동 대응 예측 제어기 설계, 속도 상한 튜닝으로 정렬 **41→27초** (Isaac Sim이 아닌 간이 수치 시뮬레이션 기준) | 환경 세팅, 도킹 제어 | [코드](https://github.com/mi1nn/satellite-mission-extension-system) |
| **[Overwatch AMR](projects/overwatch-amr.ko.md)**   | TurtleBot 4 · 목표 거리 1.0 m 추종 시 **중앙값 0.93 m**, 0.7–1.3 m 유지 **79%**, YOLO 6종 비교 **YOLO26n(3.17 ms)** 선정 | AMR 비전, 호모그래피, 추적 | [코드](https://github.com/mi1nn/overwatch-amr) |
| **[Work Order 기반 협동로봇 태양광 구조물 조립 자동화 시스템 ](projects/assembly-cobot.ko.md)**   | 두산 M0609 · 카메라 없이 힘·토크(F/T) 센서로 조립(삽입 실패 시 0.3 mm 간격 25점 재탐색) + ROS 2 Action·DB 3단계 계층 설계 | PM, 시스템 아키텍처 | [코드](https://github.com/mi1nn/assembly-cobot) |
| **[음성·비전 기반 재난 구조키트 구성](projects/disaster-kit-assembly.ko.md)**   | 두산 M0609 · 실제 로봇 **22회 전체 공정 평가**(음성 명령 해석 **22/22**, 최대 1시간 13분 연속 가동), OctoMap 충돌 환경 개선 | 인터페이스, 음성·비전, 통합 | [코드](https://github.com/mi1nn/voice-controlled-kit-assembly) |

## 🛠 Tech Stacks

<img src="https://img.shields.io/badge/ROS%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="ROS 2"/> <img src="https://img.shields.io/badge/Nav2-22314E?style=flat-square&logo=ros&logoColor=white" alt="Nav2"/> <img src="https://img.shields.io/badge/MoveIt%202-22314E?style=flat-square&logo=ros&logoColor=white" alt="MoveIt 2"/> <img src="https://img.shields.io/badge/Isaac%20Sim-76B900?style=flat-square&logo=nvidia&logoColor=white" alt="Isaac Sim"/> <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python"/> <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch"/> <img src="https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white" alt="OpenCV"/> <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker"/> <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux"/>

## 📚 Background

- **두산로보틱스 ROKEY 부트캠프 교육센터 (SparkX)** — TA 인턴 (2026.11 ~)
  <details>
  <summary>주요 업무 (PR 3건 Merged)</summary>

  - [협동로봇제어] 두산로보틱스 M0609 협동로봇 티칭펜던트 패키지([r2g-jog](https://github.com/PHYSICAL-AI-VICTOR/r2g-jog/pull/1)) 내 DRL(Doosan Robot Language, `speedl`) 비동기 속도 제어 기반 키보드 제어(Teleop) 기능 구현
  - [웹-로봇 연동] 차기 교육용 레퍼런스 패키지(robot_cafe_system) 기능 고도화
    - [안전 제어] ROS 2 노드(Callback Group·MultiThreadedExecutor) 분리를 통한 동작 중 즉시 정지·일시정지 처리 구현 ([PR #3](https://github.com/ahnisinc/robot_cafe_system/pull/3))
    - [음성·비전] YOLO11n-seg 컵 탐지(팀 모델)·PointCloud 기반 컵 자세와 3D 파지점 계산·실기 파지 파이프라인, Whisper 음성 주문 통합 ([PR #5](https://github.com/ahnisinc/robot_cafe_system/pull/5))
    - [장애물 인식] OctoMap 노드(C++) 추가: 파지 대상 컵은 제외하고, 이동 전 경로상 장애물 검사 ([PR #5](https://github.com/ahnisinc/robot_cafe_system/pull/5))
  - [트러블슈팅] 네트워크(ping), DDS(RMW_IMPLEMENTATION), ROS_DOMAIN_ID 단계별 점검으로 ROS 2 멀티 호스트 통신 불가 원인 규명 및 해결
  - [네트워크] 협동로봇-RealSense D435i 다중 PC 통신 시 발생한 대용량 데이터 병목을 조별 전용 유선 스위치를 활용해 네트워크 분리 구성으로 해결
  - [기술 검증] 기능 완전성·정확성·안전성·지속성 기준을 바탕으로 교육생 최종 프로젝트 기술 평가 및 실기 동작 검증 수행

  </details>
- **두산로보틱스 ROKEY AI 부트캠프** — ROS 2 협동로봇·AMR 개발 과정 수료 (2026.04 ~ 2026.10)
- **AI 헬스케어 스타트업** — CS/Field Engineer: 솔루션 현장 배포, 서버 운영 및 유지보수, 기술지원 (2025.10 ~ 2026.03)
- **K-Move 미래 모빌리티 품질경영 과정 (620시간)** — ISO 9001/14001/45001, IATF 16949, 비즈니스 영어 회화 (2025.05 ~ 2025.10)
- **기계공학 학사** — 4대 역학(동역학, 열역학, 유체역학, 고체역학), 공학수학, 기구학, 수치해석, 기계진동 (2019.03 ~ 2026.02)
- **뉴질랜드 워킹홀리데이** — 영어 기반 고객 응대 경험 (2023.08 ~ 2024.07)
