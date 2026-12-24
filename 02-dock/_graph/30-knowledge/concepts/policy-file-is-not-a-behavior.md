---
id: kb-20261204-policy-file-is-not-a-behavior
kind: permanent
status: evergreen
created: 2026-12-04
updated: 2026-12-24
aliases: [정책 파일은 행동이 아니다]
evidence:
  - "[[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]"
tags: [policy, robot, integration]
---

# 정책 파일(ONNX)이 있다고 로봇이 그 행동을 하지는 않는다

학습된 정책은 "관측 → 관절 목표" 함수 하나다. 로봇이 실제로 그 행동을 하려면 다음이 따로 필요하다.

1. **관측 만들기**: 학습 때와 같은 순서, 단위, 명령 칸. 명령 칸에 무엇을 넣는지 (속도, 신호)
2. **언제 켜고 끌지**: 시작 조건, 다른 정책에서 넘겨받기 (예: 앉기 → 엉덩이 이동), 멈출 조건 (예: 충전으로 배터리 전압이 오름)
3. **앞뒤 동작**: 목표 찾기, 접근, 끝난 뒤 할 일
4. **안전**: 모터 한계, 넘어짐 처리, 비상 정지, 패드 양보
5. **실물 차이 확인**: 바닥 마찰, 지연, 외부 힘 (자석 등)이 학습 범위 안인가

시뮬레이션 결과가 "90/90"이어도 2~5가 시뮬레이션 스크립트로만 있으면 로봇에서는 아무 일도 일어나지 않는다.

5번의 실제 예: MicroDock 이탈 정책 1판은 실제 dock에서 자석에 붙은 채 못 나왔고, 더 강한 자석과 서보 전류 제한을 학습에 넣은 2판이 나왔다.

## Related
- [[02-dock/_graph/20-workbench/literature/microdock-autodock-status]]
- [[01-welcome/_graph/40-execution/decisions/welcome-as-autod-state]]
