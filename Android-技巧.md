##Space控件
Space控件是在Android 4.0中加入，是个空白的view，用于进行分隔。我们在组件中加入一下XML代码，布局上下隔出20dip的空隙。
```
<Space android:layout_width="wrap_content" 
        android:layout_height="20dip" />
```

##TextView.setError() 
在验证用户输入的时候很棒
在App开发的过程中，有时需要对输入信息做信息进行过滤并提示用户。例如在使用EditText时，用户输入信息有误，友好的交互是提示用户

##TextUtils.isEmpty
(CharSequence str)这个方法是系统为我们提供的一个非常方便的判断一个CharSequence类型的
参数是否为空的方法，这个方法的返回值是一个boolean，当括号内参数为（null）或者（""）时，返回true。

##Html.fromHtml()
Android TextView使用HTML处理字体样式、显示图片等
```
String html="<html><head><title>TextView使用HTML</title></head><body><p><strong>强调</strong></p><p><em>斜体</em></p>"  
                +"<p><a href=\"http://www.dreamdu.com/xhtml/\">超链接HTML入门</a>学习HTML!</p><p><font color=\"#aabb00\">颜色1"  
                +"</p><p><font color=\"#00bbaa\">颜色2</p><h1>标题1</h1><h3>标题2</h3><h6>标题3</h6><p>大于>小于<</p><p>" +  
                "下面是网络图片</p><img src=\"http://avatar.csdn.net/0/3/8/2_zhang957411207.jpg\"/></body></html>";  
          
        tv.setMovementMethod(ScrollingMovementMethod.getInstance());//滚动  
        tv.setText(Html.fromHtml(html));     
```

##PhoneNumberUtils.convertKeypadLettersToDigits顾名思义.将字母转换为数字,类似于T9输入法,