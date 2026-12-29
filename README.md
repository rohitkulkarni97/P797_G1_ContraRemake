# Contra Remake (Unreal Engine 5.2, Blueprints)

A side-view run-and-gun inspired by the arcade game *Contra*. Two of us built it in about four weeks in February 2024 as Game 1 for IGME 797 Production Studio at Rochester Institute of Technology.

**The gameplay is written in Blueprints.** The C++ module in `Source/` contains only the default project setup and one empty test actor.

## Who built what

| Area | Rohit Kulkarni | Roosa Mozoomdar |
|---|---|---|
| Combat | Gun and fire-rate logic, projectiles, mouse aiming | Rapid-fire power-up |
| Enemies | Turret, soldier | Boss turret |
| Power-ups | Data structure, states, one-at-a-time rule | First power-ups, widgets and menu |
| Player | Shooting input | Health component and health bar |
| Level | Combat test map, camera clipping fix | Level layout, orthographic camera setup, main menu |

We both worked on the player character Blueprint.

## Where to look

All paths are under `Content/Blueprints/`.

| Asset | What it does |
|---|---|
| `Character_Gun_Logic`, `Gun` | Firing and fire rate |
| `Projectile` | Projectile behaviour |
| `Turret` | Fixed enemy that shoots |
| `BP_AISolider` | Soldier enemy that shoots and takes hits |
| `BPS_PowerUpData`, `Enumerations/` | Power-up data, types and states |

## Run it

You need Unreal Engine 5.2 and [Git LFS](https://git-lfs.com/). The assets are about 430 MB.

```bash
git lfs install
git clone https://github.com/rohitkulkarni97/P797_G1_ContraRemake.git
```

Open `P797_G1_ContraRemake.uproject`. The project starts in `ContraLevel`.

## Credits

Character models and base animations come from Unreal's Third Person template. *Contra* belongs to Konami. This is a non-commercial student project.
