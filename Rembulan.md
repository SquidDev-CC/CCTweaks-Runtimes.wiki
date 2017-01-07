[Rembulan](https://github.com/mjanicek/rembulan) is an implementation of Lua 5.3 for the JVM. Lua 5.3 allows you to use the latest features of Lua such as binary operators, `_ENV` and `goto` (please don't). However, some programs will be incompatible as Lua 5.2 and above have removed the `getfenv` and `setfenv` functions.

Rembulan can be used by setting the runtime to `rembulan`.