## 第三方API的KEY的管理

Android开发，基本都会用到第三方SDK，例如百度地图、支付宝支付等。
通常第三方的KEY都是保存在AndroidManifest中：

```java
<!-- 百度地图的KEY-->
<meta-data
  android:name="com.baidu.lbsapi.API_KEY"
 android:value="百度地图注册的KEY"/>
```

方法

AndroidManifest中的KEY，我们用一个变量代替，在build.gradle中动态的替换，还以百度地图SDK的KEY为例：
```java
<meta-data
       android:name="com.baidu.lbsapi.API_KEY"
       android:value="${baidu_key}"/>
```
在build.gradle中：
```java
 debug {
          manifestPlaceholders = [baidu_key: 百度地图的KEY]
      }

      release {
         manifestPlaceholders = [baidu_key: 百度地图的KEY]
      }
```


## Gradle中版本管理

gradle中，包含包名、VersionCode、versionName、compileSdkVersion以及第三方依赖库等大量信息，管理起来，稍有不慎就会误删或者改错，导致编译失败，能不能像管理第三方KEY一样，将所有需要修改的参数统一管理起来，只修改参数，不干扰其他因素这样在版本升级中，无需打开gradle在繁杂的代码中修改各种版本号，例如：

新建一个buildconfigure.gradle
```java
// model config file ,make app build.gradle clean
ext {
    android = [
            AndroidBuildToolsVersion : "23.0.2",
            AndridMinSdkVersion : 15,
            AndroidTargetSdkVersion : 23,
            AndroidCompileSdkVersion : 23,
            applicationId : "me.silencedut.nbaplus",
            versionCode:10,
            versionName:"1.1.0"
    ]

    //LibrariesVersion
    googlesupportVersion="23.1.1"

    goodleDependencies =[
            appcompat_v7: "com.android.support:appcompat-v7:${googlesupportVersion}",
            design : "com.android.support:design:${googlesupportVersion}",
            support_v4 :"com.android.support:support-v4:${googlesupportVersion}",
            recyclerview_v7: "com.android.support:recyclerview-v7:${googlesupportVersion}",
            cardview_v7 :"com.android.support:cardview-v7:${googlesupportVersion}"
    ]

    otherDependdencies=[
            butterknife :"com.jakewharton:butterknife:7.0.1+",
            glide :"com.github.bumptech.glide:glide:3.6.1",
            eventbus:"de.greenrobot:eventbus:2.4.0+",
            materialish_progress:"com.pnikosis:materialish-progress:1.5+",
            circleimageview :"de.hdodenhof:circleimageview:1.3.0+",
            licensesdialog :"de.psdev.licensesdialog:licensesdialog:1.8.0+",
            fir_sdk:"im.fir:sdk:latest.integration@aar",
            retrofit_2_0:"com.squareup.retrofit:retrofit:2.0.0-beta2",
            retrofit_converter_gson:"com.squareup.retrofit:converter-gson:2.0.0-beta2",
            leakcanary_debug:"com.squareup.leakcanary:leakcanary-android:1.3.1",
            leakcanary_release:"com.squareup.leakcanary:leakcanary-android-no-op:1.3.1",
            adapter_rxjava:"com.squareup.retrofit:adapter-rxjava:2.0.0-beta2",
            rxandroid:"io.reactivex:rxandroid:1.2.1",
            rxjava:"io.reactivex:rxjava:1.1.6",
            greendao:"de.greenrobot:greendao:2.0.0",
            pickview:"com.brucetoo.pickview:library:1.1.1",
            finestwebview:"com.thefinestartist:finestwebview:1.1.2"
    ]

}
```

在该项目目录build.gradle中
```java
添加buildconfigure.gradle插件
apply from: "buildconfig.gradle"
android{
  def globalConfiguration = rootProject.ext.android
    compileSdkVersion globalConfiguration.AndroidCompileSdkVersion
    buildToolsVersion globalConfiguration.AndroidBuildToolsVersion

    defaultConfig {

        applicationId globalConfiguration.applicationId
        minSdkVersion globalConfiguration.AndridMinSdkVersion
        targetSdkVersion globalConfiguration.AndroidTargetSdkVersion
        versionCode globalConfiguration.versionCode
        versionName globalConfiguration.versionName

    }
//build变种生成不同名字的apk
   applicationVariants.all { variant ->
        variant.outputs.each { output ->
            output.outputFile = new File(
                    output.outputFile.parent,
                    "AndroidNode-${variant.versionName}.apk".toLowerCase())
        }
    }
}
```

在该项目依赖中添加如下代码
```java
dependencies {

    compile fileTree(include: ['*.jar'], dir: 'libs')
    def googleDependencies = rootProject.ext.goodleDependencies
    def otherDependencies = rootProject.ext.otherDependdencies
    compile googleDependencies.support_v4
    compile googleDependencies.appcompat_v7
    compile googleDependencies.design
    compile googleDependencies.recyclerview_v7
    compile googleDependencies.cardview_v7
    compile otherDependencies.butterknife
    compile otherDependencies.glide
    compile otherDependencies.eventbus
    compile otherDependencies.materialish_progress
    compile otherDependencies.circleimageview
    compile otherDependencies.licensesdialog
    compile otherDependencies.fir_sdk
    compile otherDependencies.retrofit_2_0
    compile otherDependencies.retrofit_converter_gson
    compile otherDependencies.rxandroid
    compile otherDependencies.rxjava
    compile otherDependencies.adapter_rxjava
    compile otherDependencies.greendao
    compile otherDependencies.pickview
    compile otherDependencies.finestwebview
    debugCompile otherDependencies.leakcanary_debug
    releaseCompile otherDependencies.leakcanary_release

}
```