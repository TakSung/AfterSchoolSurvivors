# 개발 가이드

## 요구 환경

- Python 3.13 이상
- Git
- 권장: [uv](https://docs.astral.sh/uv/)를 이용한 의존성 및 가상환경 관리
- 게임 실행: Pygame을 사용할 수 있는 데스크톱 환경

## 설치

저장소를 복제한 뒤 프로젝트 루트에서 실행합니다.

```bash
git clone https://github.com/TakSung/AfterSchoolSurvivors.git
cd AfterSchoolSurvivors
```

uv를 사용하는 방법을 권장합니다.

```bash
# uv 설치는 운영체제별 공식 설치 안내를 따릅니다.
uv sync --extra dev
```

가상환경과 pip를 직접 사용하는 경우:

```bash
python -m venv .venv

# macOS / Linux
source .venv/bin/activate

# Windows PowerShell
.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
python -m pip install -e ".[dev]"
```

기존 환경과의 호환을 위해 저장소에는 `requirements.txt`도 유지합니다. 새 의존성을 추가하거나 버전을 조정할 때는 `pyproject.toml`을 기준으로 검토하고, `requirements.txt`와 `uv.lock`의 일관성도 확인합니다.

## 실행

```bash
uv run python src/main.py
```

또는 활성화된 가상환경에서:

```bash
python src/main.py
```

현재 `src/main.py`에는 개발·테스트용 아이템 지급 키가 있습니다.

| 키 | 동작 |
| --- | --- |
| 1 | 축구공 지급 |
| 2 | 농구공 지급 |
| 3 | 야구 배트 지급 |
| 4 | 축구화 지급 |
| 5 | 농구화 지급 |
| 6 | 홍삼 지급 |
| 7 | 우유 지급 |
| Esc | 게임 종료 |

이 키 입력은 현재 코드에 있는 테스트 편의 기능이며, 정식 게임 UI의 일부라고 가정하지 않습니다.

## 테스트 및 코드 품질

```bash
# 전체 테스트
uv run pytest

# 상세 출력
uv run pytest -v

# 정적 검사
uv run ruff check .

# 포맷 검사
uv run ruff format --check .
```

코드 변경 후에는 변경한 기능과 관련된 테스트를 먼저 실행하고, 가능하면 전체 테스트를 실행합니다. 테스트 환경에 그래픽 디스플레이가 필요한 경우 해당 테스트의 실행 조건을 확인합니다.

## 코드 작성 규칙

- 공통 Python 규칙: [코드 컨벤션](../ai/rules/code-convention-rule.md)
- 테스트 규칙: [단위 테스트 규칙](../ai/rules/unit-test-rule.md)
- AI 주석 규칙: [AI 주석 가이드](../ai/rules/AI_COMMENT_GUIDELINES.md)
- 저장소 설계 원칙: [Repository 코드 규칙](../ai/rules/repository-code.md)

ECS 구조를 유지하고, 변경은 필요한 컴포넌트와 시스템에 한정합니다. 기존 시스템을 크게 바꾸기 전에 호출 관계와 연관 테스트를 확인합니다.

## 설정과 비밀 정보

- 개인 API 키나 토큰은 `.env`에 저장하고 커밋하지 않습니다.
- `.env.example`은 변수 이름과 예시 형식만 제공하며 실제 비밀 값을 넣지 않습니다.
- Task Master 설정은 `.taskmaster/config.json` 및 해당 도구의 설정 명령으로 관리합니다.
