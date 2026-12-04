---
id: task-20261130-test-tof-step-detection
kind: task
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
priority: p2
blocked_by: [robot-delivery, verify-tof-fitted]
due:
owner: human
checklist: ["[[90-human-todo/01-welcome/02-robot-arrival-checks]]"]
tags: [tof, safety]
---

# ToF가 현관 단차를 감지하는지 실험

## Related
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]

## Task
현관 단차(내려가는 계단)에 다가갈 때 ToF가 바닥이 없어지는 것을 감지하는지 확인한다. 못 하면 정지 지점을 단차에서 떨어진 곳에 둔다.

## Done Criteria
- [ ] 단차 앞 50cm에서 천천히 접근하며 ToF 프레임 기록
- [ ] 감지 가능 여부와 안전 거리 결정

## Blockers
- 로봇 배송, ToF 탑재 확인

## Result
- (닫을 때 결과와 근거를 적는다)
