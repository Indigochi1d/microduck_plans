---
id: kb-20261130-session-level-validation-split
kind: permanent
status: evergreen
created: 2026-11-30
updated: 2026-11-30
aliases: [검증은 녹음 세션 단위로 나눈다]
tags: [audio, evaluation, dataset]
evidence:
  - pet-detect 학습은 50% 겹친 창을 섞은 뒤 80/20으로 랜덤 분할한다.
---

# 검증 데이터는 창이 아니라 녹음 세션 단위로 나눈다

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## MOC
- [[01-welcome/_graph/index]]

## Claim
- 겹치는 창으로 자른 오디오 데이터는 창 단위로 랜덤 분할하면 안 된다. 녹음 세션(날짜, 장소) 단위로 나눠야 검증 점수가 실제 성능을 나타낸다.

## Why It Matters
50% 겹친 이웃 창은 거의 같은 소리다. 한쪽이 학습에, 다른 쪽이 검증에 들어가면 모델은 처음 듣는 소리가 아니라 이미 들은 소리로 평가받는다. 같은 날 같은 방의 배경 소음도 공유되므로, 다른 날에 녹음한 세션으로 평가해야 실제 집에서의 성능에 가깝다.

## Evidence
- 실천 방법: 파일 이름에 세션 날짜와 위치를 넣고, 검증 세션은 학습에 절대 쓰지 않는다.

## Connected Notes
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]
- [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]
