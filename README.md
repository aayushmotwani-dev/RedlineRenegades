# Redline Renegades — 3D motorcycle racing in Unity and C#

[Download the Windows build](https://github.com/aayushmotwani-dev/RedlineRenegades/releases/latest)

Race five rivals up a 2.1 km mountain pass. You can strike to either side, dodge traffic and manage damage to both the bike and rider. I built this playable slice in Unity 6000.5.3f1.

The scene uses a procedural late-afternoon sky, aerial perspective, balanced three-tone ambient lighting, restrained color grading, micro-normal road detail, reflective roadside markers, curve chevrons, refined motorcycle construction and correctly animated traffic wheels.

![Racing up the mountain road, position 4 of 6](Preview/Gameplay.png)

| Starting grid | Title screen |
|---|---|
| ![Six riders on the starting grid](Preview/StartingGrid.png) | ![Title screen with objective and controls](Preview/Title.png) |

## Play the Windows build

Download the Windows ZIP and `SHA256SUMS.txt` from the [latest release](https://github.com/aayushmotwani-dev/RedlineRenegades/releases/latest). The Windows player is unsigned. You can also preview the screenshots above or open the source in Unity.

In PowerShell, from the download folder, run

```powershell
Get-FileHash .\RedlineRenegades-Windows.zip -Algorithm SHA256
```

Compare the hash with the entry in `SHA256SUMS.txt`. A match checks file integrity. If the values differ or Windows blocks the app, stop and use the Unity source instructions below.

Extract the entire ZIP. If you trust the source, open `RedlineRenegades.exe` and press **Enter** on the title screen. The HUD scales with the window.

No installation, Unity account or VR headset is required for the Windows build.

## Controls

| Action | Keys |
|---|---|
| Throttle / brake | W / S or Up / Down |
| Steer | A / D or Left / Right |
| Strike left / right | Q / E |
| Overtake boost | Space |
| Recover to the route | R |
| Pause / resume | Escape |
| Restart after the result | R |

## Open the source in Unity

1. Install Unity Hub and Unity Editor **6000.5.3f1** with **Windows Build Support (Mono)**.
2. In Unity Hub choose **Add > Add project from disk**.
3. Select this `RedlineRenegades` folder, not the `Builds` folder.
4. Let Unity import the project. Open `Assets/Redline/Scenes/RedlineRenegades.unity` if it is not already open.
5. Press the Play button in the Unity toolbar.

To make a fresh Windows build, use **Redline Renegades > Build Windows Demo** in Unity’s top menu. The executable is written to `Build/Windows` (generated locally and not committed; the committed copy is `Builds/RedlineRenegades-Windows.zip`).

## Technical highlights

- The point-to-point race uses Catmull–Rom route sampling for road generation, rider progress, lane positions, traffic and safe recovery.
- The motorcycle is an actively stabilized Rigidbody tuned for arcade readability, with speed-sensitive steering, lean, boost and continuous collision detection.
- Melee is a directional state machine with wind-up, a single active hit window, recovery, side validation and readable feedback.
- Rivals make local lane, overtake and attack decisions with restrained catch-up logic rather than teleporting or receiving hidden invulnerability.
- The chase camera changes framing with speed, anticipates the road and corrects for occlusion.
- The UI covers title, countdown, race HUD, pause, victory, defeat and replay at multiple window sizes.
- The project includes a command-line gameplay smoke test and automated screenshot capture used to verify physics, route progress and presentation.

## Art and audio

The road, terrain meshes, bike/rider models, materials, effects and audio are constructed by the project at runtime from deliberately authored systems and palettes. Selected race-event props come from Kenney’s CC0 Racing Kit. The display font is Oxanium under the SIL Open Font License. See `THIRD_PARTY_NOTICES.md`.

The game is an original genre exercise. It does not include Road Rash names, characters, locations, UI, music or art.

See `DESIGN_PLAN.md` for the design rationale, architecture and quality gates.

## License

[MIT](LICENSE) for my own code. The Kenney props and the motorcycle by Teh_Bucket (both CC0) and the Oxanium font (SIL Open Font License) keep their own licenses, see [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

---

[Aayush Motwani](https://github.com/aayushmotwani-dev) · [Engineering portfolio](https://aayushmotwani.vercel.app/)
