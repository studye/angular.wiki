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
눈에 띄는 것은 `app-root` 라는 태그인데 이것이 angular2의 component 이다.

>include하는 js, css등이 하나도 없다.  
이는 빌드시 자동으로 삽입된다.( webpack에 의해... )

`ng serve` 로 소스를 빌드하고 서버를 실행 시킬 수 있다.
> `http://localhost:4200`로 페이지를 열어 볼 수 있다. 

![screenshot 2016-12-05 23 29 49](https://cloud.githubusercontent.com/assets/304682/20888527/be7d7d7e-bb42-11e6-99ea-894788dcc177.png)

***

#### Component를 만들어 보자.

이제 간단한 component를 하나 추가해 보자.  
angular-cli의 도움을 받아 component 를 하나 추가한다.  

`ng generate component hello-world`  

angular2의 component는 다음과 같은 파일들로 구성된다.( html, css, ts, + test )  
![screenshot 2016-11-28 23 42 04](https://cloud.githubusercontent.com/assets/304682/20889116/1c6af6ee-bb45-11e6-80d7-6c77c77af903.png)  
> 물론 .html, .css 는  .ts 내부에 넣을 수도 있다.

![screenshot 2016-11-28 23 42 25](https://cloud.githubusercontent.com/assets/304682/20889149/403c29f8-bb45-11e6-9ee1-1219010ce0d9.png)

`hello-world.component.ts` 파일을 열어보면 component를 다음과 같이 정의하고 있다.  
![screenshot 2016-11-28 23 42 56](https://cloud.githubusercontent.com/assets/304682/20889242/976077b6-bb45-11e6-99ab-1d62a4351ee4.png)

간단히 설명하면 
* Component 를 사용하기 위해 `@angular/core`를 import 한다.
  * `./node_module/@angular/core` 안의...
* Component는 일반적으로 두 영역으로 나눠어져 있다.
  * Component Annotation (Decorator)
  * Component class  
* Annotation 은 metadata를 설정하는 부분으로 component의 여러 정보를 정의하는 부분이다.
  * selector
  * templateUrl or template
  * styleUrls or style ( style 부분이 기존과 좀 다른게 동작함. style-encapsulation )
  * 이 밖에도 설정할 수 있는 다양한 값들이 있다.  

> Component를 추가하고 이를 사용하려면 app.module.ts에 이 component를 등록해 줘야하는데  
`ng`를 통해 component를 생성하면 이 작업을 대신해준다.  
`app.module.ts` 를 열어보면 `NgModule.declarations`부분에 `HelloWorldComponent`가 추가 된 것을 볼 수 있다.  
`NgModule`과 `declarations`는 앞으로 차차 설명이 나온다.

새롭게 추가한 component를 화면에 표시할 수 있도록 html에 추가한다.  
![screenshot 2016-12-05 23 57 39](https://cloud.githubusercontent.com/assets/304682/20889511/a19bbd0c-bb46-11e6-9116-7bac959e421b.png)  

웹 페이지를 다시 살펴보면 추가한 component가 화면에 표시 됨을 할 수 있다.
![screenshot 2016-12-05 23 58 51](https://cloud.githubusercontent.com/assets/304682/20889566/ca89e6ee-bb46-11e6-963a-834b2905ab2c.png)
> `hello-world works!`는 `hello-world.component.html` 의 내용이다.

***

#### Component 가 가진 변수의 값을 화면에 표시해 보자.

다시 angular-cli의 도움을 받아 새로운 component를 하나 생성한다. 

`ng generate component user-item`  

![screenshot 2016-12-06 22 39 29](https://cloud.githubusercontent.com/assets/304682/20927481/2589de82-bc05-11e6-8d9e-fd2104e41af4.png)

이 역시 화면에 표시되도록 `app.component.html`에 추가한다.  
![screenshot 2016-12-06 22 40 10](https://cloud.githubusercontent.com/assets/304682/20927485/31b0c676-bc05-11e6-868c-549e8cb6b42e.png)

이제 `user-item.component.ts` 파일을 열고 다음과 같이 변수를 하나 추가해 보자.  
![screenshot 2016-12-06 22 40 48](https://cloud.githubusercontent.com/assets/304682/20927506/4ada5996-bc05-11e6-8a94-2fd42ff95e36.png)

변수의 값이 화면에 표시될 수 있도록 `.html` 파일을 다음과 같이 수정한다.
![screenshot 2016-12-06 22 41 12](https://cloud.githubusercontent.com/assets/304682/20927535/7381a570-bc05-11e6-9ac9-fb70ced1ef69.png)

> 앞으로 `{{ }}`, `( )`, `[ ]`등의 syntax가 나오는데 여기서는 일단 component 의 변수를 화면에 표시할 수 있는 `{{ }}`를 익힌다.

화면을 다시 살펴보면 Component에서 정의한 `name`변수의 값이 화면에 표시되고 있음을 확인할 수 있다. 
![screenshot 2016-12-06 22 46 01](https://cloud.githubusercontent.com/assets/304682/20927626/c711af32-bc05-11e6-8015-2899e244d914.png)  
즉, `{{ }}`를 이용하면 Component 변수의 값을 `.html` 과 연동하여 화면에 표시 할 수 있다.

***

#### Component에 배열을 추가하고 이를 화면에 표시해 보자.

새로운 component를 추가한다.  
`ng generate component user-list`  

![screenshot 2016-12-06 22 52 04](https://cloud.githubusercontent.com/assets/304682/20927939/fce6f080-bc06-11e6-9f14-2101b4deed47.png)

화면에 표시되도록 `app.component.html`에 태그를 추가해 준다.   
![screenshot 2016-12-06 22 52 32](https://cloud.githubusercontent.com/assets/304682/20927953/097c5c40-bc07-11e6-8c3a-1247113053fb.png)

`user-list.component.ts`에 string type의 배열 변수를 선언한다.
![screenshot 2016-12-06 22 53 34](https://cloud.githubusercontent.com/assets/304682/20927981/21827176-bc07-11e6-854c-6dfda99be89b.png)

배열을 화면에 표시할 때는 `*ngFor`(directive)를 사용한다.  
이는 angular1의 ng-repeat와 같다.  
![screenshot 2016-12-06 22 54 25](https://cloud.githubusercontent.com/assets/304682/20928006/35bf8098-bc07-11e6-9ada-442412efa36f.png)

화면에 배열 정보가 잘 표시되는 것을 확인 할 수 있다.  
그다지 어려운 내용은 없다.  
![screenshot 2016-12-06 22 54 33](https://cloud.githubusercontent.com/assets/304682/20928060/666e6ace-bc07-11e6-9c2e-0647fc39cc5e.png)

***

#### Component 간 데이터를 전달하는 방법을 알아보자.

앞서 두 개의 component를 만들었다. `user-list-component 와 user-item-component`  
이제 `user-list-component`의 값을 `user-item-component`에 전달하여 표시할 수 있도록 수정해 보자.

대략 아래와 같은 구조를 만들다고 생각하면 된다.
```` html
 <user-list>
    <user-item></user-item>
    <user-item></user-item>
    <user-item></user-item>
    ...
 </user-lit>
````

먼저 `app.component.html`에서 `app-user-item` 삭제한다.  
![screenshot 2016-12-06 23 06 09](https://cloud.githubusercontent.com/assets/304682/20928374/e72e0448-bc08-11e6-8350-f6f0c26b111e.png)

삭제한 `app-user-item`을 `user-list-component.html`에 넣어보자. 
`li` 태그에 적용한 `*ngFor` directive를 `user-list`에 동일하게 적용한다.    
이때 `user-list`가 `names` 배열의 각 값을 전달하기 위해 `[ ]`를 사용한다.(angular1과 유사하다)   
![screenshot 2016-12-06 23 07 40](https://cloud.githubusercontent.com/assets/304682/20928399/00c1ebc2-bc09-11e6-8319-a03829200dfe.png)

이제 `user-list`는 값을 `user-item`에 전달하였고 `user-item`은 이 값을 받을 수 있도록 소스를 수정해야 한다.
이를 위해 사용하는 것이 `Input()` decorator 이다.  
`name` 변수를 선언하고 `Input()` decorator를 적용하여 외부로 부터 값을 전달 받는 변수임을 지정해 준다.  
![screenshot 2016-12-06 23 10 41](https://cloud.githubusercontent.com/assets/304682/20928450/3b91ad46-bc09-11e6-8c81-f2f1de005930.png)

angular에서는 이렇게 component 간에 데이터를 전달 할 수 있다.
![screenshot 2016-12-06 23 08 07](https://cloud.githubusercontent.com/assets/304682/20928476/63cf0182-bc09-11e6-9353-7934c3623c95.png)

***

#### bootstraping + NgModule
* main.ts + app.module.ts 에서 확인
