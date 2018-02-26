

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

![image](https://note.youdao.com/yws/public/resource/d8e9f6eaecd4e5a0be7f405b3380470a/xmlnote/01BAA31014DB40B1A704AF2216389EC5/1182)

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