---
id: task-20261204-hand-dock-test
kind: task
status: active
created: 2026-12-04
updated: 2026-12-24
goal: 02-dock
priority: p2
blocked_by: [assemble-dock, measure-robot-usb-port, verify-usbc-onboard-charging]
due:
owner: human
checklist: ["[[90-human-todo/02-dock/02-robot-hand-test]]"]
tags: [dock]
---

# 손으로 도킹 10번 해 보기

## Related
- [[02-dock/_graph/40-execution/decisions/hand-dock-before-autodock]]
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]

## Task
앉은 로봇을 손으로 dock에 밀어 넣어 자석이 붙고 충전되는지, 덮개가 전원 버튼과 상태 표시등을 건드리지 않는지, 당겨서 떼면 dock이 끌려오지 않는지 본다. dock 둘 바닥에서 앉은 로봇이 엉덩이로 미끄러지는지도 본다 (정책은 마찰 0.25~0.7로 학습). 레포 루틴은 배터리 전압 상승(추정 0.08 V)으로 충전을 판단하므로, 붙기 전과 후의 전압을 적어 실제 값을 얻는다.

## Done Criteria
- [ ] 10번 중 성공 횟수 기록
- [ ] 전원 버튼 / 표시등 간섭 없음
- [ ] 떼어낼 때 dock이 움직이지 않음
- [ ] 바닥 미끄러짐 판정
- [ ] 붙기 전 / 붙고 1분 뒤 배터리 전압 기록
- [ ] (선택) 자석을 뗄 때 드는 힘 기록

## Blockers
- 조립, 포트 실측, USB-C 충전 확인

## Result
- (닫을 때 결과와 근거를 적는다)
