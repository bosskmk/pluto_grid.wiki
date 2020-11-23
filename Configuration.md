## Configuration example

> When creating PlutoGrid, pass PlutoConfiguration in configuration property.

```dart
child: PlutoGrid(
  columns: dummyData.columns,
  rows: dummyData.rows,
  onChanged: (PlutoOnChangedEvent event) {
    print(event);
  },
  onLoaded: (PlutoOnLoadedEvent event) {
    event.stateManager.setSelectingMode(PlutoSelectingMode.Square);
  },
  configuration: PlutoConfiguration(
    enableColumnBorder: false,
    gridBackgroundColor: Colors.white12,
    ...
    ...
  ),
),
```

* bool enableColumnBorder : Vertical line between columns.
* Color gridBackgroundColor : Grid background color.
* Color gridBorderColor : Grid border color. (Grid outline color, Frozen column division line color)
* Color activatedColor : Activated Color. (Current or Selected row, cell)
* Color activatedBorderColor : Activated Border Color. (Current cell)
* Color borderColor : Row border color. (horizontal row border, vertical column border)
* Color cellColorInEditState : Cell color in edit state. (only current cell)
* Color cellColorInReadOnlyState : Cell color in read-only state.
* TextStyle columnTextStyle : Column - text style.
* TextStyle cellTextStyle : Cell - text style.
* Color iconColor : Icon color. (column menu, cell of popup type)
* Color menuBackgroundColor : BackgroundColor of Popup menu. (column menu)

## Dark mode

> Call the dark constructor. You can override default properties.

```dart
child: PlutoGrid(
  columns: dummyData.columns,
  rows: dummyData.rows,
  onChanged: (PlutoOnChangedEvent event) {
    print(event);
  },
  onLoaded: (PlutoOnLoadedEvent event) {
    event.stateManager.setSelectingMode(PlutoSelectingMode.Square);
  },
  configuration: PlutoConfiguration.dark(
    enableColumnBorder: true,
    ...
    ...
  ),
),
```
