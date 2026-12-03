---
id: sys-20261130-migration-log
kind: source
status: evergreen
created: 2026-11-30
updated: 2026-11-30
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
