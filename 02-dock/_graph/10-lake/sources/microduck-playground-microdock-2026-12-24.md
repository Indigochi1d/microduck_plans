---
id: src-20261224-microduck-playground-microdock
kind: source
status: distilled
created: 2026-12-24
updated: 2026-12-24
captured_from: repo
captured_at: 2026-12-24
source_url: https://github.com/Indigochi1d/microduck-playground/tree/main/hardware/microdock-v3
source_rev: "b2aea89 (2026-12-19)"
tags: [dock, repo, policy, training]
---

# microduck-playground MicroDock 스냅샷 (2026-12-24)

## Summary
- 이전 스냅샷 `c1ba96f` 뒤로 커밋 10개. **출력 파일(STL, 3MF)과 조립 설명서 PDF는 바뀌지 않았다.**
- 새로 생긴 것: 이탈 정책 `hood_undock`(실물 1대에서 성공), 학습 코드(`training/`), 로봇용 전체 루틴 코드(`routine/`, 실물에서 안 돌려 봄).
- 읽은 문서: `hardware/microdock-v3/README.md`(변경분), `hardware/microdock-v3/training/README.md`, `hardware/microdock-v3/routine/README.md`, `hardware/microdock-v2/training/README.md`, `src/mjlab_microduck/tasks/__init__.py`(일부). 웹: https://microduckplayground.com/microdock/ (2026-12-24 확인).
- 숫자는 모두 레포에 적힌 값이다. 직접 실행하지 않았다.

## Raw Content

### 상태
| 파일 | 발췌 |
|------|------|
| v3 `training/README.md` | "version 2 has undocked one real Microduck, on one printed dock." |
| v3 `training/README.md` | "Version 1 stayed stuck on a community member's printed dock. Version 2 was retrained for stronger magnets and for the runtime's servo current limit, and it got that Microduck off the dock." |
| v3 `routine/README.md` | "The routine has not run on a robot yet (December 2026)." |
| v3 `routine/README.md` | "The robot can't sense USB power: its USB-C port only charges the battery, and the runtime reports only the battery's voltage, about once a second. `connected()` is that voltage risen 0.08 V above its level before backing in, for a second. 0.08 V is a guess" |

### `hood_undock` 시뮬레이션 결과 (도킹된 상태 200개, 자석에서 떨어진 수)
| 자석 | 전류 제한 없음 | 1000 mA (robotd 설정) |
|------|------|------|
| 4.07 N (v3 자석) | 200 | 200 |
| 8 N | 200 | 200 |
| 15 N | 200 | 200 |
| 18 N | 198 | 142 |

- 1000 mA에서는 떨어진 뒤 일어나 걸어 나가는 데 자주 실패한다 (4.07 N에서 200 중 132). 레포는 시뮬레이션의 제한이 실제보다 가혹할 가능성이 높다고 본다.
- 앉은 바닥 마찰 0.25 / 0.7, 배터리 7.0 / 8.2 V, 기어 유격 변화까지 1200번 모두 자석에서 떨어짐.
- 전체 루틴 120번: 도킹 119, 이탈 119, 걸어 나감 118.
- 설치: `sudo robotctl policy add undock HannesVonEssen/microduck-undock --command 0.05,0,0`

