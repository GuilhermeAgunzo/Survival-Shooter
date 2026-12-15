# Survival Shooter

An isometric 3D arcade survival shooter built in Unity where a kid is trapped in a dark bedroom nightmare, fighting off endless waves of haunted plush toys.

Originally created in **2016** (Unity 5, following Unity's classic Survival Shooter project) and upgraded to run cleanly on **Unity 6.6 (`6000.6.7f1`)**.

---

## Overview

Armed with a toy laser blaster in a dimly lit room full of scattered furniture and childhood toys, you must survive as long as possible while racking up points against increasingly crowded waves of nightmare enemies:

- **ZomBunny** — Quick, light stuffed-bunny enemy.
- **ZomBear** — Sturdy plush-bear enemy.
- **Hellephant** — Large, heavy plush-elephant enemy.

---

## Features

- **Isometric Movement & Mouse Aiming**
  - Smooth 4/8-directional movement with `WASD` or Arrow keys (`PlayerMovement`).
  - Cursor-tracked aiming using floor raycasting so the character always faces where you point.
  - Damped isometric camera follow (`CameraFollow`).
  - Includes cross-platform mobile touch-stick support (`MobileControlRig`, `Joystick`, `CrossPlatformInputManager`).
- **Blaster Combat & Effects**
  - Raycast shooting (`PlayerShooting`) with muzzle flash lights, laser beam tracer (`LineRenderer`), muzzle & hit particle bursts (`GunParticles`, `HitParticles`), and sound effects.
- **NavMesh Enemy AI & Spawning**
  - Enemies navigate around bedroom obstacles using Unity's `NavMeshAgent` (`EnemyMovement`).
  - Proximity melee attacks (`EnemyAttack`), damage reactions, death audio, and sink-through-the-floor death animations (`EnemyHealth`).
  - Timed continuous spawning across enemy-specific spawn points (`EnemyManager`).
- **HUD, Health & Game Over Loop**
  - Live **Score** counter (`ScoreManager`), **Health** bar (`Slider`), and red screen-flash damage feedback (`PlayerHealth`).
  - Animated Game Over screen and level restart flow (`GameOverManager`).
- **Pause Menu & Audio Mixer**
  - Press `Esc` to toggle the pause menu (`PauseManager`), pausing gameplay time and smoothly transitioning background audio via `AudioMixerSnapshot` low-pass filtering.
  - Adjustable **Music** and **Sound Effects** volume sliders, audio mute toggle, and **Resume / Quit** controls (`MixLevels`, `VolumeHandler`).
- **Atmosphere & Post-Processing**
  - Dark bedroom environment with Light Probes, Reflection Probes, and classic Built-in Render Pipeline image effects (`BloomOptimized`, `ColorCorrectionCurves`, `ScreenSpaceAmbientOcclusion`, `TiltShift`, `VignetteAndChromaticAberration`).

---

## Controls

| Action | Input |
|---|---|
| Move | `W` `A` `S` `D` or Arrow Keys |
| Aim | Mouse Cursor |
| Shoot | Left Mouse Button (`Fire1`) |
| Pause / Resume | `Esc` |

---

## Getting Started

### Requirements
- **Unity `6000.6.7f1` (Unity 6.6)** or newer 6000.6 patch release.
- Built-in Render Pipeline & Legacy Input Manager (preconfigured in `ProjectSettings/`).

### Running the Game
1. Clone this repository and open the project folder in **Unity Hub** with Unity `6000.6.7f1`.
2. In the Project window, open **`Assets/_Complete-Game.unity`** (or `Assets/_CompletedAssets/Scenes/Complete-Game.unity`) to play the full Survival Shooter game with all 3 enemy types, HUD, pause menu, audio mixer, and scoring.
   - `Assets/Scenes/Level 01.unity` is also included as a test scene using the scripts in `Assets/Scripts/`.
3. Press **Play** in the Unity Editor.

---

## Project Structure

```text
Assets/
├── Animation/                 # Player and enemy Animator Controllers
├── Audio/                     # Background music, SFX clips, and AudioMixers
├── Fonts/                     # LuckiestGuy UI font
├── Materials/                 # Environment, character, and particle materials
├── Models/                    # 3D models for environment, player, and enemies
├── Prefabs/                   # Environment, Player, Lights, and Particle prefabs
├── Scenes/
│   └── Level 01.unity         # Test scene
├── Scripts/                   # Custom C# scripts (Camera, Enemy, Managers, Player)
├── Textures/                  # Model textures and UI sprites
├── _Complete-Game.unity       # Complete playable scene
└── _CompletedAssets/          # Full completed game scripts, prefabs, MobileInput & ImageEffects
Packages/
└── manifest.json              # Package dependencies (including com.unity.ugui)
ProjectSettings/               # Unity 6.6 project, input, graphics, and quality settings
```

---

## Unity 6.6 Upgrade Notes

Migrating this 2016 Unity 5 project to Unity 6.6 included:
- Adding `com.unity.ugui` (`2.6.0`) to `Packages/manifest.json` for `UnityEngine.UI` and `UnityEngine.EventSystems`.
- Updating legacy `CrossPlatformInput` and `ImageEffects` scripts to remove dropped build targets (`WebPlayer`, `WP8`, `BlackBerry`) and deprecated APIs (`NamedBuildTarget`, `SystemInfo`, `EditorUserBuildSettings`).
- Upgrading shaders, `UnityEngine.AI.NavMeshAgent` references, and reserializing legacy Unity 5 assets and `.meta` importers.
- Disabling removed Dynamic Batching in `ProjectSettings/ProjectSettings.asset`.
- Adding a modern Unity `.gitignore` and untracking generated `Library/` and Visual Studio files.

