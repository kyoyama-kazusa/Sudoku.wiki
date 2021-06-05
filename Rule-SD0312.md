## 基本信息

**错误编号**：`SD0312`

**错误叙述**：

* **中文**：`SudokuGrid.Parse` 的字符串解析方法的字符串不正确。
* **英文**：Invalid possible sudoku grid string as argument of method `SudokuGrid.Parse`.

**级别**：编译器错误

**类型**：使用（Usage）

## 描述

`SudokuGrid` 的字符串有问题的时候，将无法正确读取。如果字符串错误，就会读取失败产生异常。为了避免异常抛出，编译器将对这个情况报错。

```csharp
var grid = SudokuGrid.Parse("4000500600104000070080003001000407000030000050608700006000000700090104000700030011");

// ...
```

整个字符串里包含一共 82 个字符。