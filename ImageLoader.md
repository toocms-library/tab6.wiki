该类主要用于实现异步加载网络图片
- DataBinding方式（推荐）
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <import type="com.toocms.sample.R" />
        <variable
            name="imageViewModel"
            type="com.toocms.sample.ui.tool.image.ImageViewModel" />
    </data>
    
    <!-- url为加载图片的url，placeholderRes为占位图的id -->
    <ImageView
        android:id="@+id/image_center"
        placeholderRes="@{R.drawable.ic_launcher_background}"
        url="@{imageViewModel.urlCenter}"
        android:layout_width="100dp"
        android:layout_height="100dp" />
</layout>
```
- 代码方式，[更多加载方式](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/imageload/ImageLoader.java)
```java
ImageLoader.loadUrl2Image("url", imageview, R.drawable.ic_crash_image);
```