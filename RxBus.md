事件总线通信类，RxJava版的EventBus
- 在继承了BaseViewModel的类中重写registerRxBus方法注册RxBus，重写removeRxBus方法移除RxBus
```java
//订阅者
private Disposable disposable;

@Override
public void registerRxBus() { // 注册RxBus
    super.registerRxBus();
    disposable= RxBus.getDefault().toObservable(String.class)
        .subscribe(new Consumer<String>() {
            @Override
            public void accept(String s) throws Exception {

            }
        });
    RxSubscriptions.add(disposable); // 将订阅者加入管理站
}

@Override
public void removeRxBus() { // 移除RxBus
    super.removeRxBus();
    RxSubscriptions.remove(disposable); // 将订阅者从管理站中移除
}
```
- 发送事件
```java
RxBus.getDefault().post(object);
```