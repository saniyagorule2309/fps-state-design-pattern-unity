# fps-state-design-pattern-unity
Wave-survival FPS built in Unity 6 (C#) using the State Design Pattern for Player, Weapon, Enemy AI and Game flow.
# FPS – State Design Pattern (Unity 6)

A wave-survival first-person shooter built in Unity 6 (C#) to show how the
State Design Pattern replaces messy bool flags and long if/else blocks.
Every behaviour lives in its own small state class.

Course: Basics of Game Development, VIT Pune.

## Demo
Gameplay video: <YouTube link>

## Gameplay
Survive five waves of enemies. Enemies patrol, notice you, chase and attack.
Clear all five waves to win; if your health reaches zero, you lose.
Includes ammo and health pickups, HUD, menu, pause and win/lose screens.

## State Pattern map

| Machine (owner) | States |
|---|---|
| PlayerController | Idle, Walk, Sprint, Crouch, Air, Dead |
| Weapon | Idle, Firing, Reloading |
| Enemy AI | Patrol, Chase, Attack, Hurt, Dead |
| GameManager (flow) | Menu, Intermission, Playing, Paused, GameOver, Victory |

`Core/StateMachine.cs` holds the generic `IState<T>` (Enter/Tick/Exit) and
`StateMachine<T>`. Each state owns its behaviour and its transitions.
A live HUD shows the current Game, Player and Weapon states.

## Controls
WASD move | Mouse look | Left click fire | Shift sprint | Ctrl/C crouch |
Space jump | R reload | Esc/P pause | Enter start/restart

## How to run
1. Install Unity Hub and Unity 6 (6000.x).
2. Unity Hub, Add, Add project from disk, select this folder.
3. Open `Assets/Scenes/Main.unity` (or menu FPS, Build Scene In Hierarchy).
4. Press Play.

## Tech
Unity 6, C#, State Design Pattern, finite state machines, enemy AI.

## Documentation
Full report: `docs/` folder.

## Author
Saniya Nitin Gorule – github.com/saniyagorule2309
