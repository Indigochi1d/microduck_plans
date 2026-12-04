---
id: task-20261130-record-doorlock-in-out
kind: task
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
priority: p2
blocked_by: [robot-delivery]
due:
owner: human
checklist: ["[[90-human-todo/01-welcome/02-robot-arrival-checks]]"]
tags: [audio, door-detect]
---

# 들어올 때 / 나갈 때 도어락 소리가 구분되는지 확인 (종은 양쪽 다 울림)

## Related
- [[01-welcome/_graph/40-execution/decisions/three-class-door-model]]
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]]

## Task
문 종은 들어올 때도 나갈 때도 울리므로, 들어옴 / 나감 구분은 도어락 소리로만 할 수 있다. 들어올 때(바깥 조작 → 해제음 → 종)와 나갈 때(안쪽 버튼이나 손잡이 → 해제음 → 종 → 잠금음) 소리를 각 20회 녹음해 스펙트로그램으로 비교한다. 이 녹음은 세션 B 데이터로도 쓴다. 결과로 v2 클래스 확장(`doorlock`을 들어옴 / 나감으로 나누기)과 배웅 기능 여부를 정한다.

## Done Criteria
- [ ] 각 20회 녹음 (8초씩, 거실에서)
- [ ] 도어락 시작 → 종 시작 간격 기록
- [ ] 스펙트로그램 비교 결과 기록
- [ ] 나갈 때 소리는 무시할지, 배웅을 만들지 사용자 결정

## Blockers
- 로봇 배송 (로봇 마이크로 녹음해야 함)

## Result
- (닫을 때 결과와 근거를 적는다)
