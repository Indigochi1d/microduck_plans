---
id: view-20261204-dock-readme
kind: view
status: active
created: 2026-12-04
updated: 2026-12-24
tags: [dock]
---

# 02-dock: 스스로 충전하러 가는 dock

microduck 배터리는 약 1시간이다. **3D 프린터로 출력한 충전 dock**(microduck-playground의 MicroDock v3)을 만들어, 처음엔 손으로 넣는 충전 거치대로 쓰고, 나중엔 로봇이 **스스로 앉아 뒷걸음쳐 들어가 충전**하게 만든다.

| 조립된 dock | 출력 부품 |
|---|---|
| ![MicroDock v3 조립 렌더](https://raw.githubusercontent.com/Indigochi1d/microduck-playground/c1ba96f596df5e99829cbb6590971eca97d96e2d/hardware/microdock-v3/renders/microdock_three_quarter.png) | ![MicroDock v3 부품 렌더](https://raw.githubusercontent.com/Indigochi1d/microduck-playground/c1ba96f596df5e99829cbb6590971eca97d96e2d/hardware/microdock-v3/renders/microdock_parts.png) |

그림: microduck-playground 레포 렌더 (커밋 `c1ba96f`).

## 지금 어디까지 왔나 (2026-12-24)

- **계획 단계.** 프린터와 출력 방법은 아직 정하지 않았고, 부품도 사지 않았다.
- 12월 19일 레포에 새 이탈 정책(**실물 1대에서 성공**)과 로봇용 전체 코드가 올라왔다. 도킹부터 이탈까지 전체를 실물에서 돌린 적은 아직 없다. 출력 파일은 그대로라 **출력은 계획대로 하면 된다** → [03-auto-docking.md](03-auto-docking.md)
- **확인 안 된 전제가 하나 있다:** 로봇이 USB-C로 충전되는가. 베타 보드는 안 되고, Pollen은 양산형에는 된다고 답했다.
- 내가 할 일: [dock 출력·조립 체크리스트](../90-human-todo/02-dock/01-print-and-build.md) (지금), [손 도킹 체크리스트](../90-human-todo/02-dock/02-robot-hand-test.md) (로봇 도착 후)

## 진행 단계

| 단계 | 내용 | 로봇 필요 |
|------|------|-----------|
| 0 | 받을 로봇이 양산형인지 확인 | |
| 1 | 출력 방법 정하기, 파일 받기, 부품 주문 | |
| 2 | 시험판 → 본 부품 출력 → 조립 → 로봇 없이 확인 | |
| 3 | 로봇 USB-C 충전 확인, 포트 재기 | ✅ |
| 4 | 손 도킹 10번, 바닥 미끄러짐 | ✅ |
| 5 | 자동 도킹 시험 계획 (Claude) | |
| 6 | 이탈 정책 시험: dock 밖에서 → dock에서 | ✅ |
| 7 | 레포 루틴으로 위치 보정 → 자동 도킹 → 반복 | ✅ |
| 예비 | 반복해서 실패할 때만 정책 재학습 | ✅ |
| 8 | autod로 옮겨 실사용: 배터리가 낮으면 스스로 충전 | ✅ |

## 읽는 순서

| 순서 | 문서 | 내용 |
|------|------|------|
| 1 | [01-dock-structure.md](01-dock-structure.md) | dock이 어떻게 생겼고 어떻게 동작하나 |
| 2 | [02-print-and-build.md](02-print-and-build.md) | 출력, 구매, 조립 |
| 3 | [03-auto-docking.md](03-auto-docking.md) | 자동 도킹은 어디까지 되어 있고 무엇이 남았나 |
| - | [decisions.md](decisions.md) | 확정이 필요한 결정 |
| - | [tasks.md](tasks.md) | 할 일 개요 |

## 01-welcome과의 관계
- 켜둘 시간: dock이 되면 "귀가 시간대만 켜기"가 "평소엔 dock에서 충전하며 대기"로 바뀔 수 있다 ([01-welcome 켜둘 시간](../90-human-todo/01-welcome/01-before-robot.md) 1번).
- 행동 흐름: 자동 도킹도 Welcome처럼 autod 상태로 넣을 가능성이 높다. 레포 루틴으로 먼저 검증한 뒤 옮긴다.

## 근거
- [에이전트용 MOC](_graph/index.md)
- [프로젝트 허브](_graph/40-execution/projects/dock-project.md)
- [사용자 요청 원문](_graph/10-lake/captures/2026-12-04-dock-request.md)
- [레포 스냅샷](_graph/10-lake/sources/microduck-playground-microdock-2026-12-04.md), [12/24 스냅샷](_graph/10-lake/sources/microduck-playground-microdock-2026-12-24.md)
