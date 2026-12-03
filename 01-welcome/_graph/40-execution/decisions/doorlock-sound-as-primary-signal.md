---
id: dec-20261130-doorlock-sound-as-primary-signal
kind: decision
status: active
created: 2026-11-30
updated: 2026-11-30
decision_status: proposed
goal: 01-welcome
tags: [audio, signal]
---

# 도어락 해제음을 주 신호로 쓴다

## Sources
- [[01-welcome/_graph/10-lake/captures/2026-11-30-welcome-goal-request]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]

## Context
현관에서는 도어락 입력음 / 해제음, 손잡이 소리, 문 여닫는 소리, 사람 목소리가 난다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 도어락 해제음 | 기계음이라 매번 거의 같음, 적은 데이터로 학습 | 도어락이 없는 문에는 못 씀, 비슷한 알림음과 혼동 가능 |
| B. 문 여닫는 소리 | 모든 문에 적용 | 다른 "쿵" 소리와 헷갈림 |
| C. 목소리 ("다녀왔어") | autod가 이미 Voice 감지 | 사람마다 다르고, 말 안 하면 실패 |

## Decision
A를 주 신호로, B는 보조 신호 후보로 둔다. C는 autod 기존 Voice 반응에 맡긴다.

## Consequences
- 집에 다른 알림음(전자레인지, 세탁기 등)이 많으면 hard negative 수집이 중요해진다.
