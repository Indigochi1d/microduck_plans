---
id: prj-20261130-sound-detection-design
kind: project
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
component: sound-detection
tags: [audio, door-detect, design]
---

# 현관 소리 감지 설계 (door-detect)

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]

## Related
- [[01-welcome/_graph/40-execution/projects/welcome-project]]
- [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]
- [[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]]

## Goal
현관 출입 소리를 생활 소음과 구분해 "현관 출입이 있었다"는 이벤트 하나를 autod에 보낸다. 방향은 판단하지 않는다 ([[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]).

## Design

### 우리 집 현관에서 나는 소리 (2026-12-04 확인)
```
밖에서 도어락 조작 → 도어락 해제 기계음 → 문이 열림 → 문에 달린 종 딸랑딸랑
        └──────────────────── 대략 2~5초 (녹음으로 확인) ────────────────────┘
```
출처: [[01-welcome/_graph/10-lake/captures/2026-12-04-door-entry-sound-structure]]

| 소리 | 특징 | 역할 |
|------|------|------|
| 도어락 조작음 / 해제 기계음 | 기계음이라 매번 거의 같음 | **신호 1**. 들어옴 / 나감 구분 후보 |
| 문 종 딸랑딸랑 | 독특함, 문이 실제로 열렸다는 뜻. 나갈 때도 울림 | **신호 2** |
| 문 여닫는 "쿵" | 다른 쿵 소리와 헷갈림 | 쓰지 않음 |
| 사람 목소리 ("다녀왔어") | autod가 이미 Voice로 감지 | autod에 맡김 |

출입 신호는 "도어락 → T초 안에 종" 순서다 → [[01-welcome/_graph/40-execution/decisions/doorlock-then-bell-entry-signal]], [[01-welcome/_graph/30-knowledge/concepts/sound-sequence-confirms-event]]

### 들어올 때 vs 나갈 때
- 들어올 때: 바깥 조작음 → 해제음 → 문 열림 → 종
- 나갈 때: 안쪽 버튼이나 손잡이 → 해제음 → 문 열림 → 종 (→ 잠금음)
- 종은 양쪽 다 울리므로 구분은 도어락 소리로만 할 수 있다. 구분 가능한지는 녹음해서 확인한다 → [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]

### 모델: pet-detect 구조 재사용
| | pet-detect (기존) | door-detect |
|---|---|---|
| 입력 | 16kHz 모노, 40밴드 log-mel, 약 1초 창 | 같음 |
| 모델 | ~20KB CNN, ONNX | 같은 구조 |
| 출력 | 쓰다듬기 확률 | v1: `doorlock` / `bell` / `other` 3클래스 ([[01-welcome/_graph/40-execution/decisions/three-class-door-model]]) |
| 판정 | 히스테리시스 0.95 / 0.85 | 클래스별 히스테리시스 + **순서 규칙** (도어락 뒤 T초 안에 종). 임계값과 T는 평가로 결정 |
| 런타임 수정 | - | `probs[1]`만 읽던 것을 `probs[1]`, `probs[2]` 둘 다 읽도록, 순서 규칙 추가 |
| 게이트 | SoundSentry | 같은 SoundSentry 공유 |
| 실행 위치 | 로봇 보드, 1ms 이내 | 같음 |

근거: [[01-welcome/_graph/40-execution/decisions/reuse-pet-detect-for-door-detect]]

### 고려할 점
- **로봇 자기 소음**: 마이크가 머리에 있어 모터 소리와 발소리가 잘 들어간다. 걷는 중 녹음이 꼭 필요하다.
- **자기 목소리**: 로봇이 소리를 낸 후 1.5초 동안 들린 소리는 버린다 (autod 기존 규칙).
- **pet-detect와 공존**: 같은 마이크 스트림이므로 한 worker 안에서 두 분류기를 함께 돌린다.
- **거리와 게이트**: 먼 방의 작은 소리는 게이트를 못 넘을 수 있다 ([[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]).

## Open Items
- [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]
- [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]

## Next Actions
- [ ] [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]] 실행 (로봇 도착 후)
