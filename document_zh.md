CSharp.lua是一个`工业级的`将C#代码直接转换成lua代码的编译器，可生成等效且`可读性良好的`lua代码，并会针对lua的语法做出合理高效的转换，`几尽支持所有的`C#的语法功能，并实现了[CoreSystem.lua](https://github.com/yanghuan/CSharp.lua#coresystemlua)库,以支持 .NET Standard中最为核心和基础的功能。

## 在线尝试
https://yanghuan.github.io/external/bridgelua-editor/index.html

## 如何使用
1) 使用[命令行指令](https://github.com/yanghuan/CSharp.lua#how-to-use)编译源代码目录。若成功，会在输出目录生成编译好了的lua文件，并且其中还有一个manifest.lua的清单文件。  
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
