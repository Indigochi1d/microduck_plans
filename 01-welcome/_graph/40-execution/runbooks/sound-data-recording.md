---
id: rb-20261130-sound-data-recording
kind: runbook
status: active
created: 2026-11-30
updated: 2026-11-30
goal: 01-welcome
tags: [runbook, audio, dataset]
---

# 현관 소리 데이터 녹음과 자르기

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]
- [[01-welcome/_graph/40-execution/tasks/record-sound-sessions]]
- [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]
- [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]]

## 목적
door-detect 학습에 쓸 양성(도어락 소리)과 음성(생활 소음, 헷갈리는 소리) 데이터를 로봇 마이크로 모으고, 이벤트 구간을 잘라 학습용 폴더에 정리한다.

## 사전 확인

| 항목 | 확인 기준 |
|------|-----------|
| 로봇 마이크 | `arecord -D plughw:aic3104,0 ...`로 녹음된 파일을 들었을 때 소리가 남 |
| 소리 게이트 | [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]] 완료 |
| 배터리 | 세션 하나는 1시간 안에 끝나도록 계획 |

## Step 1. 녹음

반드시 **로봇 마이크로** 녹음한다. 휴대폰은 마이크 특성, 높이(25cm), 모터 소음이 달라서 쓰지 않는다.

```bash
# 짧은 녹음: 도어락 한 번당 파일 하나 (5초)
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 5 door_in_001.wav

# 긴 녹음: 생활 소음 (30분)
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 1800 bg_livingroom_evening.wav
```

| 세션 | 로봇 위치 | 로봇 상태 | 녹음 내용 | 목표량 |
|------|-----------|-----------|-----------|--------|
| A | 현관 근처 | 서 있음 | 도어락 들어올 때 / 나갈 때 | 각 20회 |
| B | 거실 | 서 있음 | 도어락 들어올 때 / 나갈 때 | 각 20회 |
| C | 거실 | **걷는 중** (자율 모드) | 도어락 들어올 때 | 20회 |
| D | 가장 먼 방 | 서 있음 | 도어락 들어올 때 | 10회 |
| E | 여러 곳 | 자율 모드 | 생활 소음 (TV, 요리, 대화, 청소) | 총 3시간 이상 |
| F | 여러 곳 | 서 있음 | 헷갈리기 쉬운 소리 (아래 목록) | 소리마다 10회 |

- 세션은 **다른 날**에 나눠서 한다. 날짜 단위 검증 분할에 필요하다.
- 헷갈리기 쉬운 소리 (세션 F): 전자레인지 / 세탁기 / 밥솥 알림음, 휴대폰 알림음, 엘리베이터 도착음, 옆집 / 복도 도어락, 다른 방 문, 냉장고 문, 그릇 소리, 로봇 자기 꽥 소리, 머리 쓰다듬는 소리.

산출물:
- 세션별 WAV 파일

## Step 2. 이벤트 구간 자르기

| 방법 | 절차 | 쓰는 곳 |
|------|------|---------|
| A. 짧게 녹음 + 자동 자르기 | 5초 녹음에서 소리 에너지가 가장 큰 지점을 찾아 앞뒤 1초씩, 2초 클립으로 자름 | 세션 A~D |
| B. 길게 녹음 + 라벨 | Audacity 라벨 트랙에 이벤트 시작 / 끝 표시 → 내보낸 라벨 파일로 자름 | 실사용 중 생긴 데이터 |

- 자른 클립은 직접 들어서 확인한다. 잘못 잘린 클립 몇 개가 모델을 망친다.
- 생활 소음 긴 녹음은 자르지 않는다 (전부 음성).

산출물:
- 2초 도어락 클립

## Step 3. 폴더 정리

```
data/
  door/            # 잘라낸 도어락 클립
  background/      # 생활 소음 긴 녹음
  hard_negative/   # 헷갈리기 쉬운 소리 (학습할 땐 음성 클래스에 합침)
```

파일 이름에 세션 날짜, 세션 기호, 위치, 로봇 상태를 넣는다.
예: `2026-12-05_B_living_stand_door_in_007.wav`

산출물:
- 학습 스크립트가 바로 읽을 수 있는 `data/` 폴더
- 검증용으로 떼어둘 세션 목록

## 종료 조건

| 조건 | 검증 방법 |
|------|-----------|
| 세션 A~F 목표량 충족 | 폴더별 파일 수, 생활 소음 총 길이 |
| 클립이 이벤트를 담고 있음 | 무작위 20개 청취 |
| 세션이 2일 이상에 걸쳐 있음 | 파일 이름의 날짜 |

## 리스크와 대응

| 리스크 | 대응 |
|--------|------|
| 배터리가 녹음 중에 떨어짐 | 세션을 1시간 이내로 나눔, 예비 배터리 |
| 먼 방 소리가 게이트를 못 넘음 | 게이트 조정 또는 활동 범위 제한 ([[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]) |
| 도어락 소리만 너무 깨끗함 | 세션 C(걷는 중)와 증강으로 보완 |
