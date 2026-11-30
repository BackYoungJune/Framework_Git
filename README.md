# Framework

휴먼아이티솔루션 재직 중 팀이 함께 만든, 신규 Unity 프로젝트용 공통 프레임워크입니다. 새 프로젝트마다 다시 짜던 Manager · 데이터 로더 · UI 흐름을 한 프로젝트로 묶었습니다.

- **엔진**: Unity · C#
- **위치**: `Develop/Framework/Assets/TeamDevelop/Scripts`
- 각 파일 맨 위 `작성자` 주석에 작성자가 표시돼 있습니다. (`#AUTHOR#` 또는 표시 없음은 백영준 작성)

## 제가 작성한 부분
| 영역 | 파일 |
|---|---|
| Manager 통합 관리 | `Managers`, `ManagerDataTable`, `GameManager` · `GameManagerHeader` · `GameManager_ContentProcess`, `InputManager` |
| 데이터 | `CSVReader`, `Data.Contents`, `DataManager` |
| UI | `UIModule`, `UIModuleManager`, `UIModuleSO`, 에디터 확장 `UIModuleSOEditor` |
| 사운드 · 영상 | `SoundManager`, `SoundDatabase_ScriptableObject`, `VideoController`, `VideoStructure/*` |
| 연출 · 이벤트 | `CutSceneTimelineController`, `CutSceneTimelineTable`, `DevTimelineTrigger`, `DevTimeEvent` |
| 공용 | `SceneControllerBase`, `DevDefine`, `DevUtils`, `UnitPlayer`, `PlayerInterfaces` |

## 동료가 작성한 부분
Phase 시스템(`PhaseManager` · `RootPhase` · `SubPhase` · `BasePhase`), 오브젝트 풀(`ObjectPoolManager` · `ObjectPoolData` · `PoolEditor`), 유닛 공통 구조(`UnitBase` · `UnitManager` 등), `UIModuleStateMachine` 은 함께 일한 동료들이 작성했습니다.

## 만든 이유
스테이지마다 게임플레이가 전부 다른 콘텐츠(티온 XR · VR)를 만들면서, 새 프로젝트마다 Manager · 데이터 로더 · UI 흐름을 다시 짜는 시간이 컸습니다. 공통 부분을 이 프레임워크로 고정하고, 프로젝트마다 바뀌는 부분만 새로 구현하도록 나눴습니다.
