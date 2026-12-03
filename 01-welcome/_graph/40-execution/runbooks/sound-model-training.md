---
id: rb-20261130-sound-model-training
kind: runbook
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
tags: [runbook, audio, training, evaluation]
---

# door-detect 학습, 평가, 개선

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## Related
- [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/decisions/reuse-pet-detect-for-door-detect]]
- [[01-welcome/_graph/40-execution/decisions/binary-door-model-first]]
- [[01-welcome/_graph/30-knowledge/concepts/train-infer-feature-parity]]
- [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]]
- [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]

## 목적
녹음 데이터로 "현관 소리 vs 그 외" 2클래스 ONNX 모델을 만들고, 녹음 재생으로 감지율과 시간당 오탐을 측정해 임계값을 정한다. 실사용 오탐으로 반복 개선한다.

```
녹음 데이터 ─▶ 증강 ─▶ pet-features 특징 추출 ─▶ CNN 학습 ─▶ ONNX
         ─▶ 녹음 재생 평가 / 임계값 ─▶ 로봇 실사용 ─▶ 오탐 수집 ─▶ 다시 녹음
```

## 사전 확인

| 항목 | 확인 기준 |
|------|-----------|
| 데이터 | [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]] 종료 조건 충족 |
| 검증 세션 | 학습에 쓰지 않을 세션이 정해져 있음 |
| 도구 | microduck 레포 포크, Rust 빌드 환경, `uv`, `sox` |
| 연산 | GPU 불필요 (모델 약 20KB, 노트북 CPU로 몇 분) |

## Step 1. 증강 (배경 소음 섞기)

도어락 클립 50~100개를 배경 녹음과 섞어 수천 개로 늘린다.

| 증강 | 방법 | 효과 |
|------|------|------|
| 소음 섞기 | 도어락 클립 + 배경 녹음의 랜덤 구간, 신호 대 잡음비 0~20dB | TV나 요리 소리 속에서도 감지 |
| **로봇 걷는 소리 섞기** | 세션 C의 걷기 소음과 섞기 | 걷는 중 감지 (가장 중요) |
| 볼륨 바꾸기 | -12 ~ +6dB | 거리 차이 |
| 시간 이동 | 1초 창 안에서 이벤트 위치를 앞뒤로 | 창이 이벤트 중간을 자를 때 |
| ~~음 높이 바꾸기~~ | 쓰지 않음 | 음 높이가 도어락의 핵심 특징이라 다른 비프음과 헷갈림 |

- 섞기는 **WAV 파형 단계**에서 하고, 결과를 `pet-features`에 다시 넣는다 ([[01-welcome/_graph/30-knowledge/concepts/train-infer-feature-parity]]).
- 검증 세션 데이터는 증강하지 않는다.

산출물:
- 증강된 학습용 WAV

## Step 2. 특징 추출

```bash
cargo build --release -p pet-detect --bin pet-features
target/release/pet-features data/door/xxx.wav > xxx.f32   # [40 × 100] 블록들
```

학습 스크립트가 이 바이너리를 직접 부르므로 보통 따로 실행할 필요는 없다.

산출물:
- 특징 블록 (학습 스크립트 내부)

## Step 3. 학습

`pet-detect/training/train.py`를 복사해 `door_train.py`로 만들고 다음을 바꾼다.

- [ ] 클래스 폴더: `normal` → `background` + `hard_negative`, `petting` → `door`
- [ ] 양성 창: 이벤트와 충분히 겹치는 창만 양성 ([[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]])
- [ ] 분할: 창 단위 랜덤 → **파일 이름의 세션 날짜 단위**
- [ ] 불균형: 클래스 가중치 또는 균형 샘플링
- [ ] 조기 종료: 검증 손실 기준, 최고 모델 저장
- [ ] 출력 파일: `models/door_detect.onnx`

산출물:
- `door_detect.onnx`
- 학습 로그 (epoch별 손실, 검증 정확도)

## Step 4. 녹음 재생 평가와 임계값

`pet-detect` 바이너리는 표준입력 오디오에 대해 0.25초마다 확률을 출력한다. 검증 세션을 흘려 넣으면 로봇에서 일어날 일을 노트북에서 재현할 수 있다.

```bash
sox val_session.wav -t raw -r 16000 -e signed -b 16 -c 1 - \
  | target/release/pet-detect --model models/door_detect.onnx --threshold 0.95 --exit-threshold 0.85
# 출력: <시각ms> <확률> <상태>
```

| 지표 | 목표 |
|------|------|
| 이벤트 감지율 | 10번 중 9번 이상 |
| 시간당 오탐 (배경 1시간 기준) | 1회 이하 |
| 감지 지연 (소리 시작 → 감지) | 1초 안팎 |

임계값을 0.80~0.99로 바꿔 가며 감지율과 시간당 오탐 표를 만들고, 둘 다 만족하는 값을 고른다.

주의: 이 평가는 소리 게이트 없이 모든 창을 본다. 게이트 통과 여부는 [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]로 따로 확인한다.

산출물:
- 임계값별 감지율 / 오탐 표
- 선택한 enter / exit 임계값

## Step 5. 로봇에서 실사용하며 개선

1. 귀가 시간대에 1~2주 켜둔다.
2. 오탐이 나면 그 순간 무슨 소리였는지 기록하고, 비슷한 소리를 녹음해 `hard_negative/`에 추가한다.
3. 놓친 도어락 소리는 그 상황(위치, 로봇 상태, 주변 소음)을 녹음 계획에 추가한다.
4. 재학습 → Step 4 → 기존 모델보다 나을 때만 교체한다.

산출물:
- 모델 버전별 평가 기록

## 종료 조건

| 조건 | 검증 방법 |
|------|-----------|
| 검증 세션에서 목표 지표 충족 | Step 4 표 |
| 로봇 실사용 2주에서 목표 지표 충족 | 실사용 기록 ([[01-welcome/_graph/40-execution/projects/welcome-project]] "실사용 평가") |

## 리스크와 대응

| 리스크 | 대응 |
|--------|------|
| 검증 점수는 높은데 로봇에서 안 됨 | 세션 단위 분할 확인, 특징 추출 코드 동일 여부 확인, 게이트 확인 |
| 알림음 오탐이 많음 | hard negative 추가 수집 |
| 걷는 중 감지율이 낮음 | 걷기 소음 섞기 비율을 높임, 세션 C 추가 녹음 |
