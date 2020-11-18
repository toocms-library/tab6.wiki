该类主要便于实现底部标签切换显示不同页面的效果
- 创建Fragment类继承BaseBottomTabSegmentFragment
- 实现抽象方法，返回TabSegmentItem的数组即可，参数正常图标、选中图标、选中后显示的Fragment
```java
public class MainFgt extends BaseBottomTabSegmentFragment {

    @Override
    protected TabSegmentItem[] getTabSegmentItems() {
        return new TabSegmentItem[]{
                new TabSegmentItem(R.drawable.ic_tab_tool_normal, R.drawable.ic_tab_tool_selected, "工具", ToolFgt.class),
                new TabSegmentItem(R.drawable.ic_tab_widget_normal, R.drawable.ic_tab_widget_selected, "控件", WidgetFgt.class),
                new TabSegmentItem(R.drawable.ic_tab_expand_normal, R.drawable.ic_tab_expand_selected, "拓展", ExpandFgt.class)
        };
    }
}
```