### 루틴 (`routine/microdock.py`)
- 명령: `setup`, `tag`, `dryrun`, `calibrate`, `dock`, `undock`, `cycle`. 로봇 없이 돌리는 `fake_runtime.py`가 있다.
- 순서: 태그를 보고 200 mm 앞까지 걷기 → 항상 반시계로 돌기 → 앉기(2초 이상) → `scoot_dock`으로 5 cm/s 뒤로(충전이 보이거나 12초까지) → 정지 명령의 `scoot_dock`으로 쉬기 → 이탈 → 일어서서 걸어 나가기.
- 앉은 정책은 공식 런타임에서 **스킬**로만 돈다 (한 번에 0.5초).
- 돌 때 옆으로 밀리는 양은 시뮬레이션으로 정할 수 없다. `dryrun` 뒤 dock 중심선에서 벗어난 거리를 재서 `calibrate --offset_mm X`로 넣는다 (dock을 볼 때 오른쪽이 +).
- 쉬는 동안 공식 앉기 정책에 맡기면 30번 중 15번 연결이 몇 초씩 끊겼고, `scoot_dock` 정지 명령에서는 30번 모두 유지됐다.
- `hood_undock`을 쓸 때: 설정에 `"still_on": "seat"`, `undock --undock_skill hood_undock --strategy vx=0.05,scoot=4,still=1.5`. 레포도 먼저 dock 밖에서 앉은 채 동작만 보고, 그다음 dock에서 하라고 한다.
- 시작 조건: 서 있고, 패드 Start를 눌러 구동 중이고, dock을 보고 30~60 cm 앞.

### 학습
| 태스크 | 정책 | 패치 (`pollen-robotics/microduck_rl` `bae39f59`에 적용) |
|--------|------|------|
| `Mjlab-ButtWalk-Flat-MicroDuck` | `scoot_dock`, `scoot_undock` | `hardware/microdock-v2/training/butt_walk.patch` |
| `Mjlab-UndockHood-Flat-MicroDuck` | `hood_undock` | `hardware/microdock-v3/training/undock_hood.patch` (butt walk 포함) |

- 두 태스크는 이 레포의 `src/`에 등록되어 있지 않다.
- `scoot_dock`: 환경 4096개, H200, 분당 약 30회, 2000회 중 1400회째 선택.
- `hood_undock`: A40, 환경 4096개, 회당 3.5~6초, 이어 학습 3단계 (1500회 → 3000회째까지 → 1000회 더). 시작 체크포인트 3개는 Hugging Face `HannesVonEssen/microduck-undock`의 `training/`.
- 옵션: `MICRODUCK_BW_SEAT_MU`(앉은 바닥 마찰 범위), `MICRODUCK_UH_F`(자석 힘 커리큘럼), `MICRODUCK_UH_CAP`·`MICRODUCK_UH_CAP_PROB`(전류 제한), `MICRODUCK_UH_ROBOTD=1`(런타임의 목표값 처리).

### 레포의 정책 구성 (학습할 때 바탕으로 쓸 것)
- 공통 규격: 입력 61D(자기 상태 48 + 명령 13), 출력 14D, 50 Hz. PPO로 학습해 ONNX로 내보낸다. 농구 정책은 RNN이다.
- 등록된 태스크 예: `Velocity`(걷기 + 머리), `VelStand`(걷기 + 넘어짐 복구), `SitStand`, `GroundPick`, `StandUp`, `BallKick`, `Roulade`, `Running`, `SwingPump`.
- `Spin`은 **롤러를 신고** 제자리에서 도는 정책이다 (코드 주석: "rotation rapide sur place, sur rollers").

### 구매 안내 (웹)
- 나라 목록에 **한국은 없다.** "Another country" 안내:
  - 자석 어댑터: Amazon.de `B0GWQ71YND` €9.99 (배송 여부는 결제 화면에서 확인), 또는 AliExpress `1005009916192863` 약 $5 (같은 공장 제품이라고 하나 dock에서 시험 안 됨)
  - 꺾임 어댑터 goobay 74441: [reichelt](https://www.reichelt.com/de/en/shop/product/usb_4_0_adapter_usb-c_plug_usb-c_socket_horizontal_shape-386394) €5.49 (사이트에서 나라 선택)
- 참고로 일본은 배송비까지 두 어댑터 약 €51 (배송비 약 €36).
- 유럽 밖에서 구하기 쉬운 어댑터 2종을 시험 중이라고 한다.

## Related
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-04]]: 이전 스냅샷
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
- [[02-dock/_graph/40-execution/runbooks/scoot-policy-retraining]]
