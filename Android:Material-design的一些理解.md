Material Theme

使用Material主题：

Material主题只能应用在Android L版本。
应用Material主题很简单，只需要修改res/values/styles.xml文件，使其继承android:Theme.Material。如下：
[html] view plain copy print?在CODE上查看代码片派生到我的代码片
<!-- res/values/styles.xml -->  
<resources>  
  <!-- your app's theme inherits from the Material theme -->  
  <style name="AppTheme" parent="android:Theme.Material">  
    <!-- theme customizations -->  
  </style>  
</resources>  
或者在AndroidManifest.xml中直接设置主题：
[html] view plain copy print?在CODE上查看代码片派生到我的代码片
android:theme="@android:style/Theme.Material.Light" 
