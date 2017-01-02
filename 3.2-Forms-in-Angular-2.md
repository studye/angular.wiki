Angular2 에서 Form 부분의 컨트롤에 대해 알아본다.

# Form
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

Angular2 에서 Form 을 생성하는 방식은 2가지로 볼 수 있다.
- FormControl, FormGroup 방식
- FormBuilder 방식

## FormControls and FormGroups

### FormControl
- 1개의 input 을 표현
- input의 value, valid, dirty, error 등의 상태를 캡슐화한 컴포넌트
```html
<input type="text" [formControl]="name" />
```
```javascript

let nameControl = new FormControl("Nate");
let name = nameControl.value;

nameControl.errors; // StringMap<string, any> of error
nameControl.dirty; // false
nameControl.valid; // true
```

### FormGroup
- 여러개의 입력 Form 을 다루기 위한컴포넌트
- 다수의 FormControl 컬렉션을 Wrapping 한 Interface
- FormControl 과 동일하게 value와 status를 조회 할 수 있다.
- Group 을 통해 여러 입력 Form 을 한번에 조회 할 수 있다.
```javascript
let personInfo = new FormGroup({
    firstName : new FormControl("Nate"),
    lastName : new FormControl("Murray"),
    zip : new FormControl("90210")
});

personInfo.value;
/*
{
    firstName: "Nate",
    lastName: "Murray",
    zip : "90210"
}
*/

personInfo.errors; // StringMap<string, any> of error
personInfo.dirty; // false
personInfo.valid; // true
```

### Form Sample
- FormsModule, ReactiveFormsModule 모듈을 import 한다.
- imports 에 FormsModule, ReactiveFormsModule 모듈을 추가하여 등록
 - FormsModule : ngModel, NgForm 제공
 - ReactiveFormsModule : formControl, ngFormGroup 제공
```javascript

import {
  FormsModule,
  ReactiveFormsModule
} from '@angular/forms';

@NgModule({
  declarations: [
    FormsDemoApp,
    DemoFormSku,
    DemoFormSkuBuilder,
    DemoFormWithValidationsShorthand,
    DemoFormWithValidationsExplicit,
    DemoFormWithCustomValidations,
    DemoFormWithEvents,
    DemoFormNgModel
  ],
  imports: [
    BrowserModule,
    FormsModule,
    ReactiveFormsModule
  ],
  bootstrap: [ FormsDemoApp ]
})
```
- FormControl, NgForm을 적용하면 <form>를 인식하여 자동으로 적용된다.
```javascript

import { Component } from '@angular/core';

@Component({
  selector: 'demo-form-sku',

  template: `
  <div class="ui raised segment">
    <h2 class="ui header">Demo Form: Sku</h2>
    <form #f="ngForm"
          (ngSubmit)="onSubmit(f.value)"
          class="ui form">

      <div class="field">
        <label for="skuInput">SKU</label>
        <input type="text"
               id="skuInput"
               placeholder="SKU"
               name="sku" ngModel>
      </div>

      <button type="submit" class="ui button">Submit</button>
    </form>
  </div>
  `
})
export class DemoFormSku {
  onSubmit(form: any): void {
    console.log('you submitted value:', form);
  }
}
```
- #f : view 내부에서 사용하기위한 변수 지정
- ngForm 은 FormGroup 이고 view 내부에서 f 를 사용하여 접근
- ngSubmit에는 form의 submit action이 바인딩
- (ngSubmit) : NgForm에서 제공
- onSubmit() : Component에서 구현하는 submit 함수 핸들러
  - form 을 submit 하면 onSubmit 을 통해 FormGroup에 등록된 Form 의 모든 값을 key/value 형태로 전달
- ngModel 이라는 selector를 할당함으로서 FormGroup 내에 하나의 FormControl 을 생성한다.
 - form의 name 프로퍼티를 통해 FormGroup 내에서 접근이 가능
 - one way 데이터 바인딩

## FormBuilder 

- ngForm, ngControl 을 사용해 구성시 세부적인 변경을 하기 어려움
- FormBuilder를 통해 복잡한 Form 을 구성
```javascript
import { Component } from '@angular/core';
import {
  FormBuilder,
  FormGroup
} from '@angular/forms';

@Component({
  selector: 'demo-form-sku-builder',
  template: `
  <div class="ui raised segment">
    <h2 class="ui header">Demo Form: Sku with Builder</h2>
    <form [formGroup]="myForm" 
          (ngSubmit)="onSubmit(myForm.value)"
          class="ui form">

      <div class="field">
        <label for="skuInput">SKU</label>
        <input type="text" 
               id="skuInput" 
               placeholder="SKU"
               [formControl]="myForm.controls['sku']">
      </div>

    <button type="submit" class="ui button">Submit</button>
    </form>
  </div>
  `
})
export class DemoFormSkuBuilder {
  myForm: FormGroup;

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku': ['ABC123']
    });
  }

  onSubmit(value: string): void {
    console.log('you submitted value: ', value);
  }
}
```
- FormBuilder를 import 한다.
- constructor에 FormBuilder가 inject
- inject된 FormBuilder를 통해 group, control을 생성 가능
- View 에서는 form 태그에 /[formGroup/]="myForm" 으로 선언
  - Class 내부에서 선언한 myForm FormGroup을 View 에 바인딩
  - FormModule을 사용하면 자동으로 NgForm이 적용되는 부분이 제외됨
  - NgForm 의 selector는 다음과 같음 : form:not([ngNotForm]):not([formGroup]),ngForm,[ngForm]
