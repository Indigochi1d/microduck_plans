---
id: lit-20261130-microduck-hardware-spec
kind: literature
status: distilled
created: 2026-11-30
updated: 2026-12-04
tags: [microduck, hardware]
claims:
  - 마이크는 머리에 1채널로 쓰이므로 소리 방향 추정은 불가능하다고 본다.
  - 회전형 라이다는 없고, "LiDAR"는 8×8 ToF다 (프레스킷이 직접 그렇게 씀). 레포 측정 기준 사거리 약 1m, 공식 사거리는 미확정.
  - 배터리가 약 1시간이라 상시 대기는 불가능하다.
questions:
  - 받은 로봇에서 ToF가 실제로 동작하는가? (공식 기본 사양에는 포함, 실물 미확인)
  - 마이크가 물리적으로 여러 개인데 코드가 1채널만 쓰는 것인가?
---

# microduck 하드웨어 사양 (해석)

## Derived From
- [[01-welcome/_graph/10-lake/sources/microduck-repo-2026-11-30]]
- [[01-welcome/_graph/10-lake/sources/microduck-retail-spec-web-2026-11-30]]
- [[01-welcome/_graph/10-lake/sources/microduck-press-kit-2026-12-04]]

## Related
- [[01-welcome/_graph/index]]
- [[01-welcome/_graph/20-workbench/literature/autod-mapd-capabilities]]

## Key Points

| 항목 | 내용 |
|------|------|
| 보드 / SoC | Radxa Zero 3, RK3566 (Cortex-A55 4코어, NPU 0.8 TOPS INT8) |
| 메모리 / 저장 | RAM 1GB, eMMC 32GB |
| 크기 / 무게 | 높이 25cm, 폭 14cm, 약 800g |
| 모터 | 서보 15개, 50Hz 제어 |
| IMU | 2개 (몸통, 머리) |
| **마이크** | 머리에 1개, 16kHz 모노로 읽음 (TLV320AIC3104 코덱) |
| 스피커 | 있음. 로봇마다 다른 목소리, 볼륨 조절 가능 |
| 카메라 | 정면 1개, IMX219 계열 (가로 시야각 약 62°) |
| 거리 센서 | 머리에 8×8 ToF, 시야각 45°, 15Hz, 유효 거리 중앙값 0.42~0.56m, 90%가 1m 이내 (레포 측정). 공식 기본 사양에 포함, 부품명과 공식 사거리는 미공개 / 미확정. 실물 미확인 |
| 라이다 | 회전형 없음. 프레스킷: "compact LiDAR, an 8x8 time-of-flight matrix" |
| 배터리 | NP-F550 2600mAh 교체식, 약 1시간 |
| 무선 | Wi-Fi, Bluetooth, NFC |
| 충전 도킹 | 레포에서 찾지 못함 |

## 출처끼리 다른 점

| 항목 | 레포 | 웹 | 이 계획에서의 판단 |
|------|------|----|---------------------|
| ToF 탑재 | "most ducks have no sensor fitted" | 프레스킷 KEY SPECIFICATIONS에 "8x8 time-of-flight matrix"로 포함, 옵션 팩에는 없음 | 판매 제품 기본 탑재로 본다. 실물 동작은 받아서 확인 → [[01-welcome/_graph/40-execution/tasks/verify-tof-fitted]] |
| ToF 사거리 | 중앙값 0.42~0.56m, 90%가 1m 이내 | 프레스킷: "LiDAR range" 미확정 | 레포 측정값(1m 이내)으로 계획 |
| 마이크 개수 | 코드는 1채널만 읽음 | CNX, 프레스킷: "microphones" (개수 없음) | 방향 추정 불가로 계획 |

## Interpretation
1. **소리 방향 추정 불가** → 현관 위치는 지도에 저장해 두고 찾아간다. → [[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]
2. **ToF 사거리 1m 이내** → 멀리 있는 현관을 볼 수 없다. 장애물 회피와 지도 만들기용이다. 현관 단차를 미리 알아챌 수 있는지는 실험이 필요하다.
3. **배터리 1시간** → 상시 대기 불가. 켜두는 시간대를 정해야 한다. → [[01-welcome/_graph/40-execution/tasks/decide-operating-hours]]
4. **NPU 0.8 TOPS, RAM 1GB** → 작은 소리 분류기는 충분히 로봇에서 돌린다. 큰 모델은 로봇 밖에서 돌려야 한다.

## Promotion Candidates
- 재사용 개념: [[01-welcome/_graph/30-knowledge/concepts/single-mic-no-direction]]
- 열린 질문: 받은 로봇의 ToF 동작 여부, ToF 공식 사거리, 실제 마이크 개수
