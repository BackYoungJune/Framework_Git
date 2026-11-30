# Framework

신규 Unity 프로젝트를 시작할 때 매번 다시 만들던 공통 구조를 한 프로젝트로 묶은 프레임워크입니다. 휴먼아이티솔루션 재직 중 팀에 제안하려고 만들었습니다.

- **엔진**: Unity · C#
- **위치**: `Develop/Framework/Assets/TeamDevelop/Scripts`

## 구성
| 영역 | 내용 |
|---|---|
| Manager 통합 관리 | `Managers` 가 `GameManager` · `DataManager` · `InputManager` · `SoundManager` · `ObjectPoolManager` · `UIModuleManager` 등을 ID로 등록 · 조회 |
| 진행 단계 (Phase) | `PhaseManager` 와 `RootPhase` / `SubPhase` 로 콘텐츠 흐름을 단계 단위로 나눔 |
| 데이터 | `CSVReader` 로 CSV 테이블을 읽어 `DataManager` 에서 관리 |
| UI | `UIModule` · `UIModuleStateMachine` 으로 화면 단위를 상태로 관리, 에디터 확장 포함 |
| 오브젝트 풀 | `ObjectPoolManager` + 에디터 확장(`PoolEditor`) |
| 연출 | `CutSceneTimelineController` 로 Timeline 컷신 재생 · 트리거 |
| 유닛 | `UnitBase` · `UnitManager` · `UnitScriptableObject` 로 유닛 공통 동작과 데이터 분리 |

## 만든 이유
스테이지마다 게임플레이가 전부 다른 콘텐츠(티온 XR · VR)를 만들면서, 새 프로젝트마다 Manager · 데이터 로더 · UI 흐름을 다시 짜는 시간이 컸습니다. 공통 부분을 이 프레임워크로 고정하고, 프로젝트마다 바뀌는 부분만 새로 구현하도록 나눴습니다.
