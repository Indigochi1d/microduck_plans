---
id: prj-20261130-behavior-flow-design
kind: project
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
component: behavior-flow
tags: [autod, state-machine, design]
---

# 행동 흐름 설계 (autod Welcome 상태)

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Related
- [[01-welcome/_graph/40-execution/projects/welcome-project]]
- [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]
- [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]]

## Goal
현관 소리 이벤트를 받아 반응 → 이동 → 반기기 → 평소 상태 복귀까지를 autod brain 안의 상태로 처리한다.

## Design

![Fig. 1. 현관 도어락 소리를 들은 뒤 반기기까지 이어지는 흐름](../../../figs/fig1-welcome-flow.png)

### 상태
```
   autod 평소 상태 (Chill, Wander, Nap ...)
          │  door-detect: 도어락 → T초 안에 종 (순서 규칙, 트리거 검사 통과)
          ▼
     WelcomeAlert ── 고개 번쩍, 짧은 꽥 (약 1초)
          │  위치를 앎?
          ├─ 모름 (lost) ──▶ 제자리 반기기 ──▶ 평소 상태
          ▼  앎
     WelcomeGo ──── 현관 지점까지 이동
          │  도착 / 시간 초과
          ▼
     WelcomeGreet ── 반기는 동작
          │  동작 끝
          ▼
     WelcomeWait ─── 현관 쪽 바라보며 대기
          │  10~30초 후
          ▼
   autod 평소 상태 (Wander로 자연스럽게 복귀)
```

| 상태 | 하는 일 | 다음 상태 조건 |
|------|---------|----------------|
| WelcomeAlert | 하던 동작 멈춤, 고개 들기, 꽥 | 약 1초 후 |
| WelcomeGo | 현관 지점까지 이동 | 도착 → Greet / 시간 초과 → 그 자리에서 Greet |
| WelcomeGreet | 반기는 동작 | 동작 끝 |
| WelcomeWait | 현관 쪽 바라보며 대기 | 10~30초 후 평소 상태 |

"원래 자리로 돌아가기"는 따로 만들지 않는다. autod의 Wander가 알아서 돌아다니게 둔다.

### 트리거 검사
- 쿨다운: 한 번 반긴 뒤 1~2분은 다시 반응하지 않음
- 자기 소리 1.5초 무시 (autod 기존)
- "나가는" 소리는 반응하지 않음 (배웅은 나중 과제). 종은 나갈 때도 울리므로 들어옴 / 나감은 도어락 소리로 구분 ([[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]])
- 도어락만 나거나 종만 나면 반응하지 않음 ([[01-welcome/_graph/30-knowledge/concepts/sound-sequence-confirms-event]])
- 패드 사용 중이면 반응하지 않음 (autod 기존 양보 규칙)

### 예외 상황
| 상황 | 처리 |
|------|------|
| 넘어짐 | autod 기존 처리 (일어나기 → 실패하면 도움 꽥) |
| 게임패드를 잡음 | autod 기존 처리 (패드에 양보) |
| 앉아 있거나 자는 중 (Nap) | [[01-welcome/_graph/40-execution/tasks/decide-welcome-interrupt-rules]] |
| Laser, BallPlay 중 | [[01-welcome/_graph/40-execution/tasks/decide-welcome-interrupt-rules]] |
| 이동 중 소리가 또 남 | 무시 |
| 위치 모름 (lost) | 이동하지 않고 제자리 반기기 |
| 배터리 부족 | 이동하지 않고 제자리에서 꽥만 |

## Open Items
- [[01-welcome/_graph/40-execution/tasks/decide-welcome-interrupt-rules]]

## Next Actions
- [ ] 시뮬레이터에서 가짜 소리 이벤트로 흐름 테스트
