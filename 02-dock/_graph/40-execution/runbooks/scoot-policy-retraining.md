---
id: rb-20261224-scoot-policy-retraining
kind: runbook
status: active
created: 2026-12-24
updated: 2026-12-24
goal: 02-dock
tags: [runbook, policy, training, rl]
---

# 도킹 / 이탈 정책 재학습 (예비책)

## Sources
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-24]]

## Related
- [[02-dock/_graph/40-execution/decisions/repo-routine-before-autod]]
- [[02-dock/_graph/40-execution/tasks/hand-dock-test]]
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]

## 목적
레포의 `scoot_dock` / `hood_undock`이 우리 로봇, dock, 바닥에서 안 될 때만 다시 학습한다. 아직 이 절차를 직접 돌려 본 적은 없다.

## 언제 하나

| 로봇에서 본 것 | 먼저 할 것 | 그래도 안 되면 |
|----------------|-----------|----------------|
| 앉은 채 안 밀림 (마찰이 학습 범위 0.25~0.7 밖) | dock 앞에 매끈한 판 깔기 | `MICRODUCK_BW_SEAT_MU` 범위를 넓혀 재학습 |
| 자석에서 안 떨어짐 | 배터리 전압, 팁과 포트 걸림, 덮개 움직임 확인 | `MICRODUCK_UH_F`를 실측값이 들어가게 올려 이어 학습 |
| dock에 비뚤게 들어감 | `dryrun`과 `calibrate` 다시 하기 | 정책보다 걷기와 돌기 쪽 문제다. 재학습 전에 로그를 본다 |
| 이탈 뒤 못 일어남 | 앉은 채 1.5초 쉬는 설정 확인 | 공식 앉기/서기 정책 쪽 문제다. 이 재학습 대상이 아니다 |

## 사전 확인

| 항목 | 기준 |
|------|------|
| 실측 기록 | 바닥 재질, 자석 힘(가능하면), 실패 영상, 루틴 로그 |
| GPU | CUDA 필요. 레포는 H200 / A40에서 환경 4096개. 우리 노트북 GPU(8GB)에서 4096개가 되는지는 모른다 |
| 디스크, 네트워크 | 학습 환경과 시작 체크포인트 다운로드 |

## Step 1. 환경 만들기

```bash
git clone https://github.com/pollen-robotics/microduck_rl && cd microduck_rl
git checkout bae39f59
git apply <microduck-playground>/hardware/microdock-v3/training/undock_hood.patch   # butt walk 포함
hf download HannesVonEssen/microduck-undock --include "training/*" --local-dir undock
```

## Step 2. 짧은 시험

```bash
uv run train Mjlab-ButtWalk-Flat-MicroDuck --env.scene.num-envs 64 --agent.max-iterations 5
T=<microduck-playground>/hardware/microdock-v3/training/train_stages.sh
ENVS=64 ITERS=5 START=undock/training/scoot_undock_1100.pt $T v1
```

돌아가면 환경 수를 512 → 1024 → 2048 → 4096으로 올리며 GPU 메모리와 회당 시간을 적는다. 회당 시간 × 필요한 횟수로 노트북에서 할지 GPU를 빌릴지 정한다. 환경 수를 줄이면 같은 횟수로도 결과가 나빠질 수 있다.

## Step 3. 본 학습

- **도킹** (처음부터 2000회, 레포는 1400회째를 골랐다. 1500회에 커리큘럼이 어려워진 뒤로 나빠졌다):

```bash
MICRODUCK_BW_HIP_LIMIT=3 MICRODUCK_BW_SEAT_MU=<낮음>,<높음> \
  uv run train Mjlab-ButtWalk-Flat-MicroDuck --env.scene.num-envs 4096 --agent.max-iterations 2000
```

- **이탈** (마지막 단계만 이어 학습). `train_stages.sh`의 `s3` 단계 설정을 읽고 자석 힘 범위를 실측값에 맞게 고친 뒤 돌린다:

```bash
START=undock/training/s2_3000.pt $T s3
```

## Step 4. 고르고 확인하기
1. 마지막 것이 아니라 여러 체크포인트를 CPU 시뮬레이션으로 비교한다. 이탈은 `eval_check.sh`, `eval_robust.sh`, `eval_routine.sh`, 도킹은 v2의 `sim/scoot_eval.py`.
2. 기존 정책도 같은 시험으로 돌려, 더 나을 때만 바꾼다.
3. ONNX로 내보내고 로봇에서는 **dock 밖 → dock** 순서로 다시 시험한다.

## 종료 조건
| 조건 | 확인 방법 |
|------|-----------|
| 실측한 마찰, 자석 힘에서 기존 정책보다 성공이 많음 | Step 4 표 |
| 로봇에서 실패하던 상황이 해결됨 | 손 도킹 / 루틴 재시험 |
