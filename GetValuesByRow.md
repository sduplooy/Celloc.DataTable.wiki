Assume the following table:
```
A1, B1, C1
A2, B2, C2
A3, B3, C3
```
To get the values of a range, by row, use the `GetValuesByRow` method:
```C#
var result = myDataTable.GetValuesByRow("A1:B2");
// result[0] == [A1, B1]
// result[1] == [A2, B2]
```
To get the values of a range, where the number of columns is unknown, use the GetValuesByColumn method:
var result = myDataTable.GetValuesByRow("A1:B2");
// result[0] == [A1, B1, C1]
// result[1] == [A2, B2, C2]
// result[2] == [A3, B3, C3]

or

```C#
var result = myDataTable.GetValuesByRow(((0,0),(1,1)));
// result[0] == [A1, B1]
// result[1] == [A2, B2]
```

To get the entire table, by row, use `GetValuesByRow` method without any parameters.