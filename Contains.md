To check whether the DataTable has a specific cell, use the `Contains` method:
```C#
myDataTable.Contains((0,0));
```

To check whether the DataTable has a specific cell range:
```C#
myDataTable.Contains(((0,0),(1,1)));
```