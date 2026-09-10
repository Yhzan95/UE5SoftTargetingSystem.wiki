# Troubleshooting and FAQ

## No candidates are detected

Check the following:

- The enemy is inside `Targeting Radius`.
- Its collision object type is included in `Target Object Types`.
- Its collision component allows query/overlap operations.
- The actor has the `Enemy` Actor Tag if required by `Required Actor Tags`.
- If `Require Soft Targetable Interface` is enabled, the enemy implements the interface.
- Required/blocked classes and Gameplay Tags are configured correctly.

## A target is detected but no attack selects it

- Increase the request's `Max Range` or `Range Tolerance`.
- Increase `Max Angle`; remember that it is a half-aperture.
- Check `Line Of Sight Channel` and wall collision responses.
- Temporarily disable `Require Line Of Sight` to isolate visibility problems.

## The wrong target wins

- Enable `Debug Verbose Scores` and compare candidate score components.
- Increase `Input Direction Weight` if stick direction should dominate.
- Reduce `Distance Weight` if the nearest enemy wins too often.
- Reduce `Camera Weight` if camera framing influences selection too much.
- Make sure `Set Movement Input Direction` receives a world-space direction.

## The target changes too often

- Increase `Current Target Bonus`.
- Increase `Target Switch Threshold`.
- Increase `Line Of Sight Grace Time` slightly if changes happen near walls or pillars.
- Avoid making `Target Refresh Interval` unnecessarily small.

## Targeting stays stuck on one enemy

- Make sure `Unlock Current Target` is called when the montage or attack ends and when it is interrupted.
- Call `Clear Forced Target` after grabs, finishers, or scripted sequences.
- Reduce persistence values if no lock is active.

## Debug text or circles are too intrusive

- Disable individual debug layers instead of disabling all debugging.
- Keep `Debug State Text On Screen` enabled for a stable summary.
- Adjust `Debug Candidate Text Side Offset` and `Debug Candidate Text Height`.
- Disable `Debug Verbose Scores` to show only the final score.

## Does Soft Targeting rotate the camera?

No. The plugin selects a target and exposes useful direction/rotation data, but camera behavior remains controlled by your project.

## Does it perform damage or hit traces?

No. Damage, hit detection, combos, montages, and combat state machines are intentionally outside the plugin scope.

## Does it support multiplayer replication?

Not currently. The plugin is designed for single-player gameplay and does not contain replication, RPC, or authority logic.

## Can I use it together with a hard lock-on system?

Yes. A common setup is to use Soft Targeting for normal crowd melee attacks and a separate lock-on system for bosses or focused encounters.
