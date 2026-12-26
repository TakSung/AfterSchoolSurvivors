# AI 도구 공통 가이드

이 디렉터리는 Claude Code, Gemini CLI, Cursor 및 GitHub Copilot 등 AI 개발 도구가 공유하는 프로젝트 지침의 기준 위치입니다.

## 공통 규칙

- [코드 컨벤션](./rules/code-convention-rule.md)
- [단위 테스트 규칙](./rules/unit-test-rule.md)
- [AI 주석 가이드](./rules/AI_COMMENT_GUIDELINES.md)
- [Repository 코드 규칙](./rules/repository-code.md)

## 공통 명령

반복 작업을 위한 프롬프트는 [commands/](./commands/)에 둡니다. 도구별 명령어 디렉터리(`.claude/commands/`, `.gemini/commands/`)에는 각 도구의 명령 탐색 규칙에 필요한 파일을 유지합니다.

## 도구별 설정을 유지하는 이유

각 도구는 규칙·명령·설정 파일을 탐색하는 경로와 형식이 다릅니다. 따라서 공통 규칙을 한 곳에서 관리하되, 도구가 자동으로 읽어야 하는 어댑터 파일은 삭제하지 않습니다. 일부 도구별 규칙 파일은 기존 호환성이나 도구별 차이를 위해 남겨 둡니다.

## 변경 원칙

1. 공통 규칙을 변경하면 관련 도구별 사본과 참조 문서의 동기화 여부를 확인합니다.
2. 도구 전용 설정(JSON 등)은 해당 도구의 스키마를 유지합니다.
3. 실제로 동일한 파일 해시를 가진 명령은 도구별 경로에 유지해 자동 검색 기능을 보존합니다.
4. API 키와 개인 토큰을 저장소에 기록하지 않습니다.
