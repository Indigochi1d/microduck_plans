---
id: dec-20261224-repo-routine-before-autod
kind: decision
status: active
created: 2026-12-24
updated: 2026-12-24
decision_status: proposed
goal: 02-dock
tags: [dock, autonomy, policy]
---

# 자동 도킹은 레포의 정책과 루틴으로 먼저 검증하고, 재학습과 autod 통합은 그다음에 한다

## Sources
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-24]]
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]

## Related
- [[02-dock/_graph/40-execution/decisions/hand-dock-before-autodock]]
- [[02-dock/_graph/40-execution/tasks/plan-autodock-integration]]
- [[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]]
- [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]

## Context
2026-12-19에 레포에 로봇용 루틴 `microdock.py`와 새 이탈 정책 `hood_undock`이 들어왔다. `hood_undock`은 실물 1대에서 이탈에 성공했고, 루틴 전체는 아직 로봇에서 돈 적이 없다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 레포 루틴으로 검증 → 필요할 때만 재학습 → autod로 옮기기 | 새 코드 없이 시작. 보정과 로그가 이미 있음 | 나중에 autod로 옮기는 일이 남음. 그동안 스스로 충전하러 가지는 않음 |
| B. 처음부터 autod 상태로 만들기 | 바로 최종 형태 | 실패 원인이 정책인지, 보정인지, 새 코드인지 가리기 어려움 |
| C. 우리 집에 맞춰 먼저 재학습 | 우리 바닥에 맞음 | 무엇이 안 맞는지 재기 전이라 헛일이 될 수 있음. GPU 시간 필요 |

## Decision
(제안) A. 순서는 손 도킹 → dock 밖에서 `hood_undock` 동작만 → dock에서 이탈 → `dryrun`과 위치 보정 → 자동 도킹 → 전체 반복 → autod 통합.

## Consequences
- 재학습은 실측값이 학습 범위를 벗어나거나 로봇에서 반복해서 실패할 때만 한다.
- 루틴은 충전 여부를 배터리 전압 상승으로 판단한다. 손 도킹 때 실제 전압 변화를 재 둔다.
