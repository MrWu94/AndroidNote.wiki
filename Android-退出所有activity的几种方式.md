第一
```java
public class MyApplication extends Application {  
    private List<Activity> activityList = new ArrayList<Activity>();  
    private static MyApplication instance;  
  
    private MyApplication() {  
  
    }  
  
    // 单列模式获取唯一MyApplication的实例  
    static MyApplication getinstance() {  
        if (instance == null) {  
            instance = new MyApplication();  
        }  
        return instance;  
    }  
  
    // 添加Activity到容器中  
    public void addActivity(Activity acivity) {  
        activityList.add(acivity);  
    }  
  
    // 遍历所有的Activity并fanish  
    public void closeAllActiivty() {  
        for (int i = 0; i < activityList.size(); i++) {  
            Activity activity = activityList.get(i);  
            activity.finish();  
        }  
        System.exit(0);  
    }  
  
}  
  
在Activity 的Oncreate（）的方法中执行：  
    MyApplication.getinstance().addActivity(FirstActivity.this);  
  
在退出所有的Activity执行：  
MyApplication.getinstance().closeAllActiivty();  
```

## 原理

先来说一下原理。我们知道，Activity有四种启动模式，分别为：standard(默认模式)、singleTop、singleTask、singleInstance。本方式需要使用的就是singleTask启动模式。

如果设置一个Activity的启动模式为singleTask，那么每次启动此Activity时系统都会检查当前任务栈中是否已经存在此Activity的实例。如果已经存在，则不再创建此Activity新的实例，而是调用已存在的Activity的onNewIntent()方法，并把intent作为此方法的参数传递给它。然后它就会被置于栈顶，并把它之前的所有的Activity移除掉。

## 原理实现

(我们先将进入应用的第一个Activity称为BaseActivity)。明白了基本原理之后就好办了，先将BaseActivity的启动模式设置为singleTask，并重写此Activity的onNewIntent()方法用来结束自己，之后会在此Activity上进入其他Activity进行数量不定的跳转。在需要退出时只需在当前Activity上调用startActivity(this,BaseActivity.class)会首先将除BaseActivity外的所有Activity结束掉，然后会自动调用BaseActivity的onNewIntent()结束掉自己，这样所有Activity都完美的退出了。

![](https://github.com/AndroidPreView/AndroidNote/blob/master/blog/blogpicture/actiivtytask.png)

代码实现

第一步：设置BaseActivity的启动模式为singleTask

```java
android:launchMode="singleTask"
```
第二步：重写BaseActivity的onNewIntent()方法

```java
//声明一个静态常量，用作退出BaseActivity的Tag
public static final String EXIST = "exist";
@Override
protected void onNewIntent(Intent intent) {
    super.onNewIntent(intent);
    if (intent != null) {//判断其他Activity启动本Activity时传递来的intent是否为空
        //获取intent中对应Tag的布尔值
        boolean isExist = intent.getBooleanExtra(EXIST, false);
        //如果为真则退出本Activity
        if (isExist) {
            this.finish();
        }
    }
}
```

第三步：在需要退出应用的Activity中启动BaseActivity

```java
Intent intent = new Intent(this,BaseActivity.class);
//传递退出所有Activity的Tag对应的布尔值为true
intent.putExtra(BaseActivity.EXIST, true);
//启动BaseActivity
startActivity(intent);
```

参考链接：http://www.cnblogs.com/caobotao/p/5127645.html

