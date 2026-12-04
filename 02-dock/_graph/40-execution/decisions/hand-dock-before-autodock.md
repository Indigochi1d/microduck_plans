---
id: dec-20261204-hand-dock-before-autodock
kind: decision
status: active
created: 2026-12-04
updated: 2026-12-04
decision_status: proposed
goal: 02-dock
tags: [dock, autonomy]
---

# 먼저 손으로 넣는 충전 거치대로 쓰고, 자동 도킹은 그다음에 붙인다

## Sources
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]

## Related
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- [[02-dock/_graph/40-execution/projects/dock-project]]

## Context
정책 파일은 있지만 로봇에서 돈 적이 없고, 태그 인식·전환·USB 전원 감지·이탈 판단은 로봇 코드가 없다. 자석 힘, 지연, 바닥 마찰도 실측 전이다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| 손 도킹 먼저 | 하드웨어 문제(포트 위치, 덮개 높이, 버튼 눌림, 자석 힘)를 코드 없이 먼저 찾음. 바로 충전 거치대로 씀 | 자동화가 늦어짐 |
| 바로 자동 도킹 | 빠를 수 있음 | 실패 원인이 하드웨어인지 코드인지 구분이 어려움 |

## Decision
(제안) 손 도킹으로 하드웨어를 확인한 뒤, 엉덩이 이동 정책만 로봇에서 시험하고, 마지막에 앞뒤 동작을 붙인다.

## Consequences
- 자동 도킹 계획은 손 도킹 결과를 본 뒤 [[02-dock/_graph/40-execution/tasks/plan-autodock-integration]]에서 만든다.
