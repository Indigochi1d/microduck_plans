---
id: prj-20261130-welcome-project
kind: project
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
tags: [welcome, project, hub]
---

# 01-welcome: 현관문 소리 듣고 마중 나가기

## Sources
- [[01-welcome/_graph/10-lake/captures/2026-11-30-welcome-goal-request]]

## Related
- [[01-welcome/_graph/index]]
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Goal
집 안에서 지내던 microduck이 **현관문이 열리는 소리**를 듣고 **현관으로 가서** 들어온 사람을 **반겨준다**.

## 시나리오
1. microduck이 자율 모드(autod)로 거실 등에서 평소처럼 지낸다.
2. 현관 도어락 소리나 문 열리는 소리가 난다.
3. 하던 일을 멈추고 소리에 반응한다 (고개 들기, 짧은 꽥).
4. 지도에 저장해 둔 현관 앞 지점으로 걸어간다.
5. 도착하면 반기는 동작을 한다.
6. 일정 시간이 지나면 평소 상태로 돌아간다.

![Fig. 1. 현관 도어락 소리를 들은 뒤 반기기까지 이어지는 흐름](../../../figs/fig1-welcome-flow.png)

## 구성 요소

| 구성 요소 | 방식 | 설계 문서 |
|-----------|------|-----------|
| 현관 소리 감지 | **새로 학습** (pet-detect 구조 + 우리 집 데이터) | [[01-welcome/_graph/40-execution/projects/sound-detection-design]] |
| 현관까지 이동 | **새로 구현** (mapd 지도 + 직선 → 경로 계획) | [[01-welcome/_graph/40-execution/projects/go-to-door-design]] |
| 반기는 동작 | 기존 동작 조합 | [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]] |
| 행동 흐름 | **새로 구현** (autod에 Welcome 상태) | [[01-welcome/_graph/40-execution/projects/behavior-flow-design]] |
| 걷기, 지도, 장애물, 넘어짐 복구 | 재사용 | [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]] |

## 성공 기준

| 기준 | 목표 |
|------|------|
| 현관 출입 감지율 | 10번 중 9번 이상 |
| 오탐 | 켜둔 1시간당 1번 이하 (배터리가 약 1시간이라 "하루"가 아니라 "시간당") |
| 도착 시간 | 소리 후 N초 이내 (N은 [[01-welcome/_graph/40-execution/tasks/survey-home-layout]] 후 결정) |
| 안전 | 이동 중 현관 단차로 떨어지지 않음 |

## Current State
- 2026-11-30: 계획 단계. 로봇은 아직 받지 않았다 (배송 예정: 2026 크리스마스 전).
- 레포와 웹으로 하드웨어와 기존 기능 확인 완료.
- 설계 결정은 모두 `proposed` 상태다. 상태 보드는 [[01-welcome/_graph/index]]에 있다.

## 단계별 계획

| 단계 | 내용 | 관련 노트 |
|------|------|-----------|
| 0 | 로봇 받으면 확인: ToF 탑재, 마이크 녹음, 먼 방에서 도어락이 게이트를 넘는지 | [[01-welcome/_graph/40-execution/tasks/verify-tof-fitted]], [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]] |
| 1 | 녹음: 도어락 소리 + 생활 소음 | [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]] |
| 2 | door-detect v1 학습, 로봇에서 실시간 확률 확인 | [[01-welcome/_graph/40-execution/runbooks/sound-model-training]] |
| 3 | 반응만 먼저: 감지되면 제자리에서 고개 들고 꽥 (이동 없음) | [[01-welcome/_graph/40-execution/projects/behavior-flow-design]] |
| 4 | 자율 모드로 집 지도 만들기, 현관 지점 저장 | [[01-welcome/_graph/40-execution/projects/go-to-door-design]] |
| 5 | 현관 지점까지 직선 이동 → 필요하면 경로 계획 | [[01-welcome/_graph/40-execution/decisions/map-based-door-navigation]] |
| 6 | 반기기: 기존 동작 조합 | [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]] |
| 7 | 실사용 테스트 2주 | 아래 "실사용 평가" |
| 8 | 개선: 오탐 데이터 추가 학습, 반기기 추가, 배웅 기능 | |

로봇 없이 할 수 있는 것: 단계 3~6의 흐름은 시뮬레이터(`scripts/duck-sim`)에서 가짜 소리 이벤트로 먼저 테스트한다.

## 실사용 평가
귀가 시간대에 2주 켜두고 기록한다.
- 실제 현관 출입 횟수 / 그중 반응한 횟수
- 잘못 반응한 횟수와 그때 무슨 소리였는지
- 소리 → 현관 도착까지 걸린 시간
- 넘어진 횟수, lost 상태였던 횟수

잘못 반응한 소리는 녹음해서 다시 학습한다 ([[01-welcome/_graph/40-execution/runbooks/sound-model-training]] ⑦).

## 이 저장소 밖에서 필요한 코드 작업
이 저장소는 계획만 두므로 목록만 남긴다. 실제 작업은 microduck 레포 포크에서 한다.
- 마이크 worker에서 pet-detect와 door-detect를 같은 오디오 스트림으로 함께 돌리기
- door 이벤트를 autod까지 전달하기
- `robotd.toml` `[audio]`에 `door_detect`, `door_model`, 임계값 설정 추가
- autod brain에 Welcome 상태 추가
- `map.grid` 기반 현관 지점 저장과 경로 따라가기

## Next Actions
- [ ] 열린 결정 확정 ([[01-welcome/_graph/index]] 상태 보드)
- [ ] [[01-welcome/_graph/40-execution/tasks/decide-operating-hours]]
- [ ] [[01-welcome/_graph/40-execution/tasks/survey-home-layout]]
- [ ] 로봇 도착 후 단계 0
