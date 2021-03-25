该类用于实现轮播图片功能
- DataBinding方式（推荐）
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <variable
            name="bannerViewModel"
            type="com.toocms.sample.ui.widget.banner.BannerViewModel" />
    </data>

    <!-- 指定高度 -->
    <com.toocms.tab.widget.banner.SimpleImageBanner
        android:id="@+id/banner"
        items="@{bannerViewModel.bannerItems}"
        onItemClickListener="@{bannerViewModel.onItemClickListener}"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        app:bb_indicatorSelectColor="@color/qmui_config_color_red"
        app:bb_indicatorUnselectColor="@color/qmui_config_color_pure_black" />

    <!-- 指定宽高比例 -->
    <com.toocms.tab.widget.banner.SimpleImageBanner
        items="@{bannerViewModel.bannerItems}"
        onItemClickListener="@{bannerViewModel.onItemClickListener}"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        app:bb_scale="0.8" />

    <!-- 带圆角 -->
    <com.toocms.tab.widget.banner.RadiusImageBanner
        items="@{bannerViewModel.bannerItems}"
        onItemClickListener="@{bannerViewModel.onItemClickListener}"
        android:layout_width="match_parent"
        android:layout_height="200dp"
        app:bb_indicatorSelectColor="@color/qmui_config_color_red"
        app:bb_indicatorUnselectColor="@color/qmui_config_color_pure_black" />
</layout>
```
- 代码方式
```java
// 设置指示器颜色
banner.setIndicatorSelectColor(selectColor);
banner.setIndicatorUnselectColor(unSelectColor);
// 设置数据
banner.setSource(items);
// 设置点击监听
banner.setOnItemClickListener(onItemClickListener);
// 开始滑动
banner.startScroll();
```
- ViewModel中
```java
public class BannerViewModel extends BaseViewModel<BaseModel> {

    // banner数据源，BannerItem为非自定义实体类
    public ObservableList<BannerItem> bannerItems = new ObservableArrayList<>();

    public BannerViewModel(@NonNull Application application) {
        super(application);
    }

    // Item项点击监听
    public BaseBanner.OnItemClickListener<BannerItem> onItemClickListener = (view, item, position) -> {
        ToastUtils.showShort("点击了第" + position + "项，url：" + item.getImgUrl());
    };

    @Override
    public void onStart() {
        super.onStart();
        ApiTool.get("http://yunzhuang-api.uuudoo.com/Index/index")
                .asTooCMSResponse(Banner.class)
                .onStart(disposable -> bannerItems.clear())
                .withViewModel(this)
                .request(banner -> {
                    // 将接口返回数据构造成BannerItem
                    for (Banner.AdvertsBean advert : banner.getAdverts()) {
                        BannerItem item = new BannerItem();
                        item.setImgUrl(advert.getAbs_url());
                        bannerItems.add(item);
                    }
                });
    }
}
```