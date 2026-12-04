---
id: src-20261204-microduck-press-kit
kind: source
status: distilled
created: 2026-12-04
updated: 2026-12-04
captured_from: web
captured_at: 2026-12-04
source_url: https://pollen-robotics.com/microduck/press-kit/
source_rev: "microduck-press-kit.zip 안의 FACT-SHEET.txt (파일 날짜 2026-08-27), 2026-12-04 내려받음"
tags: [microduck, hardware, retail, web, press-kit, tof]
---

# microduck 프레스킷 사양 (Pollen 공식, 2026-12-04)

## Summary
- 제품 페이지의 "Full sheet in the press kit" 링크를 따라 프레스킷 페이지와 ZIP을 받았다.
- ZIP: https://pollen-robotics.com/assets/microduck/press/microduck-press-kit.zip
- 사양 원문은 ZIP 안의 `FACT-SHEET.txt` 하나다. 나머지는 사진, 스티커, 로고다.

## Raw Content

`FACT-SHEET.txt`의 KEY SPECIFICATIONS에서 발췌:

| 항목 | 원문 |
|------|------|
| 거리 센서 | "Range sensing: compact LiDAR, an 8x8 time-of-flight matrix" |
| IMU | "Motion sensing: 2 IMUs, one in the body and one in the head" |
| 오디오 | "Audio: microphones and speaker, with a per-robot generated voice" |
| 배터리 | "Battery: removable NP-F550 camera battery, 2600 mAh, around one hour of runtime depending on use" |
| NFC | "NFC: 2 antennas, one in the head and one in the beak" |
| 계산 | "Compute: Rockchip RK3566 with AI accelerator" / "Memory: 1 GB RAM, 32 GB storage" |

FAST FACTS: "Camera, plus LiDAR and two IMUs"

미확정 항목: "Not final yet: camera resolution and field of view, LiDAR range, radio versions and SDK languages, and any age recommendation."

구성 (PRICING AND PACKS):
- "Microduck - $399 - robot, battery, USB-C cable, game controller"
- 추가 팩(Charger, Dev, Accessory) 어디에도 거리 센서는 없다.

확인했지만 없던 것:
- ToF 부품명 (VL53 계열 등) 없음
- 마이크 개수 없음 ("microphones" 복수만)
- 판매 제품 전부에 ToF가 달린다고 직접 쓴 문장은 없음. 기본 사양(KEY SPECIFICATIONS)에 들어 있고 옵션 팩에는 없다.

## Derived Into
- [[01-welcome/_graph/20-workbench/literature/microduck-hardware-spec]]
