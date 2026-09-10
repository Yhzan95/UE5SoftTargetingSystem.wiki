# Soft Targeting Wiki

Welcome to the documentation for **Soft Targeting 1.1**, a directional melee target-selection plugin for **Unreal Engine 5.8**.

Soft Targeting chooses the enemy the player most likely intends to attack without imposing permanent camera, movement, or rotation lock-on behavior.

At each evaluation, the system follows this pipeline:

```text
Detection -> Filters -> Range -> Cone -> Score -> Sort -> Visibility -> Persistence
```

The result is exposed through `Current Target`. Individual attacks can also request an immediate selection using their own range, angle, tolerance, and other options through `Find Best Target`.

The plugin handles target detection, filtering, scoring, visibility, persistence, locking, forced targets, Blueprint events, and debug visualization. It does not implement damage, hit traces, combos, montages, AI, camera movement, character movement, or network replication.

## Documentation

- [[Installation]]
- [[Third Person Template Setup]]
- [[Creating Targetable Enemies]]
- [[Performing an Attack Query]]
- [[Configuration Reference]]
- [[Understanding Score Weights]]
- [[Target Locking and Forced Targets]]
- [[Motion Warping Integration]]
- [[Blueprint API]]
- [[Debug Visualization]]
- [[Troubleshooting and FAQ]]
- [[Performance and Scope]]

## Requirements

- Unreal Engine 5.8
- C++ or Blueprint project
- Enhanced Input only for the optional `SoftTargetingExamples` module
- Single-player gameplay

## Quick Start

1. Add the **Soft Targeting** component to your player character.
2. Add `Enemy` to **Required Actor Tags**.
3. Give enemies the `Enemy` Actor Tag and query-enabled collision.
4. Call `Find Best Target` when an attack is triggered.
5. Use the returned actor in your combat logic.

For a full walkthrough, continue with [[Installation]] and [[Third Person Template Setup]].
