---
id: task-20261204-plan-autodock-integration
kind: task
status: active
created: 2026-12-04
updated: 2026-12-04
goal: 02-dock
priority: p3
blocked_by: [hand-dock-test]
due:
owner: agent
checklist: []
tags: [dock]
---

# 자동 도킹 로봇 측 통합 계획 세우기

## Related
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]

## Task
손 도킹 결과를 보고, scoot 정책을 공식 런타임에 올리는 방법과 앞뒤 동작(태그 인식, 회전, 앉기 전환, USB 전원 감지, 충전 완료 판단, 이탈)을 어디에 넣을지 설계한다. autod 상태로 넣을지 결정을 제안한다. 그때 공식 microduck 레포를 다시 확인한다.

## Done Criteria
- [ ] USB 전원 / 배터리 값을 읽는 방법 확인 (공식 레포)
- [ ] 정책 실행 위치와 전환 설계 (project 노트)
- [ ] autod 상태 여부 결정 제안
- [ ] 단계 6 사람용 체크리스트 만들기

## Blockers
- 손 도킹 결과

## Result
- (닫을 때 결과와 근거를 적는다)
