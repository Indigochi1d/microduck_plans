---
id: view-20261130-welcome-greeting
kind: view
status: active
created: 2026-11-30
updated: 2026-12-04
tags: [welcome, greeting]
---

# 5. 어떻게 반기나

## 이미 있는 동작으로 시작한다

autod에는 표현 동작이 이미 있다. 넘어질 위험도 검증되어 있으니 이걸 조합해서 시작한다.

| 동작 | 모습 |
|------|------|
| Quack burst | 꽥 1~4번 + 부리 열고 닫기 + 고개 젖히기 |
| Dance | 몸을 흔들며 리듬 타기, 고개도 같이 |
| Ruffle | 깃털 털듯 빠르게 몸 떨기 |
| 신나는 꿈틀거림 | 쓰다듬어 줄 때 하는 동작 |
| 고개 들어 올려다보기 | 사람 얼굴 높이 쪽을 바라봄 |

예시 조합: **고개 들기 → 꽥꽥 → 짧은 춤 → 현관 쪽 바라보며 잠깐 기다리기**

## 고를 것 (내 취향)

고르기는 [로봇 오기 전 체크리스트](../90-human-todo/01-welcome/01-before-robot.md) 4번에서 한다. 후보:

- 고개 들어 올려다보기
- Quack burst
- Dance (짧게)
- Ruffle
- 제자리 빙글 돌기
- 들어온 사람 따라 몇 걸음 걷기 (카메라로 사람 감지가 필요해서 나중에)

## 더 하고 싶으면

1. **매번 다르게**: 조합 몇 개 중 랜덤, 또는 로봇 기분(에너지)에 따라 신나는 정도를 바꾼다.
2. **새 동작 만들기**: 관절을 직접 움직이는 짧은 동작을 만든다.
3. **새 동작 학습**: 몸 전체를 쓰는 동작은 시뮬레이터에서 강화학습으로 학습시킬 수 있다. 시간이 많이 들어서 1, 2가 부족할 때만.

## 사람이 안 들어오면

잘못 알아들었거나 나가는 소리였으면 아무도 안 온다. 잠깐 기다리다가 평소대로 돌아간다.

## 근거
- [반기기 설계](_graph/40-execution/projects/greeting-behavior-design.md)
- [결정: 기존 동작 조합으로 시작](_graph/40-execution/decisions/reuse-existing-greeting-motions.md)
- [할 일: 동작 고르기](_graph/40-execution/tasks/choose-greeting-motions.md)
