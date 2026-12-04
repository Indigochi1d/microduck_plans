---
id: sys-20261130-agents
kind: source
status: evergreen
created: 2026-11-30
updated: 2026-11-30
tags: [system, rules]
---

# AGENTS.md - microduck 학습 계획

## Mission
이 저장소는 microduck(Pollen Robotics)을 내 입맛대로 학습시키기 위한 **계획만** 담는다.
코드는 두지 않고 Markdown으로만 구성한다. 예외는 그림 PNG뿐이다.

## 세 개의 층

각 목표 디렉토리는 **사람이 읽는 층**과 **에이전트가 관리하는 층(`_graph/`)**으로 나뉜다.
사람이 직접 할 일은 목표를 가로질러 **사람용 체크리스트 층(`90-human-todo/`)**에 모은다.

```
microduck_plans/
  README.md               저장소 소개 (무엇을 위한 곳, 구성)
  AGENTS.md               이 규칙
  00-system/              _graph의 frontmatter 규칙, 상태 규칙, 템플릿
  NN-<goal>/              학습 목표 하나 (예: 01-welcome). NN은 01~89
    README.md             사람용 시작점: 목표, 그림, 현재 상태, 읽는 순서
    01-...md ~ 0N-...md   사람용 본문. 번호 순서대로 읽는다
    decisions.md          사람용 결정 목록 (제안 / 확정)
    tasks.md              할 일 개요 (체크박스 없음, 사람 일은 90-human-todo로 링크)
    figs/                 그림 PNG
    _graph/               에이전트용 지식 그래프
      index.md            MOC + 상태 보드
      10-lake/            원문: 사용자 요청, 레포/웹 스냅샷
      20-workbench/       해석 노트
      30-knowledge/       재사용 개념
      40-execution/       프로젝트, 결정, 작업, runbook
  90-human-todo/          사람이 할 일 체크리스트 (모든 목표를 한곳에)
    README.md             체크리스트 목록과 진행률 (목표별)
    NN-<goal>/            목표 하나 = 폴더 하나 (예: 01-welcome)
      NN-<objective>.md   대목적 하나 = 체크리스트 하나. NN은 그 목표 안에서 하는 순서
```

번호 구간: `00` 시스템, `01`~`89` 학습 목표, `90`~`99` 목표를 가로지르는 사람용 모음.

### 사람용 층
- 위에서 아래로 읽히는 긴 문서. 한 주제를 한 파일에 모은다.
- 링크는 일반 Markdown 상대 링크(`[설계](04-go-to-door.md)`)를 쓴다. 어떤 뷰어에서도 클릭된다.
- frontmatter는 짧게 쓴다 (`kind: view`). 본문 맨 끝에 `## 근거`로 `_graph` 노트를 링크한다.
- 사람에게 필요 없는 메타 정보(id 규칙, 상태 전이 등)는 쓰지 않는다.

### 에이전트용 층 (`_graph/`)
- second-brain 하네스 형식: 한 파일 한 책임, frontmatter, wikilink, 상태 관리.
- 규칙: [[00-system/conventions/frontmatter]], [[00-system/conventions/lifecycle]]
- wikilink는 저장소 루트 기준 경로를 쓴다. 예: `[[01-welcome/_graph/40-execution/projects/welcome-project]]`

### 사람용 체크리스트 층 (`90-human-todo/`)
- 주제 → 대목적 → 체크리스트(항목마다 세부 행동 체크박스) → 결과 표 → 세부 방법 순서. 체크박스는 체크리스트에만 둔다.
- 사람이 하는 작업 노트(`owner: human`)는 반드시 체크리스트 항목 하나 이상과 짝을 이룬다.
- 규칙: [[00-system/conventions/checklist]]

## 동기화 규칙 (중요)

**사실, 결정, 작업 상태의 원본은 `_graph`다. 사람용 문서는 그 뷰다.**

1. 무언가 바뀌면 먼저 `_graph`의 해당 노트를 고친다 (frontmatter `updated`, 상태 포함).
2. 같은 변경을 그 노트를 근거로 쓰는 사람용 문서에 반영한다. 사람용 문서 끝 `## 근거` 목록으로 어떤 문서인지 찾는다.
3. 결정이나 작업 상태가 바뀌면 `_graph/index.md` 상태 보드와 `decisions.md` 또는 `tasks.md`를 함께 고친다.
4. 사용자가 사람용 문서를 직접 고쳤으면, 그 내용을 `_graph`에 거꾸로 반영한다.

5. **세션을 시작하면 먼저 `90-human-todo/`를 읽는다.** 새로 체크된 행동과 결과 표를 짝지은 작업 노트에 반영하고, 상태 보드, `tasks.md`, 체크리스트 `progress`를 고친다 ([[00-system/conventions/checklist]] "에이전트 동기화 절차").
6. 사람에게 새 일이 생기면 작업 노트(`owner: human`)를 만들고 체크리스트 항목을 함께 만든다. 목표 디렉토리의 `tasks.md`에는 체크박스를 두지 않고 체크리스트로 링크한다.

두 층이 서로 다르면 `_graph`를 기준으로 맞추되, 사용자가 직접 고친 사람용 문서가 더 최신이면 그쪽을 따른다.
**예외: 사람이 하는 일의 진행 상태(체크, 결과 칸)는 체크리스트가 원본이다.**

## 공통 규칙
- 결정은 사용자가 확정해야 `accepted`(사람용: "확정")가 된다. 에이전트가 제안한 결정은 `proposed`("제안")로 만든다.
- 작업은 완료 조건을 모두 만족할 때만 닫는다.
- 외부 자료(레포, 웹)는 URL과 확인 시점(커밋 해시, 날짜)을 `_graph/10-lake/sources/`에 남긴다.
- 개인 로컬 절대경로(`/Users/...`)는 쓰지 않는다.
- 그림은 목표 디렉토리의 `figs/`에 PNG로 둔다. SVG 원본과 검사 스크립트는 저장소에 넣지 않는다.
- 구조를 바꾸면 [[00-system/conventions/migration-log]]에 기록한다.
