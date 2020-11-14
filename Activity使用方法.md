创建Activity类继承BaseActivity类，添加注解@DefaultFirstFragment，参数为项目首页的Fragment类
```java
@DefaultFirstFragment(MainFgt.class)
public class MainActivity extends BaseActivity {
}
```