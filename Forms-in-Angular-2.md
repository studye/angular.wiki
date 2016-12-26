Angular2 에서 Form 부분의 컨트롤에대해 알아본다.

Form 부분은 매우 복잡하고 핸들링이 까다롭다
- Form 입력은 페이지와 서버 모두에서 데이터가 변경될수 있다.
- 페이지내에서 변경이 반영 되어야한다.
- 입력이 자유롭기 때문에 입력값을 검증해야한다.
- 에러나 예외상황에도 UI 상태가 명확해야한다.
- 연관된 필드를 복잡한 로직을 가지고 있다.
- Dom selector에 의지않고 테스트 가능 해야한다.

Angular2에서는 다음의 컴포넌트를 제공한다.
- FormControl(s): input form 을 캡슐화하고 이를 동해 작업
- Validators : input을 검증
- Observers : form의 입력을 감시하고 반응


## FormControls and FormGroups

### FormControl