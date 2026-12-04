---
id: task-20261204-verify-mic-recording
kind: task
status: active
created: 2026-12-04
updated: 2026-12-04
goal: 01-welcome
priority: p1
blocked_by: [robot-delivery]
due:
owner: human
checklist: ["[[90-human-todo/01-welcome/02-robot-arrival-checks]]"]
tags: [audio, hardware]
---

# 로봇 마이크로 녹음이 되는지, robotd가 도는 중에도 되는지 확인

## Related
- [[01-welcome/_graph/40-execution/runbooks/sound-data-recording]]
- [[01-welcome/_graph/20-workbench/literature/pet-detect-pipeline]]

## Task
녹음 runbook은 로봇에서 `arecord -D plughw:aic3104,0 ...`로 녹음한다. 그런데 robotd의 마이크 worker도 같은 장치에서 `arecord`를 돌린다 (`pet-detect/README.md`, `deploy/robotd.toml` `[audio]`). 두 번째 `arecord`가 "Device or resource busy"로 실패할 수 있다. 실패하면 robotd를 멈춰야 녹음되는데, 그러면 걷기가 멈춰서 세션 C(걷는 중 녹음)를 할 수 없다.

## Done Criteria
- [ ] robotd가 도는 상태에서 10초 녹음 시도, 성공 / 실패와 오류 문구 기록
- [ ] 녹음된 파일을 노트북에서 들어 보고 소리가 나는지 확인
- [ ] 실패했다면 에이전트에게 오류 문구를 전달 (대안은 에이전트가 레포에서 찾아 제안)

## Blockers
- 로봇 배송

## Result
- (닫을 때 결과와 근거를 적는다)
