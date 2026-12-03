---
id: prj-20261130-sound-detection-design
kind: project
status: active
created: 2026-11-30
updated: 2026-11-30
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

## Goal
현관문 소리를 생활 소음과 구분해 "현관 소리가 났다"는 이벤트 하나를 autod에 보낸다. 방향은 판단하지 않는다 ([[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]).

## Design

### 감지 대상
| 소리 | 특징 | 난이도 |
|------|------|--------|
| 도어락 비밀번호 입력음 / 해제음 ("띠리릭") | 기계음이라 매번 거의 같음 | 쉬움 |
| 문 손잡이 / 걸쇠 소리 | 짧고 작음 | 중간 |
| 문 여닫는 소리 ("쿵") | 크지만 다른 쿵 소리와 헷갈림 | 어려움 |
| 사람 목소리 ("다녀왔어") | autod가 이미 Voice로 감지 | 보조 신호 |

주 신호는 도어락 해제음이다 → [[01-welcome/_graph/40-execution/decisions/doorlock-sound-as-primary-signal]]

### 들어올 때 vs 나갈 때
- 들어올 때: 바깥 비밀번호 입력 → 해제음 → 문 열림
- 나갈 때: 안쪽 버튼 → 해제음 → 문 열림 → 잠금음
- 구분 가능한지는 녹음해서 확인한다 → [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]

### 모델: pet-detect 구조 재사용
| | pet-detect (기존) | door-detect |
|---|---|---|
| 입력 | 16kHz 모노, 40밴드 log-mel, 약 1초 창 | 같음 |
| 모델 | ~20KB CNN, ONNX | 같은 구조 |
| 출력 | 쓰다듬기 확률 | v1: `door` vs `background` 2클래스 ([[01-welcome/_graph/40-execution/decisions/binary-door-model-first]]) |
| 판정 | 히스테리시스 0.95 / 0.85 | 같은 방식 + 짧은 시간 안에 연속으로 높을 때만, 임계값은 평가로 결정 |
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
