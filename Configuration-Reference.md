# Configuration Reference

All options are available on the **Soft Targeting** component in the Details panel.

## Detection

| Option | Default | Description |
|---|---:|---|
| `Targeting Radius` | 600 cm | Maximum detection radius. Every request is limited by this radius even if its `Max Range` is larger. A value around 500–800 cm is suitable for many brawlers. |
| `Target Object Types` | Pawn | Collision object types searched by the Sphere Overlap. Targets must use one of these types and allow collision queries. |
| `Max Tracked Targets` | 24 | Maximum number of candidates retained after score calculation. Helps limit cost in large crowds. |
| `Use 2D Direction` | Enabled | Ignores Z height in direction and angle calculations. Recommended for ground-based combat. |
| `Use 2D Distance` | Enabled | Ignores Z height in distance calculations. Prevents small vertical offsets from unfairly penalizing targets. |

`Targeting Radius` is the general search area, not necessarily the attack range. It should normally be larger than `Default Attack Range`.

## Filtering

| Option | Default | Description |
|---|---:|---|
| `Require Soft Targetable Interface` | Disabled | When enabled, only actors implementing `SoftTargetableInterface` are accepted. |
| `Required Target Classes` | Empty | If non-empty, a target must match at least one of the configured classes. |
| `Required Actor Tags` | `Enemy` recommended | A target must have at least one of these standard Actor Tags. These are not Gameplay Tags. |
| `Blocked Actor Tags` | Empty | Immediately rejects actors with any blocked tag, such as `Dead` or `Untargetable`. |
| `Required Gameplay Tags` | Empty | Tags a target must expose through `GameplayTagAssetInterface`. A target without that interface is rejected when this filter is used. |
| `Require All Gameplay Tags` | Disabled | Disabled: any required tag is enough. Enabled: all required tags must be present. |
| `Blocked Gameplay Tags` | Empty | Rejects a target with any blocked Gameplay Tag, such as `State.Dead` or `State.KnockedOut`. |
| `Reject Targets Behind Player` | Disabled | Removes targets considered too far behind the character. Leave disabled if back attacks or wide sweeps are allowed. |
| `Behind Player Angle` | 150° | Angle at which a target is considered behind the player. Used only when behind-player rejection is enabled. |

## Target Point

| Option | Default | Description |
|---|---:|---|
| `Target Socket Name` | `spine_03` | Socket or bone used on a Skeletal Mesh if the target does not override its aim point through the interface. |
| `Fallback Target Height` | 60 cm | Height added to actor location when no socket or interface aim point is available. |

Target point priority: interface location -> socket -> actor location + fallback height.

## Scoring

Weights do not need to sum to `1`. Active criteria are normalized against each other, and a weight of `0` disables that criterion.

| Option | Default | Description |
|---|---:|---|
| `Use Player Direction` | Enabled | Uses the character's current facing direction in the score. |
| `Player Direction Weight` | 0.35 | Importance of character facing. Increase to favor targets directly ahead. |
| `Max Target Angle` | 120° | Angle where the direction score falls to zero. This is not the hard attack cone. |
| `Use Input Direction` | Enabled | Uses movement/stick direction in the score. |
| `Input Direction Weight` | 0.40 | Importance of movement input. This is the main default criterion. |
| `Max Input Angle` | 90° | Angle where the input-direction score falls to zero. |
| `Input Dead Zone` | 0.20 | Minimum input magnitude. Below this value, input scoring is removed from normalization. |
| `Use Camera Direction` | Enabled | Uses camera forward direction in the score. |
| `Camera Weight` | 0.05 | Camera influence. Keep low if camera should only eliminate clearly incoherent choices. |
| `Max Camera Angle` | 100° | Angle where the camera score falls to zero. |
| `Distance Weight` | 0.20 | Favors nearby enemies. Excessive values can make the nearest target win too often. |
| `Priority Weight` | 0.00 | Influence of `Get Soft Target Priority`. Increase for bosses, threats, or scripted targets. |

## Persistence

Persistence reduces target switching caused by small score differences.

