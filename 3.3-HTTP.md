Angular2의 HTTP 모듈에 대해 알아보자.

## HTTP 모듈 사용

- HttpModule import 하고 NgModule 에 등록
```javascript
import { HttpModule } from '@angular/http';

@NgModule({
  declarations: [
    HttpApp,
    SimpleHTTPComponent,
    MoreHTTPRequests,
    YouTubeSearchComponent,
    SearchBox,
    SearchResultComponent
  ],
  imports: [
    BrowserModule,
    HttpModule // <--- right here
  ],
  bootstrap: [ HttpApp ],
  providers: [
    youTubeServiceInjectables
  ]
})
```

- Class에 http 모듈을 주입
```javascript
import {Http, Response} from '@angular/http';

export class SimpleHTTPComponent {
  constructor(private http: Http) {
  }
};
```

## http 모듈 사용
- http 모듈은 request/get/post/put/delete/patch 등의 http method 함수를 제공.
- 제공되는 함수들은 RX Observerble을 반환하고 이를 subscribe 하여 완료 후 처리.
- 이때 RxJS 의 API 를 사용하여 response 값을 정제하여 처리.
```javascript
makeRequest(): void {
    this.loading = true;
    this.http.request('http://jsonplaceholder.typicode.com/posts/1') // get, post, put, patch 등을 사용
      .subscribe((res: Response) => { // RxJS Observables 객체.
        this.data = res.json();
        this.loading = false;
      });
  }
```
- Request 옵션 Component 객체를 사용하여 세부 부분을 설정 할 수 있음.
- https://angular.io/docs/ts/latest/api/http/index/RequestOptions-class.html
```javascript
class RequestOptions {
constructor({method, headers, body, url, search, withCredentials,
     responseType}?: RequestOptionsArgs)
method : RequestMethod|string
headers : Headers
body : any
url : string
search : URLSearchParams
withCredentials : boolean
responseType : ResponseContentType
merge(options?: RequestOptionsArgs) : RequestOptions
}
```
```javascript
makeHeaders(): void {
    let headers: Headers = new Headers();
    headers.append('X-API-TOKEN', 'ng-book');

    let opts: RequestOptions = new RequestOptions();
    opts.headers = headers;

    this.http.get('http://jsonplaceholder.typicode.com/posts/1', opts)
      .subscribe((res: Response) => {
        this.data = res.json();
      });
  }
```

