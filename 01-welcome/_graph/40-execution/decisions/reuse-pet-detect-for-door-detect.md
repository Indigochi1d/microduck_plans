---
id: dec-20261130-reuse-pet-detect-for-door-detect
kind: decision
status: active
created: 2026-11-30
updated: 2026-11-30
decision_status: proposed
goal: 01-welcome
tags: [audio, door-detect]
---

# 현관 소리 분류기는 pet-detect 구조를 그대로 본뜬다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/30-knowledge/concepts/train-infer-feature-parity]]

## Context
현관 소리를 감지하는 분류기가 필요하다. 레포에는 같은 마이크로 머리 쓰다듬는 소리를 감지하는 pet-detect가 이미 있고, 녹음 방법, 특징 추출, 학습 스크립트, ONNX 런타임, 소리 게이트까지 갖추고 있다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. pet-detect 구조 복사 | 로봇에서 검증된 경로, 학습/추론 특징 일치, 1ms 이내 | 1초 창, 작은 모델이라는 제약 |
| B. 새 모델 (예: 사전학습 오디오 모델) | 표현력 높음 | RAM 1GB 보드에서 무거움, 런타임 새로 작성 |
| C. 로봇 밖(PC)에서 분류 | 큰 모델 가능 | 상시 스트리밍 필요, 배터리와 네트워크 부담 |

## Decision
A. pet-detect의 특징 추출, 모델 구조, 런타임, SoundSentry를 그대로 쓰고, 학습 데이터와 학습 레시피만 바꾼다.

## Consequences
- 주 작업이 모델 개발에서 우리 집 데이터 수집으로 바뀐다.
- 학습 레시피 4가지 변경이 필요하다 ([[01-welcome/_graph/40-execution/runbooks/sound-model-training]]).
