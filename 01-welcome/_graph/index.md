---
id: moc-20261130-welcome
kind: map
status: evergreen
created: 2026-11-30
updated: 2026-12-04
tags: [welcome, moc]
---

# 01-welcome: 현관문 소리 듣고 마중 나가기

## Scope
사람용 문서: [README](../README.md) (`kind: view`). 이 그래프가 원본이고 사람용 문서는 뷰다. 동기화 규칙은 [[AGENTS]].

집 안에서 지내던 microduck이 현관문 소리를 듣고 현관으로 가서 반겨주도록 만드는 계획.
프로젝트 허브: [[01-welcome/_graph/40-execution/projects/welcome-project]]

![Fig. 1. 현관 도어락 소리를 들은 뒤 반기기까지 이어지는 흐름](../figs/fig1-welcome-flow.png)

## 상태 보드 (2026-11-30)

### 열린 결정 (사용자 확정 필요)
| 결정                                                                            | decision_status |
| ----------------------------------------------------------------------------- | --------------- |
| [[01-welcome/_graph/40-execution/decisions/reuse-pet-detect-for-door-detect]] | proposed        |
| [[01-welcome/_graph/40-execution/decisions/binary-door-model-first]]          | proposed        |
| [[01-welcome/_graph/40-execution/decisions/doorlock-sound-as-primary-signal]] | proposed        |
| [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]           | proposed        |
| [[01-welcome/_graph/40-execution/decisions/map-based-door-navigation]]        | proposed        |
| [[01-welcome/_graph/40-execution/decisions/reuse-existing-greeting-motions]]  | proposed        |

### 열린 작업
| 작업 | 우선순위 | 막힌 이유 |
|------|----------|-----------|
| [[01-welcome/_graph/40-execution/tasks/decide-operating-hours]] | p1 | 충전 중 동작 여부는 로봇 필요 |
| [[01-welcome/_graph/40-execution/tasks/verify-tof-fitted]] | p1 | 로봇 배송 |
| [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]] | p1 | 로봇 배송 |
| [[01-welcome/_graph/40-execution/tasks/survey-home-layout]] | p2 | 없음 |
| [[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]] | p2 | 로봇 배송 |
| [[01-welcome/_graph/40-execution/tasks/record-sound-sessions]] | p2 | 로봇 배송, 게이트 확인 |
| [[01-welcome/_graph/40-execution/tasks/test-tof-step-detection]] | p2 | 로봇 배송, ToF 확인 |
| [[01-welcome/_graph/40-execution/tasks/choose-greeting-motions]] | p3 | 없음 |
| [[01-welcome/_graph/40-execution/tasks/decide-welcome-interrupt-rules]] | p3 | 없음 |

## Core Notes

### 원문 (10-lake)
- [[01-welcome/_graph/10-lake/captures/2026-11-30-welcome-goal-request]]: 사용자 요청 원문
- [[01-welcome/_graph/10-lake/sources/microduck-repo-2026-11-30]]: 공식 레포 스냅샷 (microduck `4024f6e`, microduck_rl `0daab16`)
- [[01-welcome/_graph/10-lake/sources/microduck-retail-spec-web-2026-11-30]]: 판매 제품 사양 (웹)
- [[01-welcome/_graph/10-lake/sources/microduck-press-kit-2026-12-04]]: Pollen 프레스킷 사양 (ToF 기본 사양 포함, 사거리 미확정)

### 해석 (20-workbench)
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]: 하드웨어 사양과 출처끼리 다른 점
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]: 소리 분류기 템플릿
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]: 재사용할 기능과 없는 기능

### 영속 지식 (30-knowledge)
- [[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]
- [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]
- [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]
- [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]]
- [[01-welcome/_graph/30-knowledge/concepts/train-infer-feature-parity]]
- [[01-welcome/_graph/30-knowledge/concepts/sound-gate-before-classifier]]

### 실행 (40-execution)
- 설계
  - [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
  - [[01-welcome/_graph/40-execution/projects/go-to-door-design]]
  - [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]]
  - [[01-welcome/_graph/40-execution/projects/behavior-flow-design]]
- 절차
  - [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]
  - [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]

## 읽는 순서
1. 처음 보는 사람: 이 문서 → welcome-project → 그림 → 각 설계
2. 소리 학습을 시작할 때: pet-detect-pipeline → sound-data-recording → sound-model-training
3. 결정을 확정할 때: 상태 보드의 decision 노트를 열고 `decision_status`를 `accepted`로 바꾼다 ([[00-system/conventions/lifecycle]])

## Open Questions
- 판매 제품의 실제 마이크 개수 (레포 코드는 1채널)
- 경로 계획을 autod 내부에 둘지 별도 클라이언트로 둘지
- 나갈 때 배웅 기능을 만들지
