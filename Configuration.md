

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
    enableColumnBorder: false,
      gridBackgroundColor: Colors.white12,
      ...
      ...
  ),
),
```