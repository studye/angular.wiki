# How Angular Works - Angular 앱을 개발하는 방법

### 가장 먼저 알아야 할 것은 앵귤러2 어플리케이션은 Component들을 가지고 만든다는 점이다.
### 앵귤러2에서의 Component는 브라우저에게 새로운 tag를 가르치는 것으로 이해하면 좋다.

`Angular 2 Application === tree of Components.`


```html
   <div class="ui main text container">
     <app-root>Loading </app-root> <!--  Our app loads here! -->
   </div>
```
이 root component가 app의 bootstrap이 시작되는 지점이다. 예제를 통해서 ng2의 component를 좀 더 알아보도록 하자.

## Inventory 관리 app. (예제)
![App sketch](https://cloud.githubusercontent.com/assets/1003395/21044391/19459ad0-be3f-11e6-8f53-82568bb33e7b.png)
위 그림은 만들고자 하는 재고 관리 시스템 application이다.

이것을 ng2로 구현하자면 적절하게 컴포넌트로 쪼개는 것이 좋다.

1. 네비게이션 바 component ![navigation](https://cloud.githubusercontent.com/assets/1003395/21044392/19688752-be3f-11e6-8969-61f45f49a87d.png)
1. 재고 목록 component ![product list](https://cloud.githubusercontent.com/assets/1003395/21044395/198d5cd0-be3f-11e6-9a61-6fe83f52d13b.png)
1. 목록 안에 들어갈 재고 component ![item](https://cloud.githubusercontent.com/assets/1003395/21044394/198967ec-be3f-11e6-8d3b-1b77107a223e.png)
1. 네비게이션바와 재고 component에 사용되는 bread crub component ![bread crumb](https://cloud.githubusercontent.com/assets/1003395/21044393/19880956-be3f-11e6-8fe4-6895ae42d30a.png)


추가적으로 재고 component도 아래와 같이 쪼개어볼 수 있다.

1. 상품 이미지 component ![image](https://cloud.githubusercontent.com/assets/1003395/21078363/98e0665a-bfaf-11e6-9dc9-ff49b223b2cf.png)
1. 가격 component (전세계 대응?) ![price](https://cloud.githubusercontent.com/assets/1003395/21078365/98e30b76-bfaf-11e6-8a70-13bbcede94ae.png)
1. 상품 카테고리 component ![department](https://cloud.githubusercontent.com/assets/1003395/21078364/98e1798c-bfaf-11e6-9c5e-1eff32ac6562.png)

이 Application을 위에서 정의한대로 component의 tree로 나타내면 다음과 같다
![app tree](https://cloud.githubusercontent.com/assets/1003395/21078381/40087800-bfb0-11e6-86dd-dc163a8aeed0.png)


이제 이 설계대로 다음과 같은 App을 만들어 보자.
![inventory management application](https://cloud.githubusercontent.com/assets/1003395/21078387/6f1ce2d4-bfb0-11e6-9407-12df92ac360b.png)


## Code

### Model
``` javascript
18 /**
19  * Provides a `Product` object
20  */
21 class Product {
22   constructor(
23     public sku: string,
24     public name: string,
25     public imageUrl: string,
26     public department: string[],
27     public price: number) {
28   }
29 }
```
Model 코드는 Angular 에서 공식적으로 지정된 형식은 없다. 따라서 `ng generate` 같은 방식으로 생성하는 것이 아니라 ES6의 Class 등을 활용해서 model을 작성하고 ng component에서 수동으로 `import`하는 것을 잊지 말자.

### Component
앵귤러로 Application을 만들 때에는, 마크업을 위와 같이 component로 분해하여 작업하도록 하자. 하나의 Component는 아래와 같이 세 부분으로 이루어져 있다.

1. Component Annotation - `@Component` : selector나 template 등 선언. `*.ts` 파일에 정의됨
1. View - 실제 DOM 태그. `*.html` 파일
1. Controller - `Class` 로 해당 component 의 로직 구현. `*.ts` 파일에 정의됨

> SKU란 'Stock Keeping Unit'의 약어로 개별적인 상품에 대해 재고 관리 목적으로 추적이 용이하도록 하기 위해 사용되는 식별 관리 코드. 문자와 숫자 등 기호 등을 통해 8자리로 표기하고 있습니다. SKU는 제품의 모든 정보를 집약하고 있습니다.

### 앱을 맹글자!
이런 앱을 만들 때, 이런 순서를 이 책은 제안하고 있다. (1장에서 본 내용과 동일) 나같으면 최하위 component부터 구현해가면서 올라갈 것 같은데, (bread crumb -> product -> productslist) 이 책은 top down으로 전체 앱을 구현하면서 하위 component로 쪼개는 방식을 소개하고 있다.

1. model 생성
1. component의 `constructor`에서 `this.product`에 `new Product`하여 모델을 생성/할당
1. 임시로 component의 `template`에 직접 돔을 설정하고 `{{ product.name }}`등을 선언하여 브라우저에서 확인 (template binding)
1. 이제 여러 product를 보이게... `products: Product[];`로 앱의 멤버를 바꾸고, `constructor`에서 배열로 생성
1. 왜 지금 이 단계에 하는지는 모르겠지만, 상품이 선택됐을 때의 이벤트 핸들러 메소드를 작성 `productWasSelected`
1. 위의 단계에서 products를 그냥 보여주었는데, 우리의 설계대로 재고 목록 component를 작성하자
  * 이번 예제에서는 `ng generate products-list`를 사용하지 않고 직접 `app.ts`에 컴포넌트를 작성
  * application의 template `<products-list [productList]="products" (onProductSelected)="productWasSelected($event)"></products-list>`
  * []는 해당 컴포넌트에 input으로 전달
  * ()는 컴포넌트의 output
    - (onProductSelected) - listen할 이벤트
    - "productWasSelected" - 이벤트 핸들러
    - $event 이벤트 핸들러에 전달될 특수한 변수
  * 이제 `products-list`를 app으로 부터 완전히 분리
    - `@Component` 옵션 설정
      a. `inputs` 옵션 - app에서 `[productList]="products"`으로 주면 app에서는 `products`를 들고 있으며 `products-list`에서는 이를 인풋으로 받아서 인스턴스의 변수 `productList`고 받아 들고 있게 된다. (class에서 명시적으로 선언은 해줘야 함)
      b. `inputs` 옵션 대신에 1장에서처럼 `@Input()` 어노테이션을 사용해도 된다.
      c. `outputs` 옵션은 일반적인 `(on이벤트)="이벤트핸들러"에서 built-in 이벤트가 아닌 커스텀 이벤트를 사용할 때 유용하다
      d. 커스텀 이벤트는 `Event Emitter`와 `observer`패턴을 사용하여 생성한다.![](https://cloud.githubusercontent.com/assets/1003395/21085475/fa207b66-c055-11e6-91b4-d4fd6858fb37.png)![](https://cloud.githubusercontent.com/assets/1003395/21085476/fa52475e-c055-11e6-97d3-afe87be74623.png)
    - `products-list`의 controller 작성 - inputs로 받은 product 어레이를 사용하도록, 커스텀 이벤트 핸들러를 사용하도록.
1. 이번에는 `products-list`에 `product-row` 컴포넌트를 사용하도록 수정
  * `products-list`의 템플릿 업데이트 (*ngFor 사용)
    - `<product-row `
    - `  *ngFor="let myProduct of productList" `
    - `  [product]="myProduct" `
    - `  (click)='clicked(myProduct)' //이벤트 핸들러에 클릭된 product를 전달하는 것에 주의`
    - `  [class.selected]="isSelected(myProduct)"> //isSelected메서드가 true일때 class에 "selected" 추가`
    - `</product-row>`
    - ![](https://cloud.githubusercontent.com/assets/1003395/21086333/e74b5aac-c05e-11e6-8cdc-c5b037bdda60.png)
  * `product-row` 컴포넌트
    - `productImage`, `priceDisplay`, `ProductDepartment` 컴포넌트 사용
      - `<div class="product-department">`
      - `  <span *ngFor="let name of product.department; let i=index"> // index의 사용에 주목`
      - `    <a href="#">{{ name }}</a>`
      - `    <span>{{i < (product.department.length-1) ? '>' : ''}}</span>`
      - `  </span>`
      - `</div>`
1. NgModule에 사용되는 Component 선언 (ng1에서는 global이었던 것들을 App에서 사용되는 component들을 Module에 선언함)
  * ![](https://cloud.githubusercontent.com/assets/1003395/21086590/3979717c-c061-11e6-8e70-2491b1f0f55c.png)
  * app에서 사용되는 컴포넌트들은 모듈에 선언되어야 할 뿐 아니라 접근이 가능해야 한다. (앱에서 import해주거나 앱내에 정의되어야 한다.)

### Data Architecture
ng1과 달리 특정한 architecture를 (예: two-way binding) 강제하지 않는다. 원하는 대로 구현할 수 있지만, React와 같이 one-way binding을 권장하고 있다. 가장 많이 사용되는 것들은

1. Observer 패턴 (RxJS 같은)
1. Flux
