---
id: dec-20261204-build-microdock-v3
kind: decision
status: active
created: 2026-12-04
updated: 2026-12-24
decision_status: proposed
goal: 02-dock
tags: [dock, hardware]
---

# 충전 dock은 MicroDock v3(계란 dock)로 만든다

## Sources
- [[02-dock/_graph/20-workbench/literature/microdock-v3-build]]

## Related
- [[02-dock/_graph/40-execution/projects/dock-project]]

## Context
같은 레포에 v1(서서 충전), v2(앉아서 충전), v3(v2 + 스프링으로 뜨는 덮개)가 있다. 레포는 v2를 "Superseded by MicroDock v3, the dock to build"라고 쓴다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| v3 계란 dock | 레포 권장. 덮개가 마찰 없이 뜸. 나사·접착제 없음. 실물로 출력·조립·손 시험됨 | 출력 약 9시간, 0.4mm 판 출력이 까다로움 |
| v2 | 출력 적음 | 덮개가 돌기 위에서 미끄러져 마찰. 대체됨 |
| v1 | 서서 충전 | 정책 없이 걷기로 들어감, 실물 시험 없음 |
| dock 없이 예비 배터리 | 출력·통합 없음 | 사람이 갈아 끼워야 함 |

## Decision
(제안) v3를 만든다. 도킹 정책은 v2와 같고, 실물에서 성공한 이탈 정책 `hood_undock`은 v3 dock에 맞춰 학습됐다.

## Consequences
- 자석 USB-C 어댑터(Auravale), 90° 가로형 어댑터(goobay 74441)를 사야 한다.
- 로봇이 USB-C로 충전되지 않으면 dock은 쓸모없다 → [[02-dock/_graph/40-execution/tasks/verify-usbc-onboard-charging]]
