该类主要用于实现下拉刷新和上拉加载更多功能，[更多用法](https://github.com/scwang90/SmartRefreshLayout)
- DataBinding方式（推荐）
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <variable
            name="multiLayoutViewModel"
            type="com.toocms.sample.ui.expand.multi.MultiLayoutViewModel" />
    </data>

        <!-- onRefreshCommand为下拉刷新命令 -->
        <!-- onLoadMoreCommand为下拉刷新命令 -->
        <com.scwang.smart.refresh.layout.SmartRefreshLayout
            android:id="@+id/smart_refresh"
            onLoadMoreCommand="@{multiLayoutViewModel.onLoadMoreCommand}"
            onRefreshCommand="@{multiLayoutViewModel.onRefreshCommand}"
            android:layout_width="match_parent"
            android:layout_height="match_parent">

            <androidx.recyclerview.widget.RecyclerView
                android:layout_width="match_parent"
                android:layout_height="match_parent" />
        </com.scwang.smart.refresh.layout.SmartRefreshLayout>
</layout>
```
- 代码方式
```java
smartRefreshLayout.setOnRefreshListener(refreshLayout -> {
    // 下拉刷新需要执行的代码
});

smartRefreshLayout.setOnLoadMoreListener(refreshLayout -> {
    // 上拉加载更多需要执行的代码
});
```
- ViewModel中的命令
```java
public class SmartRefreshLayoutViewModel extends BaseViewModel {

    public SingleLiveEvent<Void> onRefreshFinish = new SingleLiveEvent<>();
    public SingleLiveEvent<Void> onLoadMoreFinifh = new SingleLiveEvent<>();

    public SmartRefreshLayoutViewModel(@NonNull Application application) { super(application); }

    public BindingCommand onRefreshCommand = new BindingCommand(() -> onRefreshFinish.call());
    
    public BindingCommand onLoadMoreCommand = new BindingCommand(() -> {
        onLoadMoreFinifh.call();
    });
}
```
- Fragment中的监听
```java
@Override
protected void viewObserver() {
    viewModel.onRefreshFinish.observe(this, v -> binding.smartRefresh.finishRefresh());
    viewModel.onLoadMoreFinifh.observe(this, v -> binding.smartRefresh.finishLoadMore(2000));  // 延迟两秒
}
```