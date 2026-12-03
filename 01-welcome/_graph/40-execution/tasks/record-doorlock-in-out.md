---
id: task-20261130-record-doorlock-in-out
kind: task
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
priority: p2
blocked_by: [robot-delivery]
due:
tags: [audio, door-detect]
---

# 들어올 때 / 나갈 때 도어락 소리가 구분되는지 확인

## Related
- [[01-welcome/_graph/40-execution/decisions/binary-door-model-first]]
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]

## Task
들어올 때(바깥 입력 → 해제음)와 나갈 때(안쪽 버튼 → 해제음 → 잠금음) 소리를 각 20회 녹음해 스펙트로그램으로 비교한다. 결과로 v2 클래스 확장과 배웅 기능 여부를 정한다.

## Done Criteria
- [ ] 각 20회 녹음
- [ ] 스펙트로그램 비교 결과 기록
- [ ] 나갈 때 소리는 무시할지, 배웅을 만들지 사용자 결정

## Blockers
- 로봇 배송 (로봇 마이크로 녹음해야 함)

## Result
- (닫을 때 결과와 근거를 적는다)
