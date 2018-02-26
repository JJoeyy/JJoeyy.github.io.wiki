

工作区的状态，使用git status命令。<br>
如果git status告诉你有文件被修改过，用git diff可以查看修改内容

###### Git版本修改：
HEAD指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭，使用命令git reset --hard commit_id。<br>
场景1：当你改乱了工作区某个文件的内容，想直接丢弃工作区的修改时，用命令git checkout -- file。<br>git checkout其实是用版本库里的版本替换工作区的版本，无论工作区是修改还是删除，都可以“一键还原”。

场景2：当你不但改乱了工作区某个文件的内容，还添加到了暂存区时，想丢弃修改，分两步，第一步用命令git reset HEAD file，就回到了场景1，第二步按场景1操作。

场景3：已经提交了不合适的修改到版本库时，想要撤销本次提交，参考版本回退，不过前提是没有推送到远程库。

穿梭前，用git log可以查看提交历史，以便确定要回退到哪个版本。

要重返未来，用git reflog查看命令历史，以便确定要回到未来的哪个版本。

要从版本库中删除该文件，那就用命令git rm删掉，并且git commit

###### 工作区和缓存区：

![image](https://note.youdao.com/yws/public/resource/d8e9f6eaecd4e5a0be7f405b3380470a/xmlnote/694700B1119740A0BCD8C7EFAB581F36/1196)

Git跟踪并管理的是修改，而非文件。
###### Git远程库：
关联一个远程库，使用命令git remote add origin git@server-name:path/repo-name.git；

关联后，使用命令git push -u origin master第一次推送master分支的所有内容；

此后，每次本地提交后，只要有必要，就可以使用命令git push origin master推送最新修改；

###### Git远程库git clone，https和ssh区别：
GitHub给出的地址不止一个，实际上，Git支持多种协议，默认的git://使用ssh，但也可以使用https等其他协议。

使用https除了速度慢以外，还有个最大的麻烦是每次推送都必须输入口令，但是在某些只开放http端口的公司内部就无法使用ssh协议而只能用https

克隆一个仓库，首先必须知道仓库的地址，然后使用git clone命令克隆。

Git支持多种协议，包括https，但通过ssh支持的原生git协议速度最快。

###### Git鼓励大量使用分支：
查看分支: git branch

创建分支 git branch <name>

切换分支 git checkout <name>

创建+切换分支 git checkout -b <name>

合并某分支到当前分支 git merge <name>

删除分支 git branch -d <name>

git log --graph命令可以看到分支合并图。

合并分支时，加上--no-ff参数就可以用普通模式合并，合并后的历史有分支，能看出来曾经做过合并，而fast forward合并就看不出来曾经做过合并。

修复bug时，我们会通过创建新的bug分支进行修复，然后合并，最后删除；<br>
当手头工作没有完成时，先把工作现场git stash一下，然后去修复bug，修复后，再git stash pop，回到工作现场。

创建远程origin的dev分支到本地: $ git checkout -b dev origin/dev

###### 多人协作
多人协作的工作模式通常是这样：

1. 首先，可以试图用git push origin branch-name推送自己的修改；
 
2. 如果推送失败，则因为远程分支比你的本地更新，需要先用git pull试图合并；
 
3. 如果合并有冲突，则解决冲突，并在本地提交；

4. 没有冲突或者解决掉冲突后，再用git push origin branch-name推送就能成功！

如果git pull提示“no tracking information”，则说明本地分支和远程分支的链接关系没有创建，用命令git branch --set-upstream branch-name origin/branch-name。

查看远程库信息，使用git remote -v；

本地新建的分支如果不推送到远程，对其他人就是不可见的；

从本地推送分支，使用git push origin branch-name，如果推送失败，先用git pull抓取远程的新提交；

在本地创建和远程分支对应的分支，使用git checkout -b branch-name origin/branch-name，本地和远程分支的名称最好一致；

建立本地分支和远程分支的关联，使用git branch --set-upstream branch-name origin/branch-name；

从远程抓取分支，使用git pull，如果有冲突，要先处理冲突。

###### 标签

创建标签 git tag <name>

创建带有说明的标签，用-a指定标签名，-m指定说明文字：<br>
$ git tag -a v0.1 -m "version 0.1 released" 3628164

命令git push origin <tagname>可以推送一个本地标签；

命令git push origin --tags可以推送全部未推送过的本地标签；

命令git tag -d <tagname>可以删除一个本地标签；

命令git push origin :refs/tags/<tagname>可以删除一个远程标签。