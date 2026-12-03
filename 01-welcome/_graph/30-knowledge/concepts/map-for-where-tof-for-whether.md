---
id: kb-20261130-map-for-where-tof-for-whether
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [지도는 어디로, ToF는 지금 막혔는지]
tags: [navigation, mapping, tof]
evidence:
  - autonomous.md §6 "the map chooses where to go, never whether the way ahead is clear."
---

# 지도는 "어디로", 거리 센서는 "지금 막혔는지"를 정한다

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 이동 판단을 두 층으로 나눈다. 저장된 지도는 목적지와 경로를 정하고, 실시간 거리 센서는 바로 앞이 막혔는지만 판단한다. 지도로 "앞이 비었다"고 판단하지 않는다.

## Why It Matters
집 지도는 의자, 신발, 사람처럼 자주 바뀌는 것을 반영하지 못한다. 지도만 믿으면 부딪히고, 센서만 믿으면 목적지를 모른다. 두 역할을 섞지 않으면 각자 실패해도 다른 쪽이 안전을 지킨다.

## Evidence
- mapd는 아무것도 명령하지 않고, autod가 map.grid로 목표를 고르고 ToF로 막힘을 판단한다.

## Connected Notes
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]
- [[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]
