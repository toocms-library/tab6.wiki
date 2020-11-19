该类主要便于实现App的启动页
- 创建类继承BaseSplashActivity，并实现其抽象方法
```java
public class SplashAty extends BaseSplashActivity {

    @Override
    protected void onActivityCreated() {
        // 启动/不启动启动图动画
        startSplash(true);
    }

    @Override
    protected void onSplashFinished() {
//        // 判断是否为首次打开
//        if (isFirstOpen()) {
//            setIsFirstOpen(false);
//            ActivityUtils.startActivity(GuideAty.class);
//        }
        finish();
    }

    @Override
    protected int getSplashImageResId() {
        return R.drawable.qidong;
    }
}
```