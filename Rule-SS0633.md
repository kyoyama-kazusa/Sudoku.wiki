## 基本信息

**错误编号**：`SS0633`

**错误叙述**：

* **中文**：模式匹配的 `case var _` 和 `default` 等价。请改成 `default`。
* **英文**：`case var _` label in a `switch` expression (or statement) is equivalent to the default case (`default:` in `switch` statement and `_ =>` in `switch` expression); try to use `default:` or `_ =>` instead.

**级别**：编译器信息

**类型**：设计（Design）

## 描述

模式匹配里可包含 `case var _` 这样的模式参与匹配。但这个写法和 `default` 可以说是没有区别，因为 `var _` 不参与类型判断，也不直接转换变量，所以和 `default` 默认情况是一样的。为了帮助编译器规范化分析，我们不建议写 `case var _:` 或 `var _ =>` 这样的东西，而是使用 `default:` 或 `_ =>`。

```csharp
object o = 100;

switch (o)
{
    ...

    case var _: // Wrong.
        Console.WriteLine(o);
}
```

分析器建议你改成 `default:`。

```csharp
object o = 100;

switch (o)
{
    ...

    default:
        Console.WriteLine(o);
}
```

需要注意的是，`switch` 分两种用法，在 `switch` 语句下，需要替换为 `default`，但在 `switch` 表达式里，会建议你改成 `_ =>`。