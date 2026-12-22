# GTA6VR by PureDark

GTA6VR brings *Grand Theft Auto VI* single-player to OpenXR headsets. Its default rendering mode, **Enhanced AFW (Alternate Frame Warping)**, can deliver **nearly flawless stereoscopic 3D**.

Draw a pistol from your hip, steady a rifle with both hands, or grab the wheel and steer. You can also play with a gamepad and aim with your headset.

**GTA6VR will be open source soon.** The mod is still in development. The current Windows setup targets the Xbox 1.0.2.1 game build. This repository contains the feature overview, menu screenshots and test footage.

## Melee in motion

[![A punch sends an NPC flying, another launches a car, and one hand lifts an NPC off the ground](media/melee-highlights.webp)](media/melee-tests.mp4)

**[Watch the melee tests · 50 seconds · 1080p MP4](media/melee-tests.mp4)**

The two punches in the preview use **100× impact**. The one-handed lift uses a separate grip strength setting. In the full video, watch a palm strike, a forearm sweep and a three-punch combo at **1×**, then compare hits on the same car model at 10× and 100×.

These silent clips show single-player gameplay with simulated OpenXR headset and controller input. The game handles collisions, damage and ragdoll reactions.

## Installation

**[Download the latest GTA6VR ZIP from Releases](https://github.com/PureDark/PD-GTA6VR/releases/latest)**

You can use any GTA VI launcher. I recommend [VODKA](https://github.com/skuza-oss/vodka) for higher frame rates or [LARP More Better (LMB)](https://github.com/larp-more-better/larp-more-better) for a sharper image. With either launcher, aim for a **base frame rate of at least 30 FPS** before frame generation.

The menu paths below are for VODKA.

1. Install the launcher and select your GTA VI game folder.
2. Open **System → Runtimes** and download **NVIDIA DLSS**, **DLSS NR** (DLSS 5 Neural Rendering) and **AMD FidelityFX** (FFX).
3. In **Settings → Graphics**, set **Upscaler** to **DLSS** and **Frame Generation** to **Off**. Leave the launcher’s frame generation off even if you plan to enable VR frame generation inside GTA6VR.
4. Extract the `mods` folder from the ZIP directly into your launcher folder (e.g. `VODKA`).
5. Start the game and press **End** to open the GTA6VR menu. Enable **OpenXR** under **VR**. In VR, press **X + Y** together on the **left controller** to open or close the menu. On **Valve Index**, press **A + B** together on the **left controller**.

## Playing in VR

| Feature | What you can do |
| --- | --- |
| Movement | Look around in first or third person with six degrees of freedom. In first person, walk within your play space, crouch and lean out of cover. |
| Hands and climbing | Tracked controllers drive your character’s arms and fingers in first person. Pick up and throw objects, grab an NPC with either hand, or pull yourself up a wall hand over hand. |
| Melee | Punch, slap, shove or sweep with your forearm. Flick the right stick forward to kick, or flick twice for a jump kick. Adjust punch reach, grip strength and throw assistance separately from impact strength. |
| Weapons | Draw with your right hand from your right hip or either shoulder. Use the native weapon wheel to change your loadout. Support a long gun with your off hand. |
| Driving | Grip the steering wheel or use the left stick. Adjust seat height, smooth out bumps or switch to third person automatically while driving. |
| HUD and menus | Set the size and distance of the floating HUD. Put health, stamina and focus on the back of either hand. Point and click through the English or Simplified Chinese menus. |
| Trainer | Use the built-in GHST Trainer to spawn vehicles, browse weapons, teleport to a waypoint or change the weather and time of day. |

First-person hand interactions use two tracked controllers and **VRIK**. You can adjust haptic feedback for contact, grabs and steering. With **Head aiming** enabled, first person falls back to headset aim when VRIK is off or a controller disconnects. In third person, hold the aim button to aim with your head.

## Graphics and performance

- **Enhanced AFW** is under **VR → Rendering**. Select **Alternate Frame Warping** and set **AFW method** to **Enhanced Combined Warping**. Standard AFW modes, Alternate Eye Rendering and DIBR are also available.
- **Headset output** lets you adjust per-eye resolution and enable late reprojection to account for head turns.
- **Upscaling** options include DLSS, FSR 3.1, FSR 4 and XeSS. Foveated upscaling can keep the high-detail region fixed or follow your gaze. DLSS NR has separate foveation controls.
- **VR frame generation** offers FSR, DLSS, XeSS, ANR and PureDark’s experimental **PD Frame Synthesis (PDFS)**. PDFS Hybrid mode interpolates between rendered frames and briefly extrapolates when a frame arrives late. You can also select interpolation or extrapolation alone.
- **Desktop 3D** supports side-by-side, over-under and LeiaSR output.

Graphics options depend on your GPU and installed runtimes. Gaze tracking requires a compatible headset and runtime.

## Inside the menu

Press **Ctrl + Alt + Home** to recenter. Under **VR → Bindings**, customize Touch, Touch Plus or Valve Index controls for walking, weapons, driving, the phone and more.

These English screenshots come from the mod’s menu preview. The frame rates and device readings are sample values. Select an image to see it at full size.

[![GTA6VR overview with OpenXR, stereo rendering and runtime status](media/menu/overview.png)](media/menu/overview.png)

| Head and hand tracking | Headset output and resolution |
| --- | --- |
| [![OpenXR tracking, VRIK and head aiming](media/menu/tracking.png)](media/menu/tracking.png) | [![Per-eye resolution and desktop mirror settings](media/menu/display.png)](media/menu/display.png) |

| Touch Plus · On foot | Valve Index · Armed |
| --- | --- |
| [![Quest 3 Touch Plus controls on foot](media/menu/touch.png)](media/menu/touch.png) | [![Valve Index controls with a weapon drawn](media/menu/index.png)](media/menu/index.png) |

| Melee and throwing | Trainer shortcuts |
| --- | --- |
| [![Punch speed, reach, grip strength and throw assist](media/menu/melee.png)](media/menu/melee.png) | [![GHST Trainer quick actions and toggles](media/menu/trainer.png)](media/menu/trainer.png) |

| Foveated upscaling | PD Frame Synthesis |
| --- | --- |
| [![Upscaling quality and eye-tracked focus area](media/menu/upscaling.png)](media/menu/upscaling.png) | [![PDFS modes and controller prediction](media/menu/pdfs.png)](media/menu/pdfs.png) |

## Credits

[GHST Trainer](https://github.com/ghstace/ghst-trainer)
