标题：**使用 `GridMap`**



`GridMap` is a struct, which means it is a value type. The instance of this type consists of 2 `long` values to describe a table of the usage of a sudoku grid. A `GridMap` instance describes a cell series in a grid status.

`GridMap` 是一个结构体，这意味着它是一个值类型。这个类型大致是一个由 2 个 `long` 构成的一个盘面单元格使用表。一个实例可以表示一个盘面某个时刻下，使用到的单元格序列。

This data structure only uses 81 of total 128 bits. Two `long` values will both use approximately only 40 bits.

这个数据结构只会使用一共 128 比特里的其中 81 个比特，两个 `long` 数值都只会使用大约 40 个比特。

You can use the code like this:

你可以使用下面这样的代码来创建例子：

```c#
// An instance with the third cell set.
var exemplar = new GridMap { 3 };

// An instance with two cells set.
var exemplar2 = new GridMap(new[] { 3, 5 });
var exemplar3 = new GridMap(stackalloc[] { 3, 5 });
var examplar4 = new GridMap { 3, 5 };

// An instance with 21 cells set:
// * * * | * * * | * * *
// * * * | . . . | . . .
// * * * | . . . | . . .
// ------+-------+------
// . . * | . . . | . . .
// . . * | . . . | . . .
// . . * | . . . | . . .
// ------+-------+------
// . . * | . . . | . . .
// . . * | . . . | . . .
// . . * | . . . | . . .
var exemplar5 = new GridMap(2);

// An instance with 20 cells set:
// * * . | * * * | * * *
// * * * | . . . | . . .
// * * * | . . . | . . .
// ------+-------+------
// . . * | . . . | . . .
// . . * | . . . | . . .
// . . * | . . . | . . .
// ------+-------+------
// . . * | . . . | . . .
// . . * | . . . | . . .
// . . * | . . . | . . .
var exemplar6 = new GridMap(2, false);
```

> The last constructor `.ctor(int, bool)` is a `private` method, which means you can only use it in the struct range. If you want to use this constructor, please use the array `PeerTable` in the static class `Sudoku.Constants.Processings` instead.

> 最后一个构造器 `.ctor(int, bool)` 是一个私有方法，这意味着你无法从结构外部调用它。如果你需要使用这个构造器，请你使用 `Sudoku.Constants.Processings` 这个静态类下面的 `PeerTable` 这个数组来获取。

You can read file `GridMap.cs` to learn more about other constructors.

你可以查看 `GridMap.cs` 来了解更多有关其他构造器的信息。



## `Empty` singleton

标题：**`Empty` 单例**

We may use `GridMap.Empty` to get an empty instance, which does not contain any cell. This instance is equivalent to `default(GridMap)` or `new GridMap()`. However, I still recommend you that you should use `GridMap.Empty` instead of the instance created by default constructor.

我们可以使用 `GridMap.Empty` 这个提供好的实例，得到一个空表。它等价于 `default(GridMap)` 或者 `new GridMap()`。不过，我依然建议你使用 `GridMap.Empty` 而不是使用默认构造器实例化出来的对象。

```c#
var singleton = GridMap.Empty;
```



## Work with operators

标题：**使用该对象的运算符**

It will be powerful if we use the map to calculate for the relations among several tables of the cell usage.

当我们需要计算一些单元格使用情况的包含关系时，它将非常有用。

We can use the operator `&` to get a result table of cells that two instances both contain.

我们可以使用 `&` 运算符来得到一个表，这个表包含所有两个表格里都包含的单元格：

```c#
var map1 = new GridMap(3, false);
var map2 = new GridMap(12, false);
var map = map1 & map2;

// * * . | * * * | * * *     . . . | * * * | . . .     . . . | * * * | . . .
// * * * | . . . | . . .     * * * | . * * | * * *     * * * | . . . | . . .
// * * * | . . . | . . .     . . . | * * * | . . .     . . . | . . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . . | . . . | . . .
// . . * | . . . | . . .  &  . . . | * . . | . . .  =  . . . | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . . | . . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . . | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . . | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . . | . . . | . . .
```

And then you can get a new table containing the cells that cells from two cells can both "see".

这样你就可以得到一个新的表格，这个表格包含的单元格仅仅是两个表格包含的单元格都能“看”到的地方。

If you want to get all cells from two cells, you should use the operator `|`.

如果你想要得到两个表一共用到了哪些单元格，你可以使用 `|` 运算符.

```c#
var map1 = new GridMap(3, false);
var map2 = new GridMap(12, false);
var map = map1 | map2;

// * * . | * * * | * * *     . . . | * * * | . . .     * * . | * * * | * * *
// * * * | . . . | . . .     * * * | . * * | * * *     * * * | . * * | * * *
// * * * | . . . | . . .     . . . | * * * | . . .     * * * | * * * | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .  |  . . . | * . . | . . .  =  . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
```

