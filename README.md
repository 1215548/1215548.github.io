# E的工具箱

1215548.github.io：墨水屏取模与控制台、简历编辑器。

## 部署地址

- [Cloudflare Workers](https://e.sea-rock.workers.dev)
- [Vercel](https://eoex.vercel.app/)
- [GitHub Pages](https://1215548.github.io/)

## 工具导航

- 墨水屏工具：`elink/bluefy_BWR_v1.html`、`elink/bluefy_v3.html`、`elink/ds9.html`、`elink/BWR-Eink.html`
- 简历工具：`resume/r14-muse-jsonsave.html`

---

# Git 问题与解决方案

本节整理自 2026-11-27 的实际操作问答，以本仓库 `1215548.github.io`（分支 `master`）为例。

## 一、基础流程：改完怎么提交

文件改完都要走三步，缺一不可：

```bash
git add index.html        # 1. 把改动放进暂存区
git commit -m "说明"      # 2. 存成一次本地提交
git push                  # 3. 推到 GitHub 上
```

- 只 `commit` 不 `add`：改动还在工作区，提交是空的。
- 只 `commit` 不 `push`：改动只在本地，网上看不到。
- 已跟踪的文件可用一步完成：`git commit -am "说明"`；新文件必须先 `add`，`-a` 不管用。

## 二、同步：先拉后改，推不上去怎么办

### 1. `push` 被拒：`[rejected] master -> master (fetch first)`

原因：本地落后于远程，远程有本地没有的新提交，Git 不允许直接覆盖。

先拉下来，再推：

```bash
git pull origin master
git push
```

想历史干净一点，用：

```bash
git pull --rebase origin master
git push
```

### 2. 动手改之前先同步

`push` 能成功只有两种状态：

1. 本地 = 远程：本地就是最新提交，改完直接推。
2. 本地领先远程：本地已包含远程最新提交，又多了自己的新提交。

第三种状态会失败：本地落后 + 各自有新提交，两边分叉。

习惯：**动手改之前先 `git pull`，保证本地已同步到最新**，改完尽快 `commit` + `push`。

### 3. 怎么看本地领先还是落后

```bash
git fetch origin
git status
```

`fetch` 只下载远程信息，不改你的文件，很安全。`status` 会直接说：

- `up to date`：已同步
- `ahead of 'origin/master' by 1 commit`：本地领先 1 个提交
- `behind by 2 commits`：本地落后 2 个提交
- `have diverged`：两边分叉了，各有新提交

看具体差了哪些提交：

```bash
git log --oneline HEAD..origin/master     # 远程多出来的
git log --oneline origin/master..HEAD     # 本地多出来的
```

### 4. 改一半才发现忘了 `pull`，怎么抢救

还没 `commit`，改动还在工作区：

```bash
git stash
git pull origin master
git stash pop
git push
```

也可以一步到位：

```bash
git pull --rebase --autostash origin master
```

已经 `commit` 了：

```bash
git pull --rebase origin master
# 有冲突：解决后 git add，再 git rebase --continue
git push
```

不用重改，`stash` + `pull` 就能救回来。

## 三、冲突：整段改了为什么会冲突

### 1. 冲突是怎么产生的

Git 合并是按行、三方比对的：共同祖先、你的版、远程的版。

- 只有一边改了某行：自动合，没问题。
- 两边改了不同行：也能自动合。
- 两边改了同一行、同一段：Git 停下来报冲突，等你选。

本次实例：共同祖先是 `163bbf4` 旧版简单页面，本地把整段 `<style>` 和 `<body>` 重写成科技风，远程在 `82b5ee0` / `22fa654` 也把整段重写成卡片 + 搜索 + 简历工具版，两边改的是同一段，所以整段冲突。

不是“重写就失败”：提交本身没失败，失败的是 `push`（远程比你新）和后来的 `pull` 合并。

### 2. 冲突长什么样，怎么解决

打开 `index.html`，找到冲突标记：

```
<<<<<<< HEAD
本地的版本
=======
远程的版本
>>>>>>> origin/master
```

上段是本地版，下段是远程版。想要哪段留哪段，把 `<<<<<<<`、`=======`、`>>>>>>>` 三行都删掉，保存。

```bash
notepad index.html   # Git Bash 里用记事本打开
code index.html      # 有 VS Code 的话用这个更好找冲突行
```

别用 `start index.html`，那是浏览器打开，没法改。

解决后提交合并结果：

```bash
git add index.html
git commit -m "解决 index.html 合并冲突"
git push
```

整份直接保留本地版，不用逐行挑：

```bash
git checkout --ours index.html
git add index.html
git commit -m "解决冲突，保留本地版"
git push
```

注意：`--ours` 会丢掉远程对这个文件的改动。本次不要直接用它，远程有搜索框、简历工具、`elink/` 路径修复，正确做法是**留着远程的结构，只把科技风样式套上去**（已合并版见本次交付的 `index.html`）。

### 3. 合并提交有两个父提交

`7f60fb9` 是 `git pull` 合并时生成的合并提交，有 2 个父提交：

- 第 1 个 `35fe03c`：本地提交，基于旧版做的科技风
- 第 2 个 `22fa654`：远程提交，E的工具箱版

普通提交只有 1 个父提交，第一个提交是 0 个，有 2 个的就是合并提交。

在 GitHub 上看：仓库 → **Commits** → 点进 `7f60fb9`，上方显示 `2 parents 35fe03c + 22fa654`，点任意一个哈希就能看那个提交的改动。直接改网址也行：

```
https://github.com/1215548/1215548.github.io/commit/35fe03c
https://github.com/1215548/1215548.github.io/commit/22fa654
https://github.com/1215548/1215548.github.io/commit/7f60fb9
```

本地看：

```bash
git show 35fe03c
git show 22fa654
git log --graph --oneline -5
```

## 四、查看历史与图示

### 1. `git log --graph` 看的是本地还是远程

本地的。`git log` 从来不联网，只读本地仓库里已有的提交。没 `fetch` 过，远程的新提交根本看不到。

```bash
git log --graph --oneline -10        # 只看当前本地分支
git log --graph --oneline --all -10   # 同时看本地 + 远程跟踪分支
git log --graph --oneline origin/master -10  # 只看远程那条
```

顺序是：先 `git fetch origin` 更新本地的 `origin/master`，再 `git log --graph --all`，才能看到远程最新的样子。

### 2. 图怎么看，红线绿线是什么

从上往下看，上面最新，下面最旧。`*` 是一个提交，`|` 是一条线在往下走，`|/` 是两条线汇到一起。

```
* 7f60fb9 (origin/master)   ← 合并提交，远程最新
| * 22fa654
| * 2a94395
| * 82b5ee0
| * 35fe03c (HEAD -> master) ← 本地现在的位置
|/
* 163bbf4                   ← 两条线的共同祖先
```

颜色不能用来认本地还是远程。Git 给每条线轮换上色，线一合并颜色就可能换，同一颜色在不同行也可能代表不同线。在本次截图里，`22fa654`、`2a94395`、`82b5ee0` 这三个的 `*` 就是绿色的，和 `35fe03c` 在同一列，先后画出来，不要把它们理解成“红色那条线”。

认分支要看标签和父子关系，不是颜色：

- 一条链：`82b5ee0` → `2a94395` → `22fa654`，这是远程那条线。
- 另一条链：只有 `35fe03c`，这是本地 `master`（`HEAD -> master`）。
- 两条链都从 `163bbf4` 分叉，在 `7f60fb9` 这个合并提交处合回一起。

左边的竖线 `|` 只是另一条线在“等着”，不是某条分支本身。

### 3. `HEAD -> master` 与 `origin/master`

- `HEAD -> master`：本地。你现在就在本地 `master` 分支上，`HEAD` 是“当前所在位置”的指针。
- `origin/master`：远程的本地快照。上次 `fetch` 时远程 `master` 停在的位置，存在你本地，不是实时远程。

`->` 本身不是“本地”的意思，只是“指向”。看箭头后面的名字：不带 `origin/` 的是本地分支，带 `origin/` 的是远程跟踪分支。

例如 `7f60fb9 (HEAD -> master, origin/master, origin/HEAD)` 的意思是：这个提交同时被三个指针指着，本地和远程是同步的。

### 4. 在 GitHub 上看所有提交哈希

仓库首页 → 点右上角 **20 Commits**（文件列表上方那条栏的最右边，`7f60fb9 · 39 minutes ago` 后面），跳到：

```
https://github.com/1215548/1215548.github.io/commits/master
```

每一行就是一次提交，右边是短哈希（7 位）。点进提交页面，上方就是完整 40 位哈希，旁边有复制图标。

一次看全部完整哈希，用本地命令更快：

```bash
git log --format="%H %s"
```

## 五、提交哈希、标签与回退

### 1. `22fa654` 这种叫什么

叫**提交哈希**（`commit hash`），也叫提交 ID。`22fa654` 是缩写，只取了前 7 位，完整的是 40 位：

```
22fa654f01eb95e72652b5caeff95fa2af819365
```

每个提交都有唯一哈希，相当于提交的身份证号。从图论上讲，每个提交也是提交历史这张有向无环图里的一个节点，但平时都说提交哈希 / 提交 ID。

```bash
git show 22fa654
git log --oneline 22fa654
```

### 2. 提交失败也会生成哈希吗

分两种“失败”：

- `git commit` 本身失败（没改动、冲突没解决、钩子没过）：不会生成哈希，提交根本没创建。
- `git commit` 成功，`git push` 失败：哈希已经生成了，提交存在本地，`push` 被拒也不会删掉它。

`35fe03c` 出现在 `log` 里，就说明它的 `commit` 成功了。

### 3. 说明一样，是不是提交了两次一样的东西

不一定。说明只是标题，哈希是按内容、父提交、时间、说明一起算的。先确认各改了什么：

```bash
git show --stat 35fe03c
git show --stat 7f60fb9
git diff 35fe03c..7f60fb9 --stat
```

- 第二次改了样式部分：正常递进，留着就行。
- 第二次什么都没改、或和第一次完全一样：才是真重复。

真重复又已推上去，两种处理：不管它（网站只看最新文件，历史多一次不影响使用）；或用变基合成一次再强制推（改写远程历史，只有自己用才能这么干）。

### 4. `git log --oneline -3` 与 `git reset --hard HEAD~1`

```bash
git log --oneline -3
git reset --hard HEAD~1
```

- `git log --oneline -3`：看最近 3 次提交，每次一行，短哈希 + 提交说明。先看一眼，确认要回退到哪一个。
- `git reset --hard HEAD~1`：把当前分支退回到上一次提交。`HEAD` 是当前提交，`~1` 是往上 1 代，`--hard` 是工作区和暂存区也一起回到那个提交，改动全部丢掉。

常见错误：`git reset --hard HEAD ~1`（中间有空格）会报 `fatal: Cannot do hard reset with paths`。`HEAD~1` 必须连写，不能拆开。

不用 `HEAD`，直接用提交哈希也行，而且更明确：

```bash
git reset --hard 2a94395
git reset --hard 22fa654f01eb95e72652b5caeff95fa2af819365
```

`HEAD~1` 依赖现在的位置，跑两次就又往上退一次；哈希写死不动，想退到哪次就写哪次。

### 5. 本地提交后退回上一次，远程不动

可以，`reset` 只动本地的 HEAD 指针，不碰远程。还没 `push` 时：

```bash
git log --oneline -3
git reset --soft HEAD~1   # 只撤提交，改动留在暂存区
git reset HEAD~1          # 改动留在工作区，不暂存
git reset --hard HEAD~1   # 改动也一起丢掉，彻底回到上一次，慎用
```

已经推过了，本地和远程是同一个最新提交，想让本地回到上一次、远程保持最新，只动本地，别 `push`：

```bash
git reset --hard HEAD~1
```

退完 `git status` 会显示本地落后远程 1 个提交。注意：退完别 `push`，下次 `git pull` 又会把本地拉回最新。

只是临时想看旧版，更安全的做法是另开分支，不用 `reset`：

```bash
git checkout -b old-version HEAD~1
git checkout master   # 看完切回来
```

万一退错了，用 `git reflog` 能找到刚才那个提交的哈希，再 `reset` 回去。

### 6. 想让远程也回退

本地已退到目标提交后，强制推：

```bash
git push --force-with-lease origin master
```

`--force-with-lease` 比 `-f` 安全：先检查远程没被人新推过，没变才强制覆盖。

后果：远程那几条提交就没了。本次若把远程退到 `35fe03c`，会丢掉搜索框、简历工具、`elink/` 路径修复，网站回到旧版简单页面，4 个链接还是根目录的，点开会 404。先想清楚再推。

### 7. 只想内容回到旧版、但不想丢历史：用 `revert`

`revert` 不是删提交，是再加一个反向提交，把内容改回去：

```bash
git revert 35fe03c
git push
```

执行完历史变成：

```
abc1234  Revert "35fe03c"   ← 新提交，内容 = 撤销 35fe03c 的改动
35fe03c  科技风测试        ← 还在，没删
22fa654  E的工具箱
```

网站内容回到了旧版，但 `35fe03c` 还在记录里。对比 `reset --hard` + 强制推：`reset` 是把提交从历史里抹掉，`revert` 是什么都不抹，只是多加一个“反着改”的提交，正常 `push` 就行。

撤销合并提交 `7f60fb9` 时要多加 `-m 1`，告诉 Git 以第 1 个父提交 `35fe03c` 为主线：

```bash
git revert -m 1 7f60fb9
git push
```

## 六、标签（Tag）与 Release

### 1. `git tag` 后面只能接 `v1.0.0` 吗

不是，`v1.0.0` 只是约定俗成的语义化版本写法。标签名可以是任意名字，只要不重名、不用特殊字符：

```bash
git tag v1
git tag 20261127
git tag tech-style
git tag first-release
```

正式发版建议用 `v1.0.0`，别人一眼就知道是第几个正式版；平时自己打标记，随便起个能看懂的名字就行。

### 2. 打标签与推标签

```bash
git tag -a v1.0.0 -m "E的工具箱 科技风版"
git push origin v1.0.0
```

第二条不要写成 `git push origin -a v1.0.0 -m "..."`，`-a` 和 `-m` 是打标签时用的，`push` 只负责把标签推上去。

标签名是什么，`push` 就接什么：

```bash
git tag -a dfddf -m "ddfd"
git push origin dfddf
```

一次推全部标签：

```bash
git push origin --tags
```

### 3. 推标签名写错了会怎么样

没事，推不出去，远程也不会变。Git 先在本地找这个标签，找不到就报错退出：

```
error: src refspec dfddg does not match any
error: failed to push some refs to 'https://github.com/1215548/1215548.github.io.git'
```

查一下本地有哪些标签，再复制正确的名字重推：

```bash
git tag -l
git push origin dfddf
```

例外：打错的名字恰好也是另一个已有的标签或分支名，Git 就会把那个推上去，推之前用 `git tag -l` 对一下最保险。

### 4. `git push` 后一定要加 `origin` 吗

推分支可以省，推标签不能省。

- 推分支：`master` 已绑定上游 `origin/master`，`git push` 一个词就够了。
- 推标签：标签没有绑定上游，`git push` 一个词根本不会推标签，必须写清楚：`git push origin v1.0.0` 或 `git push --tags`。

分支第一次推、还没绑定上游时，`git push` 会报错，让你先跑 `git push --set-upstream origin master`，绑一次之后就能只打 `git push` 了。

### 5. 标签的 `-m` 会生成新哈希吗

`-m` 不生成提交哈希。分两种标签：

- 轻量标签 `git tag v1.0.0`：只是一个指向提交的指针，没有自己的哈希。
- 附注标签 `git tag -a v1.0.0 -m "..."`：会多创建一个标签对象，这个对象自己有一个哈希，和提交的哈希不一样，内容里包括 `-m` 写的那句说明、打标签的人和时间。改一下 `-m`，标签对象的哈希也会变，但它指向的提交哈希不变。

`git push origin v1.0.0` 只是把已建好的标签传上去，不会再生成新哈希。

### 6. Release 怎么弄

Release 是给当前代码打一个版本号快照，比如 `v1.0.0`，方便以后找回这个版本、下载打包好的 zip。对 GitHub Pages 网站不是必需的，网站靠 `master` 分支部署。

页面操作：仓库右侧 **Releases** → **Create a new release** → **Choose a tag** 输入 `v1.0.0`，选 `Create new tag` → **Target** 选 `master` → **Release title** 写名字 → 写改动说明 → **Publish release**。

命令行：

```bash
git tag v1.0.0
git push origin v1.0.0
```

然后再去页面点 `Create a new release`，选刚才那个标签就行。

## 七、README 与 Markdown 链接

### 1. `README.md` 一定要大写吗

不用，大写只是约定。`readme.md`、`Readme.md`、`README.md`，GitHub 都会认，都会在仓库首页下面渲染出来。扩展名 `.md` 才比较重要，有它才会按 Markdown 渲染。

### 2. 只有根目录的 README 才会在 GitHub 上显示吗

主页那个只认根目录的，但不是只有根目录的才显示。规则是：**打开哪个目录，GitHub 就显示那个目录下的 README**。根目录的管整个项目，子目录（比如 `elink/README.md`）点进那个文件夹时也会显示它自己的说明。

### 3. Markdown 链接怎么写

`[显示文字](网址)`：

```markdown
- [Cloudflare Workers](https://e.sea-rock.workers.dev)
- [Vercel](https://eoex.vercel.app/)
```

第一个网址要补上 `https://`，只写 `e.sea-rock.workers.dev` 的话，GitHub 认不出来，不会变成超链接。

## 八、常用命令速查

```bash
git status
git fetch origin
git pull origin master
git pull --rebase origin master
git add <文件>
git commit -m "说明"
git push
git push origin <标签名>
git log --oneline -5
git log --graph --oneline --all -10
git show <提交哈希>
git diff <提交A>..<提交B> --stat
git stash
git stash pop
git reset --soft HEAD~1
git reset --hard HEAD~1
git reset --hard <提交哈希>
git revert <提交哈希>
git revert -m 1 <合并提交哈希>
git tag -l
git tag -a v1.0.0 -m "说明"
git push origin v1.0.0
git remote -v
```

`origin` 是远程仓库的别名，克隆时 Git 自动把源仓库 `https://github.com/1215548/1215548.github.io.git` 记成 `origin`。查它指向哪：`git remote -v`。
