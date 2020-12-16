### PlutoStateManager

> `PlutoStateManager` is a class that manages the state and behavior of `PlutoGrid`.  
> When creating `PlutoGrid`, you can access the instance with the `event` parameter passed to the `onLoaded` callback function.

```dart
PlutoStateManager stateManager;

var grid = PlutoGrid(
  columns: columns,
  rows: rows,
  onLoaded: (PlutoOnLoadedEvent event) {
    stateManager = event.stateManager;
  },
);
```