---
id: kb-20261204-sound-sequence-confirms-event
kind: permanent
status: evergreen
created: 2026-12-04
updated: 2026-12-04
aliases: [소리 순서로 사건 확인, 두 소리 순서 규칙]
evidence:
  - 우리 집 현관은 도어락 기계음 다음에 문 종소리가 난다 (2026-12-04 사용자 설명)
  - pet-detect 모델은 약 1초 창 하나만 본다
tags: [audio, detection, false-positive]
---

# 한 사건이 소리 여러 개로 이어지면, 모델은 소리 하나씩 알아듣고 순서는 규칙으로 확인한다

## MOC
- [[01-welcome/_graph/index]]

## Core Idea
- 현관 출입처럼 한 사건이 정해진 순서의 소리(도어락 → 종)로 이어지면, 각 소리를 따로 분류하고 "A 다음 T초 안에 B"를 규칙으로 확인한다.
- 소리 하나만 볼 때 생기는 오탐 대부분은 다른 소리가 따라오지 않으므로 걸러진다.

## Why It Matters
- 1초 창 모델은 수 초에 걸친 순서를 한 번에 볼 수 없다. 순서를 모델에 배우게 하려면 더 긴 창과 훨씬 많은 데이터가 필요하다.
- 규칙으로 두면 T를 녹음에서 잰 값으로 바로 고칠 수 있고, 어느 소리 때문에 놓쳤는지도 로그에서 보인다.
- 대가: 둘 중 하나를 놓치면 사건 전체를 놓친다. 그래서 두 소리 각각의 감지율이 모두 높아야 한다.

## Example
도어락 확률이 기준을 넘은 시각을 기억해 두고, 6초 안에 종 확률이 기준을 넘으면 "현관 출입" 이벤트를 낸다. TV에서 종소리만 나면 앞선 도어락이 없어서 무시된다. 비밀번호를 틀려 도어락만 울리면 종이 따라오지 않아서 무시된다.

## Related
- [[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]]
- [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]
- [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]
