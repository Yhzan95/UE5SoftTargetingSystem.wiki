# Soft Targeting 1.1 - Getting Started

## Requirements

- Unreal Engine 5.8
- Enhanced Input (required only by the optional `SoftTargetingExamples` module)
- Single-player gameplay; networking is deliberately outside the plugin scope

## Installation

Copy the `SoftTargeting` directory into your project's `Plugins` directory, regenerate project
files if your project uses C++, build, then enable **Soft Targeting** in the Plugins window.

For a C++ game module, add `SoftTargeting` to `PublicDependencyModuleNames`. Blueprint-only
projects only need to add the **Soft Targeting** actor component to their player character.

## Minimum setup

1. Add `USoftTargetingComponent` to the player character.
2. Add `Enemy` to **Required Actor Tags** on the component.
3. Give each enemy the actor tag `Enemy` and a query-enabled Pawn collision object.
4. Optionally implement `SoftTargetableInterface` to expose targetability, liveness, aim location
   and priority.
5. At attack input time, call `Find Best Target` with a request matching that attack's range and
   half-aperture.

## Third Person template setup

The plugin intentionally ships without a test map or mannequin assets. Use the Third Person
template already present in your project, normally `/Game/ThirdPerson/Lvl_ThirdPerson`.

1. Create a Blueprint child of `BrawlerTargetDummy`.
2. Select its inherited Mesh component and assign `SKM_Manny_Simple` or Quinn.
3. Assign a compatible animation Blueprint such as `ABP_Unarmed`.
4. Place three or four instances in `Lvl_ThirdPerson`.
5. Add **Soft Targeting** to `BP_ThirdPersonCharacter`.
6. Set **Required Actor Tags** to `Enemy` and enable **Debug Targeting**.

`BrawlerTargetDummy` already has the `Enemy` actor tag and implements `SoftTargetableInterface`,
so the Blueprint child only needs its visual mesh and animation setup.

## Debugging

Enable **Debug Targeting** on the component. Each visual layer can be toggled independently.
The state summary is on-screen by default, while candidate score labels remain next to targets.
The attack cone shows `DefaultAttackAngle` at `DefaultAttackRange`.

## Shipping

Debug drawing compiles out with shipping builds. The core module does not depend on animation,
motion warping, UI or game modules. Remove `SoftTargetingExamples` from the plugin descriptor if
you do not want example classes in the final game.
