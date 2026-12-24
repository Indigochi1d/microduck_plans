---
id: prj-20261130-go-to-door-design
kind: project
status: active
created: 2026-11-30
updated: 2026-12-24
goal: 01-welcome
component: navigation
tags: [navigation, mapd, design]
---

# 현관까지 이동 설계

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]

## Related
- [[01-welcome/_graph/40-execution/projects/welcome-project]]
- [[01-welcome/_graph/40-execution/decisions/map-based-door-navigation]]
- [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]

## Goal
현관 소리를 들은 뒤, 지도에 저장한 현관 앞 정지 지점까지 안전하게 걸어간다.

## 조건
- 소리 방향을 알 수 없다 (마이크 1개).
- ToF 사거리 약 1m 이내라 멀리 있는 현관을 볼 수 없다.
- mapd가 집 지도와 자기 위치를 제공한다.
- 목적지 경로 계획은 아직 없다 (직선만 감).

## Design

### 절차
1. **지도 만들기**: 자율 모드로 집을 돌아다니게 해서 mapd가 거실~현관 지도를 만들게 한다.
2. **현관 지점 저장**: 로봇을 현관 앞 정지 지점에 두고 지도 좌표로 저장한다 (예: `welcome.door_xy`). 저장 방법은 robotctl 명령이나 NFC 태그로 만든다.
3. **이동**: 현재 위치 → 현관 지점. 단계 A는 직선, 단계 B는 `map.grid`(10cm) 위 A* 경로를 경유점으로 따라간다.
4. **장애물**: 가는 길의 실제 장애물은 기존 ToF 장애물 회피가 처리한다.

| 단계 | 방법 | 언제 |
|------|------|------|
| A | 지도 위 현관 지점까지 직선 | 거실에서 현관이 바로 이어지는 구조 |
| B | 지도 위 경로 계획 추가 | 방, 복도를 돌아가야 할 때 |

### 위치를 모를 때 (lost)
- 현관 위치를 계산할 수 없으므로 이동하지 않고 제자리에서 반응만 한다.

### 걷기
- 기존 걷기 정책에 `robot.move`(속도 / 회전)를 보낸다. **이동을 위한 새 학습은 하지 않는다.** 이 목표에서 꼭 학습할 것은 소리 분류기뿐이다.
- 이동 중에는 고개를 앞으로 고정해 ToF가 앞을 보게 한다.

### 안전
- **현관 단차**: ToF가 바닥이 없어지는 것을 감지하는지 실험한다 ([[01-welcome/_graph/40-execution/tasks/test-tof-step-detection]]). 안 되면 정지 지점을 단차에서 충분히 떨어진 곳(예: 30cm)에 둔다.
- 들어오는 사람 발에 밟히지 않도록 문에서 떨어진 곳에서 멈춘다.
- 넘어지면 기존 넘어짐 복구가 처리한다.

## Open Items
- [[01-welcome/_graph/40-execution/tasks/survey-home-layout]]
- [[01-welcome/_graph/40-execution/tasks/test-tof-step-detection]]
- 경로 계획을 autod 내부에 둘지 별도 클라이언트로 둘지

## Next Actions
- [ ] 집 구조 조사 후 단계 A로 충분한지 판단
