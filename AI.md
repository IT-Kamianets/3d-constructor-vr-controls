# AI.md: 3d-constructor-vr-controls (for coding agents)

`com.itkamianets.3d-constructor-vr-controls` turns XR controllers into a `CharacterCommand` for VR games built on
the IT-Kamianets 3D Engine. It is the VR counterpart of `3d-constructor-character-view-controls`: the same command,
so the motor, the network and bots do not care which device made it. It reads actions and poses through
`3d-unity-input`, drives the `CharacterMotor` of `3d-unity-character`, and sits on the `XRCharacterRig` of
`3d-unity-xr` (a dependency, along with the Input System). It never reads a device itself and holds no game rules.
Namespace `ITKamianets.Engine.VR`, assembly `ITKamianets.Engine.VR.Controls` (Runtime),
`ITKamianets.Engine.VR.Controls.Editor` (Editor, no code yet). Unity 6000.6. Version in `package.json`.

## Public API by file

| File | Public API |
| --- | --- |
| `Runtime/VRControls.cs` | `VRControls` (MonoBehaviour, requires `CharacterMotor` and `XRCharacterRig`, `DefaultExecutionOrder(-40)`): `Settings`, `LastCommand` (the `CharacterCommand` sent this frame); nested `enum MoveDirection { Head, OffHand }` and serializable `VRControlsSettings`: `MoveRelativeTo`, `SprintToggle`, `CrouchToggle`, `CrouchByHeadBelow` (share of standing eye height, 0 turns it off), `FollowDeadZone` (m), `FollowTime` (s). |
| `Runtime/HandAim.cs` | `HandAim` (MonoBehaviour, requires `XRCharacterRig`, implements `IAimSource`): `Hand` (get/set; the dominant hand from `EngineInput.DominantHand` unless a fixed one is set), `OffHand`, `Anchor` (the hand transform, null when untracked), `TryGetAimRay(out Ray)`. |
| `Runtime/ITKamianets.Engine.VR.Controls.asmdef` | Runtime assembly (references Core, Input, Character, XR, Input System). |
| `Editor/`, `Tests/Runtime`, `Tests/Editor` | Editor assembly and NUnit test assemblies. No code or test cases yet. |

## Usage rules

- Put `VRControls` next to the `CharacterMotor` and the `XRCharacterRig` of the local player only (an owner-only
  component in a networked game). A typical VR player has `XRCharacterRig`, `VRControls` and `HandAim`.
- Gameplay that aims (a spell, a tool) reads `IAimSource`: `HandAim` gives the hand ray in VR and the screen
  centre on flat screens, so game code never mentions XR.
- Pick VR or flat controls with `XRModeSwitch` from `3d-unity-xr`, or leave `CharacterViewControls` on the same
  object: it yields to `VRControls` in a headset (found by the component name `VRControls`).
- The body faces where the head looks; the right stick turns the rig (the rig does it, choice in `XRComfort`).
  Do not turn the character from outside.
- No game code here: anything specific to one game belongs to the game.

## Traps

- Execution order -40: after the rig (-50) has read the head, before the motor steps. Do not change either.
- While `VRControls` is enabled, the Player map listens to XR controllers only, so keys used by an XR simulator do
  not also walk the character. Disabling it restores the other devices.
- Stepping in the room: with the stick idle, the body walks after the head (`HeadOffset` of the rig), so walls
  still block. Steps smaller than `FollowDeadZone` (5 cm) are ignored; `FollowTime` is how fast the body catches up.
  The controls set `XRCharacterRig.BodyFollowsHead` and `Motion` (vignette) themselves.
- Real crouching: the command crouches when the head drops below `CrouchByHeadBelow` (75 percent of standing eye
  height). The eye height is set by `XRCharacterRig.Recenter()`, so recenter when the player stands up straight.
- With gameplay input off (`PlayerEnabled` false, a menu is open) the controls send no movement.
- `HandAim.Anchor` is null while the hand is not tracked; `TryGetAimRay` then returns false.
- Every visible file or folder in this package needs its `.meta` with a unique guid, committed. Create C# files
  in Unity (it writes the `.meta`), or copy the guid format by hand and check with
  `node .release/check-package.mjs`. Never rename a file without its `.meta`: references use the guid.

## Verification honesty

CI does not run Unity (no license): C# is not compiled and `Tests/` do not run there. CI checks the changeset,
`package.json`, the `.meta` pairs and the release step. Compile and run the Test Runner (EditMode and PlayMode)
in Unity 6000.6 before opening a pull request, and say so in it. Walking, turning and crouching need a headset or
the XR Interaction Toolkit's Device Simulator; say which one you used.

## Releasing

Not by hand. Add `.changeset/<topic>.md`; the owner merges; the "chore(release): publish" pull request bumps
`package.json` and writes `CHANGELOG.md`; merging it creates the tag `v<version>` and a GitHub release.
See `AGENTS.md` and `CONTRIBUTING.md`.
