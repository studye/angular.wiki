# Zone
> Zones `monkey-patches` global asynchronous operations such as setTimeout() and addEventListener(), which is why Angular can easily find out, when to update the DOM.

https://github.com/angular/zone.js/blob/master/dist/zone.js.d.ts#L250-L331


# ngZone
https://angular.io/docs/ts/latest/api/core/index/NgZone-class.html

- Angular2에서는 NgZone을 기반으로 사용
- PlatformRef => ApplicationRef.tick() => Change Detection 발생


```js
NgZone.prototype.forkInnerZoneWithAngularBehavior = function () {
    var _this = this;
    this.inner = this.inner.fork({
        name: 'angular',
        properties: /** @type {?} */ ({ 'isAngularZone': true }),
        onInvokeTask: function (delegate, current, target, task, applyThis, applyArgs) {
            try {
                _this.onEnter();
                return delegate.invokeTask(target, task, applyThis, applyArgs);
            }
            finally {
                _this.onLeave();
            }
        },
        onInvoke: function (delegate, current, target, callback, applyThis, applyArgs, source) {
            try {
                _this.onEnter();
                return delegate.invoke(target, callback, applyThis, applyArgs, source);
            }
            finally {
                _this.onLeave();
            }
        },
        onHasTask: function (delegate, current, target, hasTaskState) {
            delegate.hasTask(target, hasTaskState);
            if (current === target) {
                // We are only interested in hasTask events which originate from our zone
                // (A child hasTask event is not interesting to us)
                if (hasTaskState.change == 'microTask') {
                    _this.setHasMicrotask(hasTaskState.microTask);
                }
                else if (hasTaskState.change == 'macroTask') {
                    _this.setHasMacrotask(hasTaskState.macroTask);
                }
            }
        },
        onHandleError: function (delegate, current, target, error) {
            delegate.handleError(target, error);
            _this.triggerError(error);
            return false;
        }
    });
};
```

- NgZone.run : Angular Zone에서 실행
- NgZone.runOutsideAngular : Angular Zone에서 실행되지 않는다.
- NgZone.onUnstable() - Angular Zone에 진입할 때 처음 발생.
- NgZone.onMicrotaskEmpty() : - 더 이상 마이크로 작업 대기열에 대기열이 없다는 것을 알립니다.
  - Angular가 변경 감지를 수행하는 힌트로, 더 많은 마이크로 태스크를 큐에 넣는 작업을 한다.
```
this._zone.onMicrotaskEmpty.subscribe({ next: function () { _this._zone.run(function () { _this.tick(); }); } });
```

```js
ApplicationRef_.prototype.tick = function () {
    if (this._runningTick) {
        throw new Error('ApplicationRef.tick is called recursively');
    }
    var /** @type {?} */ scope = ApplicationRef_._tickScope();
    try {
        this._runningTick = true;
        this._views.forEach(function (view) { return view.ref.detectChanges(); });
        if (this._enforceNoNewChanges) {
            this._views.forEach(function (view) { return view.ref.checkNoChanges(); });
        }
    }
    finally {
        this._runningTick = false;
        wtfLeave(scope);
    }
};
```

- NgZone.onStable() - 마지막 onMicrotaskEmpty이 발생한 후, 더이상 microtask가 없는 경우.
  - 테스트나 상태 정보 확인에 유용한다.
- NgZone.onError() - 에러 발생시 호출

### 참고자료
https://blog.thoughtram.io/angular/2016/01/22/understanding-zones.html
https://angular.io/docs/ts/latest/api/core/index/NgZone-class.html


