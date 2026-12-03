---
id: task-20261130-verify-tof-fitted
kind: task
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
priority: p1
blocked_by: [robot-delivery]
due:
tags: [hardware, tof]
---

# 받은 로봇에 ToF 센서가 달려 있는지 확인

## Related
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]

## Task
레포 문서에는 "대부분의 duck에는 센서가 없다"는 문장이 있고, 제품 페이지는 "LiDAR"를 사양에 넣었다. 판매 제품에 8×8 ToF가 실제로 있는지 확인한다. ToF가 없으면 mapd 지도와 장애물 회피가 동작하지 않아 이동 설계 전체가 바뀐다.

## Done Criteria
- [ ] `tofd`가 프레임을 내보내는지 확인 (`robotctl monitor`의 ToF 블록)
- [ ] 결과를 hardware-spec 노트에 반영

## Blockers
- 로봇 배송 (2026 크리스마스 전 예정)

## Result
- (닫을 때 결과와 근거를 적는다)
