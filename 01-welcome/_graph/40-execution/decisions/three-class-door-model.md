---
id: dec-20261130-three-class-door-model
kind: decision
status: active
created: 2026-11-30
updated: 2026-12-04
decision_status: proposed
goal: 01-welcome
tags: [audio, door-detect, classes]
---

# v1은 "도어락 / 종 / 그 외" 3클래스 모델 + 순서 규칙으로 만든다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]
- [[01-welcome/_graph/10-lake/captures/2026-12-04-door-entry-sound-structure]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]]
- [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]

## Context
pet-detect 모델은 약 1초 창 하나를 보고, 런타임은 `probs[1]`(양성 확률) 하나만 읽는다. 2026-11-30 제안은 이 런타임을 고치지 않으려고 "현관 소리 vs 그 외" 2클래스를 골랐다.

그런데 출입 신호가 "도어락 → 종" 순서가 되었다 ([[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]]). 두 소리 사이는 수 초라 1초 창 하나에 들어가지 않는다. 순서 규칙 코드는 어차피 새로 써야 하므로, 런타임을 고치지 않는다는 2클래스의 장점이 사라졌다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 2클래스 (현관 소리 vs 그 외) | 데이터 가장 적음 | 도어락과 종을 구분 못 해서 순서 규칙을 못 씀 |
| B. 2클래스 모델 두 개 (도어락 vs 그 외, 종 vs 그 외) | 모델마다 기존 런타임 그대로 | 모델 두 개를 관리, 특징 추출 두 번 |
| C. 3클래스 (`doorlock`, `bell`, `other`) | 모델 하나, 특징 추출 한 번, 순서 규칙과 바로 연결 | 런타임이 `probs[1]`, `probs[2]`를 읽도록 수정 |
| D. 4클래스 이상 (도어락 들어옴 / 나감 구분) | 배웅 가능 | 구분 가능한지 아직 모름 |

## Decision
C. 마지막 층만 3출력으로 바꾸고, 런타임은 두 확률을 읽어 순서 규칙에 넘긴다.
들어올 때와 나갈 때 도어락 소리가 녹음상 확실히 다르면 v2에서 `doorlock`을 둘로 나눈다 (D).

## Consequences
- v1에서는 나갈 때도 반응할 수 있다. 쿨다운과 실사용 오탐 기록으로 영향을 본다.
- 학습 데이터 폴더가 `doorlock/`, `bell/`, `background/`, `hard_negative/`로 바뀐다.
