- 在项目根目录的build.gradle文件中添加
```
allprojects {
     repositories {
        maven { url "https://jitpack.io" }
        maven { url 'https://dl.bintray.com/umsdk/release' }
        maven { url "https://dl.bintray.com/thelasterstar/maven/" }
    }
}
```
- 在模块目录下的build.gradle文件的dependencies添加
```
android {
    defaultConfig {
        multiDexEnabled true
        dataBinding { enabled = true }  // 启动DataBinding
    }
    compileOptions {    
        targetCompatibility JavaVersion.VERSION_1_8    // Java1.8
        sourceCompatibility JavaVersion.VERSION_1_8 
    }
}

dependencies {
    implementation 'com.github.toocms-library.tab6:tab:6.0.0-alpha' // 核心必须依赖
    implementation 'com.github.toocms-library.tab6:tab-expand:6.0.0-alpha' // 扩展包
}
```