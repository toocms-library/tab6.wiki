1. 创建Fragment类继承BaseFragment类，并实现其抽象方法
2. BaseFragment类必须传入两个泛型参数，ViewDataBinding和BaseViewModel
3. ViewDataBinding为布局文件自动生成的数据绑定类，[查看具体使用方法](https://www.jianshu.com/p/bd9016418af2)，传入后即可通过binding.自定义的控件id进行对控件的操作
4. BaseViewModel则直接传入该类（简单页面）或其子类即可