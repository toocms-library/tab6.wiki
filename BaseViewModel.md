- 创建类继承[BaseViewModel](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseViewModel.java)并注入Model类，如不需要Model类可注入BaseModel类或不注入即可
```java
public class UserViewModel extends BaseViewModel<UserRepository> {

    // 注入UserRepository类需用到带Model的构造函数
    public UserViewModel(@NonNull Application application, UserRepository model) {
        super(application, model);
    }
}
```
```java
public class MD5ViewModel extends BaseViewModel<BaseModel> { // 注入BaseModel类

    // 注入BaseModel类则可用不带Model的构造函数
    public MD5ViewModel(@NonNull Application application) {
        super(application);
    }
}
```
```java
public class MD5ViewModel extends BaseViewModel { // 不注入

    // 不注入和注入BaseModel用的构造函数一样
    public MD5ViewModel(@NonNull Application application) {
        super(application);
    }
}
```
- 已注入BaseFragment的生命周期，所以可重写onResume、onDestroy等回调方法（由于是Fragment的生命周期所以onCreate方法不太好用，可以使用构造函数代替）
- 可调用[IBaseAction](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/IBaseAction.java)中的所有方法，如showToast、startFragment等方法，会触发BaseFragment中的方法
- View事件要用到BindingCommand类，如点击、长按等，在ViewModel中定义该类对象（可多个），然后在布局文件中需要注册点击事件的View中指定该对象即可
```java
public BindingCommand copy = new BindingCommand(() -> {
        ClipboardUtils.copyText(uc.setText.getValue());
        showToast("已复制");
    });
```
- Event发送要用到SingleLiveEvent类，可定义成public类型供Fragment类直接调用
```java
public SingleLiveEvent<String> setText = new SingleLiveEvent<>();

public BindingCommand md5 = new BindingCommand(() ->
     // 点击事件触发后调用setText.setValue来给事件设置新的数据
     setText.setValue(EncryptUtils.encryptMD5ToString("com.toocms." + pack.get())));
```
```java
@Override
protected void viewObserver() {
    // Fragment类中调用setText.observe来观察数据的改变，当数据改变时更新UI
    viewModel.setText.observe(this, s -> binding.tvMd5.setText(s));
}
```