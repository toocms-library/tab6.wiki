该类主要用于为ViewModel提供本地数据
1. 创建类继承BaseModel，如需在页面退出时清除数据可重写onCleared回调方法
2. 在该类中可借助SPUtils或数据库框架进行本地数据的存储
3. 如若依赖了tab-expand可继承[LoginStatusRepository](https://github.com/toocms-library/tab6/blob/master/tab-expand/src/main/java/com/toocms/tab/expand/data/LoginStatusRepository.java)类，该类实现了记录用户登录状态的逻辑
4. 存储用户信息的Model可参考Demo中的[UserRepository](https://github.com/toocms-library/tab6/blob/master/app/src/main/java/com/toocms/sample/data/UserRepository.java)类