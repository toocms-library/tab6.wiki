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
  // 该方法有重载，可继承TooCMSMessageHandler和TooCMSNotificationClickHandler类自定义接收推送消息处理以及点击事件
  TabPush.getInstance().register();
  // 注册厂商推送
  TabPush.getInstance().registerXiaoMiPush("xxxxxxxxx", "xxxxxxxxx");
  TabPush.getInstance().registerHuaWeiPush();
  TabPush.getInstance().registerOppoPush("xxxxxxxxx", "xxxxxxxxx");
  TabPush.getInstance().registerVivoPush();
}
```
### 处理推送消息点击事件（重点）
- 原理：友盟推送来的消息当设备在线时TooCMSNotificationClickHandler会通过Messenger发送消息，当设备离线时TooCMSNotifyClickActivity会调起主Activity并通过Intent传递参数
- 调用handlerNotifyClick回调，建议在MainFgt（MainActivity的DefaultFirstFragment注解类）中调用
```Java
@Override
protected void onFragmentCreated() {
  super.onFragmentCreated();
  // UMessage类中的extra为推送消息的扩展字段
  TabPush.getInstance().handlerNotifyClick(this, uMessage -> action());
}
```
- 在Loading页以及引导页调用TabPush的startActivity方法用来传递厂商通道的参数
```Java
@Override
protected void onSplashFinished() {
  // 判断是否为首次打开
  if (isFirstOpen()) {
     setIsFirstOpen(false);
     TabPush.getInstance().startActivity(this, GuideAty.class);
  } else {
     TabPush.getInstance().startActivity(this, MainActivity.class);
  }
  finish();
}
```
```Java
@Override
public void onJumpClick() {
  TabPush.getInstance().startActivity(this, MainActivity.class);
  finish();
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