## 问题描述:

从A fragment跳转到B fragment ,为了返回时不从新加载A fragment内容,通常使用add方法来将a添加到后退栈.

但是这样会出现一个小问题:

在B Fragment 中点击一个空白区域，如果A Fragment的该位置正好有一个可以点击的控件,则A Fragment会响应到点击事件，更有甚者,如果B Fragment有时候还会和A Fragment重叠显示到一起(B Fragment 透明).

##叠在一起的fragment上层会响应下层的按钮点击事件，而且还会响应activity中的点击事件。在每个fragment布局的根节点加一条android:clickable="true"可破

或者点击穿透到上一个fragment的问题：只要在Fragment中重写onTouch方法(Fragment要实现OnTouchListener).返回true.
```java
@Override  
    public boolean onTouch(View v, MotionEvent event) {  
        return true;  
    }  
```
Fragment是存在于Activity中的碎片,所以Fragment的onTouch有时候响应不到(没验证是否是有时候响应不到,也可能是永远响应不到,全部被Activity给拦截掉了，如果是这样，那么上面的点击穿透解决方案就是完全无效的)。比较保守的解决方法就是再添加一步操作,在onCreateView方法的view 里面，给view添加上onTouchListener,这样就能让fragment点击的时候不再穿透到上一层的Fragment中去了
```java
@Override  
    public View onCreateView(LayoutInflater inflater, ViewGroup container, Bundle savedInstanceState) {  
        View view = inflater.inflate(R.layout.activity_bs_bookstore, null);  
        view.setOnTouchListener(this);  
}  
```