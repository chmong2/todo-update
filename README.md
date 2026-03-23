# Todo Update Skill

Claude Code용 커스텀 스킬로, Slack 메시지, Gmail 이메일, Notion 미팅 노트를 자동으로 수집하여 Notion Todo List를 업데이트합니다.

## 기능

- **Slack 메시지 수집**: 최근 3일간의 업무 관련 메시지에서 액션 아이템 추출
- **Gmail 이메일 수집**: 최근 3일간의 업무 관련 이메일에서 액션 아이템 추출
- **Notion 미팅 노트 분석**: 미팅 노트에서 팔로업 필요 항목 추출
- **자동 Todo 생성**: 중복 방지 로직을 적용하여 Notion DB에 새로운 할일 항목 자동 생성
- **출처 추적**: 각 Todo 항목에 생성 근거와 출처 정보 자동 기록

## 설치 방법

1. 이 저장소를 클론합니다:
```bash
git clone https://github.com/chmong2/todo-update.git
```

2. Claude Code 스킬 디렉토리로 이동:
```bash
cd ~/.claude/skills/
```

3. 스킬을 심볼릭 링크로 연결하거나 디렉토리를 복사합니다:
```bash
# 심볼릭 링크 방식 (권장)
ln -s /path/to/cloned/todo-update ./todo-update

# 또는 복사 방식
cp -r /path/to/cloned/todo-update ./todo-update
```

## 사용 방법

Claude Code에서 다음과 같이 실행:

```
/todo-update
```

또는

```
todo 업데이트해줘
```

## 설정

`SKILL.md` 파일에서 다음 정보를 본인의 환경에 맞게 수정하세요:

- **Notion DB URL**: 본인의 Notion Todo Database URL
- **Notion data_source_id**: Notion DB의 고유 ID
- **Slack user_id**: 본인의 Slack 사용자 ID
- **Gmail 계정**: 본인의 Gmail/Google Workspace 이메일 주소

## 요구사항

- Claude Code CLI
- Claude 공식 커넥터 연결 (claude.ai에서 설정):
  - **Notion 커넥터** — 데이터베이스 쿼리 및 페이지 생성
  - **Slack 커넥터** — 메시지 검색 및 조회
  - **Gmail 커넥터** — 이메일 검색 및 조회 (Google OAuth)

## 작동 방식

1. 기존 Notion Todo 항목 조회 (완료/미완료 상태 파악)
2. 최근 3일간 Slack 메시지 수집
3. 최근 3일간 Gmail 이메일 수집
4. Notion 미팅 노트에서 액션 아이템 추출
5. 중복 방지 로직 적용 후 신규 Todo 항목 생성
6. 결과 요약 보고

## 생성되는 Todo 항목 정보

각 Todo 항목에는 다음 정보가 포함됩니다:

- **작업 이름**: 할일 제목
- **상태**: 시작 전 / 진행 중 / 실패 / 완료
- **우선순위**: 높음 / 보통 / 낮음 (마감 임박도, 협업 여부 등 고려)
- **마감일**: 필요시 설정
- **작업 유형**: 팀 업무 / 인사업무 / 경영진 / 기타 / 사내 커뮤니케이션
- **노력 수준**: 작게 / 보통 / 크게
- **생성 근거**: 출처, 날짜, 원문 요약

## 라이센스

MIT

## 기여

이슈나 PR은 언제나 환영합니다!
