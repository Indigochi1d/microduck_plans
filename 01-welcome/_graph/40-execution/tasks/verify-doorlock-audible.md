---
id: task-20261130-verify-doorlock-audible
kind: task
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
priority: p1
blocked_by: [robot-delivery]
due:
tags: [audio, gate]
---

# 먼 방에서도 도어락 소리가 소리 게이트를 넘는지 확인

## Related
- [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]

## Task
SoundSentry는 바닥 소음의 3배 이상 소리일 때만 분류기를 돌린다. 로봇이 지낼 가장 먼 위치에서 도어락 소리가 이 문턱을 넘는지 확인한다. 못 넘으면 모델과 상관없이 감지되지 않는다.

## Done Criteria
- [ ] 거실, 방, 주방, 가장 먼 방에서 각 5회 도어락 소리 녹음
- [ ] 로그의 `ambient floor` 대비 소리 크기 표로 기록
- [ ] 못 넘는 위치가 있으면 게이트 조정 또는 활동 범위 제한 결정

## Blockers
- 로봇 배송

## Result
- (닫을 때 결과와 근거를 적는다)
