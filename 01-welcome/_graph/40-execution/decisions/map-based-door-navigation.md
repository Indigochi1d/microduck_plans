---
id: dec-20261130-map-based-door-navigation
kind: decision
status: active
created: 2026-11-30
updated: 2026-11-30
decision_status: proposed
goal: 01-welcome
tags: [navigation, mapd]
---

# 현관 위치는 지도에 저장하고, 직선 이동부터 시작한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Related
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]
- [[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]
- [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]

## Context
마이크가 1개라 소리 방향을 알 수 없고, ToF는 1m 안쪽만 본다. mapd는 집 지도와 자기 위치를 제공하지만 목적지 경로 계획은 없다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 고정 경로 (걸음 수 / 방향) | 가장 간단 | 출발 위치가 바뀌면 실패 |
| B. 지도 + 저장된 현관 지점 | 어디서든 출발, mapd 재사용 | lost일 때 못 감, 경로 계획 필요할 수 있음 |
| C. 바닥 마커 (AprilTag 등) | 단순 | 카메라 처리 추가, 집에 마커 부착 |
| D. 소리 방향 따라가기 | 지도 불필요 | 마이크 1개라 불가능 |

## Decision
B. 현관 지점을 지도 좌표로 저장한다. 먼저 직선 이동(단계 A)으로 시작하고, 집 구조상 필요하면 `map.grid` 경로 계획(단계 B)을 추가한다.

## Consequences
- lost 상태에서는 이동하지 않고 제자리 반기기로 처리한다.
- 경로 계획을 직접 만들어야 할 수 있다 (레포에 아직 없음).
