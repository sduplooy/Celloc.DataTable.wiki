Assume the following table:
```
A1, B1
A2, B2
```

To shift a single column range to a different column, use the `Shift` method:

```C#
myDataTable.Shift("B1:B2", "A")) //A1:A2
```
or
```C#
myDataTable.Shift("B1:B?", "A")) //A1:A2
```
or
```C#
myDataTable.Shift("B1:??", "A")) //A1:A2
```
