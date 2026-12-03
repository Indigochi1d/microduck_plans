---
id: prj-20261130-greeting-behavior-design
kind: project
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
component: greeting
tags: [behavior, greeting, design]
---

# 반기는 행동 설계

## Sources
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Related
- [[01-welcome/_graph/40-execution/projects/welcome-project]]
- [[01-welcome/_graph/40-execution/decisions/reuse-existing-greeting-motions]]
- [[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]]

## Goal
현관에 도착하면 들어온 사람이 "반겨준다"고 느낄 동작을 한다.

## Design

### 쓸 수 있는 표현 수단
| 수단 | 명령 |
|------|------|
| 고개 | `robot.head`, `robot.look` (특정 지점 바라보기) |
| 부리 | `robot.mouth` |
| 소리 | `robot.sound` (로봇마다 다른 오리 목소리) |
| 몸 자세 | `robot.pose` |
| 스킬 | `robot.do` (앉기 / 서기, 줍기, 차기, roulade 등) |
| 걷기 | `robot.move` |

autod의 기존 동작: Quack burst (꽥 1~4번 + 부리 + 고개 젖히기), Dance, Ruffle, Petted의 꿈틀거림.

### 후보 동작 → [[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]]
- 고개 들어 올려다보기 (`robot.look`, 사람 얼굴 높이)
- Quack burst
- Dance 짧게
- Ruffle
- 제자리에서 빙글 돌기
- 들어온 사람을 따라 몇 걸음 (카메라 사람 감지 필요, 나중 과제)

### 구현 단계
1. **기존 동작 조합**: 예) 고개 들기 → Quack burst → 짧은 Dance
2. **변화 주기**: 조합 몇 개 중 랜덤, 또는 autod 에너지 값에 따라 신나는 정도 조절
3. **학습 (선택)**: 전신 동작이 필요하면 microduck_rl로 새 정책 학습. 1, 2단계가 만족스럽지 않을 때만

### 고려할 점
- 사람이 안 들어오면 (오탐, 나가는 소리) 일정 시간 기다리다 돌아간다.
- 카메라로 사람을 보고 반기는 건 나중 과제다. NPU로 작은 검출기는 돌릴 수 있지만 따로 만들어야 한다.

## Next Actions
- [ ] [[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]]
