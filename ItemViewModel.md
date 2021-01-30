该类是RecycleView单类型列表项的ViewModel类
## 创建类继承ItemViewModel
```java
public class TabItemViewModel extends ItemViewModel<TabViewModel> { // TabViewModel为Fragment的ViewModel

    // TabItem为列表项的实体类，通过构造函数传入
    public ObservableField<TabItem> item = new ObservableField<>();

    public TabItemViewModel(@NonNull TabViewModel viewModel, TabItem tabItem) {
        super(viewModel);
        item.set(tabItem);
    }
}
```
## 在Fragment的ViewModel中初始化ItemViewModel
```java
public class TabViewModel extends BaseViewModel<BaseModel> {

    // 列表的数据
    public ObservableList<TabItemViewModel> tabItems = new ObservableArrayList<>();
    // 列表项的DataBinding，传入列表项的viewModel和layout
    public ItemBinding<TabItemViewModel> itemBinding = ItemBinding.of(BR.tabItemViewModel, R.layout.item_tab);

    public TabViewModel(@NonNull Application application) {
        super(application);
    }
    
    {
        // 为tabItems赋值
    }
}
```
## 用DataBinding形式为RecyclerView设置Adapter
- 导入类LayoutManagers、LineManagers（划线）、ViewModel
- itemBinding为列表的DataBinding
- items为列表的数据
- layoutManagerFactory为RecyclerView的布局管理者，包含linear（线性）、grid（九宫格）、staggeredGrid（瀑布流）
- lineManagerFactory为RecyclerView的划线管理者，包含both（横竖）、horizontal（横）、vertical（竖）
  - lineManagerFactory="@{LineManagers.both()}"  // 无参，默认分割线高度1dp，默认颜色值#F6F4F4
  - lineManagerFactory='@{LineManagers.both(1)}' // 单参数（注意引号），传入分割线高度（单位：dp）、默认颜色值#F6F4F4
  - lineManagerFactory='@{LineManagers.both(1,Color.parseColor("#333333"))}'  // 两参数（注意引号），传入分割线高度（单位：dp）、颜色值
  - lineManagerFactory="@{LineManagers.both(1,0xFF333333)}"  // 两参数（注意引号），传入分割线高度（单位：dp）、颜色值（上面颜色值的简化写法）
  - 其他划线方法同理
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <import type="com.toocms.tab.binding.viewadapter.recyclerview.LayoutManagers" />
        <import type="com.toocms.tab.binding.viewadapter.recyclerview.LineManagers" />
        <variable
            name="tabViewModel"
            type="com.toocms.sample.ui.base.TabViewModel" />
    </data>
    
    <androidx.recyclerview.widget.RecyclerView
        itemBinding="@{tabViewModel.itemBinding}"
        items="@{tabViewModel.tabItems}"
        layoutManagerFactory="@{LayoutManagers.grid(2)}"
        lineManagerFactory="@{LineManagers.both()}"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</layout>
```