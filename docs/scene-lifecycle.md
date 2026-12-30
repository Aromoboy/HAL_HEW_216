# Scene lifecycle / UpdateNode order

This document captures the **current** `UpdateNode` execution order for the main gameplay scene (`SceneGame`) based on the configured phases, priorities, and registration order.

## Scheduling rules

The scheduler sorts registered nodes by:

1. **Phase** (`Core::UpdatePhase` enum order),
2. **Priority** (descending integer — higher values run earlier, matching `UpdateNode.h` and `UpdateScheduler::NodeLess`),
3. **Registration order** (earlier `Register` calls run first).

These rules are implemented in `Core::UpdateScheduler::NodeLess` (`HEWGame/Engine/Core/UpdateScheduler.cpp`).

## UpdateNode table (requested classes)

| UpdateNode | Phase | Priority | Where set |
| --- | --- | --- | --- |
| `Core::Input` | `Input` | `0` | Constructor sets `UpdatePhase::Input` (`HEWGame/Engine/Core/Input.cpp`). |
| `Systems::PhysicsMachine` | `Physics` | `0` | Constructor sets `UpdatePhase::Physics` (`HEWGame/Engine/Systems/Physics/PhysicsMachine.cpp`). |
| `Systems::PhysicsMachine::ContactDispatchNode` | `PostPhysics` | `0` | Internal node sets `UpdatePhase::PostPhysics` (`HEWGame/Engine/Systems/Physics/PhysicsMachine.cpp`). |
| `Systems::DrawSystem` | `Camera` | `0` | Constructor sets `UpdatePhase::Camera` (`HEWGame/Engine/Systems/Draw/DrawSystem.cpp`). |
| `CameraRig` | `Camera` | `0` | Constructor sets `UpdatePhase::Camera` (`HEWGame/Engine/Camera/CameraRig.cpp`). |
| `Entities::Player` | `Gameplay` | `0` | `SceneGame` constructs the player with `UpdatePhase::Gameplay` + priority `0` (`HEWGame/Game/SceneGame/SceneGame.cpp`). |
| `SweetsSpace::SweetsManager` | `Gameplay` | `0` | Defaults to `UpdateNode` base constructor (`UpdatePhase::Gameplay`, priority `0`) (`HEWGame/Engine/Core/UpdateNode.h`, `HEWGame/Game/Sweets/SweetsManager.cpp`). |
| `SceneSpace::SceneUpdateNode` | `Gameplay` | `0` | `SceneGame::ConfigureUpdates` calls `RegisterSceneUpdateNode(UpdatePhase::Gameplay, 0)` (`HEWGame/Game/SceneGame/SceneGame.cpp`, `HEWGame/Game/Scene/Scene.cpp`). |
| `EffectSystem` | `Gameplay` | `0` | Defaults to `UpdateNode` base constructor (`UpdatePhase::Gameplay`, priority `0`) (`HEWGame/Engine/Render/EffectSystem.cpp`). |
| `SweetsSpace::LateUpdateNode` | `Late` | `0` | `SweetsManager` creates `LateUpdateNode(UpdatePhase::Late, 0)` (`HEWGame/Game/Sweets/SweetsManager.cpp`). |

## Concrete order in `SceneGame::ConfigureUpdates`

`SceneGame::ConfigureUpdates` registers nodes in this sequence:

1. `Systems::PhysicsMachine`
2. `Systems::PhysicsMachine::ContactDispatchNode`
3. `Core::Input`
4. `SceneSpace::SceneUpdateNode`
5. `Systems::DrawSystem`
6. `CameraRig`
7. `SweetsSpace::SweetsManager`
8. `SweetsSpace::LateUpdateNode`
9. `Entities::Player`
10. `EffectSystem`

Because the scheduler sorts by phase first, the **effective execution order** for the registered nodes is:

1. **Input phase**: `Core::Input`
2. **Physics phase**: `Systems::PhysicsMachine`
3. **PostPhysics phase**: `Systems::PhysicsMachine::ContactDispatchNode`
4. **Gameplay phase** (priority `0`, registration order):
   - `SceneSpace::SceneUpdateNode`
   - `SweetsSpace::SweetsManager`
   - `Entities::Player`
   - `EffectSystem`
5. **Camera phase** (priority `0`, registration order):
   - `Systems::DrawSystem`
   - `CameraRig`
6. **Late phase**: `SweetsSpace::LateUpdateNode`

> Note: `Scene::RootUpdate` also registers `SceneSpace::CameraUpdateNode` (Camera phase, priority `0`) after `ConfigureUpdates`, so it runs **after** `DrawSystem` and `CameraRig` within the Camera phase.

## Scene transition input rule

`SceneManager` controls scene fade transitions via `SceneTransitionController` and applies the following runtime contract:

* When a transition starts (fade-out begins), `SceneManager` **globally disables input** by calling `Core::Input::Enable(false)` and calls `IScene::OnTransitionBegin()` on the currently active scene.
* While transitioning (`FadingOut`, `Switching`, `FadingIn`), `SceneManager::Update` **does not call** `IScene::Update`, so no input or gameplay updates run.
* During `Switching`, the old scene is exited and the pending scene is loaded/entered, but it remains in a transitioning state; if the new scene becomes active during a transition, it receives `OnTransitionBegin()` immediately.
* When fade-in completes (`Idle`), `SceneManager` calls `IScene::OnTransitionEnd()` on the active scene and re-enables input.

This guarantees that **no input events are delivered** to either the outgoing scene during fade-out or the incoming scene until fade-in finishes.
