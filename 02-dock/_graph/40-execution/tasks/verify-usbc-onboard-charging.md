---
id: task-20261204-verify-usbc-onboard-charging
kind: task
status: active
created: 2026-12-04
updated: 2026-12-04
goal: 02-dock
priority: p1
blocked_by: [로봇 배송]
due:
owner: human
checklist: ["[[90-human-todo/02-dock/01-print-and-build]]", "[[90-human-todo/02-dock/02-robot-hand-test]]"]
tags: [dock]
---

# 로봇이 USB-C로 충전되는지 확인하기

## Related
- [[02-dock/_graph/10-lake/sources/microduck-issue-174-2026-12-04]]
- [[02-dock/_graph/40-execution/decisions/build-microdock-v3]]
- [[01-welcome/_graph/40-execution/tasks/decide-operating-hours]]: 01-welcome/02 체크리스트 5번(충전하면서 켜 둘 수 있는지)과 같은 때 한다

## Task
dock은 로봇 자신의 USB-C 포트로 충전한다. 베타 보드는 USB-C가 5V 레일에만 닿아 충전이 안 되고, Pollen은 양산형에 온보드 충전이 있다고 답했다. 로봇이 오기 전에는 주문 정보로 양산형인지 보고, 오면 실제로 충전되는지 본다.

## Done Criteria
- [ ] 주문 정보로 양산형 / 베타 확인
- [ ] 로봇을 끈 채 USB-C 연결 시 충전 표시 확인
- [ ] 켠 채 10분 연결 시 배터리 값이 오르는지 확인
- [ ] 결과에 따라 dock 계속 / 중단 판단

## Blockers
- 실제 충전 확인은 로봇 도착 후

## Result
- (닫을 때 결과와 근거를 적는다)
