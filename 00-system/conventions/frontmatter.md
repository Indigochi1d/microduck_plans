---
id: sys-20261130-frontmatter
kind: source
status: evergreen
created: 2026-11-30
updated: 2026-12-04
tags: [system, frontmatter]
---

# Frontmatter Convention

## Related
- [[AGENTS]]
- [[00-system/conventions/lifecycle]]

## 필수 필드

```yaml
---
id: <prefix>-YYYYMMDD-<slug>
kind: capture | source | literature | permanent | map | project | decision | task | runbook | view | checklist
status: raw | distilled | evergreen | active | closed | archived
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags: []
---
```

## kind별 id 접두사와 위치

위치는 `NN-<goal>/_graph/` 기준이다 (view, checklist 제외).

| kind | 접두사 | 위치 | 용도 |
|------|--------|------|------|
| capture | `cap-` | `10-lake/captures/` | 사용자 요청, 대화 원문 |
| source | `src-` (시스템 문서는 `sys-`) | `10-lake/sources/` | 레포, 웹 조사 원본 스냅샷 |
| literature | `lit-` | `20-workbench/literature/` | 원문을 읽고 정리한 해석 노트 |
| permanent | `kb-` | `30-knowledge/concepts/` | 재사용할 개념, 원리 하나 |
| map | `moc-` | `index.md` | 목표의 탐색 허브 |
| project | `prj-` | `40-execution/projects/` | 목표 허브, 구성 요소 설계 |
| decision | `dec-` | `40-execution/decisions/` | 설계 결정 하나 |
| task | `task-` | `40-execution/tasks/` | 할 일 하나 |
| runbook | `rb-` | `40-execution/runbooks/` | 재현 가능한 실행 절차 |
| view | `view-` | 목표 디렉토리 최상위 (`_graph` 밖), `90-human-todo/README.md` | 사람이 읽는 문서. `_graph` 노트의 뷰 |
| checklist | `todo-` | `90-human-todo/NN-<goal>/` | 사람이 할 일 체크리스트. 대목적 하나에 하나. 규칙: [[00-system/conventions/checklist]] |

## kind별 추가 필드

| kind | 필드 |
|------|------|
| capture | `captured_from: chat \| repo \| web`, `captured_at` |
| source | `captured_from`, `captured_at`, `source_url`, `source_rev` (커밋 해시) |
| literature | `claims: []`, `questions: []` |
| permanent | `aliases: []`, `evidence: []` |
| project | `goal`, `component` (구성 요소 설계일 때) |
| decision | `decision_status: proposed \| accepted \| superseded \| rejected`, `goal` |
| task | `goal`, `priority: p1 \| p2 \| p3`, `blocked_by: []`, `due`, `owner: human \| agent`, `checklist: []` (owner가 human이면 필수) |
| checklist | `goal`, `objective`, `when`, `depends_on: []`, `progress: 끝난 항목/전체`, `steps: 체크된 행동/전체`, `tasks: []` |
| runbook | `goal` |

`goal`은 목표 디렉토리 이름이다. 예: `01-welcome`

## 본문 섹션 규칙

| kind | 반드시 채울 섹션 |
|------|------------------|
| capture, source | `## Summary` |
| literature | `## Derived From` 또는 `## Sources` |
| permanent | `## Related` 또는 `## MOC` |
| project, decision, task, runbook | `## Related` (관련 지식이나 프로젝트 최소 1개) |
| view | `## 근거` (이 문서가 근거로 삼는 `_graph` 노트) |
| checklist | 대목적 인용, `## 체크리스트` (항목 `###` + 세부 행동 체크박스), `## 결과`, `## 세부 방법`, `## 근거` |

- 노트는 고립 상태로 두지 않는다. 만들 때부터 최소 1개의 다른 노트와 연결한다.
- `updated`는 내용이 실제로 바뀔 때만 갱신한다.
