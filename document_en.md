CSharp.lua is an `industrial-quality` compiler that converts C # code into lua code, generates an equivalent and `readable` lua code, and makes a reasonably efficient transition to lua syntax, `supporting all the syntax features of C # 7.0` and implementing the [Coresystem.lua](Https://github.com/yanghuan/CSharp.lua#coresystemlua) library to support the most core and basic interfaces in the. NET class Library.

## Online Try
https://yanghuan.github.io/external/bridgelua-editor/index.html

## How To Use
1) Compile the source code directory using [command line arguments](Https://github.com/yanghuan/CSharp.lua#how-to-use). If successful, a compiled lua files is generated in the output directory, and there is also a Manifest.lua manifest file.
2) 使用并加载[CoreSystem.lua](https://raw.githubusercontent.com/yanghuan/CSharp.lua/master/download/CoreSystem.lua.zip)库,require “All.lua“ 文件即可。  
3) 通过manifest.lua文件加载所有生成的lua文件。manifest.lua 处理了各个模块之间的依赖关系，保证按此顺序可以正确加载所有的代码。

## 完整实例
- [fibonacci](https://github.com/yanghuan/CSharp.lua/tree/master/test/fibonacci)
可参考此实例的配置，其完成C# code --> Lua  code --> load lua and run 的完整流程。

交流讨论
-------
- [常见问题](https://github.com/yanghuan/CSharp.lua/wiki/FAQ_zh)
- [Issues](https://github.com/yanghuan/CSharp.lua/issues)
- 邮箱：sy.yanghuan@gmail.com
