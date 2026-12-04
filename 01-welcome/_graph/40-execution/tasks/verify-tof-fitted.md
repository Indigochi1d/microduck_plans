---
id: task-20261130-verify-tof-fitted
kind: task
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
priority: p1
blocked_by: [robot-delivery]
due:
owner: human
checklist: ["[[90-human-todo/01-welcome/02-robot-arrival-checks]]"]
tags: [hardware, tof]
---

# 받은 로봇에 ToF 센서가 달려 있는지 확인

## Related
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]

## Task
레포 문서에는 "대부분의 duck에는 센서가 없다"는 문장이 있다. 반면 Pollen 프레스킷(2026-12-04 확인)은 기본 사양에 "compact LiDAR, an 8x8 time-of-flight matrix"를 넣었다 ([[01-welcome/_graph/10-lake/sources/microduck-press-kit-2026-12-04]]). 그래서 탑재 가능성은 높지만, 받은 로봇에서 8×8 ToF가 실제로 동작하는지 확인한다. ToF가 없으면 mapd 지도와 장애물 회피가 동작하지 않아 이동 설계 전체가 바뀐다.

## Done Criteria
- [ ] `tofd`가 프레임을 내보내는지 확인 (`robotctl monitor`의 ToF 블록)
- [ ] 결과를 hardware-spec 노트에 반영

## Blockers
- 로봇 배송 (2026 크리스마스 전 예정)

## Result
- (닫을 때 결과와 근거를 적는다)
