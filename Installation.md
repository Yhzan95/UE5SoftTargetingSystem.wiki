# Installation

## Blueprint or C++ Project

1. Copy the `SoftTargeting` plugin directory into your project's plugin folder:

```text
YourProject/Plugins/SoftTargeting/
```

2. Open Unreal Engine and enable **Soft Targeting** in the Plugins window.
3. If the project contains C++, regenerate project files and compile.
4. Add a **Soft Targeting** actor component to the player character.

## C++ Module Dependency

If a C++ game module directly includes or uses the runtime component, add the module dependency:

```csharp
PublicDependencyModuleNames.Add("SoftTargeting");
```

Blueprint-only projects do not need this change.

## Optional Examples Module

The plugin contains two modules:

- `SoftTargeting`: asset-independent runtime functionality.
- `SoftTargetingExamples`: optional example classes for integration.

The examples module uses Enhanced Input. If you do not want the example classes in the final project, remove `SoftTargetingExamples` from the plugin descriptor.

## What the Plugin Does Not Ship With

The plugin intentionally contains no test map, mannequin asset, replacement mesh, or project-specific combat content. This keeps the runtime module independent from game assets.

The standard Unreal Third Person template can be used for a quick integration test. See [[Third Person Template Setup]].
