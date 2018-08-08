## 首先了解一下工作区与暂存区的关系图

![](https://github.com/AndroidPreView/AndroidNote/blob/masterX/blog/blogpicture/git%20stage.jpeg)


## git reset revert 回退回滚取消提交返回上一版本

## 总有一天你会遇到下面的问题.

(1)改完代码匆忙提交,上线发现有问题,怎么办? 赶紧回滚.

(2)改完代码测试也没有问题,但是上线发现你的修改影响了之前运行正常的代码报错,必须回滚.



这些开发中很常见的问题,所以git的取消提交,回退甚至返回上一版本都是特别重要的.

大致分为下面2种情况:

## 1.没有push

这种情况发生在你的本地代码仓库,可能你add ,commit 以后发现代码有点问题,准备取消提交,用到下面命令

```
reset
git reset [--soft | --mixed | --hard

git reset -soft :取消了commit  
git reset -mixed（默认） :取消了commit ，取消了add
git reset -hard :取消了commit ，取消了add，取消源文件修改
```
上面常见三种类型



##--mixed

会保留源码,只是将git commit和index 信息回退到了某个版本.

```
git reset 默认是 --mixed 模式 
git reset --mixed  等价于  git reset
```


## --soft

保留源码,只回退到commit 信息到某个版本.不涉及index的回退,如果还需要提交,直接commit即可.



## --hard

源码也会回退到某个版本,commit和index 都回回退到某个版本.(注意,这种方式是改变本地代码仓库源码)

当然有人在push代码以后,也使用 reset --hard <commit...> 回退代码到某个版本之前,但是这样会有一个问题,你线上的代码没有变,线上commit,index都没有变,当你把本地代码修改完提交的时候你会发现权是冲突.....

所以,这种情况你要使用下面的方式

## 2.已经push

对于已经把代码push到线上仓库,你回退本地代码其实也想同时回退线上代码,回滚到某个指定的版本,线上,线下代码保持一致.你要用到下面的命令



revert

git revert用于反转提交,执行evert命令时要求工作树必须是干净的.

git revert用一个新提交来消除一个历史提交所做的任何修改.

revert 之后你的本地代码会回滚到指定的历史版本,这时你再 git push 既可以把线上的代码更新.(这里不会像reset造成冲突的问题)



revert 使用,需要先找到你想回滚版本唯一的commit标识代码,可以用 git log 或者在adgit搭建的web环境历史提交记录里查看.

```
git revert c011eb3c20ba6fb38cc94fe5a8dda366a3990c61
```

git revert是用一次新的commit来回滚之前的commit，git reset是直接删除指定的commit

看似达到的效果是一样的,其实完全不同.

第一:

上面我们说的如果你已经push到线上代码库, reset 删除指定commit以后,你git push可能导致一大堆冲突.但是revert 并不会.

第二:

如果在日后现有分支和历史分支需要合并的时候,reset 恢复部分的代码依然会出现在历史分支里.但是revert 方向提交的commit 并不会出现在历史分支里.

第三:

reset 是在正常的commit历史中,删除了指定的commit,这时 HEAD 是向后移动了,而 revert 是在正常的commit历史中再commit一次,只不过是反向提交,他的 HEAD 是一直向前的.

## 总结:git revert是撤销每次提交，git reset是撤销每次的操作。

## git rebase

rebase 是在分支之间合并工作的第二种方法。rebase 就是取出一系列的提交记录，“复制”它们，然后把它们放在别的地方。

**rebasing 的优势是可以创造更线性的提交历史。**

解析：git rebase [branch]操作也是用来合并分支，但是合并时并不产生新的提交记录，而是复制那个分支下的所有提交记录加入到当前的分支下面，同样地，该操作不改变当前分支。

解析：git merge [branch]操作是将指定的分支合并到当前的分支，该操作会创建一个新的提交记录，但是不会改变当前分支。

在使用 Git 作为版本控制的时候，我们可能会由于各种各样的原因提交了许多临时的 commit，而这些 commit 拼接起来才是完整的任务。那么我们为了避免太多的 commit 而造成版本控制的混乱，通常我们推荐将这些 commit 合并成一个。

## (Git)合并多个commit
1,查看提交历史，git log

首先你要知道自己想合并的是哪几个提交，可以使用git log命令来查看提交历史，假如最近4条历史如下：

```
commit 3ca6ec340edc66df13423f36f52919dfa3......

commit 1b4056686d1b494a5c86757f9eaed844......

commit 53f244ac8730d33b353bee3b24210b07......

commit 3a4226b4a0b6fa68783b07f1cee7b688.......
```

历史记录是按照时间排序的，时间近的排在前面。

2,git rebase

想要合并1-3条，有两个方法

1.从HEAD版本开始往过去数3个版本
```
git rebase -i HEAD~3
2.指名要合并的版本之前的版本号

git rebase -i 3a4226b
请注意3a4226b这个版本是不参与合并的，可以把它当做一个坐标
```

3,选取要合并的提交

1.执行了rebase命令之后，会弹出一个窗口，头几行如下：
```
pick 3ca6ec3   '注释**********'

pick 1b40566   '注释*********'

pick 53f244a   '注释**********'
2.将pick改为squash或者s,之后保存并关闭文本编辑窗口即可。改完之后文本内容如下：

pick 3ca6ec3   '注释**********'

s 1b40566   '注释*********'

s 53f244a   '注释**********'
```
3.然后保存退出，Git会压缩提交历史，如果有冲突，需要修改，修改的时候要注意，保留最新的历史，不然我们的修改就丢弃了。修改以后要记得敲下面的命令：
```
git add .  

git rebase --continue  
如果你想放弃这次压缩的话，执行以下命令：

git rebase --abort  
4.如果没有冲突，或者冲突已经解决，则会出现如下的编辑窗口：
```
```
# This is a combination of 4 commits.  
#The first commit’s message is:  
注释......
# The 2nd commit’s message is:  
注释......
# The 3rd commit’s message is:  
注释......
# Please enter the commit message for your changes. Lines starting # with ‘#’ will be ignored, and an empty message aborts the commit.
```
5.输入wq保存并推出, 再次输入git log查看 commit 历史信息，你会发现这两个 commit 已经合并了。

最后  git push -f 解决

学习git最好的方式就是动手实践，逐步认识每一个命令的含义，不断使用git log --graph命令观察git flow的变化，知行而一。

推荐一个使用动画的效果演示git工作的流程一个网站，强烈推荐

https://learngitbranching.js.org/?demo

[git flow备忘清单](http://danielkummer.github.io/git-flow-cheatsheet/index.zh_CN.html)

参考：http://yijiebuyi.com/blog/8f985d539566d0bf3b804df6be4e0c90.html


