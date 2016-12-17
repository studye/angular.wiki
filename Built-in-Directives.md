# Built in Directives 
내장 Directives에 대해 알아본다

## NgIf
* Template 상의 분기 부분을 처리
* true / false 값으로 노출 비노출을 제어한다.
 * true 인경우 노출하고 false 인경우 비노출
* 분기 조건은
 * Boolean 값
 * 조건식
 * 함수 반환값
```javascript
<div *ngIf="true">True Property</div>
<div *ngIf="false">false Property</div>
<div *ngIf="num1 < num2"> innerValiable</div>
<div *ngIf="str === 'test'"> stringCompare</div>
<div *ngIf="isShown()">Function return</div>
```

## NgSwitch
* Template 에서 Switch 문을 사용하여 노출 여부를 결정
* ngSwitch 에서 할당된 변수를 ngSwitchCase 에서 조건 처리하여 노출 부분을 결정
* 해당 범위의 값이 아닌 경우 ngSwitchDefault 부분을 출력
* ngSwitchDefault 는 optional
* ngSwitchCase부분의 중복 선언도 가능.

```javascript
<h1>NgSwitch</h1>

<h4 class="ui horizontal divider header">
  Current choice is {{ choice }}
</h4>

<div class="ui raised segment">
  <ul [ngSwitch]="choice">
    <li *ngSwitchCase="1">First choice</li>
    <li *ngSwitchCase="2">Second choice</li>
    <li *ngSwitchCase="3">Third choice</li>
    <li *ngSwitchCase="4">Fourth choice</li>
    <li *ngSwitchCase="2">Second choice, again</li>
    <li *ngSwitchDefault>Default choice</li>
  </ul>
</div>

<div style="margin-top: 20px;">
  <button class="ui primary button" (click)="nextChoice()">
    Next choice
  </button>
</div>
```
## NgStyle
* inline CSS를 삽입 하는 경우 사용

* \[style.\<cssproperty\>\]="value" 형태로 사용
```javascript
<div [style.background-color] = "red">
뻘건 배경....
</div>
```
* \[ngStyle\]=Object 형태로 선언
* **주의사항**
 * 스타일 프로퍼티명에 '-' 등이 들어가 있는경우 "'" 로 묶어줘야한다.
 * 유효하지않은 Object key 선언
```javascript
<div [ngStyle] = "{color:"black", 'background-color': 'red'}">
글자는 검은색...
배경은 빨간색...
</div>
```
* style의 em, px, % 등을 사용하여 할당 가능.
```javascript
<span [style.font-size.px]="15">
    fontSize 15px
</span>
<span [style.font-size.em]="1">
    fontSize 1em
</span>
<span [style.font-size.%]="100">
    fontSize 100%
</span>

```
* 동적으로 할당 되는 스타일이 없는 경우 기본 style 설정이 가능
```javascript
<div [style.background-color]="color"
     style="color: white;">
  {{ color }} background
</div>
```

## NgClass
* CSS Class Binding 
* Angular1 과 동일한 사용
* object 형태로 Key 에 클래스 명을 지정하고 true/false 로 바인딩 하도록 한다.
```javascript
 <div [ngClass]="{bordered: false}">This is never bordered</div>
 <div [ngClass]="{bordered: true}">This is always bordered</div>
```
* true / false 부분은 Dynamic 으로 지정이 가능
```javascript
<div [ngClass]="{bordered: isBordered}">
    Using object literal. Border {{ isBordered ? "ON" : "OFF" }}
</div>
```
* Class 내부 변수의 Object 바인딩도 가능
```javascript
<div [ngClass]="classesObj">
    Using object var. Border {{ classesObj.bordered ? "ON" : "OFF" }}
  </div>
```
* **주의 사항**
 * Class 이름에 "-" 가 포함되는 경우 "'" 리터럴로 감싸워야한다.
* 배열을 사용하여 여러 Class 명을 바인딩 할수 있음
* 기본 스타일을 지정하고 추가 Class를 지정할 수 있음
```javascript
/// classList = ["blue", "red"];
<div class="base" [ngClass]="classList">
    This is {{ classList.indexOf('blue') > -1 ? "" : "NOT" }} blue
    and {{ classList.indexOf('round') > -1 ? "" : "NOT" }} round
  </div>
```

## NgFor
* For Loop 처리 
* *ngFor="let item of items" 형태로 사용
 * let item 은 루프내부에서 사용할 item
 * items 는 Class에서 바인된 변수
```javascript
<div class="ui list" *ngFor="let c of cities">
  <div class="item">{{ c }}</div>
</div>
```
* 2중 배열 순환도 가능
```javascript
<div *ngFor="let item of peopleByCity">
  <h2 class="ui header">{{ item.city }}</h2>

  <table class="ui celled table">
    <thead>
    <tr>
      <th>Name</th>
      <th>Age</th>
    </tr>
    </thead>
    <tr *ngFor="let p of item.people">
      <td>{{ p.name }}</td>
      <td>{{ p.age }}</td>
    </tr>
  </table>
</div>
```
* index를 지정하여 처리할수 있음
 * index지정시 let 인덱스변수 = index; 로 정의
```javascript
<div class="ui list" *ngFor="let c of cities; let num = index">
    <div class="item">{{ num+1 }} - {{ c }}</div>
</div>
```

## NgNonBindable
* {{}}의 경우 컴파일시 내부 변수 참조로 치환됨
* 사용자의 입력 문자열이나 { 의 표기시 바인딩 되지 않는 블럭을 정의 할때 사용.
* gNonBindable 로 지정된 부분은 컴파일시 Binding 처리가 제외된다.
```javascript
<div class='ngNonBindableDemo'>
  <span class="bordered">{{ content }}</span>
  <span class="pre" ngNonBindable>
      &larr; This is what {{ content }} rendered
    </span>
</div>
```
