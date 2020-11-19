该类主要用于实现为控件加角标
- 很简单，直接上代码了
```java
Badge badge = new BadgeView(context).bindTarget(view);
badge.setBadgeNumber(5);
```
- 由于DataBinding方式不太起作用目前只能先用代码的方式了，后续再做更新