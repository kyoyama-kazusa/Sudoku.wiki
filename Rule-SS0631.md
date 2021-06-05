## 基本信息

**错误编号**：`SS0631`

**错误叙述**：

* **中文**：LINQ 的 `Any` 方法，如果参数 Lambda 执行的是 `is` 操作，那么可以改写成分片模式。
* **英文**：Available slice pattern for LINQ method `Any`, because a lambda is passed to the method as an argument, and the lambda only returns an `is` expression result.

**级别**：编译器信息

**类型**：设计（Design）

## 描述

C# 10 提供了分片模式。因为分片模式的语法特别好使，甚至你可以在使用 `Any` 方法的时候使用这个模式。

```csharp
int[] s = ...;

//                             ↓ SS0631.
if (s.Any(static element => element is (isOdd: true, _)))
//        ~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
    // ...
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
if (s is { .., (isOdd: true, _), .. })
    // ...
```