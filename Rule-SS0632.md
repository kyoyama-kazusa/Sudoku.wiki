## 基本信息

**错误编号**：`SS0632`

**错误叙述**：

* **中文**：LINQ 的 `All` 方法，如果参数 Lambda 执行的是 `is` 操作，那么可以改写成分片模式。
* **英文**：Available slice pattern for LINQ method `All`, because a lambda is passed to the method as an argument, and the lambda only returns an `is` expression result.

**级别**：编译器信息

**类型**：设计（Design）

## 描述

C# 10 提供了分片模式。因为分片模式的语法特别好使，甚至你可以在使用 `All` 方法的时候使用这个模式。

```csharp
int[] s = ...;

//                              ↓ SS0632.
if (s.All(static element => element is (isOdd: false, _)))
//        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    // ...
```

因为 `All` 和 `Any` 的唯一区别在于匹配项要取反，然后把得到的结果取反即可，因此 `All` 方法可等价转换为 `Any` 方法的调用。既然 `Any` 方法可以转模式匹配，那么 `All` 方法也可以转模式匹配。

比如上面这个 Lambda 传入计算每一个项都不是奇数，因此我们可改写成如下一些等价的取反写法：

```csharp
!s.Any(static element => element is (isOdd: not true, _));
!s.Any(static element => element is (isOdd: false, _));
!s.Any(static element => element is not (isOdd: true, _));
```

假设对位模式调用了如下的扩展方法：

```csharp
static class Int32Ex
{
    public static bool Deconstruct(this int @this, out bool isOdd, out bool isEven)
    {
        isOdd = (@this & 1) != 0;
        isEven = (@this & 1) == 0;
    }
}
```

分析器将建议你改成分片模式。

```csharp
if (s is not { .., (isOdd: true, _), .. })
    // ...
```