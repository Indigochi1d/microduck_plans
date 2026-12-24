---
id: task-20261204-plan-autodock-integration
kind: task
status: active
created: 2026-12-04
updated: 2026-12-24
goal: 02-dock
priority: p3
blocked_by: [hand-dock-test]
due:
owner: agent
checklist: []
tags: [dock]
---

# 자동 도킹 로봇 시험 계획 세우기

## Related
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
- [[02-dock/_graph/40-execution/decisions/repo-routine-before-autod]]
- [[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]]
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]

## Task
손 도킹 결과를 보고, 레포의 `microdock.py`로 이탈 → 보정 → 도킹 → 반복을 시험하는 계획과 체크리스트를 만든다. 전압 상승 기준은 손 도킹에서 잰 값으로 정한다. 그때 microduck-playground와 공식 microduck 레포를 다시 확인한다. autod 상태로 옮기는 설계는 루틴 검증 뒤에 한다.

## Done Criteria
- [ ] 전압 상승 기준(`--rise_v`) 정하기 (손 도킹 실측)
- [ ] 받은 로봇의 런타임 버전에서 `microdock.py`와 스킬 등록이 되는지 확인
- [ ] 단계 6, 7 사람용 체크리스트 만들기
- [ ] 충전 완료 판단 방법 정하기
- [ ] 루틴 결과를 보고 autod 상태 여부 결정 제안

## Blockers
- 손 도킹 결과

## Result
- (닫을 때 결과와 근거를 적는다)
