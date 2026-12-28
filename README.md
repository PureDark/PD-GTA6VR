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

I recommend **[VODKA Continued](https://git.gtahub.st/ClemEsBot1/vodka-continued)** (Native), followed by **[LMB](https://github.com/larp-more-better/larp-more-better)** and **[Darner](https://git.gtahub.st/TrustNo1/Darner)**. The original [VODKA](https://git.gtahub.st/github/git.vodka.build--skuza--vodka) still works.

I recommend setting your headset to **72 Hz** and aiming for **at least 30 FPS** before frame generation.

1. Install your launcher and select your GTA VI game folder. In VODKA Continued, choose **Native** under **Settings → Graphics → Experimental → Renderer**. In LMB, select **Prepare to Play**.
2. In the launcher’s graphics settings, select **DLSS** and turn **Frame Generation** off.
3. Extract `mods` and `Start-GTA6VR.cmd` from the ZIP directly into your launcher folder.
4. Double-click **`Start-GTA6VR.cmd`** to launch the game. **This is required for VODKA Continued.**
5. Press **End** and enable **VR → OpenXR**. In VR, toggle the menu with **X + Y** on the left controller (**A + B** on Valve Index).

## Playing in VR

Use two tracked controllers with **VRIK** or a gamepad with **Head aiming**.

| Feature | How to play |
| --- | --- |
| Movement | Walk, crouch, lean and climb. |
| Hands | Grab, throw, eat and drink. |
| Melee | Punch, slap or shove. Flick the **right stick** forward once to kick, twice to jump kick. |
| Driving | Steer with the wheel, handlebars or **left stick**. Auto drive supports cruising and GPS. |
| Flying | Right controller · **B** yaw left · **A** yaw right |
| HUD | Show health, stamina and focus on either wrist. |
| Trainer | Spawn vehicles, get weapons, teleport or change the weather. |

### Drawing and holstering weapons

On foot in first person, reach to a hip or shoulder with your right hand and press **Grip**.

- **Handguns** — Press **Grip** again at the same hip to holster.
- **Long guns** — Return the gun to the same shoulder to stow it.

[![Right hip for handgun 1, left hip for handgun 2. Left shoulder for the weapon wheel’s left slot, right shoulder for its bottom slot.](media/weapon-draw-zones.svg)](media/weapon-draw-zones.svg)

## Graphics and performance

- **Enhanced AFW** — **VR → Rendering → AFW method → Enhanced Combined Warping** (default). Standard AFW, AER and DIBR are also supported.
- **Headset** — Per-eye resolution and late reprojection.
- **Upscaling** — DLSS, FSR 3.1, FSR 4 and XeSS. Fixed or eye-tracked foveation.
- **Frame generation** — FSR, DLSS, XeSS, ANR and **PD Frame Synthesis (PDFS)**.
- **Desktop 3D** — Side-by-side, over-under and LeiaSR.

## Inside the menu

Press **Ctrl + Alt + Home** to recenter. Remap controls under **VR → Bindings**.

*Menu previews show sample readings. Click to enlarge.*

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

- [GHST Trainer](https://github.com/ghstace/ghst-trainer)
- [Kerosene](https://github.com/ACDevkit/Kerosene)
- [VI-vr-port](https://git.gtahub.st/dariulone/VI-vr-port)
