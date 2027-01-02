---
title: C++ Scripts
type: standards_cpp
layout: single_markdown
position: 2
---

# C++ Scripts

AscEmu supports native C++ scripts for extending server behavior. C++ scripts are compiled into script libraries and loaded by the world server. They use the core's script interfaces to react to creature, game object, instance, quest, spell and server events.

Unlike Lua scripts, C++ scripts are compiled native code. Changes require rebuilding the affected script library and restarting the server to load the updated code.

## Documentation

### [Understanding AscEmu Code](/Wiki/docs/standards_scripts/understanding_ascemu_code)

Learn how the AscEmu source tree is organized, how the script system fits into the world server, and how script libraries are loaded and registered.

### [C++ Script Addons](/Wiki/docs/standards_scripts/cpp_addons)

Learn how to create a C++ script, register it with `ScriptMgr`, and include it in a script library.

## Choosing a scripting approach

| Approach | Best suited for | Build required |
| --- | --- | --- |
| C++ scripts | Core-level behavior, complex logic, custom systems and performance-sensitive code | Yes |
| Lua scripts | Custom NPC, quest, item, spell and event behavior that can use the Lua API | No core rebuild |

Use the C++ interfaces when the required behavior is not available through the Lua API or when the change belongs in the core itself. For Lua documentation, see [Lua Methods](/Wiki/docs/standards_scripts/standards_lua).

## Source code

The main implementation points are:

- [ScriptMgr.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/ScriptMgr.hpp) — script registration and dispatch interface.
- [CreatureAIScript.hpp](https://github.com/AscEmu/AscEmu/blob/develop/src/world/Server/Script/CreatureAIScript.hpp) — creature AI callbacks.
- [src/scripts](https://github.com/AscEmu/AscEmu/tree/develop/src/scripts) — built-in script libraries.
