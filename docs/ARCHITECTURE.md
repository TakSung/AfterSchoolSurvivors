# 아키텍처 안내

## 현재 구현 개요

이 프로젝트는 Python과 Pygame으로 만든 2D 생존 액션 게임입니다. 게임 로직은 Entity-Component-System(ECS) 형태로 나뉘어 있습니다.

- **Entity**: 게임 오브젝트를 식별하는 단위
- **Component**: 위치, 체력, 속도, 공격, 인벤토리 등 엔티티의 데이터
- **System**: 입력, 이동, 충돌, 공격, 레벨, 아이템, 함정, 렌더링 등의 처리

## 소스 구조

```text
src/
├── main.py                 # Pygame 초기화, ECS 조립, 메인 루프
├── core/                   # Entity, Component, System, EntityManager
├── components/             # 엔티티가 보유하는 데이터
├── entities/               # 무기, 능력, 적 등 게임 객체 생성 로직
├── systems/                # 입력·이동·충돌·공격·스폰·렌더링 처리
└── utils/                  # 공통 유틸리티
assets/                     # 이미지 등 게임 에셋
tests/                      # 시스템 단위 및 통합 테스트
```

## 실행 흐름

현재 `src/main.py`에서 확인되는 기본 흐름은 다음과 같습니다.

1. Pygame 창과 시계를 초기화합니다. 현재 창 크기는 800×600, 목표 루프 상한은 60 FPS입니다.
2. `EntityManager`를 만들고 플레이어 엔티티와 위치·속도·체력·인벤토리·공격·스프라이트 컴포넌트를 등록합니다.
3. 입력, 아이템, 함정, 적 스폰, 적 이동, 플레이어 공격, 이동, 충돌, 레벨, 렌더링 시스템을 생성합니다.
4. 프레임 루프에서 이벤트와 시스템을 갱신하고, 플레이어가 사망하면 루프를 종료합니다.

## 주요 모듈

| 영역 | 파일 | 책임 |
| --- | --- | --- |
| ECS 코어 | `src/core/entity.py`, `component.py`, `system.py`, `entity_manager.py` | 엔티티와 컴포넌트 관리, 시스템 인터페이스 |
| 플레이어·적 데이터 | `src/components/` | 위치, 체력, 속도, 공격, 인벤토리 등 |
| 게임 객체 | `src/entities/weapons.py`, `abilities.py`, `enemy.py` | 무기·능력·적 객체 |
| 전투 | `src/systems/player_attack_system.py`, `collision_system.py` | 자동 공격과 충돌 판정 |
| 진행 | `src/systems/enemy_spawner_system.py`, `player_level_system.py`, `item_system.py`, `trap_system.py` | 적 생성, 경험치·레벨, 아이템, 함정 |
| 화면 | `src/systems/render_system.py` | 스프라이트, 체력·경험치 UI, 디버그 히트박스 |

## 구현상 주의점 및 문서와의 차이

이 섹션은 현재 저장소의 코드를 읽어 확인한 관찰 사항이며, 수정 완료를 의미하지 않습니다.

- `src/main.py`는 `EnemySpawnerSystem`을 사용합니다. 별도 파일인 `src/systems/enemy_spawner.py`의 웨이브 기반 `EnemySpawner`는 현재 메인 루프에서 생성·호출되지 않는 별도 구현입니다.
- 현재 메인 루프의 시간 변환은 `clock.tick(FPS) / 60.0`입니다. Pygame의 `Clock.tick` 반환값은 밀리초이므로 초 단위 변환은 일반적으로 1000으로 나누어야 합니다. 시간 기반 이동·스폰·쿨다운에 영향을 줄 수 있어 별도 수정과 테스트가 필요합니다.
- `EnemySpawnerSystem`은 메인 루프에서 매 프레임이 아니라 `i % 20 == 1` 조건일 때 호출됩니다. 스폰 타이머의 실제 시간 간격을 검증할 필요가 있습니다.
- `EnemySpawner`는 화면 크기와 웨이브 설정을 자체 상수로 보유하고, 벽시계 `time.time()`에 의존합니다. 메인 게임의 `delta_time` 기반 시스템과 통합하기 전에 시간 기준과 화면 크기 전달 방식을 정리해야 합니다.
- PRD는 10분 플레이, 세 종류 적, 일곱 아이템 등을 목표로 정의하지만, 현재 메인 스폰 시스템은 국어 선생님 적을 생성하는 단순한 구현입니다. PRD의 모든 기능이 구현되어 있다고 가정하지 않습니다.
- 일부 문서에는 현재 트리에서 확인되지 않는 경로(예: `src/main_with_spawner.py`, `tests/test_enemy_spawner.py`)가 등장합니다. 오래된 문서는 archive에 보관하며, 실제 경로는 현재 저장소 트리를 기준으로 확인합니다.

## 변경 원칙

1. 먼저 호출 경로와 테스트를 확인한 뒤 시스템을 변경합니다.
2. 시간 단위는 초(second)로 통일하고, Pygame의 밀리초 반환값을 변환할 때 단위를 명시합니다.
3. 화면 크기·난이도·스폰 간격 등 설정은 중복 상수 대신 명확한 전달 경로를 둡니다.
4. 기능 요구사항은 [PRD](./PRD.md), 실제 동작은 코드와 테스트를 기준으로 구분해 기록합니다.
