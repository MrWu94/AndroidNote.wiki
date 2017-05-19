## Material Theme

### 使用Material主题：

Material主题只能应用在Android L版本。<br>
应用Material主题很简单，只需要修改res/values/styles.xml文件，使其继承android:Theme.Material。如下：

```xml
<!-- res/values/styles.xml -->  
<resources>  
  <!-- your app's theme inherits from the Material theme -->  
  <style name="AppTheme" parent="android:Theme.Material">  
    <!-- theme customizations -->  
  </style>  
</resources>  
```

或者在AndroidManifest.xml中直接设置主题：
```xml
android:theme="@android:style/Theme.Material.Light" 
```


对于其他主题风格可以参考API文档（android.R.style）

自定义Material主题：

material主题可以定义为如下形式：
@android:style/Theme.Material 
@android:style/Theme.Material.Light
@android:style/Theme.Material.Light.DarkActionBar



自定义颜色基调（color palette）

material可以根据自定的品牌风格，自定义主题的基础色调，如下（参考下方图片）：





```xml
<resources>  
  <!-- inherit from the material theme -->  
  <style name="AppTheme" parent="android:Theme.Material">  
    <!-- Main theme colors -->  
    <!--   your app's branding color (for the app bar) -->  
    <item name="android:colorPrimary">@color/primary</item>  
    <!--   darker variant of colorPrimary (for status bar, contextual app bars) -->  
    <item name="android:colorPrimaryDark">@color/primary_dark</item>  
    <!--   theme UI controls like checkboxes and text fields -->  
    <item name="android:colorAccent">@color/accent</item>  
  </style>  
</resources>  
```
