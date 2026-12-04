---
id: todo-20261204-welcome-robot-arrival-checks
kind: checklist
status: active
created: 2026-12-04
updated: 2026-12-04
goal: 01-welcome
objective: "녹음을 시작하기 전에, 계획이 기대는 전제(마이크 녹음, ToF, 먼 방에서 들림, 충전 중 동작)가 맞는지 확인한다"
when: "로봇 도착 후 (2026 크리스마스 전 배송 예정)"
depends_on: [todo-20261204-welcome-before-robot]
progress: 0/7
steps: 0/34
tasks:
  - "[[01-welcome/_graph/40-execution/tasks/verify-mic-recording]]"
  - "[[01-welcome/_graph/40-execution/tasks/verify-tof-fitted]]"
  - "[[01-welcome/_graph/40-execution/tasks/verify-doorlock-audible]]"
  - "[[01-welcome/_graph/40-execution/tasks/record-doorlock-in-out]]"
  - "[[01-welcome/_graph/40-execution/tasks/decide-operating-hours]]"
  - "[[01-welcome/_graph/40-execution/tasks/test-tof-step-detection]]"
tags: [welcome, human-todo, robot]
---

# 로봇 받으면 먼저 확인할 것

> **대목적**: 녹음을 시작하기 전에, 계획이 기대는 전제(마이크 녹음, ToF, 먼 방에서 들림, 충전 중 동작)가 맞는지 확인하기 위함. 하나라도 틀리면 녹음 방법이나 이동 계획이 바뀐다.

시작 전에: [로봇 오기 전 체크리스트](01-before-robot.md) 2번(가장 먼 방). 로봇, 충전한 배터리, 노트북(같은 Wi-Fi), 휴대폰 스톱워치가 필요하다.

🔴 꼭 먼저 · 🟠 보통 · ⚪ 나중

## 체크리스트

### 0. 접속 준비 🔴
- [ ] 노트북에 `sox`, Audacity 설치하기
- [ ] 로봇을 Wi-Fi에 연결하기
- [ ] 로봇 주소 확인하기 (→ 방법 0)
- [ ] 노트북에서 `ssh microduck@<로봇 주소>`로 접속되는지 확인하기

### 1. 로봇 마이크로 녹음되는지 (로봇 프로그램이 도는 중에) 🔴
- [ ] 로봇을 평소처럼 켜 둔 채로 10초 녹음하며 손뼉 3번 치기 (→ 방법 1)
- [ ] 성공 / 실패를 결과 표에 적기
- [ ] (실패했으면) 오류 문구 전체를 결과 표에 붙이고 에이전트에게 알리기
- [ ] (성공했으면) 파일을 노트북으로 가져와 손뼉 소리가 들리는지 듣기

### 2. ToF 센서가 동작하는지 🔴
- [ ] 로봇에서 `robotctl monitor`를 열고 ToF 부분 찾기
- [ ] 머리 앞 20cm에 손바닥을 댔다 치우기를 3번 하며 값이 바뀌는지 보기
- [ ] 화면을 휴대폰으로 찍기
- [ ] 결과 표에 적기 (없거나 안 바뀌면 에이전트에게 알리기)

### 3. 먼 방에서도 도어락과 종소리가 들리는지 (네 곳, 각 출입 5회) 🔴
- [ ] 거실: 3분 녹음하며 밖에서 들어오기 5번, 매번 랩 (→ 방법 3)
- [ ] 방: 같은 방법
- [ ] 주방: 같은 방법
- [ ] 가장 먼 방: 같은 방법
- [ ] 파일 4개를 노트북으로 옮기기
- [ ] 에이전트에게 "들림 확인 녹음 끝났어"라고 말하고 위치별 판정 받기
- [ ] (안 들리는 곳이 있으면) 에이전트와 대책 정하기

### 4. 들어올 때 / 나갈 때 소리 녹음 (거실, 20바퀴) 🟠
- [ ] 로봇을 거실에 세우고 25분 녹음 시작하기 (→ 방법 4)
- [ ] 나가기 → 들어오기를 20바퀴, 매번 랩, 여는 방식 섞기
- [ ] 파일과 랩 기록(`laps.txt`)을 노트북으로 옮기기
- [ ] 에이전트에게 알리고 두 소리 비교 결과 받기
- [ ] 나갈 때를 무시할지, 배웅 기능을 만들지 정하기

### 5. 충전하면서 켜 둘 수 있는지 🟠
- [ ] USB-C를 꽂은 채로 10분 서 있게 두기
- [ ] 꽂은 채로 5분 걸려 보기
- [ ] 케이블을 뽑았다 꽂아 보며 꺼지는지 보기
- [ ] 결과를 보고 켜 둘 방식 다시 정하기

### 6. 현관 단차 앞에서 ToF가 바닥 끝을 알아채는지 🟠
- [ ] (2번이 "동작함"일 때만) 단차 아래에 쿠션이나 수건 깔기
- [ ] 로봇을 단차 끝 50cm 앞에 단차를 보게 세우기
- [ ] `robotctl monitor` 화면을 휴대폰으로 동영상 촬영 시작하기
- [ ] 패드로 아주 천천히 앞으로, 단차 10cm 앞에서 반드시 멈추기 (→ 방법 6)
- [ ] 동영상에서 50 / 30 / 20 / 10cm 지점 값을 결과 표에 적기
- [ ] 에이전트에게 알리고 멈출 자리 정하기

## 결과

