GitHub，就是看你
做了什么项目
编码风格如何
能不能用 Git 做好版本控制
commit message 写得怎么样
工程管理习惯
等等

怎么正确提交commit message
```
feat(超文本驱动和资源发现): 增加了 JSON API 方案
fix(请求方法): 更新完资源后应该返回状态码 202
chore(): 增加了补充性质的文件 SUPPLEMENT.md
	
upgrade(Gradle): Upgrade gradle plugin to 2.2.0
feat(Dialog): Add folder to play list
fix(Scan Song): All local songs get deleted when inserting new songs
```

rebase命令
```
git rebase --onto git rebase -i 等到基础差不多了，玩玩这两条命令吧。
```

Git merge 合并让你觉得成就感爆棚，但是看看别人是如何优雅的使用 rebase 衍合分支的，心里总归有点儿羡慕吧。


学习博客总结的几点：http://ryanhoo.github.io/blog/2014/10/16/why-and-how-to-use-github/