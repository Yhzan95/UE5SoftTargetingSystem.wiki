# Creating Targetable Enemies

A target does not need a special base class. The minimum requirements are valid collision and whatever filters are configured on the player's Soft Targeting component.

## Minimum Setup

For the common tag-based setup:

1. Give the enemy the Actor Tag `Enemy`.
2. Use a collision object type included in **Target Object Types**. `Pawn` is the default.
3. Make sure the collision component allows query/overlap operations.

If **Required Actor Tags** contains `Enemy`, actors without this tag are rejected.

## Optional `SoftTargetableInterface`

Implement `SoftTargetableInterface` on enemies that need to expose gameplay state to the targeting system.

The interface provides:

| Function | Purpose |
|---|---|
| `Can Be Soft Targeted` | Return false during invulnerability, get-up states, scripted immunity, or other untargetable states. |
| `Is Target Alive` | Return false when the target is dead. |
| `Get Soft Target Location` | Return the exact world-space point to aim at, such as a chest socket. |
| `Get Soft Target Priority` | Return a normalized designer-controlled priority used when `Priority Weight` is above zero. |

The interface is optional unless **Require Soft Targetable Interface** is enabled.

## Target Point Priority

The plugin resolves the target point in this order:

1. `Get Soft Target Location` from `SoftTargetableInterface`.
2. The configured **Target Socket Name** on a Skeletal Mesh.
3. Actor location plus **Fallback Target Height**.

The default socket is `spine_03`, and the default fallback height is `60 cm`.

## Other Filtering Options

Targets can also be filtered with:

- required classes;
- blocked Actor Tags;
- required Gameplay Tags;
- blocked Gameplay Tags;
- ignored actors;
- the optional behind-player rejection filter.
