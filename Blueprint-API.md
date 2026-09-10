# Blueprint API

This page summarizes the Blueprint-facing API exposed by the Soft Targeting component.

## Selection

| Function | Purpose |
|---|---|
| `Refresh Targets` | Immediately evaluates background candidates and updates `Current Target`. |
| `Find Best Target` | Runs a complete attack-specific query. Recommended when an attack input is pressed. |
| `Find Best Target For Attack` | Convenience wrapper using range, angle, and current-target update options. |
| `Get Current Target` | Returns the current target or `None`. |
| `Has Target` | Returns whether a valid current target exists. |
| `Get Sorted Targets` | Returns the latest detailed candidate ranking. |
| `Get Targets In Range` | Returns valid targets within a distance without sorting. A range of `0` uses `Targeting Radius`. |

## Validation and Information

| Function | Purpose |
|---|---|
| `Is Valid Target` | Applies general target filters without the attack cone or visibility test. |
| `Is Target In Attack Range` | Checks whether a target is inside the given attack range. |
| `Calculate Target Score` | Calculates an actor's score using the component's default settings. |
| `Get Soft Target Location` | Returns the target point used for an actor. |
| `Get Direction To Current Target` | Returns the normalized direction toward the current target. |
| `Get Rotation To Current Target` | Returns the yaw rotation needed to face the current target. |
| `Get Distance To Current Target` | Returns distance to the current target, or `-1` when no target exists. |
| `Get Current Target Location` | Returns the current target's resolved aim location. |
| `Make Default Request` | Builds a request from the component's default attack settings. |

## Locking and Forced Targets

| Function | Purpose |
|---|---|
| `Lock Current Target` | Keeps the current target stable during an attack. Does not affect camera or movement. |
| `Unlock Current Target` | Releases the target lock. |
| `Is Target Locked` | Returns whether a target lock is active. |
| `Force Target` | Pins a valid target until explicitly cleared. Useful for grabs and finishers. |
| `Clear Forced Target` | Returns selection to the automatic system. |
| `Has Forced Target` | Returns whether a forced target is active. |

## Ignored Actors

| Function | Purpose |
|---|---|
| `Add Ignored Actor` | Temporarily excludes an actor from all target queries. |
| `Remove Ignored Actor` | Allows that actor to be considered again. |
| `Clear Ignored Actors` | Clears the ignore list. |
| `Get Ignored Actors` | Returns the current ignore list without destroyed references. |

## Input and Motion Warping

| Function | Purpose |
|---|---|
| `Set Movement Input Direction` | Supplies a world-space movement direction. Vector length represents input magnitude. |
| `Clear Movement Input Direction` | Clears manually supplied movement input. |
| `Get Effective Input Direction` | Returns the direction currently used by targeting. |
| `Get Effective Input Magnitude` | Returns the current input magnitude from `0` to `1`. |
| `Get Motion Warp Transform` | Calculates a target-facing position and rotation with a configurable stopping distance. |

## Blueprint Events

| Event | Fired when |
|---|---|
| `On Target Changed` | `Current Target` changes. Both old and new targets may be `None`. |
| `On Target Found` | A valid actor becomes the current target. |
| `On Target Lost` | The previous target stops being current. |
| `On Candidate Entered` | An actor becomes a valid background candidate. |
| `On Candidate Exited` | An actor stops being a valid background candidate. |
| `On Target Became Obstructed` | The current target remains hidden longer than `Line Of Sight Grace Time`. |
| `On Target Became Visible` | An obstructed current target becomes visible again. |
| `On Target Left Attack Range` | The current target leaves `Default Attack Range`. |
| `On Target Back In Range` | The current target returns to `Default Attack Range`. |

Candidate events are emitted by the background refresh, not by narrow per-attack queries.

## Target Data Returned by `Get Sorted Targets`

| Field | Meaning |
|---|---|
| `Actor` | Candidate actor. |
| `Final Score` | Final weighted score, including persistence when applicable. |
| `Distance` | Distance to the resolved target point in centimeters. |
| `Angle` | Angle between player forward direction and the target. |
| `Direction Score` | Alignment with character facing. `1` means directly ahead. |
| `Input Score` | Alignment with movement input. `0` when input is inside the dead zone. |
| `Camera Score` | Alignment with camera direction. |
| `Distance Score` | Normalized proximity score. |
| `Priority Score` | Priority supplied by the target interface. |
| `Persistence Bonus` | Bonus applied to the current target. `0` for other candidates. |
| `In Attack Range` | True when the candidate is inside `Max Range`, excluding tolerance. |
| `Has Line Of Sight` | Visibility result when this candidate required a trace. |
| `Target Location` | World-space point actually used for targeting. |

## `SoftTargetableInterface`

| Function | Purpose |
|---|---|
| `Can Be Soft Targeted` | Exposes temporary targetability state. |
| `Is Target Alive` | Exposes whether the target is alive. |
| `Get Soft Target Location` | Supplies an exact aim point. |
| `Get Soft Target Priority` | Supplies a normalized priority used when priority scoring is enabled. |
