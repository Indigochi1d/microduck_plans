---
id: todo-20261204-dock-robot-hand-test
kind: checklist
status: active
created: 2026-12-04
updated: 2026-12-04
goal: 02-dock
objective: "자동 도킹을 만들기 전에, 로봇이 USB-C로 충전되고 dock에 손으로 넣었을 때 제대로 붙어 충전되는지 확인한다"
when: "로봇 도착 후, 04 체크리스트가 끝난 뒤"
depends_on: [todo-20261204-dock-print-and-build]
progress: 0/5
steps: 0/21
tasks:
  - "[[02-dock/_graph/40-execution/tasks/verify-usbc-onboard-charging]]"
  - "[[02-dock/_graph/40-execution/tasks/measure-robot-usb-port]]"
  - "[[02-dock/_graph/40-execution/tasks/hand-dock-test]]"
tags: [dock, human-todo, robot]
---

# 로봇을 손으로 dock에 넣어 보기

> **대목적**: 자동 도킹을 만들기 전에, 로봇이 USB-C로 충전되고 dock에 손으로 넣었을 때 제대로 붙어 충전되는지 확인하기 위함. 여기서 하드웨어 문제를 먼저 찾으면, 자동 도킹이 실패했을 때 원인을 코드에서만 찾으면 된다.

시작 전에: [dock 출력·조립 체크리스트](04-dock-print-and-build.md). 로봇, 충전한 배터리, 노트북(로봇에 ssh 접속), 자 또는 버니어 캘리퍼스, 휴대폰이 필요하다. 1번은 [로봇 도착 체크리스트](02-welcome-robot-arrival-checks.md) 5번(충전하면서 켜 둘 수 있는지)과 같이 하면 좋다.

🔴 꼭 먼저 · 🟠 보통 · ⚪ 나중

## 체크리스트

### 1. 로봇이 USB-C로 충전되는지 (꺼진 채, 켠 채 10분) 🔴
- [ ] 로봇을 끈 채 USB-C 충전기를 꽂고 상태 표시등이 바뀌는지 보기 (→ 방법 1)
- [ ] 로봇을 켜고 `robotctl monitor`에서 배터리 값을 적기
- [ ] USB-C를 꽂은 채 10분 두고 배터리 값을 다시 적기
- [ ] 충전 됨 / 안 됨을 결과 표에 적기
- [ ] (안 되면) 여기서 멈추고 에이전트에게 알리기

### 2. USB-C 포트 재고 자석 팁 끼워 보기 🔴
- [ ] 로봇 등 배터리 위 USB-C 포트를 휴대폰으로 가까이 찍기 (→ 방법 2)
- [ ] 포트 중심이 배터리 위 껍데기 가장자리에서 몇 mm 위인지 재기
- [ ] 껍데기 홈 폭 재기
- [ ] 자석 팁을 꽂고 껍데기 홈에 걸리거나 떠 있지 않은지 보기
- [ ] 팁을 꽂은 채 5분 걷기, 앉기, 서기를 시키고 빠지거나 걸리는지 보기

### 3. 손으로 도킹 10번 (앉힌 채 뒤로 밀어 넣기) 🟠
- [ ] dock을 벽에 붙이고 바닥판을 테이프로 붙이기
- [ ] 로봇을 앉히고 dock 10cm 앞에 등을 dock 쪽으로 두기 (→ 방법 3)
- [ ] 손으로 천천히 뒤로 밀어 자석이 붙을 때까지 넣기
- [ ] 충전이 시작되는지 보기 (표시등 또는 배터리 값)
- [ ] 덮개가 전원 버튼을 누르거나 상태 표시등을 가리지 않는지 보기
- [ ] 로봇을 앞으로 당겨 떼면서 dock이 끌려오는지 보기
- [ ] 위를 10번 반복하고 성공 횟수를 결과 표에 적기

### 4. 앉은 로봇이 dock 앞 바닥에서 미끄러지는지 🟠
- [ ] dock 앞 바닥 재질 적기 (마루, 타일, 러그)
- [ ] 로봇을 앉히고 엉덩이 쪽을 손가락으로 살짝 뒤로 밀어 보기 (→ 방법 4)
- [ ] 잘 미끄러짐 / 뻑뻑함 / 안 움직임을 결과 표에 적기

