# These Demons of Mine

A 3D action-platformer where you fight anxiety, stress and fear made flesh.
Made in three weeks at Futuregames by a 12-person team.

- **Play:** [futuregames.itch.io/thesedemonsofmine](https://futuregames.itch.io/thesedemonsofmine)
- **Engine:** Unity 6 (6000.2.9f1), C#
- **My role:** the team's only programmer — enemy AI, plus help with the UI and menus

## Enemies

- **Fear** — ambushes the player from decoy portals and strikes with a scythe; a parry pulls it into melee. [`Assets/Scripts/Fear`](Assets/Scripts/Fear)
- **Stress** — splits into a swarm of eight copies that wait for each other and attack as one wave. [`Assets/Scripts/Stress`](Assets/Scripts/Stress)
- **Slime** — grows while it chases the player, punches and grabs. [`Assets/Scripts/Slime`](Assets/Scripts/Slime)
- [`AIManager.cs`](Assets/Scripts/AIManager.cs) tells every enemy whom to chase.

## Other code

- Player: [`Assets/Scripts/Player`](Assets/Scripts/Player)
- Camera: [`Assets/Scripts/Camera`](Assets/Scripts/Camera)
- Menus and HUD: [`Assets/Scripts/UI`](Assets/Scripts/UI)

Large assets (scenes, textures, audio, models) are stored with Git LFS.
