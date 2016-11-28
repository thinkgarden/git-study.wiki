### git 仓库结构

![git 仓库结构](https://camo.githubusercontent.com/eacc3cd372cf72b9902a1ff40b3db89df00e7539/68747470733a2f2f7777772e61746c61737369616e2e636f6d2f6769742f696d616765732f7475746f7269616c732f616476616e6365642f726573657474696e672d636865636b696e672d6f75742d616e642d726576657274696e672f30312e737667)

Git仓库有三个主要组成——工作目录，缓存区和提交历史。这张图有助于理解每个命令到底产生了哪些影响。当你阅读的时候，牢记这张图。

Git 有三种状态，你的文件可能处于其中之一：已提交（committed）、已修改（modified）和已暂存（staged）。 已提交表示数据已经安全的保存在本地数据库中。 已修改表示修改了文件，但还没保存到数据库中。 已暂存表示对一个已修改文件的当前版本做了标记，使之包含在下次提交的快照中。

### 基本的 Git 工作流程

1.在工作目录中修改文件。

2.暂存文件，将文件的快照放入暂存区域。

3.提交更新，找到暂存区域的文件，将快照永久性存储到 Git 仓库目录。


### 本地文件变化

> There could be only three categories of files when we make local changes:
  Type 1. Staged Tracked files
  Type 2. Unstaged Tracked files

  Type 3. Unstaged UnTracked files a.k.a UnTracked files

- Staged - Those that are moved to staging area/ Added to index
- Tracked - modified files
- UnTracked - new files. Always unstaged. If staged, that means they are tracked.

### What each commands do:

1.git checkout . - Removes Unstaged Tracked files ONLY [Type 2]
2.git clean -f - Removes Unstaged UnTracked files ONLY [Type 3]
3.git reset --hard - Removes Staged Tracked and UnStaged Tracked files ONLY[Type 1, Type 2]
4.git stash -u - Removes all changes [Type 1, Type 2, Type 3]

所以可以用

```
git checkout .
git clean -f
```

清除本地未提交的changes

### 如何清除commited的change ？


### 如何清除push到远端服务器的提交？


