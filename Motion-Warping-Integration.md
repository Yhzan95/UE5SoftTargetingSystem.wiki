# Motion Warping Integration

Soft Targeting does not depend on Motion Warping and does not trigger a Motion Warp by itself. It only exposes targeting data and a helper transform that your own combat system can consume.

## Recommended Flow

```text
Attack Input
    -> Find Best Target
    -> Lock Current Target
    -> Get Motion Warp Transform
    -> Add / update your Motion Warping target
    -> Play attack montage
    -> Perform hit detection
    -> Unlock Current Target
```

## `Get Motion Warp Transform`

`Get Motion Warp Transform` calculates a position and rotation in front of the current target.

Use **Stop Distance** to prevent the player from warping directly into the target's capsule or center point.

The helper is useful for:

- lunging punches;
- short dashes;
- grabs;
- finishers;
- root-motion attacks that need to end at a controlled distance from the enemy.

## Range Tolerance

`Range Tolerance` is especially useful with Motion Warping.

A target can be selected slightly outside the attack's real `Max Range` while `In Attack Range` remains false. Your combat logic can then rotate or warp toward the selected enemy before the hit frame.

For attacks that must never pull the player toward an out-of-range enemy, use a small tolerance or set it to `0`.
