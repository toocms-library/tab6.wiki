### 项目根目录的build.gradle文件配置
```
buildscript {
  repositories {
    google()
    jcenter()
      maven { url 'https://developer.huawei.com/repo/' }
  }
}
```
```
allprojects {
  repositories {
    google()
    jcenter()
    maven { url 'https://developer.huawei.com/repo/' }
  }
}
```
### Manifest配置
- 在application标签下增加replace属性
```xml
<application
   tools:replace="android:allowBackup">
</application>
```
- 配置华为、VIVO推送ID，小米、OPPO在AppConfig类中配置，暂未支持魅族
```xml
<!-- 华为推送APPID -->
<meta-data
  android:name="com.huawei.hms.client.appid"
  android:value="appid=xxxxxx" />

<!-- VIVO推送AppKey和APPID -->
<meta-data
  android:name="com.vivo.push.api_key"
  android:value="xxxxxx" />
<meta-data
  android:name="com.vivo.push.app_id"
  android:value="xxxxxx" />
```
### 代码配置
- 在AppConfig类中设置UmengPushSecret并注册推送服务
```Java
@Override
public String getUmengPushSecret() {
  return "xxxxxxxxxxxxxxxxxxxxxx";
}

@Override
public void initJarForWeApplication(Application application) {
  // 注册推送服务
  // 该方法有重载，可继承UmengMessageHandler类自定义接收推送消息处理
  TabPush.getInstance().register(new UmengNotificationClickHandler() {

    @Override
    public void dealWithCustomAction(Context context, UMessage uMessage) {
      super.dealWithCustomAction(context, uMessage);
      // 处理自定义推送消息点击事件（重点）
      Bundle bundle = new Bundle();
      bundle.putString("111", uMessage.extra.get("111"));
      bundle.putString("222", uMessage.extra.get("222"));
      // 此处可根据跳转规则打开指定页面并传参
      TabPush.getInstance().startFragment(context, PushFgt.class, bundle);
    }
  });
  // 注册厂商推送
  TabPush.getInstance().registerXiaoMiPush("xxxxxxxxx", "xxxxxxxxx");
  TabPush.getInstance().registerHuaWeiPush();
  TabPush.getInstance().registerOppoPush("xxxxxxxxx", "xxxxxxxxx");
  TabPush.getInstance().registerVivoPush();
}
```
### 其他用法
- 添加别名
```Java
// 该方法有重载，单参数方法的别名类型为m_id
TabPush.getInstance().getAliasApi().addAlias("Zero", (b, s) -> LogUtils.e(b, s));
```
- 设置别名
```Java
// 该方法有重载，单参数方法的别名类型为m_id
TabPush.getInstance().getAliasApi().setAlias("Zero", (b, s) -> LogUtils.e(b, s));
```
- 删除别名
```Java
// 该方法有重载，单参数方法的别名类型为m_id
TabPush.getInstance().getAliasApi().deleteAlias("Zero", (b, s) -> LogUtils.e(b, s));
```
- 打开推送（注册成功后默认已打开）
```Java
TabPush.getInstance().enable(new IUmengCallback() {
  @Override
  public void onSuccess() {
    showToast("已打开推送");
  }

  @Override
  public void onFailure(String s, String s1) {

  }
});
```
- 关闭推送
```Java
TabPush.getInstance().disable(new IUmengCallback() {
  @Override
  public void onSuccess() {
    showToast("已关闭推送");
  }

  @Override
  public void onFailure(String s, String s1) {

  }
});
```