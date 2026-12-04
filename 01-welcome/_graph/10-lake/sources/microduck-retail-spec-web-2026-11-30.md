---
id: src-20261130-microduck-retail-spec-web
kind: source
status: distilled
created: 2026-11-30
updated: 2026-11-30
captured_from: web
captured_at: 2026-11-30
source_url: https://pollen-robotics.com/microduck
source_rev: "Pollen 제품 페이지 (2026-11-30 열람), CNX Software 2026-08-28 기사"
tags: [microduck, hardware, retail, web]
---

# microduck 판매 제품 사양 (웹, 2026-11-30)

## Summary
- Pollen 제품 페이지와 CNX Software 기사에서 판매 제품 사양을 확인했다.
- 두 출처 모두 전체 사양표는 없고, Pollen은 상세 사양을 프레스킷으로 넘긴다 (프레스킷은 이때 보지 않음. 2026-12-04에 확인: [[01-welcome/_graph/10-lake/sources/microduck-press-kit-2026-12-04]]).

## Raw Content

출처:
- https://pollen-robotics.com/microduck
- https://www.cnx-software.com/2026/08/28/microduck-a-duck-like-biped-robot-designed-for-physical-ai-experimentation-and-fun/

| 항목 | 내용 | 출처 |
|------|------|------|
| SoC | Rockchip RK3566 (Cortex-A55 4코어 최대 1.8GHz, Mali-G52, NPU 0.8 TOPS) | CNX |
| RAM / 저장 | 1GB / eMMC 32GB | CNX |
| 카메라 | "Camera – Front camera with a dedicated camera-use indicator" | CNX |
| 오디오 | "Audio – Microphones and speaker, with a per-robot generated voice" (도입부에는 "a microphone and a speaker") | CNX |
| ToF | "Compact 8×8 ToF LiDAR (maybe something like VL53L8CX; we're also told range is not finalized)" | CNX |
| 라이다 | "Plus LiDAR and two IMUs" | Pollen |
| IMU | 2개, 몸통과 머리 | CNX, Pollen |
| 모터 | 15개 (다리, 머리, 목) | CNX, Pollen |
| 배터리 | "2600 mAh NP-F550 camera battery, good for around one hour" | CNX |
| 크기 / 무게 | 25cm, 폭 14cm, 800g 미만 | CNX, Pollen |
| 무선 | Wi-Fi, Bluetooth, NFC (머리, 부리 안테나 2개) | CNX |
| 가격 / 배송 | $399, 2026-08-27 예약 시작, 2026 크리스마스 전 배송 시작 예정, 북미 / 유럽 | Pollen, CNX |
| 구성품 | Robot, battery, USB-C cable, game controller | Pollen |

출처끼리 다른 점:
- 마이크 개수: CNX 사양 줄은 복수, 도입부는 단수
- ToF: Pollen은 "LiDAR", CNX는 "ToF LiDAR" 또는 "depth sensor"

## Derived Into
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
