该类主要针对自定义布局的轮播需求，自带指示器
```java
// 泛型参数为Item的实体类和该类
public class SimpleGuideBanner extends BaseIndicatorBanner<Object, SimpleGuideBanner> {

    public SimpleGuideBanner(Context context) {
        super(context);
    }

    public SimpleGuideBanner(Context context, AttributeSet attrs) {
        super(context, attrs);
    }

    public SimpleGuideBanner(Context context, AttributeSet attrs, int defStyle) {
        super(context, attrs, defStyle);
    }

    @Override
    public View onCreateItemView(int position) {
        // 实现该回调指定Item布局即可
        return null;
    }
}
```