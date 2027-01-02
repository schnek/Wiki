---
title: Understanding Code
type: standards_cpp
layout: single_markdown
position: 1
---

# Understanding Code

This guide introduces the structure of the AscEmu source code and explains where C++ gameplay scripts fit into the server. It is intended as a starting point for developers who want to understand an existing script or add their own behavior.

## Source tree overview

The repository is divided into several major areas. The following paths are the most useful when working on C++ scripts:

Path              | Purpose
----------------- | ------------------------------------------------------------------------------------------------------
**src/world**     | World server implementation: objects, maps, spells, sessions, management systems and script interfaces.
**src/scripts**   | Gameplay script libraries, including creature, game object, instance, quest, gossip and spell scripts.
**src/shared**    | Shared functionality used by server components.
**src/collision** | Collision and map geometry support.
**dep**           | Third-party dependencies used AscEmu.

Most gameplay scripts should be implemented in **src/scripts**. Changes to the core script interfaces or to the point where a callback is dispatched belong in **src/world**.

## How the script system works

The central entry point is **ScriptMgr**, implemented in:

- **src/world/Server/Script/ScriptMgr.hpp**
- **src/world/Server/Script/ScriptMgr.cpp**

The manager is a singleton, accessible through **sScriptMgr**. Script libraries register callbacks and script factories with this manager. When the server needs a script for a creature, game object or instance, the manager looks up the registered factory and creates the corresponding script object.

C++ scripts are not discovered by scanning source files or by reading a script name from a database table. The library's registration function explicitly connects an entry, map or spell ID to its C++ implementation.

## Script libraries

The C++ scripts are grouped into libraries under **src/scripts**. Examples include:

- **MiscScripts**
- **QuestScripts**
- **InstanceScripts**
- **GossipScripts**
- **EventScripts**
- **SpellHandlers**
- **Battlegrounds**

Each library has a CMake configuration and a registration entry point. The library is built as a shared library and installed into the script-library directory configured by the build.

At startup, **ScriptMgr::LoadScripts()** scans the configured module directory and loads the available libraries. It checks the required exported functions and compares the library build hash with the running server before registering the library. A library built against a different core revision is rejected.

The standard registration exports are defined by the script setup code:

- **_exp_set_serverstate_singleton**
- **_exp_get_version**
- **_exp_get_script_type**
- **_exp_script_register**

The **_exp_script_register** function receives a **ScriptMgr** and calls the setup functions belonging to that library. The setup functions then register individual scripts.

## Main script interfaces

Choose the interface that matches the object or system whose behavior you need to extend.

Interface                     | Used for                                            | Registration
----------------------------- | --------------------------------------------------- | ---------------------------------------------------
**CreatureAIScript**          | AI and events for a creature template               | **register_creature_script(entry, factory)**
**GameObjectAIScript**        | Interaction and events for a game object template   | **register_gameobject_script(entry, factory)**
**InstanceScript**            | Logic for an instance map                           | **register_instance_script(mapId, factory)**
**QuestScript**               | Quest lifecycle and objective callbacks             | **register_quest_script(entry, script)**
**SpellScript**               | Behavior associated with a spell                    | **register_spell_script(spellId, script)**
**AchievementCriteriaScript** | Custom achievement criteria checks                  | **register_achievement_criteria_script(criteriaId, script)**
**GossipScript**              | Creature, game object or item gossip                | **register_creature_gossip**, **register_go_gossip** or **register_item_gossip**
**EventScript**               | Game event callbacks                                | **register_event_script(entry, script)**

Server hooks provide another extension point for events that are not tied to one creature or game object. Their declarations and event identifiers are maintained in the core.

The interfaces expose different callbacks, do not assume that a callback available on one script type is also available on another. Check the corresponding header for the current signatures.

## Script object lifetime

The lifetime depends on the script type:

- A **CreatureAIScript** is created for a creature instance when its registered factory is requested.
- A **GameObjectAIScript** is created for a game object instance.
- An **InstanceScript** is created for the corresponding map instance.
- Quest, spell, gossip and other registered handlers are managed by their respective registries.

For creature AI, the base class provides callbacks such as **OnLoad**, **OnCombatStart**, **OnCombatStop**, **OnDamageTaken**, **OnDied** and **AIUpdate**. Override only the callbacks needed by the script.

## Where to go next

- [C++ Script Addons](/Wiki/docs/standards_scripts/methods_cpp/cpp_addons) - create and register a C++ script.
- [Lua Methods](/Wiki/docs/standards_scripts/standards_lua) - use the Lua scripting API.
- [Coding Standards](/Wiki/docs/coding-standards) - follow the project's C++ conventions.
