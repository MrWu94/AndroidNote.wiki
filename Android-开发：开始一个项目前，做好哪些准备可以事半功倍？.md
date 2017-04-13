1、所有第三方库进行二次封装，一个项目中大概只能用到一个库特性的10分之一甚至更少，我们最好将这部分二次封装起来以备后期的偷梁换柱。


2、每天开发以前流浪一边android.text.TextUtils和android.text.format.DateUtils里面的方法，别没事傻乎乎的写一些充满bug的staticHelperMethod

3、把所有的BeanClass（用于系列化，反系列化的类，也就是Model类）单独放一个文件夹，混淆的时候直接exclude这个文件夹就好了。

4、框架最好是根据App具体的需求以及使用场景来定制，仅会调用哪些开源lib，看不懂，改不了，这样只能让自己在技术路上越走越窄。
