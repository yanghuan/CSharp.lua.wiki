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

### @CSharpLua.Template
```
  public static class Api {
    /// <summary>
    /// @CSharpLua.Template = "print({0})"
    /// </summary>
    public extern static void Print(object a);

    /// <summary>
    /// @CSharpLua.Template = "print({0}, {1})"
    /// </summary>
    public extern static void Print(object a, object b);

    /// <summary>
    /// @CSharpLua.Template = "print({*0})"
    /// </summary>
    public extern static void Print(params object[] args);
  }
```
此属性可作用于方法和字段。模板编写规则可参考[如何控制生成的类、方法的名字中的1部分的说明](https://github.com/yanghuan/CSharp.lua/wiki/FAQ_zh#8%E5%A6%82%E4%BD%95%E6%8E%A7%E5%88%B6%E7%94%9F%E6%88%90%E7%9A%84%E7%B1%BB%E6%96%B9%E6%B3%95%E7%9A%84%E5%90%8D%E5%AD%97%E5%A6%82%E4%BD%95%E6%9B%B4%E6%94%B9%E7%94%9F%E6%88%90%E7%9A%84%E4%B8%80%E4%BA%9B%E8%A1%8C%E4%B8%BA)

### @CSharpLua.Params

```
/// <summary>
/// @CSharpLua.Params
/// </summary>
public static void Print(string format, params object[] args)
{
}
```
*output*
```
Print = function (format, ...)
end
```

