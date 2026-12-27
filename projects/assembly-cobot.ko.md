# Assembly-Cobot — 카메라 없이 힘제어로 하는 태양광 구조물 조립

**팀 프로젝트 (4명) · 두산로보틱스 ROKEY AI 부트캠프 · 2026.08**
📂 코드: [mi1nn/assembly-cobot](https://github.com/mi1nn/assembly-cobot) · 🇺🇸 [English](assembly-cobot.md) · ← [프로필](../README.md)

<p align="center">
  <img src="https://github.com/mi1nn/assembly-cobot/raw/main/img/01_post.gif" width="49%" alt="기둥 삽입">
  <img src="https://github.com/mi1nn/assembly-cobot/raw/main/img/03_snapfit.gif" width="49%" alt="스냅핀 체결">
</p>

## 1. 30초 핵심 요약

| 항목 | 내용 |
|---|---|
| **결론 (결과)** | 야외 조명·분진 환경을 가정해 비전 없이 **힘·토크(F/T) 센서 힘제어만으로 4단계 구조물(기둥→프레임→스냅핀→패널) 조립** 구현. 모든 공정 상태가 PostgreSQL에 1:1 기록되는 ROS 2 Action 실행 파이프라인 구축. |
| **내 담당** | **PM**, 전체 시스템 아키텍처·3단계 실행 모델 설계, 힘제어 루틴 다듬기 및 DB 연동 Action 인터페이스 전환. |
| **핵심 과정** | 10개 요구사항 문서로 범위·인터페이스 고정 → 로봇·DB 결합을 끊는 브리지 계층 분리 → 하드코딩된 부품 정보를 DB 기반 Action Goal로 교체하고 힘제어 재시도 루틴 정교화. |

## 2. 내가 푼 핵심 문제와 과정

1. **비전 없이 부품 공차·끼임(jamming)을 흡수해야 하는 문제**
   - **과정**: 단순 수직 삽입으로는 부품 공차에서 걸림이 발생. **2단계 삽입(1차 삽입 → 2차 가압)**을 두고, 1차 실패 시 **0.3 mm 간격 25점 재탐색**으로 최적 삽입점을 찾도록 구성. 프레임·패널 정렬에는 **XY Periodic 미세 진동**을, 자재→설치 이동에는 접촉 없는 **2차함수 Arc 경로**를 적용.
2. **로봇 제어 코드와 웹/DB 로직의 강결합 및 상태 추적 누락**
   - **과정**: `웹 대시보드 → Flask 백엔드 → PostgreSQL → ROS 2 브리지 → 로봇 제어 노드`로 계층을 분리해 로봇이 DB에 직접 쓰지 않도록 설계. `작업 지시 → 작업 실행 → 공정 실행` 3단계 모델을 ROS 2 Action Goal/Feedback과 1:1 매핑하고, 설치 부품 정보를 코드 하드코딩에서 DB 조회로 전환.

<details>
<summary><strong>상세 보기: PM 문서 체계(10종), 힘제어 요약, 기술 스택</strong></summary>

### PM 및 요구사항 관리
- 팀과 범위를 정하고 요구사항, 테스트 계획, 최종 시나리오를 **10개 요구사항 문서**(비즈니스, 시스템, 기능, 인터페이스, 테스트, 하드웨어, DB, 운영, 유지보수, 최종 시스템 시나리오)로 관리했습니다.

### 힘제어 방식 요약
- **2단계 삽입**: 1차 삽입 후 2차 가압으로 끝까지 밀어 넣습니다. 1차 삽입 실패 시 0.3 mm 간격 25개 좌표에서 최적점을 찾아 재삽입합니다.
- **Periodic 끼워맞춤**: XY 방향으로 작게 진동시켜 프레임을 기둥에 끼우고 패널을 정렬합니다.
- **Arc 경로**: 2차함수 경로로 낮은 자재 위치에서 높은 설치 위치까지 접촉 없이 이동합니다.

### 기술
ROS 2 Jazzy · Doosan M0609 · DRL (Doosan Robot Language) · F/T 힘제어 · Flask · SQLAlchemy · PostgreSQL

</details>
