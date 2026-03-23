---
name: todo-update
description: Slack과 Notion 미팅 노트를 읽고 Notion Todo List를 자동 업데이트한다. 사용자가 todo 업데이트, todo list 갱신, /todo-update를 요청할 때 사용.
---

아래 프로세스를 수행해서 Notion Todo List를 업데이트해줘.

## 기본 설정
- **업데이트 기준일**: 오늘 ($CURRENT_DATE)
- **수집 기간**: 오늘 기준 이전 3일 ~ 오늘
- **Notion DB URL**: https://www.notion.so/devsisters/1adde3da895680eab149cddc751fb405?v=1adde3da89568051ab1a000c80027b46
- **Notion data_source_id**: `1adde3da-8956-80cf-bd09-000b5b1aedb6`
- **Slack user_id**: `U08FXESU5V3` (kyunghwa.jung)

## 수행 순서

### 1단계: 기존 Notion Todo 항목 조회
아래 쿼리로 기존 항목 전체를 조회해서 완료 항목과 미완료 항목 제목을 파악한다.

```sql
SELECT "작업 이름", "상태" FROM "collection://1adde3da-8956-80cf-bd09-000b5b1aedb6"
```

- **완료** 상태 항목: 동일하거나 유사한 내용은 새로 추가하지 않음
- **미완료** 항목: 중복 추가 방지

### 2단계: Slack 메시지 수집
기간(오늘-3일 ~ 오늘)에 해당하는 메시지 검색:
- 보낸 메시지: `from:kyunghwa.jung after:YYYY-MM-DD before:YYYY-MM-DD`
- 받은 메시지: `to:<@U08FXESU5V3> after:YYYY-MM-DD before:YYYY-MM-DD`

업무 관련 액션 아이템, 팔로업 필요 항목, 마감 일정 등을 추출한다.

**수집 제외 대상** (아래 소스에서 온 메시지는 Todo 생성 대상에서 제외):
- **AppsFlyer Agent Hub** (Slack user_id: `U09V739RVDW`) — 자동 발송되는 주간 성과 보고서 DM은 제외. 해당 보고서의 이슈/액션 아이템은 별도로 직접 판단 후 수동 추가.

### 3단계: Notion 미팅 노트 수집
`notion-query-meeting-notes` 도구를 사용해 기간 내 미팅 노트를 조회하고,
각 미팅에서 액션 아이템 및 팔로업 필요 항목을 추출한다.

### 4단계: 신규 Todo 항목 생성
아래 규칙을 반드시 준수:
- **완료 항목과 동일하거나 유사한 내용은 추가하지 않음**
- **기존 미완료 항목과 중복되는 내용은 추가하지 않음**
- 새로운 항목만 `notion-create-pages`로 Notion DB에 추가

**Notion DB 스키마** (data_source_id: `1adde3da-8956-80cf-bd09-000b5b1aedb6`):
- `작업 이름` (title): 할일 제목
- `상태` (select): `시작 전` / `진행 중` / `실패` / `완료`
- `우선순위` (select): `높음` / `보통` / `낮음`
- `마감일` (date): `date:마감일:start` 형식, `date:마감일:is_datetime: 0`
- `작업 유형` (multi_select): `팀 업무` / `인사업무` / `경영진` / `기타` / `사내 커뮤니케이션`
- `노력 수준` (select): `작게` / `보통` / `크게`

**페이지 본문 (content) 필수 기입**:
각 Todo 항목을 생성할 때 반드시 `content` 필드에 해당 항목의 출처 정보를 아래 형식으로 작성한다.

```
## 생성 근거

- **출처**: [Slack / Notion 미팅 노트] — [채널명 또는 미팅 제목]
- **날짜**: YYYY-MM-DD
- **원문 요약**: [해당 항목을 생성하게 된 메시지 또는 액션 아이템 원문 (1~3줄 이내)]
```

예시:
```
## 생성 근거

- **출처**: Notion 미팅 노트 — Liftoff 미팅
- **날짜**: 2026-03-18
- **원문 요약**: "API 설정 진행 (코스트 정보 연동)" — 런칭 전 Liftoff 코스트 API 연동 필요, 미팅 중 직접 액션 아이템으로 언급됨
```

**우선순위 기준**:
- `높음`: 마감 임박, 외부 협업, 예산/보고 관련
- `보통`: 내부 팔로업, 자료 준비, 일정 조율
- `낮음`: 참고/검토 사항, 장기 과제

### 5단계: 결과 요약 보고
- 새로 추가된 항목 목록
- 완료/중복으로 제외된 항목 (있을 경우)
을 간략히 요약해서 알려준다.
