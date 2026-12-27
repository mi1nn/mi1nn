# 위성 수명연장 임무 자동화 시스템

**팀 프로젝트 (3명) · 두산로보틱스 ROKEY AI 부트캠프 · 2026.09**
📂 코드: [mi1nn/satellite-mission-extension-system](https://github.com/mi1nn/satellite-mission-extension-system) · 🇺🇸 [English](satellite-mission-extension-system.md) · ← [프로필](../README.md)

<p align="center">
  <img src="https://github.com/mi1nn/satellite-mission-extension-system/raw/main/docs/image/mep_%ED%9D%A1%EC%B0%A9.gif" width="49%" alt="Canadarm3의 MEP 포획">
  <img src="https://github.com/mi1nn/satellite-mission-extension-system/raw/main/docs/image/docking.gif" width="49%" alt="MEP의 위성 도킹">
</p>

## 1. 30초 핵심 요약

| 항목 | 내용 |
|---|---|
| **결론 (결과)** | 정지 위성 도킹 **20/20 성공**(축 −9.98 mm, 반경 6.53 mm), 표류 위성(0.02 m/s) **3/5 성공**, 6자유도 전체 임무(포획→도킹→분리) 완주 *(이전 `legacy` 제어기 기준)*. 3,000 kg 화물 진동 대응 `coupled_predictive` 제어기를 설계하고 속도 상한을 튜닝해, 간이 수치 시뮬레이션에서 정렬 시간 **41초 → 27초** 단축 *(Isaac Sim 같은 조건 비교는 미완료)*. |
| **내 담당** | Isaac Sim 5.0 시뮬레이션 환경 구축, MRV 접근~분리 도킹 시퀀스 전체 구현, 레퍼런스 기반 도킹 제어기 설계·검증. |
| **핵심 과정** | 기존 순차 제어기가 40 mm 결합 한계에 걸리는 원인(3,000 kg 화물 20초 진동 모드) 규명 → 부적합 제어 4종 배제 → SO(3) 동시 정렬·예측 추종기 구현 및 수식 해석으로 속도 상한 튜닝. |

## 2. 내가 푼 핵심 문제와 과정

1. **표류 위성 횡오차가 결합 한계(40 mm)에 바짝 붙는 문제 (39.97–39.98 mm)**
   - **원인**: 7자유도 Canadarm3가 3,000 kg MEP를 파지하면 주기 ~20초의 저감쇠 흔들림이 발생해, 기존 순차 제어기(`legacy`)가 극저속으로 위치→자세를 따로 맞춤.
   - **과정 (대안 검토·배제)**: 슬라이딩 모드(스위칭이 20초 모드 자극), 중량 화물 임피던스 제어(게인 1.0에서 0.1초 만에 발산), Reaction Null-Space·다중 모드 Input Shaping(고정 베이스·단일 모드 조건 불일치), Flatness 궤적 계획(폐루프 표류 목표 부적합) 4종을 배제.
   - **해결**: 0.3초 constant-twist 예측 + SO(3) 회전 오차 동시 추종(`coupled_predictive`) + soft gate·히스테리시스 적용, 오프라인 단위 테스트로 검증(`legacy`는 설정 선택 가능 유지).
2. **새 제어기의 정렬 속도 정체 (~7 mm/s, 50초 소요)**
   - **원인 분석**: 큰 오차 시 P항 포화 + D항 상쇄로 속도가 `상한 ÷ (1 + K_d)` = 15 ÷ 1.6 ≈ 9.4 mm/s에 수렴함을 수식과 간이 수치 시뮬레이션(8.0 mm/s), 시뮬레이터(~7 mm/s)로 일치 확인.
   - **해결**: 팔·화물의 흔들림만 남긴 오프라인 간이 수치 시뮬레이션에서 상한 15–30 mm/s를 비교해 `0.03 m/s`를 채택 → 정렬 시간 **41초 → 27초** 단축 및 최소 오버슈트 확인.

<details>
<summary><strong>상세 보기: 시스템 개요, 적용 논문·수식, 시험 결과, 한계, 기술 스택</strong></summary>

### 시스템 개요 및 구축 내역
- **임무 흐름**: Isaac Sim 5.0, Space Robotics Bench 포크(시뮬레이터 런타임 의존성 Isaac Lab 2.2.1 포함)를 세팅하고 위성·MEP 자산·크기·카메라 배치를 구성했습니다. 서비스 위성의 Canadarm3가 AprilTag로 표류하는 MEP를 포획해 이동 위성 추력기 노즐에 도킹하며, Astrobee가 RGB-D 포인트 클라우드로 도킹 통로 장애물 감지 시 중단합니다.
- **도킹 시퀀스**: MRV 접근 → MEP 포획 → 이동 위성과 속도 정합 → probe 정렬·삽입 → 그리퍼 해제와 팔 후퇴 → MRV 분리.

### 적용한 논문 및 제어 식

| 레퍼런스 | 가져온 개념 | 적용 방법 |
|---|---|---|
| Zhou, Liu, Cai — *Motion-planning and pose-tracking based rendezvous and docking with a tumbling target* | "도킹점이 어디에 있을지"와 "어떻게 따라갈지"를 분리 | 위성의 선속도·각속도로 0.3초 뒤 도킹점 pose를 예측(constant-twist 모델)하고, 예측된 pose를 추종 |
| Ye, Lu, Mu — *Compound control for autonomous docking to a three-axis tumbling target* | 위치·자세·상대 선속도/각속도를 함께 추종 | 위치와 자세를 동시에 맞추는 feed-forward + P + D 추종기. 자세 오차는 SO(3) 회전 벡터 $e_R=\log(R_dR_c^T)$로 계산 |
| Chen & Sun (2020) — *Nonlinear control of underactuated systems subject to both actuated and unactuated state constraints* | 켜고 끄는 방식 대신 연속적인 제약 | 정렬이 어긋난 정도(10–80 mm, 1–7°)에 비례해 접근을 늦추는 soft gate와, 복귀 조건의 히스테리시스 |
| Singer & Seering (1990) — Input Shaping | 계단식 명령은 잔류 진동을 일으킴 | 속도를 계단식으로 바꾸지 않고 완만하게 증가 |

$$p_d(t+T)=c+v_cT+\exp([\omega]T)\,(p_d(t)-c)$$
$$v_{cmd}=v_D+\operatorname{clip}(K_p e_p)-K_d(v_{tip}-v_D)$$

- **정렬 확인**: 횡오차 50 mm 미만, 자세 오차 4° 미만, 상대 속도 0.02 m/s 미만, 상대 회전 1°/s 미만이 0.5초 연속 성립해야 삽입 시작. 150 mm 또는 12° 초과 시 비상 정지.

### 시험 결과 및 검증 상태

| 시험 (시뮬레이션, Ground Truth 기준) | 결과 |
|---|---|
| 정지 위성 probe 도킹 | 20/20 성공 · 축 방향 오차 −9.98 mm, 반경 방향 6.53 mm |
| 표류 위성(0.02 m/s) 도킹 | 5회 중 3회 성공 |
| 6자유도 전체 임무 (포획 → 도킹 → 분리) | 끝까지 수행 |

> 이전 `legacy` 제어기로 개발 중 실행한 기록입니다. 41초 → 27초는 오프라인 간이 수치 시뮬레이션 결과이며, **Isaac Sim에서 `legacy`와 `coupled_predictive`를 같은 조건으로 비교하는 시험은 마치지 못해서** 도킹 성공률이나 오차 개선은 주장하지 않습니다.

### 한계
- 포획과 도킹 결합은 실제 래치나 흡착이 아닌 `FixedJoint` 근사입니다.
- 위성의 도킹 pose는 비전 추정이 아니라 시뮬레이터에서 가져옵니다.
- 이동 위성 도킹의 횡오차가 결합 한계 40 mm에 가깝게 남았습니다.

### 기술
Isaac Sim 5.0 · Isaac Lab 2.2.1 (SRB 런타임 의존성, RL 학습 미사용) · Space Robotics Bench · USD / PhysX · ROS 2 Jazzy · AprilTag · DLS IK · RGB-D 포인트 클라우드 · FastAPI · Firestore

</details>
