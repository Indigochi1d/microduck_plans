---
id: dec-20261130-doorlock-then-bell-entry-signal
kind: decision
status: active
created: 2026-11-30
updated: 2026-12-04
decision_status: proposed
goal: 01-welcome
tags: [audio, signal]
---

# "도어락 소리 → 몇 초 안에 종소리" 순서를 현관 출입 신호로 쓴다

## Sources
- [[01-welcome/_graph/10-lake/captures/2026-11-30-welcome-goal-request]]
- [[01-welcome/_graph/10-lake/captures/2026-12-04-door-entry-sound-structure]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/decisions/three-class-door-model]]
- [[01-welcome/_graph/30-knowledge/concepts/sound-sequence-confirms-event]]

## Context
우리 집 현관은 밖에서 열고 들어오면 **도어락 해제 기계음**이 나고, 문이 열리면서 **문에 달린 종이 딸랑딸랑** 울린다 (2026-12-04 사용자 설명). 종은 나갈 때도 울린다.

2026-11-30 제안은 도어락 해제음 하나를 주 신호로 썼다. 종소리를 알게 되어 다시 제안한다.

## Options
| 선택지 | 장점 | 단점 |
|--------|------|------|
| A. 도어락 소리만 | 기계음이라 매번 거의 같음 | 비밀번호를 틀리거나 안에서 잠글 때도 울림, 다른 알림음과 혼동 |
| B. 종소리만 | 문이 실제로 열렸다는 뜻, 소리가 독특함 | 나갈 때도 울림, 열쇠 꾸러미나 TV 속 종소리와 혼동 |
| C. 도어락 → 종 순서 | 한쪽만 나는 오탐이 걸러짐, 문이 실제로 열린 경우만 반응 | 두 소리 모두 녹음해야 함, 순서 규칙 코드 필요 |
| D. 문 여닫는 "쿵", 목소리 | 모든 문에 적용 | 다른 소리와 헷갈림, 사람마다 다름 |

## Decision
C. 도어락 소리가 나고 **T초 안에** 종소리가 나면 "현관 출입"으로 본다. T는 녹음에서 두 소리 사이 간격을 재서 정한다 (처음 가정: 6초).
- 들어오는지 나가는지는 종이 아니라 **도어락 소리**로 구분해야 한다 ([[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]).
- 목소리는 autod 기존 Voice 반응에 맡긴다.

## Consequences
- 녹음할 때 한 번 출입하면 도어락 클립과 종 클립이 함께 생긴다.
- 종소리와 헷갈리는 소리(열쇠, 수저, 캐럴, 장식 방울)를 hard negative로 모아야 한다.
- 순서 규칙은 마이크 worker 또는 autod에 새로 만든다 (pet-detect에는 없음).
