---
id: sys-20261204-checklist
kind: source
status: evergreen
created: 2026-12-04
updated: 2026-12-04
tags: [system, checklist, human-todo]
---

# 사람용 체크리스트 (`90-human-todo/`) 규칙

## Related
- [[AGENTS]]
- [[00-system/conventions/frontmatter]]
- [[00-system/conventions/lifecycle]]
- [[00-system/templates/checklist-note]]

## 왜 있나
사람이 직접 해야 하는 일(측정, 녹음, 취향 결정, 결정 확정)은 여러 목표의 `_graph` 작업 노트에 흩어져 있다. 사용자는 한곳에서 "무엇을, 어떤 순서로, 정확히 어떻게" 할지 보고 체크하고 싶어 한다. 에이전트는 그 체크 상태를 읽고 다음 일을 정한다.

## 위치와 이름

```
90-human-todo/
  README.md                          전체 목록과 진행률 (kind: view)
  NN-<goal-slug>-<objective-slug>.md 대목적 하나 = 체크리스트 하나 (kind: checklist)
```

- 저장소 번호 구간: `00` 시스템, `01`~`89` 학습 목표, `90`~`99` 목표를 가로지르는 사람용 모음.
- 파일 번호 `NN`은 **하는 순서**다. 목표가 달라도 한 줄로 이어서 번호를 붙인다.
- 파일 이름에 목표 이름을 넣는다. 예: `03-welcome-record-door-sounds.md`

## 문서 구조

| 부분 | 내용 |
|------|------|
| frontmatter | 아래 필드 |
| `## 대목적` | 이 체크리스트를 다 하면 무엇이 되는가, 한두 문장 |
| `## 시작 전에` | 필요한 물건, 먼저 끝나 있어야 할 체크리스트 |
| `## 한눈에 보기` | 항목 이름 목록. **체크박스를 두지 않는다** (상태가 두 군데 생기지 않게) |
| `## N. <항목>` | 항목 하나. 아래 형식 |
| `## 근거` | 작업 노트, runbook 링크 |

항목 형식:

```markdown
## 1. 켜둘 시간 정하기 🔴

- [ ] 완료

**왜**: 한두 문장.

**할 일**
1. 정확한 행동. 명령이 있으면 코드 블록으로.
2. ...

**완료 기준**: 무엇이 되면 끝인가.

**결과 적는 곳**
- 측정값이나 선택: 

작업 노트: [survey-home-layout](../01-welcome/_graph/40-execution/tasks/survey-home-layout.md)
```

- `- [ ] 완료`는 항목마다 **딱 하나**다. 에이전트는 이 줄만 상태로 읽는다.
- 할 일 안의 세부 단계에는 체크박스를 쓰지 않는다 (번호 목록).
- 우선순위 표시: 🔴 꼭 먼저 · 🟠 보통 · ⚪ 나중
- 링크는 사람용 층 규칙대로 일반 Markdown 상대 링크를 쓴다.

## frontmatter

```yaml
---
id: todo-YYYYMMDD-<slug>
kind: checklist
status: active            # active | closed
created: YYYY-MM-DD
updated: YYYY-MM-DD
goal: 01-welcome
objective: "<대목적 한 문장>"
when: "지금" | "로봇 도착 후" | ...   # 언제 시작할 수 있나
depends_on: []            # 먼저 끝나야 하는 체크리스트 id
progress: 0/5             # 완료 항목 / 전체 항목 (에이전트가 갱신)
tasks: []                 # 이 체크리스트가 다루는 _graph 작업 노트 wikilink
tags: []
---
```

## 작업 노트와의 연결

- 사람이 실행하는 작업 노트는 frontmatter에 `owner: human`과 `checklist: ["[[90-human-todo/...]]"]`를 둔다.
- 체크리스트 항목 끝의 "작업 노트" 링크로 항목과 작업 노트를 짝짓는다. 작업 노트 하나가 두 체크리스트에 나뉠 수 있다 (예: 로봇 없이 할 부분 / 로봇이 와야 할 부분).
- 결정 확정처럼 작업 노트가 없는 항목은 링크를 `decisions.md`나 결정 노트로 건다.

## 상태의 원본

| 무엇 | 원본 |
|------|------|
| 사람이 하는 일의 진행 (`완료` 체크, 결과 칸) | **체크리스트** |
| 작업의 정의 (왜, 완료 조건, 막힌 이유) | `_graph` 작업 노트 |
| 결정 상태 | `_graph` 결정 노트 (사용자가 체크리스트나 `decisions.md`에서 확정을 표시하면 반영) |

이것은 [[AGENTS]] 동기화 규칙 4("사용자가 사람용 문서를 직접 고쳤으면 `_graph`에 거꾸로 반영")를 체크리스트에 맞게 구체화한 것이다.

## 에이전트 동기화 절차

**언제**: 세션을 시작할 때, 사용자가 "체크했어", "했어" 같은 말을 할 때, 작업을 고르기 전에.

1. `90-human-todo/*.md`(README 제외)를 읽고 항목마다 `완료` 체크와 결과 칸을 본다.
2. 새로 체크된 항목:
   - 결과 칸 내용을 짝지은 작업 노트의 `## Result`에 옮긴다 (날짜, "체크리스트에서").
   - 작업 노트의 Done Criteria 중 충족된 것을 체크한다. 모두 충족이면 `status: closed`.
   - 결과로 사실이 바뀌면 literature, project, runbook 노트와 그 뷰 문서를 고친다.
   - `_graph/index.md` 상태 보드와 목표의 `tasks.md`를 고친다.
3. 체크는 안 됐지만 결과 칸이 채워진 항목: 진행 중으로 보고 작업 노트 `## Result`에 메모만 남긴다.
4. 체크리스트 frontmatter `progress`와 `updated`, `90-human-todo/README.md` 진행률을 고친다. 모든 항목이 끝나면 `status: closed`.
5. 사용자가 대화로 "했다"고 알려 주면 에이전트가 `완료`를 체크하고, 결과 칸에 "(대화로 전달, YYYY-MM-DD)"를 붙인다.
6. 에이전트는 사용자가 하지 않은 항목을 임의로 체크하지 않는다. 결과가 완료 기준에 못 미치면 체크를 풀지 말고 사용자에게 무엇이 부족한지 말한다.

## 새 사람 작업이 생길 때
1. `_graph`에 작업 노트를 만들고 `owner: human`, `checklist`를 채운다.
2. 대목적이 같은 체크리스트가 있으면 항목을 추가하고, 없으면 새 체크리스트를 만든다.
3. `progress`, README 목록, `tasks.md`, 상태 보드를 함께 고친다.