- form 에 대한 Control 생성 : /[formControl/]="myForm.controls/['sku'/]" 

### 주의사항
- 새로운 FormGroup 과 FormControl 을 사용하는경우
  - ngFrom, ngModel 사용
- 기존의 FormGroup 과 FormControl 을 바인딩 하는 경우
  - /[formGroup/], /[formControl/] 사용

## Validator
- Form 의 대한 입력값을 검증하고 검증결과를 사용자 에게 feedback 주기위한 validtor 제공
- Validators 컴포넌트를 사용
```javascript
constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku':  ['', Validators.required]
    });

    this.sku = this.myForm.controls['sku'];
  }
```
- 선언된 sku Control을 내부변수 sku 로 할당
 - Form 빌드를 Class 와 View 에서 모두 사용가능
- Validators.required 를 통해 필수입력 부분을 표시
- Angular 공식 가이드에는 아래와 같은 부분이 제공 (https://angular.io/docs/ts/latest/api/forms/index/Validators-class.html)
```javascript

class Validators {
    static required(control: AbstractControl) : {[key: string]: boolean}
    static requiredTrue(control: AbstractControl) : {[key: string]: boolean}
    static minLength(minLength: number) : ValidatorFn
    static maxLength(maxLength: number) : ValidatorFn
    static pattern(pattern: string|RegExp) : ValidatorFn
    static nullValidator(c: AbstractControl) : {[key: string]: boolean}
    static compose(validators: ValidatorFn[]) : ValidatorFn
    static composeAsync(validators: AsyncValidatorFn[]) : AsyncValidatorFn
}
```
### Validator 를 통한 메세지 노출
- Form의 valid 프로퍼티 상태를 ngIf를 사용하여 UI 에 표현
```javascript
<div *ngIf="!sku.valid"
           class="ui error message">SKU is invalid</div>
```
- Form의 errors 상태로 어떤 Validation 에러인지 UI 에 표현
- Form 의 에러원인의 값으로 체크
- errors 필드에는 객체형태로 에러의 원인이 기록되어있음.
```javascript
<div *ngIf="sku.hasError('required')"
           class="ui error message">SKU is required</div>
```
- Css를 사용하여 표현도 가능
```javascript
 <div class="field"
          [class.error]="!sku.valid && sku.touched">
```
- .touched 의 경우 Form 이 편집 되었는지의 상태
- Class 변수로 접근 하지 않는 경우 View 내부 Form 변수로 접근하여 정의
```javascript
 <div *ngIf="!myForm.controls['sku'].valid"
         class="ui error message">SKU is invalid</div>
       <div *ngIf="myForm.controls['sku'].hasError('required')"
         class="ui error message">SKU is required</div>
```
### Custom Validation
- Validators의 compose 를 사용하여 커스텀 Validator 확장가능
```javascript
function skuValidator(control: FormControl): { [s: string]: boolean } {
  if (!control.value.match(/^123/)) {
    return {invalidSku: true};
  }
}
```
```javascript
constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku':  ['', Validators.compose([
        Validators.required, skuValidator])]
    });

    this.sku = this.myForm.controls['sku'];
  }
```
- View 에서 hasError 를 통해 확인 가능
```javascript
 <div *ngIf="sku.hasError('invalidSku')"
           class="ui error message">SKU must begin with <span>123</span></div>
```

## Form 변경의 감시
- Form을 submit 하기 전까지는 Form 의 값에대해 핸들링을 할수 없음.
- Form의 변경을 실시간으로 감지 하기위해 FormGroup, FormControl 에는 EventEmitter 를 내장
 - EventEmitter 는 RX Observable 객체
```javascript
constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'sku':  ['', Validators.required]
    });

    this.sku = this.myForm.controls['sku'];

    this.sku.valueChanges.subscribe(
      (value: string) => {
        console.log('sku changed to:', value);
      }
    );

    this.myForm.valueChanges.subscribe(
      (form: any) => {
        console.log('form changed to:', form);
      }
    );

  }
```
- FormGroup과 FormControl 에 모두 subscribe 를 사용하여 변경이벤트를 감지

## ngModel
- ngModel 은 특별한 directive 객체
- Two-way Binding 설정
 - 필요한 곳에서만 쓰기를 권장 (Angular1에서의 단점)
-  [(ngModel)]="productName" 방식으로 Class내부 변수와 연결하고 입력 값이 바로 View에 반영
```javascript
@Component({
  selector: 'demo-form-ng-model',
  template: `
  <div class="ui raised segment">
    <h2 class="ui header">Demo Form: with ng-model</h2>

    <div class="ui info message">
      The product name is: {{productName}}
    </div>

    <form [formGroup]="myForm"
          (ngSubmit)="onSubmit(myForm.value)"
          class="ui form">

      <div class="field">
        <label for="productNameInput">Product Name</label>
        <input type="text"
               id="productNameInput"
               placeholder="Product Name"
               [formControl]="myForm.get('productName')"
               [(ngModel)]="productName">
      </div>

      <div *ngIf="!myForm.valid"
        class="ui error message">Form is invalid</div>
      <button type="submit" class="ui button">Submit</button>
    </form>

  </div>
  `
})
export class DemoFormNgModel {
  myForm: FormGroup;
  productName: string;

  constructor(fb: FormBuilder) {
    this.myForm = fb.group({
      'productName':  ['', Validators.required]
    });
  }

  onSubmit(value: string): void {
    console.log('you submitted value: ', value);
  }
}
```


