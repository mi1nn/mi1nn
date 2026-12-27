# 음성·비전 기반 재난 구조키트 자동 구성 시스템

**팀 프로젝트 (4명) · 두산로보틱스 ROKEY AI 부트캠프 · 2026.09**
📂 코드: [mi1nn/voice-controlled-kit-assembly](https://github.com/mi1nn/voice-controlled-kit-assembly) · 🇺🇸 [English](disaster-kit-assembly.md) · ← [프로필](../README.md)

<p align="center">
  <img src="https://github.com/mi1nn/voice-controlled-kit-assembly/raw/main/image/cycle.gif" width="49%" alt="키트 구성 사이클">
  <img src="https://github.com/mi1nn/voice-controlled-kit-assembly/raw/main/image/cup.gif" width="49%" alt="컵라면 파지">
</p>

## 1. 30초 핵심 요약

| 항목 | 내용 |
|---|---|
| **결론 (결과)** | 실제 로봇 **22회 전체 공정(E2E) 평가**(최대 연속 가동 **1시간 13분**): 내 `kit_voice` 유효 JSON **22/22(100%)**, 키워드 인식 **20/22(90.9%)**, 품목 작업 **84/116(72.4%)**, 전체 공정 성공(키트 완성+최종 검사 통과) **0/22**. 팀과 함께 병목(2D 파지·최종 검사)을 데이터로 규명했고, v0.2.0에서 내 담당인 **OctoMap 충돌 환경을 개선** *(MoveIt 2 모션·6-DoF 파지는 팀원 담당, 2차 평가는 미수행)*. |
| **내 담당** | ROS 2 공용 인터페이스(`kit_interfaces`), `kit_voice`(STT·LLM 직접 구현), `kit_vision`·초기 위치 추정, OctoMap 개선(충돌 환경), 전체 시스템 통합. |
| **핵심 과정** | STT·LLM–YOLO–MoveIt 2 모듈형 VLA 파이프라인*(End-to-End 학습 정책 아님)*의 공용 계약+mock 노드로 팀 병렬 개발 → RealSense USB 밀림·OctoMap 자기충돌 규칙 소실 등 실기 장애 해결 → 22회 평가 결과로 팀과 병목을 분석하고 내 파트인 OctoMap 개선. |

## 2. 내가 푼 핵심 문제와 과정

1. **실기 평가 병목 분석과 내 파트 개선 방향 도출 (v0.1.0 → v0.2.0)**
   - **과정**: 그리퍼 자체 성공 판정이 부정확해 팀이 22회 전 구간을 영상 라벨링과 MongoDB 로그로 분석. 내 `kit_voice`의 음성 해석 오류는 0건이었고, 병목은 **컵라면(53.3%)·마스크(16.7%) 2D 파지**와 고정 경로 실패로 확인.
   - **역할 분담**: v0.2.0에서 모션(MoveIt 2 Pose Goal)과 6-DoF 파지는 팀원이 맡았고, 저는 계획 경로가 장애물을 피하도록 **OctoMap 충돌 환경 개선**을 맡음(아래 2번).
2. **OctoMap 개선: 가짜 장애물로 인한 경로 계획 실패와 자기충돌 규칙 소실**
   - **과정**: 실시간 OctoMap이 팔·그리퍼·트레이 노이즈까지 장애물로 잡아 16회 파라미터·마스킹 튜닝 끝에 **관찰 자세 3초 스캔 정적 지도(검사 영역)**로 범위 축소. 그리퍼/손목 충돌 허용 시 일부만 전송하면 기존 자기충돌 규칙이 덮어쓰여 사라지는 문제를 찾아 **현재 ACM(충돌 허용 행렬)에 병합 전송**으로 해결.
3. **실기 센서·추론 동시 구동 안정화 (`kit_voice` / `kit_vision`)**
   - **과정**: PyTorch가 CPU 스레드 10~16개를 점유해 RealSense USB 드라이버가 밀리는 문제를 스레드 수 제한으로 해결. 품목 3D 좌표는 segmentation 폴리곤 내부 유효 depth 중앙값으로 노이즈를 줄였고, 음성과 비전이 같은 클래스 파일을 참조해 품목 불일치를 차단.

<details>
<summary><strong>상세 보기: 패키지별 구현 상세, 22회 평가·품목별 파지표, YOLO 성능, 시연 영상(4개)</strong></summary>

### 패키지별 상세 구현
- **공용 인터페이스 (`kit_interfaces`)**: 음성·비전·컨트롤러·모션·DB 사이 토픽·서비스·메시지를 초반에 계약으로 고정하고 mock 검출 노드를 두어 팀 병렬 개발을 진행했습니다.
- **`kit_voice`**: openWakeWord("hello rokey", 80 ms 프레임, STT 전 마이크 해제·USB 자동 재연결) → 16 kHz 5초 Whisper STT → GPT-4o(LangChain) JSON 파싱·스키마 검증 → `/get_command` 서비스(크레딧 소진 vs 요청 한도 초과 오류 분리).
- **`kit_vision`**: RealSense 최신 프레임 유지 및 컬러–depth 시각 차이 필터링, 별도 스레드 ~3 Hz YOLO-seg 추론(Docker GPU 패키징), Hand–Eye 보정 기반 베이스 좌표 변환 및 timestamp 최신성 검사.
- **OctoMap 필터링**: RealSense 포인트 클라우드 → 무효점·0.28 m 이내 제거 → 베이스 좌표 변환 → 1 cm voxel → 주변 27칸 중 4칸 이상 점유 voxel만 유지.

### 1차 End-to-End 평가 (2026.09.08 · v0.1.0)
Pick 영역에 품목 8~9개를 무작위로 놓고 키트 트레이에 상자를 장애물로 배치해 실제 로봇으로 22회 수행했습니다.

| 지표 | 결과 |
|---|---:|
| **명령 키워드 인식** (음성) | **20/22 (90.9%)** |
| **유효한 JSON 명령 생성** (LLM + 검증) | **22/22 (100%)** |
| 품목 작업 성공 | 84/116 (72.4%) |
| 구성 완료 (실제로 키트에 담긴 품목) | 78/112 (69.6%) |
| 키트 완성 | 3/22 (13.6%) |
| **End-to-End 성공** (키트 완성 *및* 최종 검사 PASS) | **0/22 (0%)** |
| 최대 연속 가동 | 1시간 13분 |

- 음성 놓친 2건은 키트명 오인식("응급기트", "시사 킬투")이며 JSON 해석 오류는 없었습니다.
- **한계**: 계획했던 2차 평가(20회)를 수행하지 못해 1차 평가 대비 개선 효과는 주장하지 않습니다.

| 품목별 파지 성공률 | 성공 | 품목 | 성공 |
|---|---:|---|---:|
| 햄 | 13/15 (86.7%) | 양갱 | 14/20 (70.0%) |
| 샴푸리필 | 6/7 (85.7%) | 여행용티슈 | 6/9 (66.7%) |
| 일회용숟가락 | 12/14 (85.7%) | 컵라면 | 8/15 (53.3%) |
| 수세미 | 13/16 (81.3%) | 마스크 | 1/6 (16.7%) |
| 분유 | 11/14 (78.6%) | | |

### 탐지 모델 (팀원 학습 · 본인 `kit_vision` 노드 실행)

| 파인튜닝 YOLO26s-seg (Validation, 객체 319개) | Box | Mask |
|---|---:|---:|
| Precision | 97.7% | 98.5% |
| Recall | 96.3% | 96.9% |
| mAP50 | 99.0% | 99.0% |
| mAP50-95 | 94.8% | 91.1% |

> 검출 성능이며, 파지 성공률이 아닙니다.

### 시연 영상 & 기술
- **시연 영상**: [시연 1](https://youtu.be/gEU7pFmAMOg) · [시연 2](https://youtu.be/UJp21P18yG4) · [시연 3](https://youtu.be/BEMkkk1yyE4) · [시연 4](https://youtu.be/7j6hGa2-f7E)
- **기술**: ROS 2 Jazzy · Doosan M0609 · RealSense · YOLO26-seg · PyTorch · OpenCV · OctoMap · MoveIt 2 · Whisper · Docker

</details>
