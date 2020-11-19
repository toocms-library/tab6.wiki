1. 创建Fragment类继承BaseFragment类，并实现其抽象方法
```java
public class HttpFgt extends BaseFgt<FgtToolHttpBinding, HttpViewModel> {

    @Override
    protected void onFragmentCreated() {    // Fragment创建完毕回调
        topBar.setTitle("网络请求"); // topBar为标题栏View
    }

    @Override
    protected int getLayoutResId() { // 指定布局文件
        return R.layout.fgt_tool_http;
    }

    @Override
    public int getVariableId() { // 指定ViewModel的变量ID
        return BR.httpViewModel;
    }

    @Override
    protected void viewObserver() { // 观察者更新UI，通过观察ViewModel中定义的SingleLiveEvent变量的数据改变更新UI
        viewModel.getUc().setText.observe(this, s -> binding.httpTextview.setText(s));
    }
}
```
2. ViewModel的ID创建
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <!-- 通过variable标签的name属性定义ViewModel在布局文件中的变量名，type属性引用ViewModel的类型 -->
        <variable
            name="httpViewModel"
            type="com.toocms.sample.ui.tool.http.HttpViewModel" />
    </data>
    <androidx.constraintlayout.widget.ConstraintLayout
        android:layout_width="match_parent"
        android:layout_height="match_parent">
    </androidx.constraintlayout.widget.ConstraintLayout>
</layout>
```
3. BaseFragment类必须传入两个泛型参数，ViewDataBinding和BaseViewModel
4. ViewDataBinding为布局文件自动生成的数据绑定类，[查看具体使用方法](https://www.jianshu.com/p/bd9016418af2)，传入后即可使用binding变量
5. BaseViewModel可直接传入该类（简单页面，避免再创建一个空类）或其子类即可，传入后即可使用viewModel变量
6. getViewModel回调，该方法是为Fragment指定ViewModel（当不重写该回调时，只能自动处理ViewModel构造函数只有一个Application的情况），一般用于在ViewModel的构造函数不仅仅只有Application时使用，工厂类参考[AppViewModelFactory](https://github.com/toocms-library/tab6/blob/master/app/src/main/java/com/toocms/sample/data/AppViewModelFactory.java)
```java
@Override
protected UserViewModel getViewModel() {
    AppViewModelFactory factory = AppViewModelFactory.getInstance(TooCMSApplication.getInstance());
    return new ViewModelProvider(this, factory).get(UserViewModel.class);
}
```