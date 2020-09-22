修改用户名邮箱
git config user.name "newName"
git config user.email "newEmail"

修改已提交commit的用户名邮箱
修改最近一次
git commit --amend --author="userName <userEmail>"

https://www.jianshu.com/p/7def4f387e9f


修改历史提交
如果是上几次的提交呢？可以利用rebase来实现，如：

git rebase -i orgin/master
1
在列表中将开头的pick修改为edit，然后重复执行以下命令直到完成：

git commit --amend --author="mn <mn@furzoom.com>"
git rebase --continue
1
2
修改所有的提交
与上面的不同在于，不能再使用特定的commit id，使用

git rebase -i --root

https://blog.csdn.net/furzoom/article/details/90670893

https://juejin.im/post/6844903806224826375


