
![screenshot 2017-02-08 23 48 51](https://cloud.githubusercontent.com/assets/304682/22742202/422c91ac-ee59-11e6-8d76-0ab6988c8436.png)
---
![screenshot 2017-02-08 23 48 59](https://cloud.githubusercontent.com/assets/304682/22742203/4242fff0-ee59-11e6-9922-8b89ace779c0.png)


* ngAfterContentInit
  * 아직 template과 연동된 변수가 값으로 대체되지 않음.
* ngAfterViewInit
  * template과 연동된 변수가 값으로 대체 됨.

각각 Content와 View가 지칭하는 것은 아래와 같음.  

![screenshot 2017-02-10 00 21 04](https://cloud.githubusercontent.com/assets/304682/22789622/dc72be9e-ef26-11e6-9fb7-ec0a4c7ec4b7.png)


***

\<ng-content\>를 포함한 경우의 hook 호출 순서

![screenshot 2017-02-15 00 21 04](https://cloud.githubusercontent.com/assets/304682/22935081/b4cb9518-f314-11e6-8bb3-2701c4e91877.png)
----
![screenshot 2017-02-14 22 42 34](https://cloud.githubusercontent.com/assets/304682/22931181/011ec506-f307-11e6-96ba-13cb5efb2e86.png)


***
@angular/core/src/view/view.ts 의 lifecycle hooks 을 호출하는 부분...

```` javascript 
export function checkAndUpdateView(view: ViewData) {
  Services.updateDirectives(checkAndUpdateNode, view);
  execEmbeddedViewsAction(view, ViewAction.CheckAndUpdate); // 하위의 checkAndUpdateView() 를 호출함.
  execQueriesAction(view, NodeFlags.HasContentQuery, QueryAction.CheckAndUpdate);

  // 초기화 상황인 경우 AfterContentInit -> AfterContentChecked 로 실행 됨을 알 수 있다.
  callLifecycleHooksChildrenFirst(
      view, NodeFlags.AfterContentChecked |
          (view.state & ViewState.FirstCheck ? NodeFlags.AfterContentInit : 0));

  Services.updateRenderer(checkAndUpdateNode, view);

  execComponentViewsAction(view, ViewAction.CheckAndUpdate); // 하위의 checkAndUpdateView() 를 호출함.
  execQueriesAction(view, NodeFlags.HasViewQuery, QueryAction.CheckAndUpdate);

  // 초기화 상황인 경우 AfterViewInit -> AfterViewChecked 로 실행 됨을 할 수 있다.
  callLifecycleHooksChildrenFirst(
      view, NodeFlags.AfterViewChecked |
          (view.state & ViewState.FirstCheck ? NodeFlags.AfterViewInit : 0));

  if (view.def.flags & ViewFlags.OnPush) {
    view.state &= ~ViewState.ChecksEnabled;
  }
  view.state &= ~ViewState.FirstCheck;
}

```` 
