---
id: lit-20261204-microdock-autodock-status
kind: literature
status: distilled
created: 2026-12-04
updated: 2026-12-24
tags: [dock, policy, autonomy, charging]
claims:
  - 도킹/이탈 정책 ONNX(scoot_dock, scoot_undock)는 레포에 있다.
  - 새 이탈 정책 hood_undock은 실물 1대에서 이탈에 성공했다. 도킹 정책 scoot_dock은 로봇에서 돈 기록이 없다.
  - 앞뒤 동작까지 이은 로봇용 루틴(microdock.py)이 레포에 생겼지만 로봇에서 돈 적이 없다.
  - 로봇은 USB 전원을 감지할 수 없다. 루틴은 배터리 전압이 0.08 V 오르는지로 충전을 판단하고, 이 값은 추정이다.
  - 현재 베타 보드는 USB-C로 충전이 안 되고, Pollen은 양산형에 온보드 충전이 들어간다고 답했다.
questions:
  - 받을 로봇이 USB-C로 충전되나? (양산형인가)
  - 우리 로봇에서 dock에 붙으면 배터리 전압이 얼마나 오르나?
  - 돌 때 옆으로 얼마나 밀리나? (dryrun으로 잰다)
  - 앉은 상태에서 우리 집 바닥이 학습한 마찰(0.25~0.7) 안에 드나?
---

# 자동 도킹은 어디까지 되어 있나 (해석)

## Derived From
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-24]]
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-04]]
- [[02-dock/_graph/10-lake/sources/microduck-issue-174-2026-12-04]]

## Related
- [[02-dock/_graph/index]]
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- [[02-dock/_graph/40-execution/projects/dock-project]]

## Key Points

| 단계 | 무엇이 하나 | 레포에 있나 | 로봇에서 돌았나 |
|------|-------------|-------------|-----------------|
| dock 찾기 (태그 인식, 거리·방향) | 카메라 + AprilTag 검출 | ✓ `routine/` | ✗ |
| 걸어가서 200mm 앞에서 회전 | 공식 걷기 + 제어 로직 | ✓ `routine/` (위치 보정 필요) | 걷기만 ✓ |
| 앉기 | 공식 `alpha_sitstand` | 공식 | ✓ (공식 동작) |
| 앉은 채 뒤로 6~9cm | `scoot_dock.onnx` | ✓ 정책 파일 | ✗ |
| 자석 연결 후 멈춤 | 배터리 전압 상승 또는 12초 제한 | ✓ `routine/` (0.08 V는 추정) | ✗ |
| 충전 중 쉬기 | `scoot_dock` 정지 명령으로 자세 유지 | ✓ `routine/` | ✗ |
| 충전 완료 판단 | 정한 시간만큼 쉼 (`cycle --rest_s`) | 배터리로 판단하는 것은 못 찾음 | ✗ |
| 앞으로 나가며 자석 떼기 | `hood_undock.onnx` (이전: `scoot_undock`) | ✓ 정책 파일 | **✓ 1대** |
| 서서 걸어 나가기 | 공식 `alpha_sitstand`, `velstand` | 공식 | ✓ |

- 정책 입력은 공식 61D 관측(명령 칸 twist `[vx, vy, wz]`), 출력 14, 50Hz. 공식 런타임에는 `robotctl policy add`로 **스킬**로 올린다. 켜고 끄고 이어 붙이는 일은 `microdock.py`가 한다.
- 이전 정책 `scoot_undock`은 학습 때 넣은 지연이 있어야만 자석에서 떨어졌다. `hood_undock`은 1판이 실제 dock에서 실패한 뒤, 더 강한 자석과 서보 전류 제한을 넣어 다시 학습한 2판이다. 시뮬레이션에서 15 N까지 200/200.
- 바닥 마찰이 0.25~0.7을 벗어나면 엉덩이 이동이 안 될 수 있다.

## Interpretation
- 로봇 측 코드가 생겨서 남은 일의 중심이 "만들기"에서 "우리 로봇에서 검증하고 보정하기"로 바뀌었다. 순서는 [[02-dock/_graph/40-execution/decisions/repo-routine-before-autod]].
- 재학습은 예비책이다 ([[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]]). `hood_undock` 2판이 "실물에서 실패 → 원인을 학습에 넣기 → 재학습"의 실제 예다.
- 01-welcome의 autod 상태 설계와 겹친다: 도킹도 autod 상태("Dock")로 넣으면 넘어짐 처리와 패드 양보를 얻을 것으로 본다. 루틴으로 검증한 뒤 옮긴다.

## Promotion Candidates
- 재사용 개념: [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- 열린 질문: 위 questions
