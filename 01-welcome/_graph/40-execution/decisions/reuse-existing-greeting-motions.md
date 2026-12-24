---
id: dec-20261130-reuse-existing-greeting-motions
kind: decision
status: active
created: 2026-11-30
updated: 2026-12-24
decision_status: proposed
goal: 01-welcome
tags: [greeting, behavior]
---

# 반기는 동작은 autod의 기존 동작 조합으로 시작한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Related
- [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]]
- [[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]]

## Context
반기는 동작이 필요하다. autod에는 Quack burst, Dance, Ruffle 같은 표현 동작이 이미 있다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 기존 동작 조합 | 바로 사용, 넘어질 위험 검증됨 | 새로운 느낌이 적음 |
| B. 키프레임 스크립트 동작 | 원하는 모양 | 직접 만들고 안정성 확인 필요 |
| C. RL로 전신 동작 학습 | 자연스러운 전신 동작 | 시간과 비용이 큼 |

## Decision
A로 시작하고, 부족하면 B, 그래도 부족하면 C.

## Consequences
- C까지 가면 비슷한 기존 학습 환경을 바탕으로 하고 공통 규격(61D → 14D)을 지킨다 ([[01-welcome/_graph/40-execution/projects/greeting-behavior-design]] "3단계(학습)를 하게 되면").
- 어떤 조합을 쓸지는 사용자가 고른다 ([[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]]).
