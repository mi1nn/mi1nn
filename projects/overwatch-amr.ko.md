# Overwatch AMR — 고정 웹캠 협업 RC카 추적 로봇

**팀 프로젝트 (3명) · 두산로보틱스 ROKEY AI 부트캠프 · 2026.10**
📂 코드: [mi1nn/overwatch-amr](https://github.com/mi1nn/overwatch-amr) · 🇺🇸 [English](overwatch-amr.md) · ← [프로필](../README.md)

<p align="center">
  <img src="../assets/overwatch-amr-demo.gif" width="100%" alt="Overwatch AMR demo">
  <br><sub>최종 시연, 4배속 · 고정 웹캠(왼쪽) · 로봇 OAK-D 카메라(가운데) · RViz 지도(오른쪽)</sub>
</p>

## 1. 30초 핵심 요약

| 항목 | 내용 |
|---|---|
| **결론 (결과)** | 최종 시연(266회 측정)에서 이동 RC카 목표 1.0 m 대비 **거리 중앙값 0.93 m, 0.7–1.3 m 유지율 79%** 달성. YOLO 6종 동조건 비교로 **YOLO26n(mAP50-95 0.977, 3.17 ms)** 선정. |
| **내 담당** | AMR 비전(OAK-D 데이터셋 구축·6종 모델 비교), 고정 웹캠 호모그래피 보정, depth+AMCL+Nav2 추적 주행 구현. |
| **핵심 과정** | 직접 녹화·라벨링한 데이터셋으로 6개 모델 비교 및 발산 원인 규명 → 바닥면 기준 호모그래피 검증 노드 제작 → Nav2 재계획 폭주를 막는 주기·거리 임계치 기반 추종 제어 설계. |

## 2. 내가 푼 핵심 문제와 과정

1. **YOLOv8s 학습 조기 종료 및 `dummy` 검출 0건 (mAP50-95 0.500)**
   - **과정**: OAK-D rosbag에서 20프레임마다 추출해 `car`/`dummy` 데이터셋을 직접 구축하고 6종(YOLOv8n/s, YOLO11n/s, YOLO26n/s)을 동조건 비교. YOLOv8s가 21 epoch에서 멈춘 원인이 2~3 epoch 일시 발산 뒤 회복 전 `patience=20` 조기 종료임을 규명하고, `patience=50` 재학습으로 **0.953 회복**을 검증. 최종적으로 정확도·파라미터(2.50M)·지연(3.17 ms) 모두 앞선 **YOLO26n** 선정.
2. **고정 웹캠 픽셀 → Nav2 map 좌표 변환 오차**
   - **과정**: 바닥 점의 픽셀–`/amcl_pose` 쌍으로 호모그래피 **H**를 산출. 호모그래피가 바닥 평면에서만 성립하므로 bbox 중심 대신 **하단 중앙**을 변환해 차고(높이) 오차를 제거. 주행 전 불량 보정을 거르도록 점별 재투영 오차·RANSAC 인라이어·leave-one-out 오차를 출력하는 보정 노드 구현.
3. **이동 목표 추적 중 Nav2 경로 재계획 지연 및 근거리 진동**
   - **과정**: OAK-D 화각(69°) 방향각 + bbox 중심 depth 중앙값(방향각 보정) + AMCL(`map → base_link`)로 RC카 map 좌표를 계산. 목표 갱신을 **최소 0.5초·0.2 m 이상 이동 시**로 제한하고 경로상 1.0 m 남으면 정지. 1.0 m 이내 진입 시 Nav2 목표를 취소하고 **P 제어(게인 1.2, 최대 1.0 rad/s)** 제자리 회전으로 화면 중앙 유지.

<details>
<summary><strong>상세 보기: 추적 거리 그래프, SLAM 지도, YOLO 6종 비교표, 기술 스택</strong></summary>

### 추적 성능 (최종 시연)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/overwatch-chase-distance-dark.png">
  <img src="../assets/overwatch-chase-distance-light.png" width="100%" alt="최종 시연 중 RC카까지의 거리 변화, 목표 1.0 m 부근 유지">
</picture>

| 추적 중 측정 횟수 | 거리 중앙값 | 가운데 50% | 0.7–1.3 m 안 |
|---:|---:|---:|---:|
| 266 | 0.93 m | 0.83 – 1.21 m | 79% |

- 사람이 RC카를 이리저리 움직이는 동안 로봇은 목표 거리 1.0 m 근처를 유지했습니다.
- **2.8 m까지 튄 구간**은 RC카를 빠르게 멀리 옮긴 순간이고, 로봇은 몇 초 안에 다시 거리를 좁혔습니다.
- **RC카가 멈춘 뒤(약 172초부터)** 로봇은 0.83 m에서 멈춰 그대로 유지했습니다(경로상 1.0 m 남으면 정지, 후진 미수행).

> 거리는 시연 녹화 영상에서 추적 노드가 카메라 창에 표시한 depth 값을 0.5초마다 읽고 프레임과 대조해 확인했습니다. 사람이 RC카를 손으로 움직인 한 번의 시연 기록이며, 통제된 성능 시험은 아닙니다.

### SLAM으로 만든 지도

<p align="center">
  <img src="../assets/overwatch-slam-maps.png" width="55%" alt="막힌 시험 공간의 점유 격자 지도 두 개">
  <br><sub>막힌 시험 공간의 점유 격자 지도(0.05 m/px). 자동 탐색과 수동 조종으로 각각 작성. 실제 추적 시 AMCL과 Nav2 costmap에 재사용.</sub>
</p>

### AMR 비전 모델 비교

6개 모델을 같은 설정(100 epoch, patience 20, 640 px, batch 16)으로 학습하고 같은 test 셋으로 평가했습니다.

| 모델 | 파라미터 (M) | Test mAP50-95 | 지연 시간 (ms/img) | |
|---|---:|---:|---:|---|
| **YOLO26n** | **2.50** | **0.977** | **3.17** | ✅ 선정 |
| YOLO11n | 2.59 | 0.964 | 3.18 | |
| YOLOv8n | 3.01 | 0.949 | 3.48 | |
| YOLO26s | 9.95 | 0.961 | 7.23 | |
| YOLOv8s (재학습, patience 50) | 11.14 | 0.953 | 6.84 | |
| YOLO11s | 9.43 | 0.928 | 6.16 | |
| YOLOv8s (1차) | 11.14 | 0.500 | 7.10 | ❌ 발산, `dummy` 전부 미검출 |

<p align="center">
  <img src="https://github.com/mi1nn/overwatch-amr/raw/main/results/runs/compare/03_speed_size_vs_accuracy.png" width="90%" alt="AMR YOLO 모델 정확도 대비 속도·크기">
  <br><sub>지연 시간·파라미터 수 대비 test mAP50-95. 주황색 YOLOv8s는 발산한 1차 학습 결과입니다.</sub>
</p>

- 정상 학습된 모델은 모두 test 박스 24개를 전부 맞혔고(`car`/`dummy` 오분류 0건), 이 데이터 규모에서는 s 모델이 약 2배 느리면서 정확도 이점이 없었습니다.
- 지연 시간은 RTX 3060 Laptop GPU batch 1 기준(전처리+추론+후처리)이며, test 셋이 12장(박스 24개)으로 작아 mAP50-95의 0.01~0.02 차이는 통계적으로 유의미한 차이로 보지 않습니다.

📄 전체 분석: [학습 통계 보고서](https://github.com/mi1nn/overwatch-amr/blob/main/docs/amr/YOLO_TRAINING_REPORT.md) · [모델 비교](https://github.com/mi1nn/overwatch-amr/blob/main/docs/amr/AMR-VISION.md)

### 기술
ROS 2 Jazzy · TurtleBot 4 · 2D LiDAR · SLAM (지도 작성) · AMCL · Nav2 · OAK-D · YOLO26 · Ultralytics · Homography

</details>
