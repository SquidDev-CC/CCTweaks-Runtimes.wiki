CCTweaks-Runtimes is a collection of additional VMs for ComputerCraft and its various emulators. They are registered through [CCTweaks-Lua](https://github.com/SquidDev-CC/CCTweaks-Lua)'s plugin infrastructure.

## Getting started
 - Download [CCTweaks-Lua](https://github.com/SquidDev-CC/CCTweaks-Lua)/[CCTweaks](https://github.com/SquidDev-CC/CCTweaks) as appropriate.
 - Download CCTweaks-Runtimes
 - Change the Lua runtime [as detailed here](https://github.com/SquidDev-CC/CCTweaks-Lua/wiki/Lua-runtimes) to the appropriate value.

You can view the various runtimes available on the sidebar.

## Configuring
CCTweaks-Runtimes is configured similarly to [CCTweaks-Lua](https://github.com/SquidDev-CC/CCTweaks-Lua/wiki#configuring-cctweaks-from-the-command-line), though using the `cctweaks-runtimes` prefix instead. For instance, to set `LuaJC.verify` to `true`:


 - `-Dcctweaks-runtimes.LuaJC.verify=true`

You set the runtime in the same way as CCTweaks-Lua, with the `cctweaks.Computer.runtime` flag.
 