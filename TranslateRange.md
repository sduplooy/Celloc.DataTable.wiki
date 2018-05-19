Assume the following table:
```
A1, B1, C1
A2, B2, C2
A3, B3, C3
```

To translate a range with an unknown number of rows, specify the range as, for example, `A1:B?`:

```C#
myDataTable.Translate("A1:B?") //((0,0),(1,2))
```

To translate a range with an unknown number of columns, specify the range as, for example, `A1:?2`:

```C#
myDataTable.Translate("A1:?2") //((0,0),(1,2))
```

To translate a range with an unknown number of rows and columns, specify the range as, for example, `A1:??`:

```C#
myDataTable.Translate("A1:??") //((0,0),(1,2))
```