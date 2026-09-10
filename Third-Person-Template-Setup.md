# Third Person Template Setup

The plugin can be tested directly in Unreal Engine's standard Third Person template.

## Player Setup

1. Open `/Game/ThirdPerson/Lvl_ThirdPerson`.
2. Open `BP_ThirdPersonCharacter`.
3. Add a **Soft Targeting** component.
4. Under **Filtering**, add `Enemy` to **Required Actor Tags**.
5. Enable **Debug Targeting** while testing.

## Target Dummy Setup

1. Create a Blueprint child of `BrawlerTargetDummy`.
2. Select the inherited Mesh component.
3. Assign `SKM_Manny_Simple` or Quinn.
4. Assign a compatible Animation Blueprint, for example `ABP_Unarmed`.
5. Place three or four instances in `Lvl_ThirdPerson`.

`BrawlerTargetDummy` already has the `Enemy` Actor Tag and implements `SoftTargetableInterface`, so the Blueprint child only needs its visual mesh and animation setup.

## First Test

Start PIE and move around the target dummies. With **Debug Targeting** enabled, you should see candidate information, target lines, target points, and the current targeting state.

If nothing is detected, see [[Troubleshooting and FAQ]].
