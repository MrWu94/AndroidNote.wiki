状态栏和标题栏的颜色设置可以通过theme主题来控制,这里不做介绍了,下面说一下如何改变底部虚拟按键的背景颜色：
在Window类中有一个方法可以设置虚拟按键的背景颜色

```java
public abstract void setNavigationBarColor(@ColorInt int color);  
```

大家看到了这是一个抽象方法,那么Window的子类有没有实现这个方法呢,Window有一个子类PhoneWindow它实现了父类所有的抽象方法

```java
@Override  
    public void setNavigationBarColor(int color) {  
        mNavigationBarColor = color;  
        mForcedNavigationBarColor = true;  
        if (mDecor != null) {  
            mDecor.updateColorViews(null, false /* animate */);  
            mDecor.updateNavigationGuardColor();  
        }  
    }  
```
