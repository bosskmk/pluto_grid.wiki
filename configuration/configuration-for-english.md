### Configuration

> When creating PlutoGrid you can change its settings by passing PlutoConfiguration in the configuration property.

<br>

```dart
var grid = PlutoGrid(
  columns: myData.columns,
  rows: myData.rows,
  configuration: PlutoConfiguration(
    enableColumnBorder: true,
    // ...
  ),
);
```

<br>

### List of properties that can be added

|Property name|Explanation|
|:---|:---|
|enableColumnBorder|Activate the vertical line between the column and the column.|
|gridBackgroundColor|Set color on grid background.|
|gridBorderColor|Sets the color of the grid border.|
|activatedColor|Sets the color for the background of the currently active cell, row, or checkbox.|
|activatedBorderColor|Sets the color for the border of the currently active cell, row, or checkbox.|
|checkedColor|Sets the color for the background of selected rows.|
|borderColor|Sets the color for the borders of rows or cells that are not active.|
|cellColorInEditState|Sets the color of the background of the editing state cell.|
|cellColorInReadOnlyState|Sets the color for the background of cells that are read-only.|
|columnTextStyle|Set the text style of the column.|
|cellTextStyle|Sets the cell's text style.|
|iconColor|Sets the color of the icons used in the grid. (Column menu, icon to the right of popup type cell, etc.)|
|iconSize|Sets the size of the icons used in the grid.|
|menuBackgroundColor|Set the background color of the column menu popup.|
|rowHeight|Set the height of the row.|
|enableMoveDownAfterSelecting|After selecting a value from the selection popup (date, time, selection column), it automatically moves to the lower row.|
|enterKeyAction|Set the operation of the Enter key.|
|localeText|Set the text within the grid.|
|scrollbarConfig|Set the settings of the scroll bar.|
|columnFilters|Set the filter on the column.|

<br>

### Detailed description

#### columnFilters

> You can pass filters as an array in the columnFilters property.

```dart
class YourCustomFilter implements PlutoFilterType {
  @override
  get compare => (dynamic base, dynamic search) =>
      base.toString().contains(search.toString());

  @override
  String get title => 'Custom filter';
}

var grid = PlutoGrid(
  columns: myData.columns,
  rows: myData.rows,
  configuration: PlutoConfiguration(
    columnFilters: [
      // Basic column filter
      PlutoFilterTypeContains(),
      PlutoFilterTypeEquals(),
      PlutoFilterTypeStartsWith(),
      PlutoFilterTypeEndsWith(),
      // Custom filter
      YourCustomFilter(),
      // ...
    ],
    // ...
  ),
);
```