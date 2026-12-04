---
id: src-20261204-microduck-playground-microdock
kind: source
status: distilled
created: 2026-12-04
updated: 2026-12-04
captured_from: repo
captured_at: 2026-12-04
source_url: https://github.com/Indigochi1d/microduck-playground/tree/main/hardware/microdock-v3
source_rev: "c1ba96f (2026-11-21)"
tags: [dock, repo, hardware, 3d-print, policy]
---

# microduck-playground MicroDock 스냅샷 (2026-12-04)

## Summary
- `Indigochi1d/microduck-playground`(사용자 계정의 레포. README CI 배지는 `Vottivott/microduck-playground`를 가리킨다)를 `c1ba96f`에서 sparse clone해서 읽었다.
- 레포 자체 설명: Pollen 공식이 아닌, `pollen-robotics/microduck_rl`(`d424a0c`)을 이어받은 독립 실험 레포.
- 읽은 문서: `hardware/microdock-v3/README.md`, `hardware/microdock-v2/README.md`, `hardware/microdock-v2/training/README.md`, `hardware/microdock/README.md`, `hardware/microdock/print/README.md`, `integrations/pollen-microduck/README.md`, 루트 `README.md`.

## Raw Content

### 상태
| 파일 | 발췌 |
|------|------|
| 루트 `README.md` | "Self-charging dock. ... 90/90 docked and undocked in simulation. Real-life validation in progress." |
| v3 `README.md` | "**Status:** printed, assembled and tried by hand; the docking and undocking moves run in simulation only." / "v2's scoot policies, unchanged ... They have not run on a robot yet." / "The behaviour around them is scripted in the simulation, as for v2: tag detection, the turn and the sit, stopping on USB power, leaving when charged." |
| v2 `README.md` | "Superseded by MicroDock v3, the dock to build." / 시뮬레이션에만 있는 것: "tag detection, the turn and the sit; stopping on USB power; going to sleep and waking; leaving when charged." |
| v2 `training/README.md` | "none of the scoot policies has run on a robot. Before trying one, check these on a real unit: whether the seat slides on your floor (friction 0.25–0.7 was trained); the hand-over from the sit; for the undocking, the real magnet's pull and the robot's latency." |
| v1 `README.md` | "**Onboard charging.** Pollen says the final production units will have it (microduck#174). The current beta boards do not charge over USB-C (their USB-C port only reaches the 5 V rail)." |
| v1 `README.md` | 포트 위치는 사진으로 추정: "the port's centre is about 4.5 mm above the shell's edge over the battery, and the cut-out is about 12 mm wide. These are estimates from photos. Measure them on a real unit" |

### 정책 파일
| 파일 | 내용 |
|------|------|
| `hardware/microdock-v2/policy/scoot_dock.onnx` | 뒤로 엉덩이 이동 (도킹) |
| `hardware/microdock-v2/policy/scoot_undock.onnx` | 앞으로 엉덩이 이동 (이탈) |
| `hardware/microdock-v2/policy/experimental/scoot_dock_undock.onnx` | 둘을 하나로 (실험) |
| v2 `training/README.md` | 입력 61D (고유감각 48 + 명령 13, twist `[vx, vy, wz]`), 출력 14, 50Hz, 정규화 포함. 학습 명령 vx −0.10~+0.06 m/s, wz ±0.3 rad/s |
| 공식 정책 (별도) | `velstand.onnx`(걷기), `alpha_sitstand.onnx`(앉기/서기) |

### 도킹 순서 (v2/v3)
1. 태그를 보고 걸어가 dock 약 200mm 앞에서 제자리 회전 (6.6° 더 돈다. 앉으면서 되돌아오므로)
2. `alpha_sitstand`로 앉기 (앉으며 약 65mm 뒤로)
3. `scoot_dock`으로 약 4 cm/s로 마지막 6~9cm 뒤로
4. USB 전원이 들어오면 정지 명령(전부 0)으로 멈춤
5. 충전 끝: `scoot_undock`으로 앞으로, 약 1.3초에 자석에서 떨어짐 → `alpha_sitstand`로 서기 → `velstand`로 걷기

### v3 출력 (Bambu P1S, PLA, 0.4mm 노즐, 0.20mm Standard)
| 판 | 부품 | 출력 방식 | 시간 | PLA |
|----|------|-----------|------|-----|
| 1 | Base | as it sits | 2h 8m | 100 g |
| 2 | Front plate | face down, supports under the tag pocket's floor | 2h 4m | 89 g |
| 3 | Dome | standing on its floor, brim | 2h 31m | 100 g |
| 4 | Spring stage | flat, no supports (Arachne walls for the 0.4 mm blades) | 40m | 19 g |
| 5 | Hood | upside down, supports | 1h 30m | 48 g |
| 6 | Tag | black base, then the white cells | 22m | 9 g |
| 7 | Hood fit test (optional) | the hood's middle, as plate 5 | 33m | 13 g |

- 판 1~6 합계 약 9h 15m, 365 g. 핀: 1.75mm PLA 필라멘트 2조각, 각 약 4cm.
- 파일: `print/microdock_v3_P1S.3mf`, `print/microdock_v3_plate{1..7}_*.stl`, `stl/microdock_v3_{base,front,dome,stage,hood,tag,test}.stl`
- v1 print README: 텍스처 PEI판, Bambu PLA Basic, 덮개 서포트는 그리드(트리 서포트는 돌기 밑면이 비어서), 태그는 1.6mm에서 검정→흰색, AMS 없으면 1.6mm에 일시정지 후 교체. Bambu Studio 02.09.01.70으로 만듦.

### v3 구매 (2026년 11월 가격)
| 부품 | 제품 | 가격 |
|------|------|------|
| 자석 USB-C 어댑터 2개 (24핀, CC 통과) | Auravale 240 W, Amazon B0GWQ71YND (DE/FR/IT/ES) | €9~13 |
| 90° 가로형 USB-C 어댑터 | goobay 74441 (USB4). 74442~74446 안 맞음 | 약 €6 |
| 케이블 | Apple 60 W USB-C (1 m). 플러그 10.2 × 14.5 × 4.5 mm. 최대 폭 12.3 mm, 두께 6.4 mm | $19 |
| 충전기 | 아무 폰 충전기 | |

### v3 스프링 부품
- 기둥: 앞판 뒤 돌기 2개 + 1.75mm 핀. 리프트 판 2장 (0.4mm, 42mm): 쉴 때 0.33 N, 도킹 시 1.1 N. 매다는 판 4장 (64mm). 받침틀 + 두 번째 핀.
- 강성: 옆 67 N/m, 위 97 N/m. 이동: 위 15mm, 좌우 각 16mm. 판 깊이 16mm라 계란 쪽으로는 거의 안 움직임.
- 자석 어댑터 묶음은 덮개 안에서 1.45mm 앞뒤로 뜬다. 케이블은 클립까지 약 7cm 느슨하게.
- 바닥판은 벽에 붙이고 테이프로 고정 (도킹 때 dock을 최대 약 3 N, 순간 6 N으로 민다: v2).

### 런타임 연결 예 (스윙 정책)
- `integrations/pollen-microduck/README.md`: 공식 런타임에 새 정책을 올릴 때 `Observation::build`, 50Hz tick, 액션 → `HOME + 0.7 * action`, 정책 선택·arming·모터 한계·넘어짐·비상정지는 "must be added by the integrator". "has not been merged into Pollen's runtime and has not been validated on hardware."

## Related
- [[02-dock/_graph/20-workbench/literature/microdock-v3-build]]
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