If you want to get the cells that only one table contains, you should use the operator  `^`.

如果你要获取两个表里，只出现在其中一个表里的单元格序列，你需要使用 `^` 运算符。

```c#
var map1 = new GridMap(3, false);
var map2 = new GridMap(12, false);
var map = map1 ^ map2;

// * * . | * * * | * * *     . . . | * * * | . . .     * * . | . . . | * * *
// * * * | . . . | . . .     * * * | . * * | * * *     . . . | . * * | * * *
// * * * | . . . | . . .     . . . | * * * | . . .     * * * | * * * | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .  ^  . . . | * . . | . . .  =  . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | * . . | . . .
```

In addition, if you want to get the cells that only exist in the first map, but does not exist the second map, you should use the operator `-`.

另外，如果你只需要获得第一个表里有的单元格，但第二个表格里不含有的单元格，你需要使用减法运算符 `-`。

```c#
var map1 = new GridMap(3, false);
var map2 = new GridMap(12, false);
var map = map1 - map2;

// * * . | * * * | * * *     . . . | * * * | . . .     * * . | . . . | * * *
// * * * | . . . | . . .     * * * | . * * | * * *     . . . | . . . | . . .
// * * * | . . . | . . .     . . . | * * * | . . .     * * * | . . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | . . . | . . .
// . . * | . . . | . . .  -  . . . | * . . | . . .  =  . . * | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | . . . | . . .
// ------+-------+------     ------+-------+------     ------+-------+------
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | . . . | . . .
// . . * | . . . | . . .     . . . | * . . | . . .     . . * | . . . | . . .
```

Finally, if you want to negate the table, you should use the operator `~`.

最后，如果你要取反一个表，你可以使用 `~` 运算符。

```c#
var map1 = new GridMap(3, false);
var map = ~map1;

//    * * . | * * * | * * *     . . * | . . . | . . .
//    * * * | . . . | . . .     . . . | * * * | * * *
//    * * * | . . . | . . .     . . . | * * * | * * *
//    ------+-------+------     ------+-------+------
//    . . * | . . . | . . .     * * . | * * * | * * *
// ~  . . * | . . . | . . .  =  * * . | * * * | * * *
//    . . * | . . . | . . .     * * . | * * * | * * *
//    ------+-------+------     ------+-------+------
//    . . * | . . . | . . .     * * . | * * * | * * *
//    . . * | . . . | . . .     * * . | * * * | * * *
//    . . * | . . . | . . .     * * . | * * * | * * *
```



## Properties `CoveredRegions` and `Regions`

标题：**`CoveredRegions` 和 `Regions` 属性**

If you want to get the regions which all sets are in, you will use the property `CoveredRegions` to get them, where `0..9` is for block index, `9..18` is for row index and `18..27` is for column index.

如果你想要得到这个表格里所有单元格都在的区域，你可以使用属性 `CoveredRegions` 获得所有这些区域。其中 `0..9` 表示宫索引，`9..18` 表示行索引，而 `18..27` 表示列索引。

```c#
var regions1 = new GridMap { 0, 1 }.CoveredRegions; // Two elements: 0 and 9.
var regions2 = new GridMap { 0, 3 }.CoveredRegions; // One element: 9.
var regions3 = new GridMap { 0, 1, 27, 28 }.CoveredRegions; // No element.
```

The return type is `IEnumerable<int>`, which means you can use `foreach` loop to get them.

```c#
foreach (int region in someGridMap.CoveredRegions)
{
    // Code using the region.
}
```

However, if you want to get all regions that the cells cover, you should use the property `Regions`.

但是，如果你要获取结构所有占据的区域，你需要使用属性 `Regions`。

```c#
var regions1 = new GridMap { 0, 1 }.CoveredRegions; // Four elements: 0, 9, 18, 19.
var regions2 = new GridMap { 0, 3 }.CoveredRegions; // Four elements: 0, 9, 18, 21.
var regions3 = new GridMap { 0, 1, 27, 28 }.CoveredRegions; // Six elements: 0, 3, 9, 12, 18, 19.
```



## Using `foreach`

标题：**使用 `foreach`**

You can use `foreach` loop to iterate on each cells that the map contains.

你可以直接使用 `foreach` 循环获取这个数据结构的所有已经存入的单元格序列。

```c#
var map = new GridMap { 0, 3, 6, 9, 12, 15, 18, 21, 24 };
foreach (int cell in map)
{
    // Code using each cell.
    int row = cell / 9 + 1, column = cell % 9 + 1;
    Console.WriteLine($"r{r}c{c}");
}
```