---
id: sys-20261130-migration-log
kind: source
status: evergreen
created: 2026-11-30
updated: 2026-12-04
tags: [system, migration]
---

# Migration Log

## Related
- [[AGENTS]]

## 2026-11-30: 01-welcome를 라이프사이클 구조로 전환

참고한 구조: 팀 second-brain 저장소의 하네스 (frontmatter, 라이프사이클 폴더, wikilink, MOC)

| 이전 파일 | 옮긴 곳 |
|-----------|---------|
| `README.md` | `index.md` (MOC), `40-execution/projects/welcome-project.md` |
| `00-hardware.md` | `10-lake/sources/` (원본 스냅샷 2개), `20-workbench/literature/microduck-hardware-spec.md`, `20-workbench/literature/autod-mapd-capabilities.md` |
| `01-sound-detection.md` | `40-execution/projects/sound-detection-design.md`, 결정 노트 |
| `02-go-to-door.md` | `40-execution/projects/go-to-door-design.md`, 결정 노트 |
| `03-greeting-behavior.md` | `40-execution/projects/greeting-behavior-design.md`, 결정 노트 |
| `04-behavior-flow.md` | `40-execution/projects/behavior-flow-design.md`, 결정 노트 |
| `05-data-training-eval.md` | `40-execution/projects/welcome-project.md` (단계 계획, 실사용 평가), `40-execution/runbooks/` |
| `06-sound-training.md` | `20-workbench/literature/pet-detect-pipeline.md`, `40-execution/runbooks/sound-data-recording.md`, `40-execution/runbooks/sound-model-training.md`, `30-knowledge/concepts/` |
| `figs/fig1.png` | `40-execution/assets/fig1-welcome-flow.png` |
| 각 문서의 "정해야 할 것" | `40-execution/tasks/`, `40-execution/decisions/` |

이전 파일은 옮긴 뒤 삭제했다.

## 2026-11-30 (2차): 사람용 층과 에이전트용 층 분리

이유: second-brain 구조는 에이전트가 읽기엔 좋지만 사람이 읽기엔 파일이 너무 잘게 나뉘어 불편했다.

| 변경 | 내용 |
|------|------|
| `01-welcome/{10-lake,20-workbench,30-knowledge,40-execution,index.md}` | `01-welcome/_graph/` 아래로 이동, wikilink 경로 갱신 |
| `40-execution/assets/fig1-welcome-flow.png` | `01-welcome/figs/fig1-welcome-flow.png` |
| 새 사람용 문서 | `README.md`, `01-hardware.md` ~ `06-behavior-flow.md`, `decisions.md`, `tasks.md` (`kind: view`) |
| 규칙 | `AGENTS.md`에 두 층 구조와 동기화 규칙 추가, frontmatter에 `kind: view` 추가 |

## 2026-12-04: 사람용 체크리스트 층(`90-human-todo/`) 추가

이유: 사용자가 직접 해야 할 일을 대목적별로 모아 보고 체크하고 싶어 했다. 에이전트는 그 체크 상태를 읽고 일을 이어가야 한다.

| 변경 | 내용 |
|------|------|
| 새 디렉토리 | `90-human-todo/` (번호 구간: `00` 시스템, `01`~`89` 목표, `90`~`99` 목표를 가로지르는 사람용 모음) |
| 새 kind | `checklist` (`todo-` 접두사). 규칙 [[00-system/conventions/checklist]], 템플릿 [[00-system/templates/checklist-note]] |
| task 필드 | `owner: human \| agent`, `checklist: []` 추가. 01-welcome 작업 노트 10개에 채움 |
| 상태 원본 | 사람 작업의 진행 상태는 체크리스트가 원본, 작업 정의는 `_graph`가 원본 |
| 01-welcome `tasks.md` | 사람 작업 체크박스를 없애고 체크리스트 링크로 바꿈 (체크 상태가 두 군데 생기지 않게) |
| 01-welcome `05-greeting.md` | "고를 것" 체크박스를 체크리스트로 옮김 |

