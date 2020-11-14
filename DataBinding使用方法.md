- 首先绑定ViewModel，然后通过ViewModel获取其变量/方法，[更多绑定方法](https://github.com/toocms-library/tab6/tree/master/tab/src/main/java/com/toocms/tab/binding/viewadapter)
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">
    <data>
        <variable
            name="userViewModel"
            type="com.toocms.sample.ui.tool.user.UserViewModel" />
    </data>

        <!-- 为TextView控件的指定显示的文字，注意：showText的类型为ObservableField -->
        <TextView
            android:id="@+id/http_textview"
            android:layout_width="match_parent"
            android:layout_height="wrap_content"
            android:text="@{userViewModel.showText}" />

        <!-- 为Button绑定点击事件 -->
        <com.qmuiteam.qmui.widget.roundwidget.QMUIRoundButton
            onClickCommand="@{userViewModel.login}"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:layout_marginBottom="20dp"
            android:text="登录" />
</layout>
```
```xml
<?xml version="1.0" encoding="utf-8"?>
<layout xmlns:android="http://schemas.android.com/apk/res/android">

    <data>

        <import type="com.toocms.sample.R" />

        <variable
            name="imageViewModel"
            type="com.toocms.sample.ui.tool.image.ImageViewModel" />

    </data>

        <!-- 异步加载网络图片 -->
        <ImageView
            android:id="@+id/image_center"
            placeholderRes="@{R.drawable.ic_launcher_background}"
            url="@{imageViewModel.urlCenter}"
            android:layout_width="100dp"
            android:layout_height="100dp" />
</layout>
```