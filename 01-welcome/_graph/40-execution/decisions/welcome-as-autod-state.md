---
id: dec-20261130-welcome-as-autod-state
kind: decision
status: active
created: 2026-11-30
updated: 2026-11-30
decision_status: proposed
goal: 01-welcome
tags: [autod, state-machine]
---

# 마중 나가기는 autod brain의 Welcome 상태로 넣는다

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Related
- [[01-welcome/_graph/40-execution/projects/behavior-flow-design]]

## Context
반응 → 이동 → 반기기 흐름을 관리할 상태 머신이 필요하다. 레포의 autod는 자율 행동 상태 머신을 이미 갖고 있고, 새 행동은 별도 모드가 아니라 brain의 입력과 상태로 넣으라고 권한다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. autod brain에 상태 추가 | 넘어짐 복구, 패드 양보, 자기 소리 무시, 장애물 회피, 지도 연동을 그대로 씀 | autod 코드 구조를 이해해야 함 |
| B. 별도 데몬 / 모드 | 독립적 | autod와 명령이 충돌, 예외 처리를 다시 만들어야 함 |

## Decision
A. WelcomeAlert, WelcomeGo, WelcomeGreet, WelcomeWait 상태를 autod brain에 추가한다.

## Consequences
- 자율 모드가 켜져 있을 때만 동작한다.
- 다른 상태(Nap, Laser, BallPlay)와의 우선순위를 정해야 한다 ([[01-welcome/_graph/40-execution/tasks/decide-welcome-interrupt-rules]]).
