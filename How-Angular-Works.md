# How Angular Works - 앵투 동작의 이해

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
