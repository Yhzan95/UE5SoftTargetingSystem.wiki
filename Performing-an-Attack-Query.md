# Performing an Attack Query

For attacks, the recommended entry point is `Find Best Target` with an attack-specific `Soft Targeting Request`.

## Recommended Blueprint Flow

```text
Attack Input
  -> Make Default Request
  -> Set Max Range / Max Angle / Range Tolerance
  -> Find Best Target
  -> Is Valid?
       Yes -> Lock Current Target
            -> Rotate or Motion Warp toward target
            -> Play attack montage
            -> Perform hit trace / combat logic
            -> Unlock Current Target when attack ends
       No  -> Attack without a target or cancel, depending on your design
```

## C++ Example

```cpp
FSoftTargetingRequest Request = SoftTargeting->MakeDefaultRequest();
Request.MaxRange = 180.0f;
Request.MaxAngle = 70.0f;
Request.RangeTolerance = 60.0f;

if (AActor* Target = SoftTargeting->FindBestTarget(Request))
{
    SoftTargeting->LockCurrentTarget();
    StartAttack(Target);
}
```

Call `UnlockCurrentTarget()` when the attack state or montage ends, including interruptions.

## Request Options

| Option | Default | Description |
|---|---:|---|
| `Max Range` | 250 cm | Real attack range. A target inside this distance reports `In Attack Range = true`. |
| `Max Angle` | 90° | Half-aperture of the hard selection cone. Targets outside it are rejected. |
| `Range Tolerance` | 80 cm | Extra distance in which a target may remain selectable while still reporting out of attack range. |
| `Use Input Direction` | Enabled | Allows movement input to influence scoring for this attack. |
| `Use Camera Direction` | Enabled | Allows camera direction to influence scoring for this attack. |
| `Require Line Of Sight` | Enabled | Requires a visible target for this attack. |
| `Apply Persistence` | Enabled | Applies current-target bonus and switch threshold. |
| `Respect Target Lock` | Enabled | Returns an existing locked target instead of selecting a new one. |
| `Update Current Target` | Enabled | Stores the result in `Current Target` and fires the corresponding events. |

> `Max Angle` is a half-aperture. `90°` covers the entire front half, not a total 90-degree cone.

## Example Attack Shapes

| Attack | Max Range | Max Angle | Range Tolerance |
|---|---:|---:|---:|
| Light punch | 180 cm | 70° | 40–60 cm |
| Roundhouse kick | 250 cm | 120° | 60–100 cm |
| Heavy attack | 220 cm | 80° | 60 cm |
| Sweep | 220 cm | 180° | 50 cm |
| Dash attack | 450 cm | 45° | 100–150 cm |
| Grab | 160 cm | 60° | 0–30 cm |

Use `Find Best Target For Attack` when you only need a convenience wrapper for range, angle, and whether to update the current target.
