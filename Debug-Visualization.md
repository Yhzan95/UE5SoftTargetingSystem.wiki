# Debug Visualization

Enable **Debug Targeting** on the Soft Targeting component to inspect target selection in real time.

Debug drawing is intended for Editor and Development builds and is excluded from Shipping builds.

## Debug Options

| Option | Default | Description |
|---|---:|---|
| `Debug Targeting` | Disabled | Master debug switch. |
| `Debug Draw Detection Radius` | Enabled | Draws the `Targeting Radius`. |
| `Debug Draw Attack Range` | Enabled | Draws the `Default Attack Range`. |
| `Debug Draw Attack Cone` | Enabled | Draws the cone defined by `Default Attack Angle` and `Default Attack Range`. |
| `Debug Draw Directions` | Enabled | Draws character-facing and movement-input directions. |
| `Debug Draw Target Lines` | Enabled | Draws a line toward each evaluated candidate. |
| `Debug Draw Target Spheres` | Enabled | Draws a sphere at each candidate's actual target point. |
| `Debug Draw Candidate Text` | Enabled | Displays candidate name and score. |
| `Debug Draw State Text` | Enabled | Displays current target, candidate count, and input state. |
| `Debug State Text On Screen` | Enabled | Keeps the state summary in a stable screen position. |
| `Debug Verbose Scores` | Enabled | Shows the full score breakdown instead of only the final score. |
| `Debug Screen Text Scale` | 1.0 | Scale of the fixed on-screen summary. |
| `Debug Attack Cone Segments` | 24 | Number of arc segments used to draw the attack cone. |
| `Debug Candidate Text Side Offset` | 55 cm | Moves candidate labels sideways relative to the camera. |
| `Debug Candidate Text Height` | 70 cm | Height of candidate labels above the target point. |
| `Debug State Text Side Offset` | 120 cm | Side offset for world-space state text. |
| `Debug State Text Height` | 140 cm | Height of world-space state text. |

## Smooth Debug Rendering

Target evaluation remains throttled by `Target Refresh Interval`, but debug rendering updates every rendered frame. This keeps the debug view visually smooth while character and camera movement continue between evaluations.

## Lightweight Debug Setup

For a less cluttered view, keep only:

- `Debug Draw Target Lines`;
- `Debug Draw Candidate Text`;
- `Debug Draw State Text`.

Disable circles, cones, and verbose score details when they are not needed.
