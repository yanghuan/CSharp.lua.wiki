可以在文档注释中标记一些属性，来控制编译器的行为。

### @CSharpLua.NoField

```
/// <summary>
/// @CSharpLua.NoField
/// </summary>
public int Field { get; set; }
```
自动属性不会处理成字段，会生成对应的get、set函数。

### @CSharpLua.Ignore
```
/// <summary>
/// @CSharpLua.Ignore
/// </summary>
public class A { }
```
此类不会导出到生成的lua文件中，此属性可作用在类、方法、属性。

