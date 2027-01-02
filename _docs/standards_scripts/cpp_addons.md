---
title: C++ Script Addons
layout: single_markdown
---

# C++ Script Addons

C++ script addons extend AscEmu with native code. In the current AscEmu architecture, scripts are compiled into shared script libraries and registered with the world server through `ScriptMgr`.

The old Ascent instructions for creating a separate scripts checkout and manually changing the server makefiles do not apply to the current AscEmu build. Add new scripts to the appropriate library in the AscEmu source tree and use its CMake configuration and registration entry point.

## Before you start

1. Set up and build AscEmu using the [Windows Guide](/Wiki/docs/installguide/windows) or [Linux Guide](/Wiki/docs/installguide/linux).
2. Make sure the core and script libraries are built from the same source revision.
3. Identify the correct script interface: creature, game object, instance, quest, spell, gossip or event.
4. Find an existing script of the same type and use it as a reference.

The examples below show the current registration pattern. Include paths and API calls should be checked against the headers in your checkout because the core interfaces evolve.

## Example: creature script

A creature script derives from `CreatureAIScript`. Its static factory creates the script object, and the setup function registers that factory for a creature entry.

```cpp
#include "Setup.h"
#include "Server/Script/CreatureAIScript.hpp"

class ExampleCreature final : public CreatureAIScript
{
public:
    static CreatureAIScript* Create(Creature* creature)
    {
        return new ExampleCreature(creature);
    }

    explicit ExampleCreature(Creature* creature)
        : CreatureAIScript(creature)
    {
    }

    void OnCombatStart(Unit* /*target*/) override
    {
        // Add behavior when this creature enters combat.
    }

    void OnCombatStop(Unit* /*target*/) override
    {
        // Clean up combat-specific state.
    }
};

void SetupExampleCreatures(ScriptMgr* mgr)
{
    mgr->register_creature_script(12345, &ExampleCreature::Create);
}
```

Replace `12345` with the creature template entry from your world database. The example deliberately leaves the callback bodies empty; add only the behavior required by your script.

## Example: game object script

A game object script derives from `GameObjectAIScript` and registers a factory for the game object entry.

```cpp
#include "Setup.h"
#include "Server/Script/GameObjectAIScript.hpp"

class ExampleGameObject final : public GameObjectAIScript
{
public:
    explicit ExampleGameObject(GameObject* gameObject)
        : GameObjectAIScript(gameObject)
    {
    }

    static GameObjectAIScript* Create(GameObject* gameObject)
    {
        return new ExampleGameObject(gameObject);
    }

    void OnActivate(Player* player) override
    {
        // Handle the player's interaction with the game object.
    }
};

void SetupExampleGameObjects(ScriptMgr* mgr)
{
    mgr->register_gameobject_script(190000, &ExampleGameObject::Create);
}
```

Use the callback signatures declared in the current `GameObjectAIScript.hpp`; not every script type uses the same method names or parameters.

## Register the setup function

The setup function must be declared in the library's `Setup.h`:

```cpp
void SetupExampleCreatures(ScriptMgr* mgr);
```

Then call it from the library's `_exp_script_register` function in `Setup.cpp`:

```cpp
extern "C" SCRIPT_DECL void _exp_script_register(ScriptMgr* mgr)
{
    SetupExampleCreatures(mgr);
}
```

Most existing libraries already have this export function. Do not add a second definition to the same library; add your setup call to the existing registration function.

The setup function is where registrations are connected to the manager. Merely defining a class or compiling its source file does not register it.

## Add the source file to the build

Place the script in the appropriate directory under `src/scripts`. For example, a creature script related to a quest may belong in `src/scripts/QuestScripts`, while a general world creature script may belong in `src/scripts/MiscScripts`.

Check the library's `CMakeLists.txt` to see how source files are collected. Some libraries include files from their root directory and selected subdirectories; if you create a new subdirectory, update its CMake source list as needed.

The script libraries are built as shared libraries and linked against the world server. The project-level script build is controlled by the AscEmu CMake options, including `BUILD_ASCEMUSCRIPTS` and the relevant per-library option. Build the library that contains your new source file, then install or deploy the resulting library to the configured script-library directory.

## Loading and testing

1. Build the core and the modified script library from the same source revision.
2. Deploy the updated script library to the configured script-library directory.
3. Restart the world server so the library is loaded.
4. Check the startup log for script-library loading errors.
5. Test the script with the matching creature, game object, map or spell entry.

The loader validates the build hash exported by each library. If the library was built against a different core revision, the server will reject it. C++ script libraries are loaded at server startup; rebuilding a library does not hot-reload its native code into a running server.

## Common problems

| Problem | What to check |
| --- | --- |
| The script does not run | Confirm that the setup function is called by `_exp_script_register`. |
| The wrong entry is scripted | Check the creature or game object template entry, not its spawn GUID. |
| The library is not loaded | Check the configured script-library directory and startup log. |
| The server rejects the library | Rebuild the library from the exact same source revision as the core. |
| The code compiles but has no effect | Confirm that the registration function is reached and that the relevant callback is actually dispatched by the core. |
| A callback does not compile | Compare its signature with the current script interface header. |

## Useful source files

- [ScriptMgr.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/ScriptMgr.hpp)
- [CreatureAIScript.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/CreatureAIScript.hpp)
- [GameObjectAIScript.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/GameObjectAIScript.hpp)
- [ScriptSetup.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/ScriptSetup.hpp)
- [MiscScripts/Setup.cpp](https://github.com/AscEmu/AscEmu/blob/develop/src/scripts/MiscScripts/Setup.cpp)
- [QuestScripts/Quest_UnGoro.cpp](https://github.com/AscEmu/AscEmu/blob/develop/src/scripts/QuestScripts/Quest_UnGoro.cpp)
