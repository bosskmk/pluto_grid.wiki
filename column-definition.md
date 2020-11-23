## Text column
```dart
  PlutoColumn(
    title: 'your column title',
    field: 'your_column_field_name',
    type: PlutoColumnType.text(
      readOnly: false,
      defaultValue: '',
    ),
    width: 200,
    textAlign: PlutoColumnTextAlign.Left,
    frozen: PlutoColumnFrozen.Left,
    sort: PlutoColumnSort.None,
    enableDraggable: true,
    enableSorting: true,
    enableContextMenu: true,
  ),
```
* title (required) : A title to be displayed on the screen.
* field (required) : Unique value in column list.
* type (required) : Set the column type.
  - readOnly : Whether to modify. (default false)
  - defaultValue : Default value when new cells are added. (default '')
* width : default 200. (minimum 80)
* textAlign: default Left,
* frozen : PlutoColumnFrozen.Left, PlutoColumnFrozen.Right, PlutoColumnFrozen.None(default)
* sort : PlutoColumnSort.Ascending, PlutoColumnSort.Descending, PlutoColumnSort.None(default)
* enableDraggable : Drag the column to change its position.(default true)
* enableSorting : Sort by tapping on a column heading.(default true)
* enableContextMenu : Menu icon to the right of the column heading.(default true)

## Number column
> Same as Text column except for type

```dart
  PlutoColumn(
    title: 'your column title',
    field: 'your_column_field_name',
    type: PlutoColumnType.number(
      readOnly: false,
      defaultValue: 0,
      format: '#,###',
      negative: true,
      applyFormatOnInit: true,
    ),
    width: 200,
    textAlign: PlutoColumnTextAlign.Left,
    frozen: PlutoColumnFrozen.Left,
    sort: PlutoColumnSort.None,
    enableDraggable: true,
    enableSorting: true,
    enableContextMenu: true,
  ),
```
* type (required) : Set the column type.
  - readOnly : Whether to modify. (default false)
  - defaultValue : Default value when new cells are added. (default 0)
  - format : [intl/NumberFormat](https://pub.dev/documentation/intl/latest/intl/NumberFormat-class.html)
  - negative : Allow negative numbers. (default false)
  - applyFormatOnInit : Convert the initial value to fit the Format. (default true)

## Select column
> Same as Text column except for type

```dart
  PlutoColumn(
    title: 'your column title',
    field: 'your_column_field_name',
    type: PlutoColumnType.select(['item1', 'item2', 'item3'], readOnly: false, defaultValue: ''),
    width: 200,
    textAlign: PlutoColumnTextAlign.Left,
    frozen: PlutoColumnFrozen.Left,
    sort: PlutoColumnSort.None,
    enableDraggable: true,
    enableSorting: true,
    enableContextMenu: true,
  ),
```
* type (required) : Set the column type.
  - first parameter(List\<dynamic\>) required : Items in the list to select.
  - readOnly : Whether to modify. (default false)
  - defaultValue : Default value when new cells are added. (default '')

## Date column
> Same as Text column except for type.  

```dart
  PlutoColumn(
    title: 'your column title',
    field: 'your_column_field_name',
    type: PlutoColumnType.date(
      startDate: DateTime(2020, 1, 1),
      endDate: DateTime(2020, 12, 31),
      readOnly: false,
      defaultValue: '',
      format: 'yyyy-MM-dd',
      applyFormatOnInit: true,
    ),
    width: 200,
    textAlign: PlutoColumnTextAlign.Left,
    frozen: PlutoColumnFrozen.Left,
    sort: PlutoColumnSort.None,
    enableDraggable: true,
    enableSorting: true,
    enableContextMenu: true,
  ),
```
* type (required) : Set the column type.
  - startDate : Setting startDate specifies the start date, If not set, infinite scrolling to the previous date is possible.
  - endDate : Setting endDate specifies the end date, If not set, infinite scrolling to future dates is possible.
  - readOnly : Whether to modify. (default false)
  - defaultValue : Default value when new cells are added. (default '')
  - format : [intl DateFormat](https://pub.dev/documentation/intl/latest/intl/DateFormat-class.html)
  - applyFormatOnInit : Convert the initial value to fit the Format. (default true)

## Time column
> Same as Text column except for type.  

```dart
  PlutoColumn(
    title: 'your column title',
    field: 'your_column_field_name',
    type: PlutoColumnType.time(
      readOnly: false,
      defaultValue: '00:00',
    ),
    width: 200,
    textAlign: PlutoColumnTextAlign.Left,
    frozen: PlutoColumnFrozen.Left,
    sort: PlutoColumnSort.None,
    enableDraggable: true,
    enableSorting: true,
    enableContextMenu: true,
  ),
```
* type (required) : Set the column type.
  - readOnly : Whether to modify. (default false)
  - defaultValue : Default value when new cells are added. (default '00:00')