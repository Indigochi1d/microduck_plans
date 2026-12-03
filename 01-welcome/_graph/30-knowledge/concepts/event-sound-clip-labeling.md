---
id: kb-20261130-event-sound-clip-labeling
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [짧은 소리는 구간만 라벨링한다]
tags: [audio, labeling, dataset]
evidence:
  - pet-detect는 파일 전체를 1초 창으로 잘라 전부 같은 라벨을 붙인다.
  - 쓰다듬기는 수십 초 이어지지만 도어락 소리는 1~2초다.
---

# 짧은 이벤트 소리는 파일이 아니라 구간에 라벨을 붙인다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 계속 이어지는 소리(쓰다듬기, 청소기)는 녹음 파일 전체에 라벨을 붙여도 되지만, 짧은 이벤트 소리(도어락, 초인종, 박수)는 소리가 난 구간만 잘라서 양성으로 써야 한다.

## Why It Matters
30초 녹음에 1~2초짜리 도어락 소리가 있는데 파일 전체를 "도어락"으로 라벨링하면, 양성 창의 90% 이상이 조용한 방 소리다. 모델은 도어락이 아니라 "그 방의 배경 소리"를 양성으로 배우게 되고, 같은 방에서는 아무 소리에나 반응하게 된다.

## Evidence
- 실천 방법: 짧은 녹음(이벤트 1회당 5초) 후 에너지 피크 중심으로 2초 자르기, 또는 긴 녹음에 라벨 트랙으로 구간 표시.
- 창을 만들 때는 이벤트와 충분히 겹치는 창만 양성으로 쓴다.

## Connected Notes
- [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]
- [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]]
