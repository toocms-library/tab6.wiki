该类主要便于实现App引导页
- 创建类继承BaseGuideActivity，并实现其抽象方法
```java
public class GuideAty extends BaseGuideActivity {

    @Override
    protected Object[] getGuideResourceList() { // 引导图的资源Id
        return new Object[]{
                R.drawable.guide1,
                R.drawable.guide2,
                R.drawable.guide3
        };
    }

    @Override
    protected Class<? extends Activity> getSkipClass() { // 跳转到的类
        return MainActivity.class;
    }
}
```