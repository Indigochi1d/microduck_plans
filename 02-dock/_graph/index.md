---
id: moc-20261204-dock
kind: map
status: evergreen
created: 2026-12-04
updated: 2026-12-24
tags: [dock, moc]
---

# 02-dock: 스스로 충전하러 가는 dock

## Scope
사람용 문서: [README](../README.md) (`kind: view`). 이 그래프가 원본이고 사람용 문서는 뷰다. 동기화 규칙은 [[AGENTS]].

microduck-playground의 MicroDock v3를 3D 프린터로 만들어 충전 거치대로 쓰고, 나중에 로봇이 스스로 들어가 충전하게 만드는 계획.
프로젝트 허브: [[02-dock/_graph/40-execution/projects/dock-project]]

## 상태 보드 (2026-12-24)

사람이 하는 작업의 진행은 체크리스트가 원본이다 ([[00-system/conventions/checklist]]).

### 열린 결정 (사용자 확정 필요)
| 결정 | decision_status | 확정 받는 곳 |
|------|-----------------|--------------|
| [[02-dock/_graph/40-execution/decisions/build-microdock-v3]] | proposed | [decisions.md](../decisions.md) |
| [[02-dock/_graph/40-execution/decisions/hand-dock-before-autodock]] | proposed | [decisions.md](../decisions.md) |
| [[02-dock/_graph/40-execution/decisions/repo-routine-before-autod]] | proposed | [decisions.md](../decisions.md) |

### 열린 작업
| 작업 | 우선순위 | owner | 막힌 이유 | 체크리스트 항목 |
|------|----------|-------|-----------|-----------------|
| [[02-dock/_graph/40-execution/tasks/verify-usbc-onboard-charging]] | p1 | human | 실제 충전 확인은 로봇 필요 | [[90-human-todo/02-dock/01-print-and-build]] 1, [[90-human-todo/02-dock/02-robot-hand-test]] 1 |
| [[02-dock/_graph/40-execution/tasks/choose-dock-print-method]] | p1 | human | 없음 | [[90-human-todo/02-dock/01-print-and-build]] 2 |
| [[02-dock/_graph/40-execution/tasks/buy-dock-parts]] | p1 | human | 없음 | [[90-human-todo/02-dock/01-print-and-build]] 4, 5 |
| [[02-dock/_graph/40-execution/tasks/print-dock-parts]] | p2 | human | 출력 방법 | [[90-human-todo/02-dock/01-print-and-build]] 3, 5, 6 |
| [[02-dock/_graph/40-execution/tasks/assemble-dock]] | p2 | human | 출력, 부품 | [[90-human-todo/02-dock/01-print-and-build]] 7, 8 |
| [[02-dock/_graph/40-execution/tasks/measure-robot-usb-port]] | p2 | human | 로봇 배송 | [[90-human-todo/02-dock/02-robot-hand-test]] 2 |
| [[02-dock/_graph/40-execution/tasks/hand-dock-test]] | p2 | human | 조립, 포트, USB-C 충전 | [[90-human-todo/02-dock/02-robot-hand-test]] 3, 4 |
| [[02-dock/_graph/40-execution/tasks/plan-autodock-integration]] | p3 | agent | 손 도킹 결과 | [[90-human-todo/02-dock/02-robot-hand-test]] 5 |

### 사람용 체크리스트
| 체크리스트 | 진행 |
|------------|------|
| [[90-human-todo/02-dock/01-print-and-build]] | 항목 0/8, 행동 0/42 |
| [[90-human-todo/02-dock/02-robot-hand-test]] | 항목 0/5, 행동 0/23 |

## Core Notes

### 원문 (10-lake)
- [[02-dock/_graph/10-lake/captures/2026-12-04-dock-request]]: 사용자 요청 원문
- [[02-dock/_graph/10-lake/captures/2026-12-24-policy-learning-request]]: 정책을 학습 계획에 반영하기 요청
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-24]]: 새 이탈 정책, 로봇용 루틴, 학습 코드 (`b2aea89`)
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-04]]: MicroDock v1~v3 레포 스냅샷 (`c1ba96f`)
- [[02-dock/_graph/10-lake/sources/microduck-issue-174-2026-12-04]]: 로봇에 꽂은 채 충전 (Pollen: 양산형에 있음)

### 해석 (20-workbench)
- [[02-dock/_graph/20-workbench/literature/microdock-v3-build]]: 구성, 원리, 출력, 구매
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]: 이탈 정책만 실물 성공, 전체 루틴은 실물 검증 전

### 영속 지식 (30-knowledge)
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]

### 실행 (40-execution)
- 절차
  - [[02-dock/_graph/40-execution/runbooks/dock-printing]]
  - [[02-dock/_graph/40-execution/runbooks/dock-assembly]]
  - [[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]]: 예비책

## Open Questions
- 받을 로봇이 USB-C로 충전되나 (양산형인가)
- 국내에서 어댑터 2종을 어디서 사나
- dock에 붙으면 배터리 전압이 얼마나 오르나 (루틴의 충전 판단 기준)
- 도킹을 autod 상태로 넣을지 (01-welcome의 Welcome 상태와 우선순위)
