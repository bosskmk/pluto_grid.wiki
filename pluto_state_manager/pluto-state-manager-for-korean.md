### PlutoGridStateManager

> `PlutoGridStateManager` 는 `PlutoGrid` 의 상태와 동작을 관리하는 클래스 입니다.  
> `PlutoGrid` 생성 시 `onLoaded` 콜백 함수로 전달 받는 `event` 매개변수로 인스턴스에 접근 할 수 있습니다.

```dart
PlutoGridStateManager stateManager;

var grid = PlutoGrid(
  columns: columns,
  rows: rows,
  onLoaded: (PlutoGridOnLoadedEvent event) {
    stateManager = event.stateManager;
  },
);
```