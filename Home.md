![MVVM协同工作流程图](http://www.toocms.com/tab6.png)
该版本秉承MVVM开发模式，代表类：[BaseModel](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseModel.java)（Model基类）、[BaseFragment](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseFragment.java)（View基类）、[BaseViewModel](https://github.com/toocms-library/tab6/blob/master/tab/src/main/java/com/toocms/tab/base/BaseViewModel.java)（ViewModel基类）
### 各类作用域：
-  BaseModel：主要负责本地数据的存储，基本很少用到
-  BaseFragment：主要负责对View的初始化以及刷新操作
-  BaseViewModel：主要负责网络数据请求、收发事件、逻辑处理等操作，并且该类已绑定BaseFragment的生命周期以及动作，例如：onResume、startFragment等