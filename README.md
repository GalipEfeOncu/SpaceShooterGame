# Space Shooter Game

A 2.5D Unity arcade game about piloting a ship through five waves of asteroids.

**Status:** Playable Unity project · **Stack:** Unity 6 · C# · TextMeshPro

**Build links:** [Windows](https://drive.google.com/file/d/1jDoh5UxkL6rh7dfKbWnyGiZUIYRcM3de/view?usp=sharing) · [Linux](https://drive.google.com/file/d/1rkerq04vX1JuKjjuozr7XJGQzgJcmqOv/view?usp=sharing) · [macOS](https://drive.google.com/file/d/1FybdtVulgionEODvZwuTJlyKRlkULMs3/view?usp=sharing)

## What it does

- Escalates asteroid counts and health across waves, with three lives and distinct victory and defeat states.
- Includes independent audio controls, a heart HUD, camera shake and an FPS indicator.

## Getting started

Open the repository root in Unity Hub using Unity **6000.1.1f1**. In the editor, open [StartingScene.unity](./Assets/Scenes/StartingScene.unity) and enter Play mode.

Move with **WASD** or arrow keys, use the Fire input to shoot, and press **Escape** for audio settings.

## Project structure

- [`Assets/Scripts/`](./Assets/Scripts/) contains ship controls, spawning, collision feedback and UI.
- [`Assets/Scenes/`](./Assets/Scenes/) contains the start menu and gameplay scene.

## License

See [LICENSE](./LICENSE).
