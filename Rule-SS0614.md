## 基本信息

**错误编号**：`SS0614`

**错误叙述**：

* **中文**：属性模式的空大括号模式 `{ }` 仅对可空类型有匹配含义，因此不建议对不可空类型使用空大括号模式判断；请改成 `var` 模式或别的模式，或删除这个子句。
* **英文**：The empty-brace property pattern `{ }` will take effects only in nullable types, so we don't suggest you use the pattern to judge non-nullable types; please change the clause to `var` pattern or other valid patterns, or just remove it.

**级别**：编译器警告

**警告级别**：1

**类型**：设计（Design）

## 描述

C# 8 的空大括号模式匹配的是可空类型里不为 `null` 的对象。但是，如果对整数这样的不可空类型使用空大括号匹配的话，是没有意义的。

假设我们有如下的记录结构类型。

```csharp
record struct R(int A, double B, float C, string D);
```

假设我们使用空大括号的属性模式判断：

```csharp
var o = new R(1, 2D, 3F, "4");

//        ↓ SS0614.
if (o is { })
//       ~~~
{
    Console.WriteLine(o);
}
```

因为 `o` 此时是记录结构类型，所以是不可能为 `null` 的情况。因此这样的书写格式等价于 `o is not null`，是显然没有判定意义的。

请删除这段子句以取消信息。

```csharp
var o = new R(1, 2D, 3F, "4");

Console.WriteLine(o);
```

## 备注

另外，还存在一种情况是没有意义的。

虽然按照 C# 语法设计规则，`var` 总是暗示指代可空版本的引用类型。

假设我们删去前面 `R` 类型的 `struct` 符号，直接使用 `record` 声明，或者改成 `record class`：

```csharp
record R(int A, double B, float C, string D);
```

并假设一个实例化语句：

```csharp
var r = new R(1, 2D, 3F, "4");
```

按照 C# 语言设计规则，`var` 此时相当于 `R` 而不是 `R?`。不过，因为上面直接就是实例化语句，所以这里的 `R?` 实际上跟 `R` 在可空性的分析上，没有任何差别。如果我们直接对一个可空引用类型（使用 `var` 作为隐式类型的变量）对象判断可空的话，就没有任何意义了。因此分析器甚至会对这种情况，告诉你这样用没有意义。