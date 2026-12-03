---
id: lit-20261130-autod-mapd-capabilities
kind: literature
status: distilled
created: 2026-11-30
updated: 2026-11-30
tags: [autod, mapd, navigation, behavior]
claims:
  - 새 행동은 autod brain의 상태로 넣는 것이 레포의 방침이다.
  - 지도와 위치 추정(mapd)은 있지만 목적지 경로 계획은 아직 없다.
  - 넘어짐 복구, 패드 양보, 자기 소리 무시, 장애물 회피는 이미 있다.
questions:
  - 경로 계획을 autod 안에 넣을지 별도 클라이언트로 만들지
---

# autod / mapd / 기존 소프트웨어 기능 (해석)

## Derived From
- [[01-welcome/_graph/10-lake/sources/microduck-repo-2026-11-30]]

## Related
- [[01-welcome/_graph/40-execution/projects/behavior-flow-design]]
- [[01-welcome/_graph/40-execution/projects/go-to-door-design]]
- [[01-welcome/_graph/40-execution/projects/greeting-behavior-design]]

## Key Points

### 이미 있는 기능
| 기능 | 위치 | 이 목표에서의 쓰임 |
|------|------|--------------------|
| autod: 자율 행동 상태 머신 (14개 상태), 에너지 모델, 소리 반응(Noise / Voice) | `autod/src/brain.rs` | Welcome 상태를 넣을 곳 |
| 자기 소리 무시: 로봇이 소리를 낸 후 1.5초 동안 들린 소리는 버림 | `autod` | 자기 꽥 소리 오탐 방지 |
| mapd: ToF + 다리 odometry로 집 지도, 자기 위치, 재부팅 후 재위치 | `mapd/`, `maploc/` | 현관 지점 저장, 위치 판정 |
| 장애물 회피: ToF 1.5m 이내 | `autod/src/obstacle.rs` | 현관 가는 길 |
| 넘어짐 복구: 자동 일어나기, 실패하면 도움 꽥 | `robotd`, `autod/src/getup.rs` | 예외 처리 |
| 패드 양보: 패드를 만지면 autod가 멈춤 | `autod` §3 | 예외 처리 |
| 표현 명령: `robot.head`, `robot.look`, `robot.mouth`, `robot.sound`, `robot.do`, `robot.pose`, `robot.move` | `duck-ipc-proto` | 반기기 |
| 기존 동작: Quack burst, Dance, Ruffle, Petted의 꿈틀거림 | `autod` §4 | 반기기 |
| 시뮬레이터: `scripts/duck-sim` (MuJoCo) | `docs/robot/simulation.md` | 로봇 없이 흐름 테스트 |
| 정책 학습: MuJoCo + PPO → ONNX | `microduck_rl` | 전신 반기기 동작이 필요할 때 |

### 아직 없는 기능
- **목적지 경로 계획**: 목표는 아직 직선으로만 간다. 레포는 `map.grid`와 `map.status`를 쓰는 autonomy 레이어 클라이언트로 만들라고 한다.
- **충전 도킹**

### 역할 분담 원칙 (레포)
- 지도는 "어디로 갈지"를 정하고, ToF는 "지금 막혔는지"를 정한다. → [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]
- 새 행동은 모드를 따로 만들지 말고 brain의 입력과 상태로 넣는다. (`ideas/autonomous_behavior.md` "Shape notes")

## Interpretation
- 상태 머신, 예외 처리, 표현 동작을 새로 만들 필요가 없다. 새로 만들 것은 Welcome 상태와 현관까지의 경로뿐이다. → [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]
- mapd가 lost일 때는 현관 위치를 계산할 수 없으므로 이동하지 않는 분기가 필요하다.

## Promotion Candidates
- 재사용 개념: [[01-welcome/_graph/30-knowledge/concepts/map-for-where-tof-for-whether]]
- 열린 질문: 경로 계획의 위치 (autod 내부 vs 별도 클라이언트)