| # | 무엇 | 결과 |
|---|------|------|
| 0 | 로봇 주소 | |
| 1 | 로봇 프로그램이 도는 중 녹음 (성공 / 실패) | |
| 1 | 오류 문구 (실패 시) | |
| 1 | 손뼉 소리가 들림 | |
| 2 | ToF 표시가 있음 / 손에 따라 값이 바뀜 | |
| 3 | 랩 시각: 거실 / 방 / 주방 / 가장 먼 방 | |
| 3 | 위치별 판정 (에이전트 계산 후) | |
| 3 | 대책 (필요하면) | |
| 4 | 바퀴 수, 여는 방식과 횟수 | |
| 4 | 두 소리 비교 (확실히 다름 / 비슷함) | |
| 4 | 나갈 때 (무시 / 배웅) | |
| 5 | 충전 중 서 있기 / 걷기 / 뽑고 꽂기 | |
| 5 | 켜 둘 방식 (최종) | |
| 6 | 50 / 30 / 20 / 10cm ToF 값 | |
| 6 | 바닥 끝을 알아챔 / 멈출 자리 (단차에서 cm) | |

---

## 세부 방법

`arecord`, `robotctl`은 **로봇에서**(ssh 접속 후), `scp`, `play`는 **노트북에서** 실행한다.

### 0. 접속 준비
- 로봇 주소: `uvx duckctl --name <로봇 이름> info`로 본다. 안 나오면 공유기 관리 화면에서 찾는다.

### 1. 로봇 마이크로 녹음되는지
로봇 프로그램(robotd)이 같은 마이크를 이미 쓰고 있어서 녹음이 "Device or resource busy"로 실패할 수 있다. 실패하면 걷는 중 녹음 방법을 새로 찾아야 한다.

```bash
# 로봇
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 10 /var/tmp/mic_test.wav
# 노트북
scp microduck@<로봇 주소>:/var/tmp/mic_test.wav .
play mic_test.wav
```

작업 노트: [verify-mic-recording](../../01-welcome/_graph/40-execution/tasks/verify-mic-recording.md)

### 2. ToF 센서가 동작하는지
공식 사양에는 있지만 레포에 "대부분의 로봇에는 센서가 없다"는 문장도 있다. 없으면 지도와 장애물 피하기가 안 돼서 이동 계획이 바뀐다.

작업 노트: [verify-tof-fitted](../../01-welcome/_graph/40-execution/tasks/verify-tof-fitted.md)

### 3. 먼 방에서도 들리는지
로봇은 일정 크기 이상의 소리만 AI에 넘긴다. 도어락과 종 **둘 다** 그 문턱을 넘어야 한다. 1번이 성공한 뒤에 한다.

```bash
# 로봇. <위치>는 living, room, kitchen, far 중 하나
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 180 /var/tmp/audible_<위치>.wav
# 노트북 (네 곳 다 끝난 뒤)
mkdir -p microduck-data/raw/audible
scp microduck@<로봇 주소>:/var/tmp/audible_*.wav microduck-data/raw/audible/
```

작업 노트: [verify-doorlock-audible](../../01-welcome/_graph/40-execution/tasks/verify-doorlock-audible.md)

### 4. 들어올 때 / 나갈 때 소리 녹음
종은 양쪽 다 울리므로 들어옴 / 나감은 도어락 소리로만 구분된다. 이 녹음은 [녹음 체크리스트](03-record-door-sounds.md) 세션 B로도 쓴다.
- 랩: 홀수 = 나감, 짝수 = 들어옴. 한 바퀴 사이에 10초 이상 쉰다.
- 여는 방식(비밀번호, 지문, 카드)을 섞고 몇 번씩 썼는지 적는다.

```bash
# 로봇. <날짜> 예: 2026-12-26
arecord -D plughw:aic3104,0 -f S16_LE -r 16000 -c 1 -d 1500 /var/tmp/<날짜>_B_living_stand.wav
# 노트북 (랩 기록은 같은 폴더에 laps.txt로 저장)
mkdir -p microduck-data/raw/<날짜>_B
scp microduck@<로봇 주소>:/var/tmp/<날짜>_B_living_stand.wav microduck-data/raw/<날짜>_B/
```

작업 노트: [record-doorlock-in-out](../../01-welcome/_graph/40-execution/tasks/record-doorlock-in-out.md)

### 5. 충전하면서 켜 둘 수 있는지
걷기는 케이블이 닿는 거리 안에서만 한다. 케이블이 걸리적거리거나 걷기가 불안해지는지도 본다.

작업 노트: [decide-operating-hours](../../01-welcome/_graph/40-execution/tasks/decide-operating-hours.md)

### 6. 현관 단차 실험
로봇 키가 25cm라 단차로 떨어지면 위험하다. 다른 손은 항상 로봇 바로 옆에 둔다. ToF가 바닥 끝을 알아채면 단차 가까이까지, 못 알아채면 단차에서 30cm쯤 떨어진 곳에 멈추게 한다.

작업 노트: [test-tof-step-detection](../../01-welcome/_graph/40-execution/tasks/test-tof-step-detection.md)

## 근거
- [01-welcome 할 일 개요](../../01-welcome/tasks.md)
- [하드웨어 정리](../../01-welcome/01-hardware.md)
- [녹음 절차 (runbook)](../../01-welcome/_graph/40-execution/runbooks/sound-data-recording.md)
- [체크리스트 규칙](../../00-system/conventions/checklist.md)
