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


