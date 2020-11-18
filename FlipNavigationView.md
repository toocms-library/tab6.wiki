该类主要用于实现翻页导航图标功能
- DataBinding方式
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto">
    <data>
        <variable
            name="navigationItemViewModel"
            type="com.toocms.sample.ui.expand.multi.NavigationItemViewModel" />
    </data>

    <!-- bb_isLoopEnable属性控制是否自动轮播 -->
    <com.toocms.tab.widget.navigation.FlipNavigationView
        items="@{navigationItemViewModel.navigationItems}"
        onItemClickListener="@{navigationItemViewModel.listener}"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:bb_isLoopEnable="false" />
</layout>
```
- ViewModel中
```java
public class NavigationItemViewModel extends MultiItemViewModel<MultiLayoutViewModel> {

    // NavigationItem为非自定义实体类
    public ObservableList<NavigationItem> navigationItems = new ObservableArrayList<>();

    public NavigationItemViewModel(@NonNull MultiLayoutViewModel viewModel, List<Index.NavsBean> list) {
        super(viewModel);
        // 将接口返回数据构造成NavigationItem
        for (Index.NavsBean nav : list) {
            NavigationItem item = new NavigationItem();
            item.setIcon(nav.getIcon_path());
            item.setName(nav.getName());
            item.setTarget_rule(nav.getTarget_rule());
            item.setParam(nav.getParam());
            // 扩展字段
            item.setExpand1("");
            item.setExpand2("");
            item.setExpand3("");
            navigationItems.add(item);
        }
    }

    public FlipNavigationView.OnItemClickListener listener = item -> viewModel.showToast(item.toString());
}
```