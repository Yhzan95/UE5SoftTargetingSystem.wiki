# Understanding Score Weights

After filtering by target validity, attack range, and cone, candidates are scored to determine which target best matches player intent.

## Default Weights

| Criterion | Default weight |
|---|---:|
| Movement input | 0.40 |
| Character facing | 0.35 |
| Distance | 0.20 |
| Camera direction | 0.05 |
| Target priority | 0.00 |

Weights do not need to add up to `1.0`. Active criteria are normalized against each other. Setting a weight to `0` removes that criterion's influence.

## Player Direction

`Player Direction Weight` rewards targets aligned with the character's current facing direction.

`Max Target Angle` defines where the direction score falls to zero. It is a scoring parameter, not the hard attack cone filter.

Increase this weight if attacks should strongly favor what the character is facing.

## Movement Input

Movement input is intentionally the strongest default criterion. It lets the player naturally redirect attacks toward nearby enemies with the stick or movement controls.

`Input Dead Zone` prevents weak or noisy input from affecting target selection. When input magnitude is below the dead zone, the input criterion is removed from normalization rather than assigning every target an input score of zero.

For maximum precision, call `Set Movement Input Direction` with a world-space direction from your movement input event and call `Clear Movement Input Direction` when input is released.

## Camera Direction

Camera direction has a low default weight. It is intended to reject obviously incoherent choices without letting camera framing dominate player intent.

Increase it only if your combat design should strongly favor enemies near the center of the camera.

## Distance

Distance rewards nearby targets. A very high distance weight can cause the closest enemy to win even when the player's direction clearly indicates another target.

If this happens, reduce `Distance Weight` or increase input/facing weights.

## Target Priority

`Priority Weight` uses `Get Soft Target Priority` from `SoftTargetableInterface`.

Its default value is `0.00`, so priority has no effect until explicitly enabled. It can be useful for bosses, scripted threats, interactable enemies, or special combat states.

## Recommended Presets

### Responsive Brawler

- `Input Direction Weight`: `0.45`
- `Player Direction Weight`: `0.30`
- `Distance Weight`: `0.20`
- `Camera Weight`: `0.05`
- `Current Target Bonus`: `0.10`
- `Target Switch Threshold`: `0.05`

### More Stable Targeting

- `Current Target Bonus`: `0.20`
- `Target Switch Threshold`: `0.15`
- `Input Overrides Persistence`: `0.45`

### Strongly Directional Combat

- `Input Direction Weight`: `0.55`
- `Max Input Angle`: `60°`
- `Player Direction Weight`: `0.25`
- `Distance Weight`: `0.15`
- `Camera Weight`: `0.05`
