### Row 와 Cell 정의

> Row 는 Column 의 수 만큼 `cells` 속성에 Cell 을 포함해야 합니다.   
> Cell 은 Column 의 `type` 속성으로 설정한 타입에 따라 `value` 에 값을 가질 수 있습니다.

```dart
var columns = [
  PlutoColumn(
    title: 'Column A',
    field: 'column_a',
    type: PlutoColumnType.text(),
  ),
  PlutoColumn(
    title: 'Column B',
    field: 'column_b',
    type: PlutoColumnType.date(),
  ),
];

var row = PlutoRow(
  cells: {
    'column_a': PlutoCell(
      value: 'column a value',
    ),
    'column_b': PlutoCell(
      value: '2020-12-31',
    ),
  },
);
```

<br>

### Row 속성 목록

|속성 명|설명|
|:---|:---|
|cells|Column 의 수 만큼 cells 의 key-value 쌍을 정의 해야 합니다.|
|sortIdx|각 Row 가 정렬 되지 않았을 때의 정렬 순서를 정합니다. 전달 하지 않아도 리스트의 순서에 맞게 입력 됩니다.|
|checked|체크박스가 체크 되도록 설정 합니다. `PlutoColum` 의 `enableRowChecked` 속성이 활성화 되어 있는 경우에만 유효 합니다. `PlutoGrid` 가 이미 시작 된 이후에 체크박스의 값을 변경 하려면 `PlutoGridStateManager` 의 `toggleAllRowChecked` 메소드를 사용해야 UI에 바로 반영이 됩니다.|

<br>

### Cell 속성 목록

> Cell 은 값에 해당 하는 `value` 외에 추가 속성이 없습니다.