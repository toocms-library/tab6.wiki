<p align="center">
  <img src="http://www.toocms.com/tab6.png" width="674" height="536" alt="Banner" />
</p>

## 各层职责以及代表类
### Model（[BaseModel](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseModel.java)）
Model层负责数据的存储、操作数据库数据以及I/O，在ViewModel类中调用获取数据
### View（[BaseFragment](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseFragment.java)）
View层包括Activity、Fragment、Layout（XML），该层不做任何业务逻辑、不涉及操作数据、不处理数据、UI和数据严格的分开
### ViewModel（[BaseViewModel](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseViewModel.java)）
ViewModel层只做和业务逻辑和业务数据相关的事，不做任何和UI、控件相关的事，ViewModel层不会持有任何控件的引用，更不会在ViewModel中通过UI控件的引用去做更新UI的事情，一般通过[SingleLiveEvent](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/bus/event/SingleLiveEvent.java)发送事件、[BindingCommand](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/binding/command/BindingCommand.java)定义View事件的方式来实现，ViewModel就是专注于业务的逻辑处理，操作的也都是对数据进行操作，这些个数据源绑定在相应的控件上会自动去更改UI，ViewModel和ViewModel之间的通讯则通过[Messenger](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/bus/Messenger.java)来完成
## 原理
View层的Fragment通过传入DataBinding和ViewModel两个参数将其绑定，从而实现View中layout与ViewModel的双向绑定