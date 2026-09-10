# Performance and Scope

## Intended Scale

Soft Targeting is designed for one player fighting approximately **3–30 enemies**.

A normal background evaluation performs a Sphere Overlap and typically one line-of-sight trace. Candidate sorting is capped by `Max Tracked Targets`, while visibility checks are constrained by `Max Line Of Sight Checks`.

## Default Refresh Rate

`Target Refresh Interval` defaults to `0.05 s`, which corresponds to 20 targeting evaluations per second.

This is usually responsive enough for melee combat while avoiding unnecessary overlap work every rendered frame. Debug rendering remains smooth because its drawing can update every frame independently of target evaluation.

## Visibility Budget

The plugin sorts candidates before line-of-sight checks. The best candidates are checked first, and the search stops when a suitable visible target is found.

`Max Line Of Sight Checks` defaults to `5`.

## Cached Target Locations

Target locations are cached during an evaluation to avoid repeated skeletal socket lookups for the same candidate.

## Scope

The plugin handles:

- candidate detection;
- target validation and filtering;
- directional scoring;
- per-attack selection requests;
- target persistence;
- line-of-sight checks and grace time;
- target locking;
- forced targets;
- Blueprint events;
- Motion Warping helper data;
- configurable debug visualization.

It deliberately does not implement:

- health or damage;
- attack hit traces;
- combos;
- attack state machines;
- animation montages;
- camera or character movement;
- enemy AI;
- networking or replication.

These systems remain project-specific.
