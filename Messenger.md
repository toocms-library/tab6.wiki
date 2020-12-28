Messenger是一个轻量级全局的消息通信工具，一般情况下用于ViewModel与ViewModel之间的数据交换（Fragment中禁用，会造成多次回调的情况），可以通过Messenger发送一个实体或一个空消息，将事件从一个ViewModel回调到另一个ViewModel中
- 定义一个静态字符串TOKEN
```java
public static final String TOKEN_REFRESH = "TOKEN_REFRESH";
```
- 在需要接收的ViewModel中注册消息监听
```java
//注册空消息监听 
//参数：接收人、定义的TOKEN、回调
Messenger.getDefault().register(this, TOKEN_REFRESH, new BindingAction() {
    @Override
    public void call() {
	
    }
});

//注册带数据的消息监听 
//参数：接收人、定义的TOKEN、接收的数据类型、回调
Messenger.getDefault().register(this, TOKEN_REFRESH, String.class, new BindingConsumer<String>() {
    @Override
    public void call(String s) {
         
    }
});
```
- 在需要发送的ViewModel中调用发送方法
```java
//发送空消息
//参数：定义的TOKEN
Messenger.getDefault().sendNoMsg(TOKEN_REFRESH);

//发送带数据的消息
//参数：发送的数据、定义的TOKEN
Messenger.getDefault().send("refresh",TOKEN_REFRESH);
```
- 注销（该步骤已在BaseFragment销毁时自动执行，无需调用）
```java
Messenger.getDefault().unregister(viewModel);
```