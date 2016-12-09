# How Angular Works - 앵투 동작의 이해

### 가장 먼저 알아야 할 것은 앵귤러2 어플리케이션은 Component들을 가지고 만든다는 점이다.
### 앵귤러2에서의 Component는 브라우저에게 새로운 tag를 가르치는 것으로 이해하면 좋다.

`Angular 2 Application === tree of Components.`


```html
   <div class="ui main text container">
     <app-root>Loading </app-root> <!--  Our app loads here! -->
   </div>
```
이 root component가 app의 bootstrap이 시작되는 지점이다.

## Inventory 관리 app. (예제)
![App sketch](./img/02-001.png)
