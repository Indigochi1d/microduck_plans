---
id: lit-20261130-pet-detect-pipeline
kind: literature
status: distilled
created: 2026-11-30
updated: 2026-12-04
tags: [pet-detect, audio, classifier, training]
claims:
  - pet-detect는 현관 소리 분류기의 템플릿으로 거의 그대로 쓸 수 있다.
  - 런타임이 probs[1]만 읽으므로 2클래스 모델은 모델 파일 교체만으로 돌아간다.
  - 학습 레시피는 지속형 소리용이라 짧은 이벤트 소리에는 4가지를 바꿔야 한다.
questions:
  - 먼 방의 도어락 소리와 종소리가 SoundSentry 문턱(바닥 소음 3배)을 넘는가?
---

# pet-detect 파이프라인 (해석)

## Derived From
- [[01-welcome/_graph/10-lake/sources/microduck-repo-2026-11-30]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]

## Key Points

pet-detect는 머리를 쓰다듬는 소리를 감지하는 레포의 기존 분류기다.

| 항목 | 값 |
|------|-----|
| 입력 오디오 | 16kHz 모노 (`arecord -D plughw:aic3104,0 -r 16000 -c 1`) |
| 분석 창 | 약 1초 (16,240 샘플) |
| 특징 | log-mel 40밴드 (0~8kHz), FFT 512, 프레임 25ms, 간격 10ms → `[40 × 100]` |
| 모델 | `TinyAudioCNN`: Conv(8) → Conv(16) → 평균 풀링 → Linear. 약 20KB |
| 출력 | softmax 2클래스. 런타임은 `probs[1]`만 사용 |
| 추론 간격 | 0.25초 (창 75% 겹침) |
| 판정 | 히스테리시스: 0.95 이상이면 시작, 0.85 미만이면 끝 |
| 게이트 (SoundSentry) | 바닥 소음의 3배 이상 소리일 때만 분류기 실행. 조용하면 비용 0 |
| 학습 데이터 | 폴더 하나가 클래스 하나. 파일을 1초 창으로 50%씩 겹쳐 자름 |
| 학습 | 창 단위 80/20 랜덤 분할, Adam 1e-3, batch 32, 1000 epoch 고정 → ONNX |
| 특징 일치 | 학습도 로봇과 같은 Rust 바이너리(`pet-features`)로 특징을 뽑음 |
| 재생 평가 | `pet-detect` 바이너리가 표준입력 PCM을 받아 0.25초마다 확률을 출력 |

## Interpretation

### 그대로 쓸 수 있는 것
- 특징 추출, 모델 구조, ONNX 내보내기, 런타임 감지 코드, SoundSentry 게이트
- 런타임이 `probs[1]`만 읽으므로 **"현관 소리 vs 그 외" 2클래스 모델은 모델 파일과 임계값만 바꿔서** 돌릴 수 있다. → [[01-welcome/_graph/40-execution/decisions/three-class-door-model]]
  - 2026-12-04: 출입 신호가 "도어락 → 종" 순서가 되어, 런타임을 조금 고치고 3클래스 + 순서 규칙으로 가는 쪽으로 다시 제안했다.
- 모델이 작아서 GPU 없이 노트북 CPU로 학습할 수 있다.

### 짧은 이벤트 소리에 맞게 바꿔야 하는 것

| # | pet-detect 방식 | 문제 | 바꿀 점 |
|---|-----------------|------|---------|
| 1 | 파일 전체를 양성으로 씀 | 쓰다듬기는 수십 초 이어지지만 도어락은 1~2초 | 이벤트 구간만 잘라 양성으로 → [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]] |
| 2 | 창 단위 랜덤 분할 | 겹친 창이 학습과 검증에 나뉘어 점수가 부풀려짐 | 세션(날짜) 단위 분할 → [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]] |
| 3 | 불균형 처리 없음 | 배경은 몇 시간, 도어락은 몇 분 | 클래스 가중치 또는 균형 샘플링 |
| 4 | 1000 epoch 고정 | 데이터가 적으면 과적합 | 조기 종료, 최고 모델 저장 |

### 위험
- SoundSentry 게이트를 못 넘는 작은 소리는 분류기에 아예 들어가지 않는다. → [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]

## Promotion Candidates
- 재사용 개념: [[01-welcome/_graph/30-knowledge/concepts/train-infer-feature-parity]], [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]], [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]], [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]
- 열린 질문: 먼 방 도어락 소리의 게이트 통과 여부 → [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]
