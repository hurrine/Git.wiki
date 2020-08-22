https://www.cnblogs.com/yanglang/p/11794861.html


1. 当次提交
当次的提交显示指定提交者信息：
> git commit -m "Initial commit" --author="mn <mn@furzoom.com>"

2. 修改上次提交
修改已经提交的commit的信息：
> git commit --amend --author="mn <mn@furzoom.com>"

3. 修改历史提交
如果是上几次的提交呢？可以利用rebase来实现，如：

> git rebase -i orgin/master
在列表中将开头的pick修改为edit，然后重复执行以下命令直到完成：

> git commit --amend --author="mn <mn@furzoom.com>"
> git rebase --continue

4. 修改所有的提交
与上面的不同在于，不能再使用特定的commit id，使用
> git rebase -i --root
