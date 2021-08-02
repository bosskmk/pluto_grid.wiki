### Pagination

> When creating a PlutoGrid, you can perform pagination on the client side by returning the default PlutoPagination widget as the return value of the createFooter (or createHeader) callback function.

<br>

```dart
var grid = PlutoGrid(
  columns: myData.columns,
  rows: myData.rows,
  createFooter: (stateManager) {
    stateManager.setPageSize(100, notify: false); // Can be omitted. (Default 40)
    return PlutoPagination(stateManager);
  },
);
```

<br>

### Note

* When pagination is enabled, the behavior of stateManager properties or methods changes as shown below.
  * `stateManager.rows` - Refers to rows on the current page, not all rows.
  * `stateManager.refRows` - Refers to rows on the current page, not all rows.
  * `stateManager.refRows.originalList` - Refers to all rows, whether filtering or paging.
  * `stateManager.refRows.filteredList` - If it is filtered regardless of whether it is paging or not, it refers to the filtered result rows.