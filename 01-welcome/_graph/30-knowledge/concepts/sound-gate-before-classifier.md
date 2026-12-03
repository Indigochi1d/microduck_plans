---
id: kb-20261130-sound-gate-before-classifier
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [게이트가 감지 상한을 정한다]
tags: [audio, detection, runtime]
evidence:
  - pet-detect의 SoundSentry는 주변 바닥 소음의 3배 이상 소리일 때만 분류기를 돌린다.
---

# 분류기 앞의 소리 게이트가 감지 가능한 범위를 정한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 비용을 줄이려고 분류기 앞에 소리 크기 게이트를 두면, 게이트를 못 넘는 작은 소리는 모델이 아무리 좋아도 감지되지 않는다. 감지율은 모델보다 게이트에 먼저 막힌다.

## Why It Matters
멀리서 나는 소리(다른 방의 현관 소리)는 작게 들린다. 오프라인 평가에서 모델 감지율이 높아도, 실제 로봇에서는 게이트가 닫혀 분류기가 돌지 않을 수 있다. 오프라인 평가는 게이트 없이 모든 창을 보므로 이 문제를 드러내지 못한다.

## Evidence
- `worker.rs`: `off_thresh = floor * 3`, `on_thresh = floor * 6`. 분류기는 낮은 문턱에서 켜진다.
- 확인 방법: 가장 먼 위치에서 들은 목표 소리의 크기를 로그의 `ambient floor`와 비교한다.

## Connected Notes
- [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]
