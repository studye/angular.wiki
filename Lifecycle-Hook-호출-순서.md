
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

![screenshot 2017-02-14 22 42 25](https://cloud.githubusercontent.com/assets/304682/22931180/011a5cb4-f307-11e6-8c1f-032fa778782b.png)
----
![screenshot 2017-02-14 22 42 34](https://cloud.githubusercontent.com/assets/304682/22931181/011ec506-f307-11e6-96ba-13cb5efb2e86.png)


***
@angular/core/src/view/view.ts