## 2026-12-04: 01-welcome 결정 노트 이름 변경

종소리 신호를 반영하면서 내용이 바뀌어 이름이 맞지 않게 되었다. 둘 다 `proposed`라 새 노트로 대체하지 않고 이름과 내용을 바꿨다.

| 이전 | 이후 |
|------|------|
| `decisions/doorlock-sound-as-primary-signal.md` | `decisions/doorlock-then-bell-entry-signal.md` |
| `decisions/binary-door-model-first.md` | `decisions/three-class-door-model.md` |

## 2026-12-04 (2차): 체크리스트를 세부 행동 단위로 재구성

이유: 항목마다 "왜 / 할 일 / 완료 기준 / 결과"가 이어져 길고 읽기 힘들었다. 사용자가 "주제 → 대목적 → 체크리스트 모음 → 세부 섹션" 구조와 세부 행동 단위 체크를 골랐다.

| 변경 | 내용 |
|------|------|
| 문서 구조 | 주제 → 대목적 인용 → `## 체크리스트`(항목 `###` + 세부 행동 체크박스) → `## 결과` 표 → `## 세부 방법` |
| 상태 판정 | 항목 아래 행동이 모두 체크되면 항목 끝. `- [ ] 완료` 한 줄 규칙은 없앰 |
| frontmatter | `steps: 체크된 행동/전체` 추가 |
| 02 체크리스트 | 접속 준비를 항목 0으로 분리 (항목 6 → 7개) |
| 03 체크리스트 | 검증 세션 정하기를 항목 7 "마무리"로 분리 (항목 6 → 7개) |

## 2026-12-04 (3차): 학습 목표 02-dock 추가

이유: 사용자가 microduck-playground의 MicroDock v3(3D 프린트 충전 dock)를 출력해서 쓰고 싶어 했다. 01-welcome과 목적(충전, 자동 도킹)이 달라 별도 목표로 만들었다.

| 변경 | 내용 |
|------|------|
| 새 디렉토리 | `02-dock/` (사람용 문서 + `_graph/`, 01-welcome과 같은 구조). 그림은 레포 렌더를 커밋 고정 URL로 링크하고 PNG는 복사하지 않음 |
| 새 체크리스트 | `90-human-todo/04-dock-print-and-build.md`, `05-dock-robot-hand-test.md` |
| 연결 | 01-welcome `decide-operating-hours`와 체크리스트 01 방법 1에 dock 링크 추가 |

## 2026-12-04 (4차): `90-human-todo/`를 목표별 폴더로 나눔

이유: 사용자가 체크리스트를 목표(01-welcome, 02-dock)별로 나눠 보고 싶어 했다.

| 이전 | 이후 |
|------|------|
| `90-human-todo/01-welcome-before-robot.md` | `90-human-todo/01-welcome/01-before-robot.md` |
| `90-human-todo/02-welcome-robot-arrival-checks.md` | `90-human-todo/01-welcome/02-robot-arrival-checks.md` |
| `90-human-todo/03-welcome-record-door-sounds.md` | `90-human-todo/01-welcome/03-record-door-sounds.md` |
| `90-human-todo/04-dock-print-and-build.md` | `90-human-todo/02-dock/01-print-and-build.md` |
| `90-human-todo/05-dock-robot-hand-test.md` | `90-human-todo/02-dock/02-robot-hand-test.md` |

- 파일 번호는 목표 안에서 하는 순서로 바꿨다 (전에는 목표를 가로질러 한 줄). 체크리스트 `id`는 그대로 둬서 `depends_on`은 바뀌지 않는다.
- 모든 wikilink와 상대 링크를 새 경로로 고쳤다. 위 기록들의 옛 파일 이름은 당시 기록이라 그대로 둔다.
- 규칙 갱신: [[00-system/conventions/checklist]] "위치와 이름", [[AGENTS]] 구조도, [[00-system/conventions/frontmatter]] 위치.

