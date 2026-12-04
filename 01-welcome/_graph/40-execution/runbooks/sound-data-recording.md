---
id: rb-20261130-sound-data-recording
kind: runbook
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
tags: [runbook, audio, dataset]
---

# 현관 소리 데이터 녹음과 자르기

## Sources
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]
- [[01-welcome/_graph/10-lake/captures/2026-12-04-door-entry-sound-structure]]

## Related
- [[01-welcome/_graph/40-execution/projects/sound-detection-design]]
- [[01-welcome/_graph/40-execution/runbooks/sound-model-training]]
- [[01-welcome/_graph/40-execution/tasks/record-sound-sessions]]
- [[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]
- [[01-welcome/_graph/30-knowledge/concepts/session-level-validation-split]]
- 사람용 체크리스트: [[90-human-todo/01-welcome/03-record-door-sounds]]

## 목적
door-detect 3클래스 학습에 쓸 데이터를 로봇 마이크로 모은다.
- 양성 1: 도어락 소리 (조작음 + 해제 기계음)
- 양성 2: 문 종 딸랑딸랑
- 음성: 생활 소음, 헷갈리는 소리

한 번 출입할 때 도어락 클립과 종 클립이 함께 생기므로, 녹음 횟수는 **문이 열린 횟수**로 센다.

## 사전 확인

| 항목 | 확인 기준 |
|------|-----------|
| 로봇 마이크 | [[01-welcome/_graph/40-execution/tasks/verify-mic-recording]] 완료. robotd가 마이크를 쓰는 중에도 녹음되는지 포함 |
| 소리 게이트 | [[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]] 완료 (도어락, 종 둘 다) |
| 배터리 | 세션 하나는 1시간 안에 끝나도록 계획 |

## Step 1. 녹음

반드시 **로봇 마이크로** 녹음한다. 휴대폰은 마이크 특성, 높이(25cm), 모터 소음이 달라서 쓰지 않는다.

### 녹음 방식
| 방식 | 언제 | 방법 |
|------|------|------|
| **세션 통째로 길게 녹음 (기본)** | 혼자서 연출할 때 | 세션 시작에 녹음을 켜고 끝에 끈다. 출입할 때마다 휴대폰 스톱워치 랩을 눌러 시각을 남긴다 |
| 한 번에 한 파일 (8초) | 두 사람일 때 (한 명은 로봇, 한 명은 문) | 문을 열기 직전에 8초 녹음을 시작한다 |

8초인 이유: 도어락 조작부터 종이 멎을 때까지 한 파일에 들어가야 한다 (2026-11-30 계획의 5초는 도어락만 기준이었다).

```bash
# 로봇에서 (ssh로 접속한 상태)
# 세션 통째로: 25분
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 1500 /var/tmp/2026-12-26_A_entrance_stand.wav
# 한 번에 한 파일: 8초
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 8 /var/tmp/2026-12-26_B_living_stand_in_007.wav
# 생활 소음: 30분
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 1800 /var/tmp/2026-12-27_E_living_auto_bg.wav
```

### 세션 표 (방법 A 기준 추정치)
1차 목표는 "최소"다. 첫 모델 평가에서 목표 지표에 못 미치면 "권장"까지 늘린다.

| 세션 | 로봇 위치 | 로봇 상태 | 녹음 내용 | 최소 | 권장 |
|------|-----------|-----------|-----------|------|------|
| A | 현관 근처 | 서 있음 | 밖에서 들어옴 | 15 | 30 |
| B | 거실 | 서 있음 | 밖에서 들어옴 / 안에서 나감 | 20 / 10 | 40 / 20 |
| C | 거실 | **걷는 중** (`robotctl autonomous on`) | 밖에서 들어옴 | 15 | 30 |
| D | 가장 먼 방 | 서 있음 | 밖에서 들어옴 / 안에서 나감 | 10 / 10 | 20 / 20 |
| E | 여러 곳 | 자율 모드 | 생활 소음 (TV, 요리, 대화, 청소) | 2시간 | 3시간 이상 |
| F | 여러 곳 | 서 있음 | 헷갈리는 소리 (아래) | 소리마다 5회 | 소리마다 10회 |
| **합계** | | | **들어옴 / 나감** | **60 / 20** | **120 / 40** |

- 근거: 비슷한 크기의 작은 소리 분류기 경험에서 잡은 추정이다. 레포에서 잰 값이 아니다.
- 세션은 **다른 날**에 나눠서 한다. 날짜 단위 검증 분할에 필요하다.
- **횟수보다 다양성**: 여는 사람, 열쇠 방식(비밀번호 / 지문 / 카드), 문 여는 속도(종 흔들림), 시간대를 섞는다.
- 헷갈리기 쉬운 소리 (세션 F)
  - 도어락 쪽: 전자레인지 / 세탁기 / 밥솥 알림음, 휴대폰 알림음, 엘리베이터 도착음, 옆집 / 복도 도어락
  - 종 쪽: 열쇠 꾸러미 짤랑, 수저 / 그릇 부딪힘, 풍경, 반려동물 방울, TV 속 종소리와 캐럴, 크리스마스 장식 방울
  - 그 밖: 다른 방 문, 냉장고 문, 로봇 자기 꽥 소리, 머리 쓰다듬는 소리
- 실제 귀가 장면이 세션 E 긴 녹음에 들어 있으면 따로 표시해 둔다. 가장 값진 데이터다.

산출물:
- 세션별 WAV 파일과 스톱워치 랩 기록

## Step 2. 이벤트 구간 자르기

| 방법 | 절차 | 쓰는 곳 |
|------|------|---------|
| A. 랩 시각 + 에너지 | 랩 시각 앞뒤 10초에서 소리 에너지 봉우리 두 개(도어락, 종)를 찾아 각각 2초 클립으로 자름 | 세션 A~D |
| B. 라벨 트랙 | Audacity 라벨 트랙에 `doorlock`, `bell` 구간 표시 → 내보낸 라벨 파일로 자름 | 실사용 중 생긴 데이터, 자동 자르기 실패분 |

- 도어락 클립과 종 클립은 **따로** 자르고 따로 라벨을 붙인다 ([[01-welcome/_graph/30-knowledge/concepts/event-sound-clip-labeling]]).
- 각 출입에서 **도어락 시작 → 종 시작 간격**을 기록한다. 순서 규칙의 T를 정하는 데 쓴다.
- 자른 클립은 직접 들어서 확인한다. 잘못 잘린 클립 몇 개가 모델을 망친다.
- 생활 소음 긴 녹음은 자르지 않는다 (전부 음성).

산출물:
- 2초 도어락 클립, 2초 종 클립
- 출입별 도어락 → 종 간격 표

## Step 3. 폴더 정리

```
data/
  raw/             # 로봇에서 가져온 원본 WAV와 랩 기록 (지우지 않음)
  doorlock/        # 잘라낸 도어락 클립 (in / out은 파일 이름으로 구분)
  bell/            # 잘라낸 종 클립
  background/      # 생활 소음 긴 녹음
  hard_negative/   # 헷갈리는 소리 (학습할 땐 other 클래스에 합침)
```

파일 이름에 세션 날짜, 세션 기호, 위치, 로봇 상태, 들어옴 / 나감을 넣는다.
예: `2026-12-26_B_living_stand_in_007_bell.wav`

산출물:
- 학습 스크립트가 바로 읽을 수 있는 `data/` 폴더
- 검증용으로 떼어둘 세션 날짜

## 종료 조건

| 조건 | 검증 방법 |
|------|-----------|
| 세션 A~F 최소 목표량 충족 | 랩 기록 수, 폴더별 파일 수, 생활 소음 총 길이 |
| 클립이 이벤트를 담고 있음 | 무작위 20개 청취 |
| 세션이 2일 이상에 걸쳐 있음 | 파일 이름의 날짜 |

## 리스크와 대응

| 리스크 | 대응 |
|--------|------|
| robotd가 마이크를 쓰고 있어 `arecord`가 "Device or resource busy"로 실패 | [[01-welcome/_graph/40-execution/tasks/verify-mic-recording]]에서 방법을 정한다. robotd를 멈추면 걷기가 멈추므로 세션 C는 다른 방법이 필요 |
| 배터리가 녹음 중에 떨어짐 | 세션을 1시간 이내로 나눔, 예비 배터리 |
| 먼 방 소리가 게이트를 못 넘음 | 게이트 조정 또는 활동 범위 제한 ([[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]) |
| 연출 출입만 너무 깨끗함 | 세션 C(걷는 중), 실제 귀가 장면, 증강으로 보완 |
| 캐럴 철이라 배경에 종소리가 많음 | 오히려 hard negative로 쓴다. 단, 실제 출입이 섞이지 않았는지 확인 |
