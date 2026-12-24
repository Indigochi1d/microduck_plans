---
id: lit-20261204-microdock-v3-build
kind: literature
status: distilled
created: 2026-12-04
updated: 2026-12-24
tags: [dock, hardware, 3d-print]
claims:
  - MicroDock v3는 출력 부품 6개(+선택 시험판 1개)와 필라멘트 핀 2개로 되어 있고, 나사와 접착제가 없다.
  - 사야 할 것은 자석 USB-C 어댑터, 90° 가로형 꺾임 어댑터, 얇은 USB-C 케이블, 충전기뿐이다.
  - 덮개 안쪽은 Auravale 자석 어댑터와 goobay 74441 치수에 맞춰져 있어 다른 제품은 안 맞을 수 있다.
  - 가장 까다로운 출력은 0.4mm 판이 들어간 스프링 부품(판 4)이다.
  - 로봇 포트 위치는 사진으로 추정한 값이라 실물로 재야 한다.
questions:
  - 한국에서 Auravale 어댑터와 goobay 74441을 어디서 살 수 있나? (레포의 나라별 구매 안내에 한국 없음, 직구가 기본. 2026-12-24)
  - Bambu P1S가 아닌 프린터에서 판 4의 0.4mm 판이 제대로 나오나?
  - 받을 로봇의 USB-C 포트 높이와 껍데기 홈 폭이 추정값(4.5mm, 12mm)과 맞나?
---

# MicroDock v3 만들기 (해석)

## Derived From
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-04]]
- [[02-dock/_graph/10-lake/sources/microduck-playground-microdock-2026-12-24]]: 출력 파일 변경 없음, 구매처 갱신

## Related
- [[02-dock/_graph/index]]
- [[02-dock/_graph/40-execution/runbooks/dock-printing]]
- [[02-dock/_graph/40-execution/runbooks/dock-assembly]]

## Key Points

### 구성
| 부품 | 역할 |
|------|------|
| 바닥판 | 계란을 꽂는 소켓. 벽에 붙여 테이프로 고정 |
| 앞판 | 계란 앞면. 태그 홈, 덮개 팔이 지나는 창, 기둥 돌기 |
| 돔 | 계란 뒷면. 스프링 부품을 숨김 |
| 스프링 부품 | 기둥 → 리프트 판 2장(위아래) → 매다는 판 4장(좌우) → 받침틀 |
| 덮개 | 로봇 등에 올라타는 부분. 벌어진 옆벽, 자석 어댑터 + 꺾임 어댑터 + 케이블 플러그 묶음과 클립 |
| 태그 | AprilTag. 로봇이 dock을 찾는 표식 |
| 핀 2개 | 1.75mm 필라멘트 약 4cm. 기둥과 덮개 팔 고정. 이미 단단하면 생략 가능 |

### 동작 원리
- 덮개는 위로 15mm, 좌우로 16mm까지 떠서 로봇 등에 맞춰 따라간다. 앞뒤(계란 쪽)로는 거의 안 움직여서 미는 힘과 자석이 당기는 힘을 계란 몸체가 받는다.
- 덮개 옆벽이 로봇을 가운데로 모으고, 어댑터 둘레의 경사면이 마지막 1mm를 안내하며, 자석이 붙인다.
- 충전은 로봇 자신의 USB-C 포트로 한다. 별도 배터리 접점이 없다. → 로봇이 USB-C로 충전돼야만 의미가 있다 ([[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]).

### 출력과 구매
- 판별 설정, 시간, 재료는 원문 표. 판 1~6 약 9시간 15분, 365 g.
- 시험판(판 7)으로 산 어댑터가 덮개에 맞는지 먼저 확인할 수 있다.
- 케이블은 dock 쪽만 USB-C면 되고, 플러그 폭 12.3mm, 두께 6.4mm 이하. 굵거나 뻣뻣하면 떠 있는 덮개를 밀어서 안 좋다. 설명서 2쪽에 1:1 플러그 검사가 있다.

## Interpretation
- 로봇 없이 할 수 있는 일(출력, 조립, 덮개 움직임 확인, 자석-케이블 경로로 휴대폰 충전 시험)과 로봇이 와야 할 일(포트 실측, 손 도킹)을 나눌 수 있다.
- 구매 부품은 유럽 아마존 링크뿐이라 배송이 길다. 로봇이 USB-C로 충전되는지 모르는 상태에서 사면 쓸모없어질 위험이 있지만 부품값은 작다(약 €15~20 + 케이블). 다만 배송비가 더 클 수 있다 (안내의 일본 예: 약 €36).
- 출력 대행을 쓰면 판 4는 "PLA, 0.4mm 노즐, Arachne, 서포트 없음, 눕혀서"를 반드시 지정해야 한다.

## Promotion Candidates
- 재사용 개념: 없음 (dock 고유)
- 열린 질문: 위 questions
