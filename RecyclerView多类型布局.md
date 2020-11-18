## 创建MultiItemViewModel类
```java
public class AdvertItemViewModel extends MultiItemViewModel<MultiLayoutViewModel> { // MultiLayoutViewModel为Fragment的ViewModel

     // BannerItem为该类型列表项的实体类，通过构造函数传入
    public ObservableList<BannerItem> bannerItems = new ObservableArrayList<>();

    public AdvertItemViewModel(@NonNull MultiLayoutViewModel viewModel, List<Index.AdvertsBean> list) {
        super(viewModel);
        for (Index.AdvertsBean advertsBean : list) {
            BannerItem item = new BannerItem();
            item.setImgUrl(advertsBean.getAbs_url());
            bannerItems.add(item);
        }
    }
}
```
```java
public class RecommendItemViewModel extends MultiItemViewModel<MultiLayoutViewModel> {

    public ObservableField<Index.RecommendsBean> recommend = new ObservableField<>();

    public RecommendItemViewModel(@NonNull MultiLayoutViewModel viewModel, Index.RecommendsBean recommend) {
        super(viewModel);
        this.recommend.set(recommend);
    }
}
```
## 在Fragment的ViewModel中初始化MultiItemViewModel
```java
public class MultiLayoutViewModel extends BaseViewModel<BaseModel> {

    private static final String TYPE_ADVERTS = "TYPE_ADVERTS";  // 轮播图
    private static final String TYPE_RECOMMENDS = "TYPE_RECOMMENDS";    //  推荐商品

    public ObservableList<MultiItemViewModel> list = new ObservableArrayList<>();

    public MultiLayoutViewModel(@NonNull Application application) {
        super(application);
    }

    // 网络请求列表数据
    public void loadData(boolean isShowLoading) {
        ApiTool.get("http://hotpotshop-api.uuudoo.com/Index/index")
                .asTooCMSResponse(Index.class)
                .withViewModel(this)
                .showLoading(isShowLoading)
                .request(index -> {
                    // 将响应数据拆分成需要的列表展示顺序
                    MultiItemViewModel itemViewModel;
                    // 轮播图
                    itemViewModel = new AdvertItemViewModel(this, index.getAdverts());
                    itemViewModel.setItemType(TYPE_ADVERTS);
                    list.add(itemViewModel);
                    // 推荐
                    List<Index.RecommendsBean> recommendsBeans = index.getRecommends();
                    for (Index.RecommendsBean recommend : recommendsBeans) {
                        itemViewModel = new RecommendItemViewModel(this, recommend);
                        itemViewModel.setItemType(TYPE_RECOMMENDS);
                        list.add(itemViewModel);
                    }
                });
    }

    // 各类型列表项的DataBinding，通过回调设置各类型列表项的viewModel和layout
    public ItemBinding<MultiItemViewModel> itemBinding = ItemBinding.of((itemBinding, position, item) -> {
        switch (item.getItemType()) {
            case TYPE_ADVERTS:
                itemBinding.set(BR.advertItemViewModel, R.layout.fgt_expand_item_advert);
                break;
            case TYPE_RECOMMENDS:
                itemBinding.set(BR.recommendItemViewModel, R.layout.fgt_expand_item_recommend);
                break;
        }
    });

    // 该类只有在layoutManagerFactory为grid时才起作用，即为通过SpanSizeLookup来决定各类型列表项的跨度（列表项占grid的几列）
    public GridLayoutManager.SpanSizeLookup spanSizeLookup = new GridLayoutManager.SpanSizeLookup() {
        @Override
        public int getSpanSize(int position) {
            switch (list.get(position).getItemType()) {
                case TYPE_RECOMMENDS:
                    return 1;
                default:
                    return 2;
            }
        }
    };
}
```
## 用DataBinding形式为RecyclerView设置Adapter
- 导入类LayoutManagers、LineManagers（划线）、ViewModel
- itemBinding为列表的DataBinding
- items为列表的数据
- layoutManagerFactory为RecyclerView的布局管理者，包含linear（线性）、grid（九宫格）、staggeredGrid（瀑布流）
- lineManagerFactory为RecyclerView的划线管理者，包含both（横竖）、horizontal（横）、vertical（竖）
- spanSizeLookup为各类型列表项的跨度
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <variable
            name="multiLayoutViewModel"
            type="com.toocms.sample.ui.expand.multi.MultiLayoutViewModel" />
        <import type="com.toocms.tab.binding.viewadapter.recyclerview.LayoutManagers" />
        <import type="com.toocms.tab.binding.viewadapter.recyclerview.LineManagers" />
    </data>

    <androidx.recyclerview.widget.RecyclerView
        android:id="@+id/multi_layout"
        itemBinding="@{multiLayoutViewModel.itemBinding}"
        items="@{multiLayoutViewModel.list}"
        layoutManagerFactory="@{LayoutManagers.grid(2)}"
        lineManagerFactory="@{LineManagers.both()}"
        spanSizeLookup="@{multiLayoutViewModel.spanSizeLookup}"
        android:layout_width="match_parent"
        android:layout_height="match_parent" />
</layout>
```