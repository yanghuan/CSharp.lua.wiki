CSharp.lua is an `industrial-quality` compiler that converts C # code into lua code, generates an equivalent and `readable` lua code, and makes a reasonably efficient transition to lua syntax, `supporting all the syntax features of C # 7.0` and implementing the [Coresystem.lua](Https://github.com/yanghuan/CSharp.lua#coresystemlua) library to support the most core and basic interfaces in the. NET class Library.

## Online Try
https://yanghuan.github.io/external/bridgelua-editor/index.html

## How To Use
1) Compile the source code directory using [command line arguments](Https://github.com/yanghuan/CSharp.lua#how-to-use). If successful, a compiled lua files is generated in the output directory, and there is also a Manifest.lua manifest file.
2) Use and load [Coresystem.lua](https://raw.githubusercontent.com/yanghuan/CSharp.lua/master/download/CoreSystem.lua.zip  ) library, require "All.lua" file.
3) Loads all generated LUA files through the Manifest.lua file. Manifest.lua processes dependencies between modules to ensure that all code is loaded correctly in this order.

## Sample
- [fibonacci](https://github.com/yanghuan/CSharp.lua/tree/master/test/fibonacci)
Refer to the configuration of this instance, which completes the complete process of C # code--> LUA Code--> load LUA and run.

Communication
-------
- [FAQ](https://github.com/yanghuan/CSharp.lua/wiki/FAQ_en)
- [Issues](https://github.com/yanghuan/CSharp.lua/issues)
- Mail：sy.yanghuan@gmail.com
