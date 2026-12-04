---
id: src-20261204-microduck-issue-174
kind: source
status: distilled
created: 2026-12-04
updated: 2026-12-04
captured_from: web
captured_at: 2026-12-04
source_url: https://github.com/pollen-robotics/microduck/issues/174
source_rev: "2026-12-04 확인, 이슈 상태 CLOSED"
tags: [dock, charging, battery]
---

# microduck 이슈 #174: 로봇에 꽂은 채 충전 (2026-12-04)

## Summary
- 제목: "Charging the pack in place: is there onboard charge management, or is the external charger the only path?"
- 질문자도 자동 귀환 도킹을 만들려다 이 사실이 설계 전체를 막는다고 썼다.
- Pollen 답: "Yess there will be onboard charging on the final production units !" 이슈는 닫혀 있다.

## Raw Content
- 배터리: NP-F550 팩 (2S). 레포에는 충전 관리 코드가 없다 (`configd/src/power.rs`는 재부팅만).
- 배터리 전압은 서보 레지스터 144~146에서 1초마다 읽는다. 전용 연료계 없음.
- `BATTERY_EMPTY_V`가 되면 로봇을 앉히고 전원을 끈다 (10초 EMA).
- 확인 못 한 것 (질문자): 배럴/USB-C 입력과 팩 사이에 무엇이 있는지.

## Related
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
- [[02-dock/_graph/40-execution/tasks/verify-usbc-onboard-charging]]
