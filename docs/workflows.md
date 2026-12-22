---
title: Recommended Workflows
sidebar_position: 6
---

This document aims to outline some recommended workflows for using Rojo solo and in teams.

### Development Places

Many Roblox developers collaborate using [Team Create](https://developer.roblox.com/en-us/articles/Team-Create). While Team Create is great for collaborative building and newer developers, it is also prone to issues.

What workflow you migrate to depends on how much of your game you would like Rojo to manage.

If you just want to use Rojo to manage your game's scripts, and leave everything else managed by Team Create or a similar feature, that is called **Partially Managed Rojo**.

If you want to manage your entire game with Rojo and reap all of its benefits like continuous deployment and hermetic builds, that is called **Fully Managed Rojo**.

## Partially Managed Rojo

Best practice is still being developed here, but it is generally recommended that each programmer on a project have their own place to work in.

In this example, Rojo owns the two code folders and the Roblox place owns the level. Create these two files in a new folder:

```text
src/server/main.server.luau
src/shared/Config.luau
```

Put `print("Hello from Rojo")` in the script and `return { enabled = true }` in the module. Save this project file alongside `src`:

```json title="partial.project.json"
{
  "name": "PartialExample",
  "tree": {
    "$className": "DataModel",
    "ServerScriptService": {
      "Server": { "$path": "src/server" }
    },
    "ReplicatedStorage": {
      "Shared": { "$path": "src/shared" }
    }
  }
}
```

Run `rojo build partial.project.json -o partial.rbxlx`. The sample contains the script under `ServerScriptService.Server` and the module under `ReplicatedStorage.Shared`. Since the project does not map the level, the build cannot recreate a level that only exists in Studio. Treat this output as a local check of the source tree, not a replacement for the existing place.

For a larger team example, see [Partially managed projects](https://create.roblox.com/docs/projects/rojo/partially-managed) in the Roblox Creator Hub.

## Fully Managed Rojo

To make the miniature level part of the source tree too, add this file:

```json title="src/level/Marker.model.json"
{
  "ClassName": "Folder",
  "Children": [
    {
      "Name": "BuildMarker",
      "ClassName": "StringValue",
      "Properties": { "Value": "from disk" }
    }
  ]
}
```

Add a separate project file alongside the first:

```json title="full.project.json"
{
  "name": "FullExample",
  "tree": {
    "$className": "DataModel",
    "ServerScriptService": {
      "Server": { "$path": "src/server" }
    },
    "ReplicatedStorage": {
      "Shared": { "$path": "src/shared" }
    },
    "Workspace": {
      "Level": { "$path": "src/level" }
    }
  }
}
```

Run `rojo build full.project.json -o full.rbxlx`. This build includes both code folders and `Workspace.Level.Marker.BuildMarker` with the value `from disk`. The mapped level is now part of what the build can recreate. This example shows a place build, not what the Studio plugin can live-sync.

For a larger team example, see [Fully managed projects](https://create.roblox.com/docs/projects/rojo/fully-managed) in the Roblox Creator Hub.
