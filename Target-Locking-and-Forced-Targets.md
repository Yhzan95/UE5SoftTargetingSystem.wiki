# Target Locking and Forced Targets

Soft Targeting includes two different mechanisms for keeping a target stable: **target lock** and **forced target**.

Neither mechanism controls the camera or movement.

## Target Lock

Use `Lock Current Target` when an attack has already committed to an opponent and should not switch mid-animation.

Typical flow:

```text
Find Best Target
    -> Lock Current Target
    -> Start attack
    -> Rotate / Motion Warp / animate
    -> Finish or interrupt attack
    -> Unlock Current Target
```

Functions:

- `Lock Current Target`
- `Unlock Current Target`
- `Is Target Locked`

A locked target is intended to preserve the opponent selected for an attack that is already in progress.

## Forced Target

A forced target has stronger priority than normal automatic selection and is intended for scripted or explicit actions such as:

- grabs;
- throws;
- finishers;
- contextual executions;
- scripted combat sequences.

Functions:

- `Force Target`
- `Clear Forced Target`
- `Has Forced Target`

Always call `Clear Forced Target` when the scripted action ends.

## Invalid or Destroyed Targets

If a locked or forced target is destroyed or becomes invalid, the plugin releases it automatically.

## Persistence Is Different

Target persistence is not a lock. `Current Target Bonus` and `Target Switch Threshold` only make small score differences less likely to switch the current target. Strong deliberate input can still override persistence when `Input Overrides Persistence` is reached.
