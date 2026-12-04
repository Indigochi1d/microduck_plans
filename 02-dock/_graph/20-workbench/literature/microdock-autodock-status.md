---
id: lit-20261204-microdock-autodock-status
kind: literature
status: distilled
created: 2026-12-04
updated: 2026-12-04
tags: [dock, policy, autonomy, charging]
claims:
  - 도킹/이탈 정책 ONNX(scoot_dock, scoot_undock)는 레포에 있다.
  - 그 정책은 로봇에서 한 번도 돌지 않았다. dock 자체만 출력·조립해서 손으로 시험했다.
  - 정책 앞뒤 동작(태그 인식, 회전, 앉기 전환, USB 전원 감지 정지, 충전 완료 판단, 이탈 후 서기)은 시뮬레이션 스크립트에만 있고 로봇 코드는 없다.
  - 현재 베타 보드는 USB-C로 충전이 안 되고, Pollen은 양산형에 온보드 충전이 들어간다고 답했다.
questions:
  - 받을 로봇이 USB-C로 충전되나? (양산형인가)
  - 로봇에서 USB 전원이 들어온 것을 어떻게 읽나?
  - 공식 런타임(robotd)에 새 정책을 어떻게 끼우나? 스윙 어댑터 예를 따를 수 있나?
  - 앉은 상태에서 우리 집 바닥이 학습한 마찰(0.25~0.7) 안에 드나?
---

# 자동 도킹은 어디까지 되어 있나 (해석)

## Derived From
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-04]]
- [[02-dock/_graph/10-lake/sources/microduck-issue-174-2026-12-04]]

## Related
- [[02-dock/_graph/index]]
- [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- [[02-dock/_graph/40-execution/projects/dock-project]]

## Key Points

| 단계 | 무엇이 하나 | 레포에 있나 | 로봇에서 돌았나 |
|------|-------------|-------------|-----------------|
| dock 찾기 (태그 인식, 거리·방향) | 카메라 + AprilTag 검출 | 시뮬레이션 스크립트만 (태그 추정에 노이즈 넣음) | ✗ |
| 걸어가서 200mm 앞에서 회전 | 공식 `velstand` + 제어 로직 | 정책은 공식, 로직은 시뮬레이션만 | 걷기만 ✓ |
| 앉기 | 공식 `alpha_sitstand` | 공식 | ✓ (공식 동작) |
| 앉은 채 뒤로 6~9cm | `scoot_dock.onnx` | ✓ 정책 파일 | ✗ |
| 자석 연결 후 멈춤 | USB 전원 감지 → 0 명령 | 시뮬레이션만 | ✗ |
| 충전 중 쉬기 / 잠 | 서보 끄기, 깨우기 | 시뮬레이션만 | ✗ |
| 충전 완료 판단 | 배터리 값 | 없음 | ✗ |
| 앞으로 나가며 자석 떼기 | `scoot_undock.onnx` | ✓ 정책 파일 | ✗ |
| 서서 걸어 나가기 | 공식 `alpha_sitstand`, `velstand` | 공식 | ✓ |

- 정책 입력은 공식 61D 관측(명령 칸 twist `[vx, vy, wz]`), 출력 14, 50Hz. 공식 관측 형태를 그대로 써서 공식 런타임에 올리기는 비교적 쉬울 것으로 보이지만, 정책 선택과 전환은 직접 넣어야 한다 (스윙 어댑터 README: "must be added by the integrator").
- 이탈은 학습 때 넣은 지연이 있어야만 자석에서 떨어졌다 (지연 없으면 10번 중 1번). 실제 로봇 지연과 자석 힘이 다르면 안 떨어질 수 있다.
- 바닥 마찰이 0.25~0.7을 벗어나면 엉덩이 이동이 안 될 수 있다.

## Interpretation
- "정책이 레포에 있다"와 "로봇이 스스로 충전하러 간다" 사이에는 로봇 측 코드와 실물 검증이 남아 있다. 그래서 순서는 ① 로봇이 USB-C로 충전되는지 ② 손 도킹 ③ 정책을 로봇에 올려 엉덩이 이동만 시험 ④ 앞뒤 동작 붙이기다.
- 01-welcome의 autod 상태 설계와 겹친다: 도킹도 autod 상태("Dock")로 넣으면 넘어짐 처리와 패드 양보를 그대로 얻는다. 아직 제안하지 않음 (손 도킹 결과를 본 뒤).

## Promotion Candidates
- 재사용 개념: [[02-dock/_graph/30-knowledge/concepts/policy-file-is-not-a-behavior]]
- 열린 질문: 위 questions
