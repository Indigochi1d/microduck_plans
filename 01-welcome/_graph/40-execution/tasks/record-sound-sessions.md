---
id: task-20261130-record-sound-sessions
kind: task
status: active
created: 2026-11-30
updated: 2026-12-04
goal: 01-welcome
priority: p2
blocked_by: [robot-delivery, verify-mic-recording, verify-doorlock-audible]
due:
owner: human
checklist: ["[[90-human-todo/01-welcome/03-record-door-sounds]]"]
tags: [audio, dataset]
---

# 소리 데이터 녹음 세션 A~F 수행

## Related
- [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]

## Task
녹음 runbook의 세션 A~F를 서로 다른 날에 나눠 수행한다. 1차 목표는 최소량(밖에서 들어옴 60회, 안에서 나감 20회, 생활 소음 2시간, 헷갈리는 소리 소리마다 5회)이다. 첫 모델 평가가 목표에 못 미치면 권장량(120 / 40회, 3시간, 10회)까지 늘린다. 클립 자르기는 학습을 시작할 때 runbook Step 2로 한다.

## Done Criteria
- [ ] 세션 A~F 완료, 최소 목표량 충족 (랩 기록 수로 확인)
- [ ] 원본 WAV와 랩 기록을 노트북 `data/raw/`로 옮김
- [ ] 세션마다 무작위 출입 3개를 들어서 도어락과 종이 모두 들어 있음을 확인
- [ ] 검증용 세션 날짜 지정

## Blockers
- 로봇 배송
- 게이트 확인 결과에 따라 녹음 위치가 바뀔 수 있음

## Result
- (닫을 때 결과와 근거를 적는다)
