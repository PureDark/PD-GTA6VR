# GTA6VR by PureDark

GTA6VR brings *Grand Theft Auto VI* single-player to OpenXR headsets. Its default rendering mode, **Enhanced AFW (Alternate Frame Warping)**, can deliver **nearly flawless stereoscopic 3D**.

Draw a pistol from either hip, reach over your shoulder for a rifle, or grab the wheel and steer. You can also play with a gamepad and aim with your headset.

**GTA6VR will be open source soon.** The mod is still in development. The current Windows setup targets the Xbox 1.0.2.1 game build. This repository contains the feature overview, menu screenshots and test footage.

## Melee in motion

[![A punch sends an NPC flying, another launches a car, and one hand lifts an NPC off the ground](media/melee-highlights.webp)](media/melee-tests.mp4)

**[Watch the melee tests · 50 seconds · 1080p MP4](media/melee-tests.mp4)**

The two punches in the preview use **100× impact**. The one-handed lift uses a separate grip strength setting. In the full video, watch a palm strike, a forearm sweep and a three-punch combo at **1×**, then compare hits on the same car model at 10× and 100×.

These silent clips show single-player gameplay with simulated OpenXR headset and controller input. The game handles collisions, damage and ragdoll reactions.

## Installation

**[Download the latest GTA6VR ZIP from Releases](https://github.com/PureDark/PD-GTA6VR/releases/latest)**

You can use any GTA VI launcher. My first choice is **[LARP More Better (LMB)](https://github.com/larp-more-better/larp-more-better)**, followed by **[Darner](https://git.gtahub.st/TrustNo1/Darner)**. They delivered nearly identical game frame rates in a simulated VR test. [VODKA](https://git.gtahub.st/github/git.vodka.build--skuza--vodka) also works, but its game frame rate was **about 16.5% lower than LMB’s** under the same conditions.

<details>
<summary>Compare launcher performance in GTA6VR v0.1.47</summary>

| Launcher | Game FPS | XR submissions/s | Game CPU usage |
| --- | ---: | ---: | ---: |
| LMB 0.9.1 | **41.59** | 71.98 | 39.9% |
| Darner | 41.30 | 71.97 | 38.8% |
| VODKA | 34.73 | 71.76 | 59.6% |

I loaded the same save and stood still in first person for each run. The simulated PICO headset ran at 3212 × 2972 per eye and 72 Hz. All three runs used 65% post-processing scale, a 4K side-by-side preview and PDFS. The test excluded headset streaming and desktop compositing.

CPU usage was higher with VODKA. The number of side-by-side frames produced also varied across launchers, so the exact bottleneck is still unclear.

</details>

I recommend setting your headset to **72 Hz** and aiming for **at least 30 FPS** before frame generation.

1. Install your launcher and select your GTA VI game folder. In LMB, open `larp-launcher.exe` and select **Prepare to Play**.
   <details>
   <summary>VODKA only — Runtime downloads and Streamline</summary>

   Open **System → Runtimes** and download **NVIDIA DLSS**, **DLSS NR** (DLSS 5 Neural Rendering) and **AMD FidelityFX** (FFX).

   **Do not download Streamline.** If you already downloaded it, temporarily rename VODKA’s `streamline` folder to `streamline.disabled`. Leave `mods/GTA6VR/PDPerf/Streamline` unchanged.

   </details>

2. In the launcher’s graphics settings, select **DLSS** as the upscaler and turn **Frame Generation** off. Keep it off even if you enable VR frame generation in GTA6VR.
3. Extract the `mods` folder from the ZIP directly into your launcher folder (next to `larp-launcher.exe` for LMB).
4. Start the game and press **End** to open the GTA6VR menu. Enable **OpenXR** under **VR**. In VR, press **X + Y** together on the **left controller** to open or close the menu. On **Valve Index**, press **A + B** together on the **left controller**.

## Playing in VR

| Feature | What you can do |
| --- | --- |
| Movement | Look around in first or third person with six degrees of freedom. In first person, walk within your play space, crouch and lean out of cover. When looking down at your holsters, you can turn your head up to 45° to either side before your body follows. |
| Hands and climbing | Tracked controllers drive your character’s arms and fingers in first person. Pick up and throw objects, grab an NPC with either hand, or climb hand over hand. Brief tracking interruptions no longer break your grip on a wall. |
| Melee | Punch, slap, shove or sweep with your forearm. Flick the right stick forward to kick, or flick twice for a jump kick. Adjust punch reach, grip strength and throw assistance separately from impact strength. |
| Weapons | [Draw from either hip or shoulder](#drawing-and-holstering-weapons) with your right hand. Change your loadout with the weapon wheel and steady a long gun with your left hand. |
| Driving | Grip the steering wheel or use the left stick. Adjust seat height, smooth out bumps or switch to third person automatically while driving. |
| HUD and menus | Set the size and distance of the floating HUD. Put health, stamina and focus on the back of either hand. Point and click through the English or Simplified Chinese menus. |
| Trainer | Use the built-in GHST Trainer to spawn vehicles, browse weapons, teleport to a waypoint or change the weather and time of day. |

First-person hand interactions use two tracked controllers and **VRIK**. You can adjust haptic feedback for contact, grabs and steering. With **Head aiming** enabled, first person falls back to headset aim when VRIK is off or a controller disconnects. In third person, hold the aim button to aim with your head.

### Drawing and holstering weapons

In first person on foot, reach into one of the four zones with your **right hand**. A short vibration tells you a weapon is available. Press **Grip** to draw.

[![Rear and side views of the four draw zones. Each zone is 28 cm across. Shoulder zones are at eye level, 17 cm back and 18 cm to either side. Hip zones follow the handguns.](media/weapon-draw-zones.svg)](media/weapon-draw-zones.svg)

- **Handguns** sit in the two blue zones at your waist. Reach to your **right hip** for the first handgun or across to your **left hip** for the second. To holster it, return to the same hip and press **Grip** again.
- **Long guns** use the two orange zones just behind your head at eye level. Reach over your **left shoulder** for the weapon wheel’s left slot or your **right shoulder** for the bottom slot. Bring the gun back to the same shoulder to stow it automatically.

## Graphics and performance

- **Enhanced AFW** is under **VR → Rendering**. Select **Alternate Frame Warping** and set **AFW method** to **Enhanced Combined Warping**. Standard AFW modes, Alternate Eye Rendering and DIBR are also available.
- **Headset output** lets you adjust per-eye resolution and enable late reprojection to account for head turns.
- **Upscaling** options include DLSS, FSR 3.1, FSR 4 and XeSS. Foveated upscaling can keep the high-detail region fixed or follow your gaze. DLSS NR has separate foveation controls.
- **VR frame generation** offers FSR, DLSS, XeSS, ANR and PureDark’s experimental **PD Frame Synthesis (PDFS)**. In stereo VR, PDFS Hybrid mode interpolates between rendered frames and briefly extrapolates when a frame arrives late. You can also select interpolation or extrapolation alone. PDFS also supports 2× frame interpolation for flat-screen play, desktop stereo 3D and Mono VR.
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
