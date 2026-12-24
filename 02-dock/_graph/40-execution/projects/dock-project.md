---
id: prj-20261204-dock-project
kind: project
status: active
created: 2026-12-04
updated: 2026-12-24
goal: 02-dock
tags: [dock, charging]
---

# 02-dock 프로젝트 허브: 스스로 충전하러 가는 dock

## Sources
- [[02-dock/_graph/10-lake/captures/2026-12-04-dock-request]]
- [[02-dock/_graph/20-workbench/literature/microdock-v3-build]]
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]

## Related
- [[02-dock/_graph/index]]
- [[01-welcome/_graph/40-execution/tasks/decide-operating-hours]]: 배터리 약 1시간 제약. dock이 되면 켜둘 시간 계획이 바뀐다.

## Goal
microduck-playground의 MicroDock v3(계란 dock)를 3D 프린터로 만들고, 처음엔 손으로 앉혀 넣는 충전 거치대로, 나중엔 로봇이 스스로 들어가 충전하는 dock으로 쓴다.

## Current State (2026-12-24)
- 계획 단계. 로봇 미도착, 프린터·출력 방법 미정, 부품 미구매.
- dock 설계, 정책, 로봇용 루틴이 레포에 있다 (`b2aea89`). 이탈 정책 `hood_undock`만 실물 1대에서 성공했고, 전체 루틴은 로봇에서 돈 적 없음.
- 출력 파일은 바뀌지 않아 출력은 그대로 진행해도 된다.
- **전제가 하나 확인 안 됐다**: 받을 로봇이 USB-C로 충전되는가 (베타 보드는 안 됨, 양산형은 된다고 Pollen 답).

## Design

| 단계 | 내용 | 로봇 필요 | 체크리스트 |
|------|------|-----------|------------|
| 0 | 받을 로봇이 양산형인지 확인 (주문 정보) | | [[90-human-todo/02-dock/01-print-and-build]] 1 |
| 1 | 출력 방법 정하기, 파일 받기, 부품 주문 | | [[90-human-todo/02-dock/01-print-and-build]] 2~4 |
| 2 | 시험판 → 본 부품 출력 → 조립 → 로봇 없이 확인 | | [[90-human-todo/02-dock/01-print-and-build]] 5~8 |
| 3 | 로봇 USB-C 충전 확인, 포트 실측, 팁 끼우고 움직이기 | ✅ | [[90-human-todo/02-dock/02-robot-hand-test]] 1~2 |
| 4 | 손 도킹 10회, 앉은 자세 바닥 미끄러짐 | ✅ | [[90-human-todo/02-dock/02-robot-hand-test]] 3~4 |
| 5 | 자동 도킹 시험 계획과 체크리스트 (에이전트) | | [[02-dock/_graph/40-execution/tasks/plan-autodock-integration]] |
| 6 | dock 밖에서 `hood_undock` 동작만 → dock에서 이탈 | ✅ | 단계 5 뒤에 만든다 |
| 7 | `microdock.py`로 `tag` → `dryrun`과 보정 → `dock` → `cycle` 반복 | ✅ | 단계 5 뒤에 만든다 |
| 예비 | 반복해서 실패하면 재학습 | ✅ | [[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]] |
| 8 | autod로 옮겨 실사용: 배터리 낮으면 스스로 충전 | ✅ | |

## Open Items
- 출력 방법 (내 프린터 / 지인 / 메이커스페이스 / 출력 대행)
- 국내 구매처 (어댑터 2종)
- 도킹을 autod 상태로 넣을지 (단계 7 결과를 보고 제안)

## Next Actions
- [ ] 사용자: [[90-human-todo/02-dock/01-print-and-build]] 1~4
- [ ] 결정 3개 확정 받기: [[02-dock/_graph/40-execution/decisions/repo-routine-before-autod]], [[02-dock/_graph/40-execution/decisions/build-microdock-v3]], [[02-dock/_graph/40-execution/decisions/hand-dock-before-autodock]]
