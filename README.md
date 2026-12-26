# AfterSchoolSurvivors

**방과 후 생존**은 Pygame으로 개발하는 2D 생존 액션 로그라이크 프로젝트입니다. 플레이어는 운동부 학생이 되어 몰려오는 선생님들을 상대하고, 경험치와 아이템 선택을 통해 한 판 안에서 성장합니다.

## 시작하기

- Python 3.13 이상
- Git
- 권장 패키지 관리자: [uv](https://docs.astral.sh/uv/)

```bash
git clone https://github.com/TakSung/AfterSchoolSurvivors.git
cd AfterSchoolSurvivors
uv sync --extra dev
uv run python src/main.py
```

uv 대신 가상환경과 pip를 사용하려면:

```bash
python -m venv .venv
# macOS / Linux: source .venv/bin/activate
# Windows PowerShell: .venv\Scripts\Activate.ps1
python -m pip install -e ".[dev]"
python src/main.py
```

## 테스트 및 코드 검사

```bash
uv run pytest
uv run ruff check .
uv run ruff format --check .
```

## 프로젝트 구조

- `src/core/`: ECS 코어와 EntityManager
- `src/components/`: 엔티티 데이터 컴포넌트
- `src/entities/`: 플레이어 무기·능력·적 객체
- `src/systems/`: 입력, 이동, 전투, 스폰, 아이템, 함정, 렌더링
- `assets/`: 게임 에셋
- `tests/`: 시스템 및 통합 테스트
- `docs/`: 기획, 아키텍처, 개발 절차 및 기록
- `ai/`: AI 도구 공통 규칙, 명령, 페르소나

## 문서

| 문서 | 설명 |
| --- | --- |
| [문서 목차](docs/README.md) | 프로젝트 문서 전체 안내 |
| [PRD](docs/PRD.md) | MVP 제품 요구사항 |
| [개발 가이드](docs/DEVELOPMENT_GUIDE.md) | 설치, 실행, 테스트 |
| [아키텍처 안내](docs/ARCHITECTURE.md) | 현재 구현 구조와 주의점 |
| [개발 기록](docs/DEVELOPMENT_LOG.md) | 과거 회의·인터뷰·작업 기록 |

## 개발 참고

현재 구현 상태와 PRD의 목표는 다를 수 있습니다. 실제 실행 흐름과 알려진 차이는 [아키텍처 안내](docs/ARCHITECTURE.md)를, 게임의 기준 요구사항은 [PRD](docs/PRD.md)를 확인하세요. 날짜가 있는 과거 기록은 보존합니다.
