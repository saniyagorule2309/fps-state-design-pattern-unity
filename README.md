# FPS – State Design Pattern (Unity 6)

## Run
1. Unity Hub -> Add -> select this folder (Unity 6, 6000.x). Let it import.
2. On first open the scene `Assets/Scenes/Main.unity` is built automatically (or menu **FPS -> Build Scene In Hierarchy**). Open it and press **Play**.
   Every object is a REAL object in the Hierarchy - select it, move it in the Scene view, change values in the Inspector.
3. Works with the new Input System or the legacy Input Manager (see `GameInput.cs`).

## Hierarchy (editable objects)
```
Sun                         Directional Light
Arena
  Floor
  Walls  (WallN, WallS, WallE, WallW)
  Crates (Crate0 ... Crate15)
Player                      CharacterController, Health, PlayerController
  Main Camera               Camera, AudioListener, Weapon
    WeaponModel             Body, Barrel, Grip, Mag, Muzzle (Light = muzzle flash)
GameManager                 GameManager (waves, prefabs), HUD
```
Prefabs (`Assets/Prefabs`): `Enemy`, `AmmoPickup`, `HealthPickup` - edit the prefab to change every spawned copy.
Materials (`Assets/Materials`): Floor, Wall, Crate, GunDark ... - change colours here.
Tip: select `GameManager` or an `Enemy` prefab to see spawn / sight / attack ranges drawn as Gizmos.
If you edit Main.unity and want a fresh one: **FPS -> Build Scene In Hierarchy** (overwrites Main.unity).

## Controls
WASD move | Mouse look | LMB fire (auto) | Shift sprint | Ctrl/C crouch | Space jump | R reload | Esc/P pause | Enter start/restart

## State Pattern map
`Core/StateMachine.cs` - `IState<T>` (Enter/Tick/Exit) + `StateMachine<T>` (Current, Previous, ChangeState).

| Machine (owner)    | States                                                  | File |
|--------------------|---------------------------------------------------------|------|
| PlayerController   | Idle, Walk, Sprint, Crouch, Air, Dead                   | Player/PlayerStates.cs |
| Weapon             | Idle, Firing, Reloading                                 | Weapons/WeaponStates.cs |
| Enemy (AI)         | Patrol, Chase, Attack, Hurt, Dead                       | Enemy/EnemyStates.cs |
| GameManager (flow) | Menu, Intermission, Playing, Paused, GameOver, Victory  | Game/GameStates.cs |

Each state owns its behaviour AND its transitions; owners expose shared helpers (`Locomote`, `MoveTo`).
Paused returns via `Machine.Previous`. Enemy colour = state (green patrol, orange chase, red attack, white hurt, grey dead).
The top-right HUD shows live Game/Player/Weapon state names.

## Add a new state
Create a class implementing `IState<Owner>`, add a `public readonly` instance on the owner, call `Machine.ChangeState(...)`.
