### Column 숨기기 - v1.1.0 이상의 버전.

> Column 을 숨기거나 다시 보기게 할 수 있습니다.

<br>

### 주의 사항

> 컬럼을 하나 이상 숨긴 경우 `PlutoGridStateManager` 의 `columns` 속성은 숨겨진 컬럼에 대한 접근이 불가 합니다.  
> [A, B, C] 컬럼이 있는 경우 A 컬럼을 숨겼다면 `columns.first` 의 리턴 값은 A가 아닌 B 입니다.  
> 모든 컬럼에 대한 접근은 `refColumns.originalList` 로 해야 합니다.  
> 따라서 A 컬럼이 숨겨진 상태에서 `refColumns.originalList.first` 는 A를 리턴 합니다.

<br>

### 컬럼 숨기기 (Hide column) - 컬럼 제목 우측 메뉴의 아이템

> `Hide column` 을 탭하면 컬럼을 숨길 수 있습니다.

<br>

### 컬럼 설정 팝업 (Set columns) - 컬럼 제목 우측 메뉴의 아이템

> `Set columns` 을 탭하면 컬럼을 숨기거나 보이게 할 수 있는 팝업이 호출 됩니다.  
> 팝업에 있는 컬럼 제목 앞의 체크 박스를 체크 하거나 해제 하여 컬럼을 숨기거나 보이게 할 수 있습니다.

<br>

### 컬럼 숨기기 (hideColumn) - PlutoGridStateManager 의 메소드

> `PlutoGridStateManager` 의 `hideColumn` 을 호출 하면 컬럼을 숨기거나 보이게 할 수 있습니다.

<br>

### 컬럼 설정 팝업 (showSetColumnsPopup) - PlutoGridStateManager 의 메소드

> `PlutoGridStateManager` 의 `showSetColumnsPopup` 을 호출 하면 컬럼을 숨기거나 보이게 할 수 있는 팝업이 호출 됩니다.  
> 팝업에 있는 컬럼 제목 앞의 체크 박스를 체크 하거나 해제 하여 컬럼을 숨기거나 보이게 할 수 있습니다.

<br>
