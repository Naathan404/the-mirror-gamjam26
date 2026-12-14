<div align="center">

**English** | [Tiếng Việt](README.vi.md)

<img src="Assets/_Game/Art/Icon/LogoGameFinal.png" alt="THE MIRROR — project logo with CRT distortion" width="300" />

# THE MIRROR

**PSYCHOLOGICAL HORROR · PUZZLES · ESCAPE ROOM**

*Is this your first escape attempt — or just the only one you remember?*

![Unity](https://img.shields.io/badge/Unity-6000.0.80f1-181717?style=for-the-badge&logo=unity&logoColor=white)
![C#](https://img.shields.io/badge/C%23-Gameplay-663399?style=for-the-badge)
![URP](https://img.shields.io/badge/URP-17.0.4-8B1E2D?style=for-the-badge)
![DOTween](https://img.shields.io/badge/DOTween-Animation-B53131?style=for-the-badge)
![Languages](https://img.shields.io/badge/Languages-VI_%7C_EN-374151?style=for-the-badge)

[Overview](#overview) · [Gameplay](#gameplay) · [Features](#features) · [Tech Stack](#tech-stack) · [Getting Started](#getting-started) · [Team](#team)

</div>

---

**THE MIRROR** is a horror puzzle game developed by **MeowgaByte**. Divide your attention between the puzzles on your desk, the light's battery, and an entity drawing closer in the mirror. Every decision affects how long you survive — and whether you escape.

| Detail | Description |
| --- | --- |
| Genre | Psychological horror, puzzle, escape room |
| Mode | Single player |
| Languages | Vietnamese, English |
| Engine | Unity 6 |
| Developer | MeowgaByte |

<p align="center">
  <img src="Assets/_Game/Art/ViewArts/BG-5.png" alt="Cover artwork depicting the room in THE MIRROR" width="100%" />
  <br />
  <sub>Environment artwork from THE MIRROR.</sub>
</p>

## Overview

You awaken in an unfamiliar room with only fragments of memory. In the mirror, a figure silently draws closer. Its face seems familiar, but every attempt to remember leads to nothing.

To escape, you must solve puzzles, collect passcode clues, and find the key to the door, all while watching the mirror and keeping the light charged. Light can force the entity back, but each use makes it approach faster.

Just when the open door seems to promise freedom, you awaken in another room much like the last, your memories further fractured. Only the figure in the mirror is still waiting.

## Gameplay

1. **Explore the room:** Switch between three views — the mirror, the puzzle desk, and the area behind you.
2. **Solve puzzles:** Complete minigames to receive paper clues containing digits. Match color and shape clues to determine the lock combination.
3. **Watch the entity:** Check the mirror to judge how close the threat has become. Looking away gives it opportunities to approach faster.
4. **Manage the light:** Trigger the light to push the entity back, then recharge its battery for the next encounter. Each use also increases the entity's speed.
5. **Find a way out:** Complete all four selected minigames, enter the correct combination, collect the key, and open the door.

## Features

| Feature | Experience |
| --- | --- |
| **Randomized puzzles** | Each run selects four of eight minigames and generates a new passcode. |
| **An evolving threat** | The entity's approach depends on your view, time spent away from the mirror, puzzle progress, and mistakes. |
| **Light management** | Light repels the entity but makes it faster; recharge time increases with each use. |
| **Progressive difficulty** | Puzzle configurations change as minigames are completed, alongside selectable AI difficulty levels. |
| **CRT/VHS aesthetics** | Visual distortion, flickering lights, and ambient audio create an unsettling atmosphere. |
| **Localization** | Interface and content available in Vietnamese and English. |

## Minigames

| Minigame | Objective |
| --- | --- |
| Maze | Find a route through a maze. |
| Card Match | Remember and match pairs of cards. |
| Wires | Connect wires according to the puzzle's rules. |
| Word Search | Find hidden words in a letter grid. |
| Lazors | Arrange the path of a laser beam. |
| Waveform | Adjust wave components to match a target. |
| Mastermind | Deduce a sequence of symbols using feedback from each guess. |
| Switch | Solve a puzzle involving switches and their connections. |

## Tech Stack

| Technology | Purpose |
| --- | --- |
| Unity 6 — `6000.0.80f1` | Game engine. |
| C# | Gameplay logic, entity behavior, and puzzle systems. |
| Universal Render Pipeline — `17.0.4` | Rendering and visual effects. |
| DOTween | Animation, transitions, and UI effects. |
| Unity Localization — `1.5.12` | Multilingual content. |
| TextMesh Pro / Unity UI | Text rendering and interface components. |
| Git / Git LFS | Version control for source code and binary assets. |

## Getting Started

### Requirements

- Unity Hub and **Unity Editor `6000.0.80f1`**.
- Git and Git LFS to download images, audio, and other LFS assets.
- The appropriate Unity build module if you plan to create a standalone build.

### Setup

1. Clone the repository and download LFS assets:

   ```bash
   git lfs install
   git clone https://github.com/Naathan404/the-mirror-gamjam26.git
   cd the-mirror-gamjam26
   git lfs pull
   ```

2. In Unity Hub, select **Add project from disk** and open the cloned folder with the specified Unity version.
3. Wait for Unity to import assets and restore packages.
4. Open `Assets/Scenes/SplashScene.unity` and press **Play** to start from the splash screen. For direct gameplay testing, open `Assets/Scenes/_CoreScene.unity`.

### Controls

| Action | Input |
| --- | --- |
| Interact with objects, buttons, and UI | Left mouse button |
| Switch views | On-screen navigation buttons |
| Rotate a combination wheel | Hover over the wheel and scroll |
| Use the light / recharge the battery | On-screen light button / charge button in the room |
| Toggle settings during gameplay | `Esc` |

### Building

Open **File → Build Profiles**, choose a platform, and confirm that the scene list uses this order:

1. `Assets/Scenes/SplashScene.unity`
2. `Assets/Scenes/MenuScene.unity`
3. `Assets/Scenes/_CoreScene.unity`

Select **Build** or **Build And Run** to export the game.

## Project Structure

```text
Assets/
├── Scenes/                  # Splash, menu, and main gameplay scenes
└── _Game/
    ├── Art/                 # Environment, entity, and object artwork
    ├── Data/                # Difficulty, audio, and language configurations
    ├── Materials/           # Object materials
    ├── Prefabs/             # Minigames, objects, and managers
    ├── Scripts/
    │   ├── Core/            # Event bus, bootstrap, and constants
    │   ├── Camera/          # View transitions
    │   ├── Entity/          # Entity behavior and jumpscares
    │   ├── LightBulb/       # Light, battery, and charge button
    │   ├── Managers/        # Game state, UI, audio, and scene management
    │   ├── Minigames/       # Shared base class and eight minigame types
    │   ├── Systems/         # Passcode generation, lockbox, and key
    │   ├── Effect/          # Visual effects and ambient audio
    │   ├── UI/              # Interface components
    │   └── Views/           # View-specific presentation
    ├── Shaders/             # Shaders and CRT effects
    ├── Sounds/              # Music and sound effects
    └── Sprites/             # Gameplay and interface sprites
```

Systems primarily communicate through `GameEvents` in `Assets/_Game/Scripts/Core/GameEvents.cs`. Difficulty settings are stored in ScriptableObjects. `PasscodeController` manages each run's passcode, while minigames inherit from `MinigameBaseController` to share lifecycle and reward behavior.

## Team

<p align="center">
  <img src="Assets/_Game/Art/Icon/MeowgaByte_Logo.png" alt="MeowgaByte team logo" width="120" />
  <br />
  <strong>MeowgaByte</strong>
  <br />
  The team behind THE MIRROR
</p>

- **Repository:** [Naathan404/the-mirror-gamjam26](https://github.com/Naathan404/the-mirror-gamjam26)
- **Bug reports and feedback:** [GitHub Issues](https://github.com/Naathan404/the-mirror-gamjam26/issues)

---

<p align="center"><em>The door may open. The loop may not end.</em></p>
