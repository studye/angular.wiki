# TypeScript 

typescript는 es6의 superset으로 아래의 그림이 이를 잘 표현하고 있다.  
![](https://cloud.githubusercontent.com/assets/304682/20714247/bc062aa4-b68e-11e6-9e7c-d440277cf0ac.png)  
때문에 typescript로 개발한 코드를 브라우저에서 실행시키기 위해서는 기본적으로 transpiler를 이용해 변환을 해줘야 한다.  
어차피 변환 단계를 피할 수 없다면 es6 및 typescript의 확장 기능들을 자유롭게 사용해 보는 것도 나쁘지 않을 듯 하다.  
`하지만 angular2 가 꼭 typescript(문법)를 필요로 하는 것은 아니다.`    

### 설치 
typescript는 `npm` 이용해 간단히 설치할 수 있다.

`npm install -g typescript` //현재 최신 버젼은 2.0.8

> 이번 장에서는 typescript의 모든 기능을 소개하지는 않는다.  
가장 기본적인 type과 class에 대해서만 설명하고 나머지 기능들은 
해당 기능을 사용하는 장에서 다시 설명하고 있다.

### Features
#### 1. Types
typescript의 가장 큰 특징 중 하나이다. ( es5, es6, es7에도 기능이 제안되어 있지 않다. )  
컴파일시 버그를 찾을 수 있다는 점 그리고 개발자의 의도가 명확히 들어난다는 점을 장점이라 할 수 있다.  
superset이기 때문에 type을 꼭 선언하지 않아도 상관은 없다.  
> javascript 개발자라면 type 선언이 익숙하지 않을 수 있으니 먼저 type 없이 개발 후 점차적으로 type을 추가하는 방법도 나쁘지 않다.

type을 선언하는 문법은 다음과 같다.
```` javascript
var name: string; // 뒤에 type을 붙여준다.

// arguments의 type과 함수의 반환값에 대한 type을 선언해 준다.  
function greetText(name: string): string { 
  return "Hello " + name;
}
````
현재 지원하고 있는 type은 다음과 같다. ( 책에서 설명하는 type... )
```` javascript
// 1. string type
var name: string = 'Felipe';

// 2. number type
var age: number = 36;

// 3. boolean type
var married: boolean = true;

// 4. array type
// Array<type>, type[] 두 가지 방식이 있음.
var jobs: Array<string> = ['IBM', 'Microsoft', 'Google'];
var jobs: string[] = ['Apple', 'Dell', 'HP'];

// 5. enum type
enum Role { Employee, Manage, Admin };
var role: Role = Role.Employee;
// Employee == 0 부터 시작..

// 6. any type
var something: any = 'as string';
something = 1;
something = [1, 2, 3];

// 7. void type
function setName(name: string): void {
  this.name = name;
}

// 그외 undefined, null, never 등도 있다. 
````
[Typescript Basic Types](http://www.typescriptlang.org/docs/handbook/basic-types.html)

#### 2. Classes
ES6와 마찬가지로 Class 문법을 지원한다.
[ES6 Class 문법 ](https://medium.com/@kennyd98/test-84871b82f990#.m0pu628st) 참고 

여기서는 코드로 설명을 대체한다.
```` typescript
// constructors, methods, properties
class Person extends People {
  first_name: string;
  last_name: string;
  age: number;
  
  constructor() {
  }
  great() {
    console.log( "Hello", this.first_name );
  }
}
var p: Person = new Person();
````
`ES6의 class 와는 뭐가 다를까?`
