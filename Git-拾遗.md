# 在包含子模块的项目上工作
现在我们有一份包含子模块的项目副本，我们将会同时在主项目和子模块项目上与队员协作。
## 拉取上游修改
在项目中使用子模块的最简模型，就是只使用子项目并不时地获取更新，而并不在你的检出中进行任何更改。 我们来看一个简单的例子。  
如果想要在子模块中查看新工作，可以进入到目录中运行 git fetch 与 git merge，合并上游分支来更新本地代码。  

     $ git fetch  
    From https://github.com/chaconinc/DbConnector  
       c3f01dc..d0354fc  master     -> origin/master  
    $ git merge origin/master  
    Updating c3f01dc..d0354fc  
    Fast-forward  
     scripts/connect.sh | 1 +  
     src/db.c           | 1 +  
     2 files changed, 2 insertions(+)  

如果你现在返回到主项目并运行 git diff --submodule，就会看到子模块被更新的同时获得了一个包含新添加提交的列表。 如果你不想每次运行 git diff 时都输入 --submodle，那么可以将diff.submodule 设置为 “log” 来将其作为默认行为。  

    $ git config --global diff.submodule log  
    $ git diff  
    Submodule DbConnector c3f01dc..d0354fc:  
      > more efficient db routine  
      > better connection routine  

如果在此时提交，那么你会将子模块锁定为其他人更新时的新代码。  
如果你不想在子目录中手动抓取与合并，那么还有种更容易的方式。 运行 git submodule update --remote，Git 将会进入子模块然后抓取并更新。
  
    $ git submodule update --remote DbConnector  
    remote: Counting objects: 4, done.  
    remote: Compressing objects: 100% (2/2), done.  
    remote: Total 4 (delta 2), reused 4 (delta 2)  
    Unpacking objects: 100% (4/4), done.  
    From https://github.com/chaconinc/DbConnector  
       3f19983..d0354fc  master     -> origin/master  
    Submodule path 'DbConnector': checked out 'd0354fc054692d3906c85c3af05ddce39a1c0644'  

此命令默认会假定你想要更新并检出子模块仓库的 master 分支。 不过你也可以设置为想要的其他分支。  
例如，你想要 DbConnector 子模块跟踪仓库的 “stable” 分支，那么…   

>Pasted from <https://git-scm.com/book/zh/v2/Git-%E5%B7%A5%E5%85%B7-%E5%AD%90%E6%A8%A1%E5%9D%97>   
