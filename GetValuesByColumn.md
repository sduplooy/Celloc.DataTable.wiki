Assume the following table:
```
A1, B1, C1
A2, B2, C2
A3, B3, C3
```
To get the values of a range, by column, use the `GetValuesByColumn` method:
```C#
var result = myDataTable.GetValuesByColumn("A1:B2");
// result[0] == [A1, A2]
// result[1] == [B1, B2]
```
or
```C#
var result = myDataTable.GetValuesByColumn(((0,0),(1,1)));
// result[0] == [A1, A2]
// result[1] == [B1, B2]
```
To get the entire table, by column, use `GetValuesByColumn` method without any parameters.
