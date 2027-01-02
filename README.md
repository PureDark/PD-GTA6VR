# GTA6VR by PureDark

GTA6VR brings *Grand Theft Auto VI* single-player to OpenXR headsets. Its default rendering mode, **Enhanced AFW (Alternate Frame Warping)**, can deliver **nearly flawless stereoscopic 3D**.

Draw a pistol from either hip, reach over your shoulder for a rifle, or grab the wheel and steer. You can also play with a gamepad and aim with your headset.

**GTA6VR will be open source soon.** The mod is still in development. The current Windows setup targets the Xbox 1.0.2.1 game build. This repository contains the feature overview, menu screenshots and test footage.

## Melee in motion

[![A punch sends an NPC flying, another launches a car, and one hand lifts an NPC off the ground](media/melee-highlights.webp)](media/melee-tests.mp4)

## Installation

**[Download the latest GTA6VR ZIP from Releases](https://github.com/PureDark/PD-GTA6VR/releases/latest)**

**GTA6VR requires Native rendering.** Legacy rendering is no longer supported.

| Launcher | Tested version | Recommendation |
| --- | --- | --- |
| **[CNF 2.0](https://git.gtahub.st/recklessfish/CNF-Larp/releases/tag/v2027.01.01.10.14)** | **v2027.01.01.10.14** | **First choice.** Highest FPS in our tests. Use this exact build. |
| [Darner](https://git.gtahub.st/TrustNo1/Darner) | **v2026.12.30.01** | **Second choice.** We tested Darner the most, and it delivered the most consistent image quality. |
| [LMB](https://github.com/larp-more-better/larp-more-better) | **v0.9.1** | Third choice. |

### CNF 2.0 setup

1. Run CNF’s **`configure.cmd`** once and select `game_scarlett_master.exe` in your GTA VI folder.
2. Extract the GTA6VR ZIP into the **CNF root folder**. `mods` and `Start-GTA6VR-Native.cmd` should sit alongside `bin`.
3. Launch the game with **`Start-GTA6VR-Native.cmd`**.
4. If VR is off, press **End** and enable **VR → OpenXR**. In VR, press **X + Y** on the left controller (**A + B** on Valve Index) to open the menu.

**Updates** — The launcher checks GitHub at startup. When prompted, press **Y** to update or **Enter** to keep playing your installed version.

For best results, set your headset to **72 Hz** and aim for **at least 30 FPS** before frame generation.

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

- **Rendering** — Enhanced AFW is the default. You can also select Native Stereo in VR.
- **Theater mode** — Play in stereo on a floating screen and switch back to immersive VR at any time.
- **Headset** — Per-eye resolution and late reprojection.
- **Upscaling** — DLSS, FSR 3.1, FSR 4 and XeSS. Fixed or eye-tracked foveation.
- **Frame generation** — FSR, DLSS, XeSS, ANR and **PD Frame Synthesis (PDFS)**.
- **Desktop 3D** — Side-by-side, over-under and LeiaSR.

### Settings for 16 GB cards

If you are below 30 FPS before frame generation, or graphics memory runs full, try these in order:

| Change | FPS before frame generation | Graphics memory |
| --- | --- | --- |
| Defaults, headset at 120 Hz | 27 | 11.7 GB |
| Headset at **72 Hz** | 31 | 11.7 GB |
| Also **Series S** profile, **draw distance scale** 70%, **crowd** and **traffic density** 75% | 36 | 10.7 GB |
| Also upscaling quality **Performance** | 43 | 9.3 GB |

The Series S profile is in the VODKA Continued launcher. Draw distance, crowds and traffic are in its **F10** menu.

*v0.1.64 with VODKA Continued 1.1.3 on an RTX 5070 Ti and Core Ultra 7 265F, 2496 × 2688 per eye. Average of four directions at one place in town, measured with a simulated headset. A real one also needs the graphics card for streaming, so expect less.*

## Inside the menu

| Default shortcut | Touch / Touch Plus | Valve Index | Keyboard |
| --- | --- | --- | --- |
| Recenter (tap) | **Left X + right stick click** | **Left A + right stick click** | **Ctrl + Alt + Home** |
| Switch first/third person (hold 0.7 s) | **Left X + right stick click** | **Left A + right stick click** | — |
| Toggle menu | **Left X + Y** | **Left A + B** | **End** |

Remap controls under **VR → Bindings**.

*v0.1.58 menu previews with sample readings. Click to enlarge.*

[![GTA6VR overview with OpenXR, stereo rendering and runtime status](media/menu/overview.png)](media/menu/overview.png)

| Head and hand tracking | Headset output and resolution |
| --- | --- |
| [![OpenXR tracking, VRIK and head aiming](media/menu/tracking.png)](media/menu/tracking.png) | [![Per-eye resolution and desktop mirror settings](media/menu/display.png)](media/menu/display.png) |

| Touch Plus · On foot | Valve Index · On foot |
| --- | --- |
| [![Quest 3 Touch Plus controls on foot](media/menu/touch.png)](media/menu/touch.png) | [![Valve Index controls on foot](media/menu/index.png)](media/menu/index.png) |

| Melee and throwing | Immersion |
| --- | --- |
| [![Punch speed, reach, grip strength and throw assist](media/menu/melee.png)](media/menu/melee.png) | [![Glasses, hats and motion controls for eating and drinking](media/menu/immersion.png)](media/menu/immersion.png) |

| Trainer · Quick actions | Trainer · Vehicles |
| --- | --- |
| [![Trainer shortcuts and quick toggles](media/menu/trainer.png)](media/menu/trainer.png) | [![Search, favorite and spawn vehicles](media/menu/vehicles.png)](media/menu/vehicles.png) |

| Foveated upscaling | PD Frame Synthesis |
| --- | --- |
| [![Upscaling quality and eye-tracked focus area](media/menu/upscaling.png)](media/menu/upscaling.png) | [![PDFS frame generation and controller prediction](media/menu/pdfs.png)](media/menu/pdfs.png) |

## Credits

- [GHST Trainer](https://github.com/ghstace/ghst-trainer)
- [Kerosene](https://github.com/ACDevkit/Kerosene)
- [VI-vr-port](https://git.gtahub.st/dariulone/VI-vr-port)
