---
id: dec-20261130-binary-door-model-first
kind: decision
status: active
created: 2026-11-30
updated: 2026-11-30
decision_status: proposed
goal: 01-welcome
tags: [audio, door-detect, classes]
---

# v1은 "현관 소리 vs 그 외" 2클래스 모델로 시작한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]

## Context
처음에는 `door_unlock_in`, `door_unlock_out`, `door_close`, `background` 4클래스를 생각했다. 그런데 pet-detect 런타임은 `probs[1]`(양성 확률) 하나만 읽는다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 2클래스 (door vs background) | 런타임 코드 수정 없이 모델 파일 교체만으로 동작, 데이터 적게 필요 | 들어올 때 / 나갈 때 구분 못 함 |
| B. 4클래스 | 배웅 같은 기능 가능 | 런타임 수정, 클래스별 데이터 필요, 구분 가능한지 아직 모름 |

## Decision
A. v1은 2클래스. 들어올 때 / 나갈 때 소리가 녹음상 확실히 다르면 v2에서 클래스를 늘린다.

## Consequences
- v1에서는 나갈 때도 반응할 수 있다. 쿨다운과 실사용 오탐 기록으로 영향을 본다.
