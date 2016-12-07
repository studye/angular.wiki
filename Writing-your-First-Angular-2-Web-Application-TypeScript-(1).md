이 장에서는 angular2 로 본격적으로 들어가기 전에 간단한 맛보기 예제를 소개한다.  
angular2 을 사용했을 때의 소스 구조와 문법 형식을 간단하게나마 살펴 볼 수 있다.  
  
우선 angular2의 기본 architecture 가 다음과 같음을 기억하면 예제를 살펴보는데 더욱 도움이 된다.
![anruglar2 overview](https://angular.io/resources/images/devguide/architecture/overview2.png)

>책의 예제는 angular-cli를 이용하는데 최신 angluar-cli를 이용하는 경우 scaffolding이 책과 약간 다르다. 
이는 angular-cli의 버젼에 따른 차이이다.  
참고로 angular-cli의 scaffolding 구조는 기본적으로 angular.io/docs 에 소개된 예제의 구조를 따르고 있다.

***

예제를 진행하기 앞서 다음과 같이 typescript와 angular-cli를 미리 설치해 두자.
```` javascript
// typscript 설치
npm install -g typescript  
// angular-cli 설치   
// angular-cli는 빠르게 버젼업 되고 있기 때문에 문서 작성시의 버젼과 현재 버젼이 다를 수 있다.
npm install -g angular-cli@1.0.0-beta.22-1
````

***

### 첫번째 예제

첫 번째 예제는 다음과 같은 내용을 소개하고 있다.  
이를 잘 유념하고 예제를 살펴보자.  
* static 정보를 표시하는 기본적인 구조
* 변수의 값을 화면에 표시하는 방법
* component의 hierarchy를 구성하고 값을 전달하는 방법

#### 프로젝트 생성  

먼저 angular-cli를 이용하여 새로운 프로젝트 생성한다.    
`ng new angular2_hello_world`  

> `ng` 명령은 angular-cli의 command 명령이다.

`ng new` 명령을 이용해 프로젝트를 생성하면 다음과 같은 구조로 프로젝트를 생성해준다.
![screenshot 2016-11-28 23 24 48](https://cloud.githubusercontent.com/assets/304682/20888383/0373694e-bb42-11e6-8152-4d745e9e763b.png)  

`npm install`로 package.json의 모듈을 먼저 설치해 준다.  
프로젝트의 첫 화면은 `src`폴더 및의 `index.html` 파일이다.   
파일을 열어보면 다음과 같은 소스를 확인 할 수 있다.  
![screenshot 2016-11-28 23 33 08](https://cloud.githubusercontent.com/assets/304682/20888430/4a6267b0-bb42-11e6-8c76-2a4e5116044c.png)  
눈에 띄는 것은 `app-root` 라는 태그인데 이것이 angular의 component 이다.

>include하는 js, css등이 하나도 없다.  
이는 빌드시 자동으로 삽입된다.( webpack에 의해... )

`ng serve` 로 소스를 빌드하고 서버를 실행 시킬 수 있다.
> `http://localhost:4200`로 페이지를 열어 볼 수 있다. 

![screenshot 2016-12-05 23 29 49](https://cloud.githubusercontent.com/assets/304682/20888527/be7d7d7e-bb42-11e6-99ea-894788dcc177.png)

여기까지 따라하면 angular-cli를 이용해 프로젝트를 생성하고 angular2 web application을 한번 띄어 봐 본 것.
> ng serve 에서 tsc 빌드 등의 처리가 모두 수행 됨.

* 이제 angular의 기본 구성 요소인 component를 생성.
* `ng generate component hello-world`  
* 일반적으로 우리가 생각하는 UI Component가 가질만한 요소들의 파일들이 생성됨. ( html, css, js, + test )
![screenshot 2016-11-28 23 42 04](https://cloud.githubusercontent.com/assets/304682/20889116/1c6af6ee-bb45-11e6-80d7-6c77c77af903.png)  
![screenshot 2016-11-28 23 42 25](https://cloud.githubusercontent.com/assets/304682/20889149/403c29f8-bb45-11e6-9ee1-1219010ce0d9.png)
* 중요 소스인 .ts를 봐 보면   
![screenshot 2016-11-28 23 42 56](https://cloud.githubusercontent.com/assets/304682/20889242/976077b6-bb45-11e6-99ab-1d62a4351ee4.png)
* 먼저 `@angular/core` 를 import 하는 것을 볼 수 있음.
* `./node_module/@angular/core` 안의...
* Component는 일반적으로 두 영역으로 나눠서 볼 수 있음
  * Component Annotation (Decorator)
  * Component class  
* Annotation 은 metadata를 설정하는 부분임.
  * selector
  * templateUrl or template
  * styleUrls or style ( style 부분이 기존과 좀 다른게 동작함. style-encapsulation )
* 추가한 component 가 화면에 표시될 수 있도록 추가  
![screenshot 2016-12-05 23 57 39](https://cloud.githubusercontent.com/assets/304682/20889511/a19bbd0c-bb46-11e6-9116-7bac959e421b.png)  
![screenshot 2016-12-05 23 58 51](https://cloud.githubusercontent.com/assets/304682/20889566/ca89e6ee-bb46-11e6-963a-834b2905ab2c.png)
> app.modules.ts 의 declarations 항목에 HelloWorldComponent 를 추가해야 함.  
-----  지금 까지는 static한 데이터만 화면에 표시하는 예제였음. 이제 변수의 정보를 화면에 출력하는 예제 ----

* `ng generate component user-item` 새로운 component 를 만듬.  
![screenshot 2016-12-06 22 39 29](https://cloud.githubusercontent.com/assets/304682/20927481/2589de82-bc05-11e6-8d9e-fd2104e41af4.png)
* 새로운 컴포넌트 UI 가 화면에 표시되도록 `app.component.html`에 추가   
![screenshot 2016-12-06 22 40 10](https://cloud.githubusercontent.com/assets/304682/20927485/31b0c676-bc05-11e6-868c-549e8cb6b42e.png)
* 이제 `user-item.component.ts`에 변수를 추가  
![screenshot 2016-12-06 22 40 48](https://cloud.githubusercontent.com/assets/304682/20927506/4ada5996-bc05-11e6-8a94-2fd42ff95e36.png)
* 변수의 값이 화면에 표시될 수 있도록 .html 에 다음과 같은 syntax를 사용  
![screenshot 2016-12-06 22 41 12](https://cloud.githubusercontent.com/assets/304682/20927535/7381a570-bc05-11e6-9ac9-fb70ced1ef69.png)

> 앞으로 `{{ }}`, `( )`등의 syntax가 나오는데 여기서는 일단 component 의 변수를 화면에 표시할 수 있는 `{{ }}`를 익힌다.

![screenshot 2016-12-06 22 46 01](https://cloud.githubusercontent.com/assets/304682/20927626/c711af32-bc05-11e6-8015-2899e244d914.png)


--------------- 다음 예제는 배열 정보를 화면에 표시하는 예제 ------------
* `ng generate component user-list` 로 component를 추가한다.   
![screenshot 2016-12-06 22 52 04](https://cloud.githubusercontent.com/assets/304682/20927939/fce6f080-bc06-11e6-9f14-2101b4deed47.png)
* 화면에 표시되도록 역시나 `app.component.html`에 태그를 추가해 준다.  
![screenshot 2016-12-06 22 52 32](https://cloud.githubusercontent.com/assets/304682/20927953/097c5c40-bc07-11e6-8c3a-1247113053fb.png)
* `user-list.component.ts`에 배열 정보를 추가한다.  
![screenshot 2016-12-06 22 53 34](https://cloud.githubusercontent.com/assets/304682/20927981/21827176-bc07-11e6-854c-6dfda99be89b.png)
* 이제 이 배열 정보를 화면에 표시하기 위해 `*ngFor`(directive)를 사용한다. angular1의 ng-repeat와 같다.  
![screenshot 2016-12-06 22 54 25](https://cloud.githubusercontent.com/assets/304682/20928006/35bf8098-bc07-11e6-9ada-442412efa36f.png)
* 화면에 잘 표시하는 것을 볼 수 있다.  
![screenshot 2016-12-06 22 54 33](https://cloud.githubusercontent.com/assets/304682/20928060/666e6ace-bc07-11e6-9c2e-0647fc39cc5e.png)

------------------- 다음으로 Component 간 데이터를 전달하는 방법을 ---------------------

* 앞서 user-item component와 user-list component를 만들었다.
* 이제 user-list의 정보를 user-item에 전달해 표시할 수 있도록 구조를 변경해 보자.
* 이는 dom 구조 상 user-list와 user-item는 parent-child 구조가 됨을 알 수 있다.
* 그러면 user-list에서 user-item으로 데이터는 어떻게 전달할 수 있을까?
* 먼저 `app.component.html`에서 `app-user-item` 삭제  
![screenshot 2016-12-06 23 06 09](https://cloud.githubusercontent.com/assets/304682/20928374/e72e0448-bc08-11e6-8350-f6f0c26b111e.png)
* 삭제한 `app-user-item`을 `user-list-component.html`에 적용 
![screenshot 2016-12-06 23 07 40](https://cloud.githubusercontent.com/assets/304682/20928399/00c1ebc2-bc09-11e6-8319-a03829200dfe.png)
* 이때 변수의 전달은 `[ ]` syntax를 이용하여 할 수 있다.
* 이제 `name`의 값을 parent 로 부터 받는 값임을 표시하기 위해 다음과 같이 `Input()` decorator을 적용한다.  
![screenshot 2016-12-06 23 10 41](https://cloud.githubusercontent.com/assets/304682/20928450/3b91ad46-bc09-11e6-8c81-f2f1de005930.png)
* parent 로 부터 받은 name 값을 잘 표시하는 것을 볼 수 있다.  
![screenshot 2016-12-06 23 08 07](https://cloud.githubusercontent.com/assets/304682/20928476/63cf0182-bc09-11e6-9353-7934c3623c95.png)

### bootstraping + NgModule
* main.ts + app.module.ts 에서 확인
