Certain functions are available in twitchy lua, including `ModTextFileSetContent` and `ModTextFileGetContent`.

You may create your own virtual files this way, and reference them in other code.

You can also bypass the 500 character limitation (minus the 5 required to create a valid script, `LUA: `) this way, by adding to a file over multiple steps:

```lua
LUA: ModTextFileSetContent("data/test.lua", "GamePrint("Hi!");")
```

```lua
LUA: ModTextFileSetContent("data/test.lua", ModTextFileGetContent("data/test.lua") .. "GamePrint("Hello!");")
```

```lua
LUA: dofile("data/test.lua")
```