### 5. 결과 알리기 ⚪
- [ ] 에이전트에게 "손 도킹 끝났어"라고 말하고 자동 도킹 계획 받기

## 결과

| # | 무엇 | 결과 |
|---|------|------|
| 1 | 꺼진 채 충전 표시 | |
| 1 | 켠 채 배터리 값 (처음 / 10분 뒤) | |
| 1 | 충전 됨 / 안 됨 | |
| 2 | 포트 높이 (mm, 레포 추정 4.5) | |
| 2 | 홈 폭 (mm, 레포 추정 12) | |
| 2 | 팁 꽂은 채 움직임 (문제 없음 / 빠짐 / 걸림) | |
| 3 | 10번 중 성공 | |
| 3 | 전원 버튼 / 표시등 간섭 | |
| 3 | 뗄 때 dock이 끌려옴 | |
| 4 | 바닥 재질 / 미끄러짐 | |

---

## 세부 방법

`robotctl`은 **로봇에서**(ssh 접속 후) 실행한다. 접속 방법은 [로봇 도착 체크리스트](02-welcome-robot-arrival-checks.md) 0번.

### 1. USB-C 충전
dock은 로봇 자신의 USB-C 포트로 충전한다. 베타 보드는 USB-C로 충전되지 않는다 (5V에만 닿음). 여기서 안 되면 dock 계획을 멈추고 다른 방법(예비 배터리 교체)을 상의한다.
- 배터리 값은 서보가 읽은 팩 전압이라 걷는 중에는 출렁인다. 서 있는 상태에서 잰다.

작업 노트: [verify-usbc-onboard-charging](../02-dock/_graph/40-execution/tasks/verify-usbc-onboard-charging.md)

### 2. 포트 재기
dock 덮개 높이는 사진으로 추정한 포트 위치(배터리 위 껍데기 가장자리에서 약 4.5mm, 홈 폭 약 12mm)에 맞춰져 있다. 크게 다르면 덮개가 팁과 안 맞는다. 자석 팁 머리는 11.8 × 6mm다.

작업 노트: [measure-robot-usb-port](../02-dock/_graph/40-execution/tasks/measure-robot-usb-port.md)

### 3. 손 도킹
- 앉히는 법: 앱이나 패드의 앉기 동작. 앉으면서 약 6~7cm 뒤로 간다.
- 실제 자동 도킹에서는 로봇이 앉은 채 약 4cm/s로 6~9cm 뒤로 온다. 손으로도 그 정도 속도로 천천히 민다.
- 덮개는 로봇 등에 올라타며 최대 약 14mm 올라가고 옆으로 따라 움직인다. 로봇이 비뚤게 들어가도 붙는지 몇 번은 일부러 비뚤게 넣어 본다.

작업 노트: [hand-dock-test](../02-dock/_graph/40-execution/tasks/hand-dock-test.md)

### 4. 바닥 미끄러짐
도킹 정책은 앉은 엉덩이와 바닥의 마찰 0.25~0.7(플라스틱과 보통 바닥)로 학습했다. 러그처럼 뻑뻑하면 엉덩이 이동이 안 될 수 있다. 그러면 dock 앞에 매끈한 판을 까는 방법을 상의한다.

작업 노트: [hand-dock-test](../02-dock/_graph/40-execution/tasks/hand-dock-test.md)

### 5. 결과 알리기
에이전트가 결과로 자동 도킹(정책을 로봇에 올리기, 태그 인식, USB 전원으로 멈추기) 계획과 다음 체크리스트를 만든다.

작업 노트: [plan-autodock-integration](../02-dock/_graph/40-execution/tasks/plan-autodock-integration.md)

## 근거
- [02-dock 할 일 개요](../02-dock/tasks.md)
- [자동 도킹 설명](../02-dock/03-auto-docking.md)
- [체크리스트 규칙](../00-system/conventions/checklist.md)
