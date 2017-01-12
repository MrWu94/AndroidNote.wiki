首先ImageView有两个显示图片的属性，分别是src和background。从名字上看可以知道第一个是资源（画），第二个是背景（画框）。

```
//background
mImageView.setBackground();
mImageView.setBackgroundResource();
mImageView.setBackgroundColor();
mImageView.setBackgroundDrawable();

//src
mImageView.setImageResource();
mImageView.setImageDrawable();
mImageView.setImageURI();
```

区别：
```
1.src存放的是原图大小， background会根据组件的大小进行拉伸。
2.src是图片的内容（画），background是图片的背景（画框），可以同时存在。
3.background可以设置透明度，src不可以。
4.scaleType只对src起作用。这篇文字解释的很清楚->ScaleType详解
5.自定义ImageView中画图的时候使用setBackgroundDrawable。如果使用setImageDrawable，需要设置setIntrinsicHeight和setIntrinsicWidth，不然不会显示的，具体原因去看看源码吧。
```

ImageView的Scaletype决定了图片在View上显示时的样子，如进行何种比例的缩放，及显示图片的整体还是部分，等等。
设置的方式包括：
1. 在layout xml中定义Android:scaleType="CENTER"
2. 或在代码中调用imageView.setScaleType(ImageView.ScaleType.CENTER)


1. SetScaleType(ImageView.ScaleType.CENTER);
 按图片的原来size居中显示，当图片长/宽超过View的长/宽，则截取图片的居中部分显示

2. SetScaleType(ImageView.ScaleType.CENTER_CROP);
按比例扩大图片的size居中显示，使得图片长(宽)等于或大于View的长(宽) 

3. setScaleType(ImageView.ScaleType.CENTER_INSIDE);
将图片的内容完整居中显示，通过按比例缩小或原来的size使得图片长/宽等于或小于View的长/宽 


