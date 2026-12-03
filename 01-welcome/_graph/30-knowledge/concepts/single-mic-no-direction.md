---
id: kb-20261130-single-mic-no-direction
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [마이크 1개는 방향을 모른다]
tags: [audio, navigation, hardware]
evidence:
  - microduck 마이크 worker는 머리 마이크를 1채널(16kHz 모노)로만 읽는다.
---

# 마이크가 1개면 소리 방향을 알 수 없다

## Sources
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 마이크가 1개인 로봇은 "무슨 소리인지"만 알 수 있고 "어디서 났는지"는 모른다. 소리 쪽으로 가야 하면 위치는 소리가 아니라 지도에서 가져와야 한다.

## Why It Matters
소리 방향 추정(DOA)은 마이크 2개 이상의 도착 시간 차이를 써야 한다. 마이크 1개로는 원리적으로 불가능하다. 그래서 "소리를 듣고 그쪽으로 간다"는 목표는 "소리 종류를 알아듣고, 그 소리가 나는 장소를 미리 지도에 저장해 둔다"로 바뀐다. 실내에서는 반사음 때문에 마이크가 여러 개여도 방향이 자주 틀리므로, 고정된 장소(현관, 초인종)라면 지도 방식이 더 안정적이다.

## Evidence
- `pet-detect/README.md`의 녹음 명령이 `-c 1`이다.

## Connected Notes
- [[01-welcome/_graph/40-execution/decisions/map-based-door-navigation]]
- [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]
