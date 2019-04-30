参考链接：

https://yanhaijing.com/git/2014/11/01/my-git-note/

https://www.bbsmax.com/A/WpdKPgqzVQ/

此图来源于https://yanhaijing.com/git/2014/11/01/my-git-note/
，如有侵权，删除请联系。
![Git](https://yanhaijing.com/blog/146.png)

git status #获取状态 最好每次操作前运行

----

git remote#显示全部源

git remote -v#显示全部源+详细信息

----
git checkout test#切换到test分支

git checkout -b test#新建+切换到test分支

git checkout -b [分支名] [远程名]/[分支名]

git checkout -b test dev#基于dev新建test分支，并切换

----
git branch -r#列出远端分支

git branch -a#列出所有分支

----
git diff master origin/master

git diff branch1 branch2 #比较两次分支之间的差异

----
git log # 查看提交记录

----

git add [file1] [file2] ... #.或*代表全部添加

----
git commit # 提交更新	

----
git merge test#将test分支合并到当前分支

git merge origin/test #将远程test分支合并到当前分支

----
git push origin branch_name#将当前分支，推送到远端上指定分支

git push origin localbranch_name:remotebranch_name#推送本地指定分支，到远端上指定分支

git push origin :remotebranch_name # 删除远端指定分支

git push origin remotebranch_name --delete # 删除远程分支

git branch -dr branch_name # 删除本地和远程分支

