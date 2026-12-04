# Microduck plans
<img src="pics/microduck_thought_graph.png" width="500" height="500" alt="microduck 지식 그래프">

Pollen Robotics의 두 발 로봇 **microduck**을 내 입맛대로 학습시키기 위한 **계획 저장소**다.
코드는 두지 않는다. Markdown(과 그림 PNG)만 두고, **Obsidian vault**로 열어 **second-brain**처럼 쓴다.
노트는 frontmatter와 상태값을 가지고, wikilink로 서로 이어진다. Claude가 이 그래프를 관리하고 나는 읽고 체크한다. 아래의 구성은 필요에 따라 최신화된다.

## 구성

```
00-system/        규칙과 템플릿 (frontmatter, 상태 전이, 체크리스트 형식)
01-welcome/       학습 목표 하나. 01~89번이 목표 자리
02-dock/          충전 dock 목표 (같은 구조)
  README.md …     사람용 문서: 위에서 아래로 읽는 설명
  _graph/         에이전트용 지식 그래프 (사실, 결정, 작업 상태의 원본)
    10-lake/        원문: 내 요청, 레포·웹 스냅샷
    20-workbench/   원문을 읽고 정리한 해석
    30-knowledge/   다른 목표에도 쓸 개념
    40-execution/   설계, 결정, 작업, 실행 절차(runbook)
90-human-todo/    내가 할 일 체크리스트 (목표별 폴더: 01-welcome/, 02-dock/)
AGENTS.md         에이전트 작업 규칙
```

| 층 | 누가 | 역할 |
|----|------|------|
| 사람용 문서 | 내가 읽음 | 목표마다 한 주제를 한 파일에 모은 설명 |
| `_graph/` | Claude가 관리 | 한 파일 한 책임. 결정은 `proposed → accepted`, 작업은 `active → closed` |
| `90-human-todo/` | 내가 체크 | 주제 → 대목적 → 세부 행동 체크리스트 → 결과 표 → 세부 방법 |

내가 체크하면 Claude가 다음 세션에 읽어 `_graph`에 반영하고 다음 일을 정한다.

## 어디서 시작하나

- **할 일 보기**: [90-human-todo/](90-human-todo/README.md)
- **목표 이해하기**: [01-welcome](01-welcome/README.md) (현관 도어락과 문 종소리를 듣고 마중 나가기)
- **규칙**: [AGENTS.md](AGENTS.md), [00-system](00-system/index.md)

## 목표

| # | 목표 | 상태 |
|---|------|------|
| 01 | [welcome](01-welcome/README.md): 현관 출입 소리를 듣고 현관으로 가서 반기기 | 계획 단계, 로봇 배송 대기 (2026 크리스마스 전) |
| 02 | [dock](02-dock/README.md): 3D 프린트 충전 dock을 만들고, 스스로 충전하러 가기 | 계획 단계, 출력 방법 결정 대기 |