| Option | Default | Description |
|---|---:|---|
| `Current Target Bonus` | 0.15 | Bonus added to the current target in close scoring situations. |
| `Target Switch Threshold` | 0.10 | Additional margin a new target must exceed before replacing the current target. |
| `Input Overrides Persistence` | 0.50 | Input magnitude above which deliberate direction bypasses persistence and allows immediate switching. |

If targeting changes too often, increase `Current Target Bonus` or `Target Switch Threshold`. If targeting feels stuck, reduce them or lower `Input Overrides Persistence`.

## Attack Defaults

These values are used by automatic evaluation and `Find Best Target For Attack`. A custom `Find Best Target` request can override them per attack.

| Option | Default | Description |
|---|---:|---|
| `Default Attack Range` | 220 cm | Range where a standard attack is considered able to hit. |
| `Default Attack Angle` | 120° | Half-aperture of the default attack cone. |
| `Default Range Tolerance` | 80 cm | Extra selectable distance outside attack range. Useful for rotation or Motion Warping. Set to `0` for strict range rejection. |

## Line of Sight

| Option | Default | Description |
|---|---:|---|
| `Require Line Of Sight` | Enabled | Rejects targets hidden by level geometry. Can be overridden per request. |
| `Line Of Sight Channel` | Visibility | Trace channel used for visibility checks. Walls should block it. Characters should ideally not block it. |
| `Line Of Sight Eye Height` | 60 cm | Trace start height above the player's origin. |
| `Ignore Other Targets In Line Of Sight` | Enabled | Ignores other candidate actors during visibility traces so one enemy does not block another. |
| `Max Line Of Sight Checks` | 5 | Maximum number of visibility traces per evaluation. Best candidates are checked first. |
| `Line Of Sight Grace Time` | 0.15 s | Briefly keeps a recently visible target to avoid rapid switching around wall or pillar edges. |

## Refresh

| Option | Default | Description |
|---|---:|---|
| `Auto Refresh` | Enabled | Automatically refreshes candidates and `Current Target`. Disable if targeting should only run on attacks. |
| `Target Refresh Interval` | 0.05 s | Interval between automatic evaluations, 20 Hz by default. Debug drawing remains visually smooth because it can update every frame. |

Values around `0.05–0.10 s` are appropriate for many melee games.

## Input

| Option | Default | Description |
|---|---:|---|
| `Auto Read Movement Input` | Enabled | Automatically reads the Pawn's movement input when the game does not call `Set Movement Input Direction`. |
| `Manual Input Valid Time` | 0.20 s | Time manually supplied input remains authoritative before the system falls back to automatic input reading. |

For maximum precision, call `Set Movement Input Direction` from your movement input event using a world-space direction. Call `Clear Movement Input Direction` when input is released.

## Debug

| Option | Default | Description |
|---|---:|---|
| `Debug Targeting` | Disabled | Master debug visualization toggle. |
| `Debug Draw Detection Radius` | Enabled | Draws `Targeting Radius`. |
| `Debug Draw Attack Range` | Enabled | Draws `Default Attack Range`. |
| `Debug Draw Attack Cone` | Enabled | Draws the default attack cone. |
| `Debug Draw Directions` | Enabled | Draws player-facing and input direction. |
| `Debug Draw Target Lines` | Enabled | Draws lines toward evaluated candidates. |
| `Debug Draw Target Spheres` | Enabled | Draws target points. |
| `Debug Draw Candidate Text` | Enabled | Displays candidate name and score. |
| `Debug Draw State Text` | Enabled | Displays current targeting state. |
| `Debug State Text On Screen` | Enabled | Places the summary in a stable screen-space position. |
| `Debug Verbose Scores` | Enabled | Displays score breakdown instead of only final score. |
| `Debug Screen Text Scale` | 1.0 | On-screen state-text scale. |
| `Debug Attack Cone Segments` | 24 | Number of segments in the debug cone arc. |
| `Debug Candidate Text Side Offset` | 55 cm | Camera-relative side offset for candidate labels. |
| `Debug Candidate Text Height` | 70 cm | Candidate label height. |
| `Debug State Text Side Offset` | 120 cm | Side offset for world-space state text. |
| `Debug State Text Height` | 140 cm | Height for world-space state text. |
