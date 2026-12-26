# Gemini CLI 안내

이 파일은 Gemini CLI가 저장소에서 작업할 때 필요한 진입점입니다. 공통 개발 원칙은 `ai/rules/`의 기준 문서를 사용합니다.

## 작업 전 확인

1. `README.md`와 `docs/DEVELOPMENT_GUIDE.md`를 읽습니다.
2. 기능 요구사항은 `docs/PRD.md`, 실제 구조와 실행 흐름은 `docs/ARCHITECTURE.md`를 기준으로 확인합니다.
3. Task Master 작업은 `.taskmaster/GEMINI.md` 및 `.gemini/commands/`의 해당 명령을 확인합니다.

## 필수 공통 규칙

다음 파일을 작업 전에 읽고 준수합니다.

- `ai/rules/code-convention-rule.md`
- `ai/rules/unit-test-rule.md`
- `ai/rules/AI_COMMENT_GUIDELINES.md`
- `ai/rules/repository-code.md`

## 개발 원칙

- Python 3.13+와 Pygame을 사용합니다.
- 기존 Entity-Component-System(ECS) 구조와 모듈 경계를 존중합니다.
- 변경 전에 호출 관계와 관련 테스트를 확인하고, 요청 범위를 벗어난 수정은 피합니다.
- 기능 변경에는 적절한 테스트를 추가하거나 기존 테스트를 갱신합니다.
- 테스트와 Ruff 검사를 실행하고, 실행하지 못한 검사는 결과에 명시합니다.
- API 키, 토큰, 개인 환경 설정 등 비밀 정보는 커밋하지 않습니다.
- 날짜가 있는 과거 회의록·인터뷰·개발 기록은 보존합니다.

## 자주 사용하는 명령

```bash
uv sync --extra dev
uv run python src/main.py
uv run pytest
uv run ruff check .
uv run ruff format --check .
```
