---
id: sys-20261130-lifecycle
kind: source
status: evergreen
created: 2026-11-30
updated: 2026-12-04
tags: [system, lifecycle, status]
---

# Lifecycle and Status

## Related
- [[AGENTS]]
- [[00-system/conventions/frontmatter]]
- [[00-system/conventions/checklist]]

## status 값

| status | 뜻 |
|--------|-----|
| `raw` | 수집만 끝남. 아직 읽고 정리하지 않음 |
| `distilled` | 해석과 요약이 끝남 |
| `evergreen` | 오래 재사용할 수 있는 지식 |
| `active` | 진행 중인 프로젝트, 결정, 작업 |
| `closed` | 끝난 작업, 확정되어 더 바뀌지 않는 결정 |
| `archived` | 기록 보존용. 더 이상 참고하지 않음 (예: 대체된 결정) |

## kind별 상태 전이

```
capture / source   raw ──(literature로 정리)──▶ distilled
literature         distilled ──(내용이 낡음)──▶ archived
permanent          evergreen ──(틀린 것으로 밝혀짐)──▶ archived
project            active ──(목표 달성 또는 중단)──▶ closed
decision           active + proposed ──(사용자 확정)──▶ active + accepted
                   accepted ──(새 결정으로 대체)──▶ archived + superseded
                   proposed ──(채택 안 함)──▶ archived + rejected
task               active ──(Done Criteria 충족)──▶ closed
checklist          active ──(모든 항목 `완료` 체크)──▶ closed
runbook            active ──(절차가 바뀌어 새 runbook으로 대체)──▶ archived
```

## 규칙
- **결정은 사용자가 확정해야 `accepted`가 된다.** 에이전트가 제안한 결정은 `proposed`로 만든다.
- **작업은 Done Criteria를 모두 만족할 때만 `closed`가 된다.** 닫을 때 본문 `## Result`에 결과와 근거를 적는다.
- 작업 결과로 사실이 새로 확인되면 관련 literature나 project 노트도 함께 고치고 `updated`를 갱신한다.
- **사람이 하는 작업(`owner: human`)의 진행 상태는 `90-human-todo/` 체크리스트가 원본이다.** 에이전트는 세션 시작 때 체크리스트를 읽고 작업 노트에 반영한다 ([[00-system/conventions/checklist]] "에이전트 동기화 절차").
- 외부 레포를 다시 확인하면 새 source 스냅샷을 만들고, 이전 스냅샷은 지우지 않는다.

## 목표(goal)별 상태 확인
각 목표의 `index.md`에 다음 표를 유지한다.
- 열린 결정 (`decision_status: proposed`)
- 열린 작업 (`kind: task`, `status: active`)과 막힌 이유 (`blocked_by`), 누가 하는지 (`owner`), 사람 작업이면 체크리스트
