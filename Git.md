
GIT: first-parent
     fast-forward

//---------------------------------------------------------------
&&&& 統計 tag patch 數
//---------------------------------------------------------------
# git log --oneline v3.18..m/master | tr '[:]/' ' ' | awk '{ print $2 }' | sort | uniq -ci

     212 android
      50 arm
      42 arm64

//---------------------------------------------------------------
//---------------------------------------------------------------
git xxx --help => show help

====================================
Working -> Staging -> Repository
      git add      git commit

=> submit
git status => 知道要放什麼 code
git add
git commit -m "xxx"

$ git commit --amend    剛提交，但你期望你輸入的是一條不同的信息？那麼鍵入

git push

====================================
=> show log
git log
git log filename => Check filename log
git log --stat =>
git log -p => 顯示詳細的 log (include diff)
git log -p # 將所有 log 和修改過得檔案內容列出
git log -p filename # 將此檔案的 commit log 和 修改檔案內容差異部份列出

git log -2
git log --de       => Print out the ref names of any commits that are shown
                      包含 HEAD, TAGS (refs/heads/, refs/tags/, refs/remotes)
git log --graph    => 將 branch graph 一起 show 出來

git log --all
git log --pretty=full
git log --pretty=fuller
git log --pretty=oneline => show one line

=> check path history (and list modifiction file)
git log --stat --  ./init

====================================
git show 31fc97ce79bc7d0adbeab6ea90c36df101b13afa
=> 描述 file and 修改的 summary, it show --stat <SHA1>

=> 看某個 changelist 的 file
git show 85cdf7d1ef6e8911be33d13fe539341bd7401497:mt8135/external/meta/ADC/meta_adc.c

=> 看某個 commt 的時間
git show -s --format="%ci" 9ca0d4909f35d014b04cc4a19a92be7f2b3aae7f

====================================
=> Diff 某兩個版本差別
git diff 85cdf7d1ef6e8911be33d13fe539341bd7401497:mt8135/external/meta/ADC/meta_adc.c aaad44c0dabd5049f713b8f675c264abbf7de92c:mt8135/external/meta/ADC/meta_adc.c

Working -> Staging -> Repository
git diff           => compare working directory and staging
git diff --cached  => compare staging area and repository
git diff HEAD      => comapre repository and working directory

git diff --summary sha1 sha2 => 新增或減少 file

git diff --stat sha1 sha2

====================================
=> 把某個 file reset 前某個版本
git reset aaad44c0dabd5049f713b8f675c264abbf7de92c meta_adc.c

=> 回到 commit 的上一版
git reset --hard HEAD^

====================================
=> Checkout 某個 branch
git checkout

====================================
// 取得 gerrit4 server alias name, ex. jungle
git remote -v 

====================================
對遠端的操作
git remote

git remote add name url => 僅建立一個引用

====================================
git rm

git cherry-pick => 只合併指定的 commit
git cherry-pick -x -s

git fetch + git merge = git pull

====================================
=> git am conflict 時
git am --reject xxx.patch

====================================
git revert

//---------------------------------------------------------------
&&&& Check recent modification
//---------------------------------------------------------------
git whatchanged --since="5/2/2018"

git log --since="yesterday"

git log --since="1 week ago" --until="yesterday"

//---------------------------------------------------------------
&&&& Find common base
//---------------------------------------------------------------
git merge-base - Find as good common ancestors as possible for a merge

//---------------------------------------------------------------
&&&& Don't change file permission
//---------------------------------------------------------------
git config --global core.filemode false

//---------------------------------------------------------------
&&&& tags
//---------------------------------------------------------------
顯示所有的 tag
git tag -l

git tag -a v1.4 -m 'my version 1.4'
	-a 就是標籤名稱，-m 代表該標籤說明

git push 並不會把標籤上傳到遠端，所以必須透過底下才行
	$ git push origin v1.5
	
git fetch --tags => update remote tag to local
	
			remote tag		local tag
git fetch origin refs/tags/mtk-audio-20150326-1:refs/tags/mtk-audio-20150326-1

git fetch ssh://mtk01538@mtksgt08:29418/kernel/mediatek refs/changes/79/22679/4 && git cherry-pick FETCH_HEAD

//---------------------------------------------------------------
&&&& format-patch
//---------------------------------------------------------------
Next time, use the git-format-patch -M option to send so only the changes have to be reviewed.

//---------------------------------------------------------------
&&&& submodule
//---------------------------------------------------------------
submodule information
=> .gitmodules

==> get submodule code
git submodule init
git submodule update

==> direct get submodule
git clone --recursive https://xxx

//---------------------------------------------------------------
&&&& squash commit, or edit commit comment
//---------------------------------------------------------------
git rebase -i <last_change_before_mine>

//---------------------------------------------------------------
&&& git rebase
//---------------------------------------------------------------
mywork 接在 origin 後面
$ git checkout mywork
$ git rebase origin

git push => push 到哪一個 branch, 那一個 branch 的 HEAD 就指到結果點

git rebase --onto <new base-commit> <current base-commit>

//---------------------------------------------------------------
&&&& git disable auto resolved conflict
//---------------------------------------------------------------
git config rerere.enabled false
=> rerere = reuse recorded resolution

//---------------------------------------------------------------
&&&& set worktree
//---------------------------------------------------------------
git --git-dir=./.git --work-tree=. checkout FETCH_HEAD

//---------------------------------------------------------------
&&&& refspec
//---------------------------------------------------------------
refs/tags
refs/heads

refs/for => push to gerrit
refs/changes => fetch from gerrit

//---------------------------------------------------------------
&&&& git 退回到某一點
//---------------------------------------------------------------
git reset 040553da281a5f265d8f672d94cfc15fceacf22f --hard
git push -f origin HEAD:refs/heads/dev-3.15

//---------------------------------------------------------------
//---------------------------------------------------------------
Repo: Repo是谷歌用Python?本?的?用git的一??本。主要是用?下?、管理Android?目的?件??
（也就是?Repo是用?管理?Git管理的一????的）

repo init -u xxx -b xxx
repo sync

repo init -u xxx -m xxx -b xxx

-m 選擇獲取 repository 中的某一個特定的 manifest 文件. 如果不指定, 就為 default.xml
-b 指定 branch

查看目前所在的分支：repo branch
Check 某個 branch/tag
  repo forall -c 'git checkout ALPS.JB6.TC6.AOSP.SP.p33.JUNGLE.V9'

repo help [command]

repo diff [project-list]
repo download target revision
repo start newbranchname
repo prune

#查看所有git狀態
repo forall -c “git status"

#所有git都切換至branch,名稱為"branch_abc"
repo forall -c “git checkout branch_abc"

#查看某個commit的資訊
repo forall -c git log –oneline | grep “commit name"

#上傳修改的部分(類似git push)
repo [–trace] upload

#初始設定repo
repo init -u ssh://@10.xx.xx.xx/opt/git/antares/android/manifest.git -b antares-xxxx –mirror

//---------------------------------------------------------------
&&&& report start
//---------------------------------------------------------------
cd src/private-overlays/overlay-oak-private/
repo start my_branch .
<make changes>
git commit ...
repo upload my_branch

//---------------------------------------------------------------
&&&& report start & git checkout
//---------------------------------------------------------------
repo start xxx .
git fetch http://mtk01538@gerrit.mediatek.inc:8080/kernel/mediatek refs/changes/09/39109/1 
git reset --hard FETCH_HEAD
repo upload . --noverify
 
//---------------------------------------------------------------
&&&& MTK GIT and VSB diff
//---------------------------------------------------------------
0.	Add public key and setting : http://172.21.77.88:8080/gerrit/
1.	sync jungle vsb’s latest code at first
2.	mkdir -p mtk_git/.repo
3.	cd mtk_git/.repo
4.	ln -s ../../<jungle vsb>/.repo/projects projects  ex.(my local , ln -s ../../jungle_aosp_1224/.repo/projects projects)
5.	cd ..
6.	/mtkoss/git/mtk_repo init -u ssh://mtk01538@172.21.77.88:29418/platform/manifest -b mediatek/trunk/kk.aosptc6 -m protect.xml    // internal git
7.	/mtkoss/git/mtk_repo sync -j8
8.	repo forall -c 'pwd ; git --no-pager diff HEAD amazon/vendorsupport/mt8135/kk-release ; echo -----------------------------------------------------------------' |tee diff.log   
8.1.	repo forall -c 'pwd ; git --no-pager diff HEAD amazon/vendorsupport/mt8135/kk-release --name-only ; echo -----------------------------------------------------------------' |tee diff_files.log

repo forall -c 'pwd ; git  diff --stat HEAD amazon/vendorsupport/mt8135/kk-release ; echo -----------------------------------------------------------------' |tee diff.log

//---------------------------------------------------------------
&&&& MTK internal GIT
//---------------------------------------------------------------
/mtkoss/git/mtk_repo init -u ssh://mtk01538@172.21.77.88:29418/platform/manifest -b mediatek/mp/kk.aosptc6.mp1pb.tc6sp -g YuSu_Group,no-restrict
/mtkoss/git/mtk_repo sync -j8

/mtkoss/git/mtk_repo init -u ssh://mtk01538@172.21.77.88:29418/platform/manifest -b mediatek/mp/kk.aosptc6.mp1pb.tc6sp.w1424 -g YuSu_Group,no-restrict

//---------------------------------------------------------------
//---------------------------------------------------------------
 git 優點:
高速, 實現簡單, 超強支援非線性開發, 完全分散式開發, 支援超大專案 (Linux, Android)

每次 commit 是一個 snapshot

git 資料夾主要子目錄包括
.git/objects: 所有物件, 包括 commit, tree, blob
.git/refs/heads: 所有 branch. Branch 僅是一個位址引用, 每個引用指向該 branch 中最後一次 commit 記錄
.git/refs/tags: 所有的 tags, 可以為某次提交打上 tags, 方便以後查看
.git/logs/HEAD: HEAD 的變化歷史
.git/logs/refs/heads: 除 master branch 外, 其他分支的 HEAD 變化歷史0

rebase 是局部小功能, merge 的理念是主體大功能
rebase 是臨時性合併

git remote 用法
=> 本地以 name/branch 的格式引用遠端分支
對遠端分支的操作不能像本地分支那樣任意移動 HEAD 位置, 任意合併等, 而必須依賴 remote 相關的命令進行有限的操作

git remote add name url => 僅建立一個引用
git fetch original

fetch => 會讓本地倉庫與遠端倉庫的內容保持一致
pull => 除了有 fetch 功能外, 會把新取出來的內容 merge 到本地

git 內容主要包括三個部份
1. 基本資訊如 submitter email, name
2. merge tool
3. gitignore setting

/etc/gitconfig => 全域設定, git config -system name value
~/.gitconfig: 適用現在使用者, git config --global name value
.git/config: 現在的工作倉庫, git config --local name value

HEAD => 當前工作區的基礎版本
master 

修改檔案 => 加入 stage (git add) => 提交( git commit )=> 繼續修改其他檔案

//---------------------------------------------------------------
//---------------------------------------------------------------
git config -l
git clone ssh://mtk01538@mtksgt04:29418/MTK_Test
git push

gitk => 圖形化介面

//---------------------------------------------------------------
    MTK GIT: 一開始 release 給 Jungle 的 MTK internal GIT server
//---------------------------------------------------------------
1.	Download the attached repoMtk file, save to your ~/bin, let it have executable permission.
$ mkdir ~/bin
$ chmod +x ~/bin/repoMtk
 
2.    Make a new directory to save the download
   $ mkdir mtk-git
 
3.    Use the saved repo to initialize
$ cd mtk-git

// JB
$ ~/bin/repoMtk init -u wcp2gitadm@git01.mediatek.com:jungle-aosp/platform/manifest -b ALPS.JB2.AOSP
(NOTICE: Must have “-b ALPS.JB2.AOSP”, otherwise repo sync will fail)
(You may be prompt to set git environment variables if first time use Git. Just follow the prompt message to set them.)

// KK
$ ~/bin/repoMtk init -u wcp2gitadm@git01.mediatek.com:jungle-aosp/platform/manifest -b ALPS.KK.AOSP
 
4.   Sync
$ repo sync

repo forall -c 'git checkout ALPS.JB6.TC6.AOSP.SP.p33.JUNGLE.V9'

########
=> 直接 checkout 某個 tag
~/bin/repoMtk init -u wcp2gitadm@git01.mediatek.com:jungle-aosp/platform/manifest -b ALPS.JB6.TC6.AOSP.SP.p33.JUNGLE.V9 
repo sync

//---------------------------------------------------------------
&&&& Jungle gerrit
//---------------------------------------------------------------
/mtkoss/git/mtk_repo init -u ssh://eddie.huang@gerrit4.labcollab.net:9418/vendorsupport/mtk/manifest -b vendorsupport/mt8135/kk-release
/mtkoss/git/mtk_repo sync

//---------------------------------------------------------------
&&&& Jungle change manifest
//---------------------------------------------------------------
repo init -u ssh://eddie.huang@gerrit4.labcollab.net:9418/vendorsupport/mtk/manifest -m restricted.xml -b vendorsupport/mt8135/kk-release

repo init -u ssh://eddie.huang@gerrit4.labcollab.net:9418/vendorsupport/mtk/manifest -m default.xml -b vendorsupport/mt8135/kk-release

//---------------------------------------------------------------
//---------------------------------------------------------------
請幫這些人開帳號，並請撰寫SOP協助同仁：
1.	開通帳號
2.	測試Jungle git/gerrit server (幫忙想一些scenario然後先寫好用法，比如我們是否能測試push code進Jungle的gerrit server，是否能測試互相擔任reviewer之類的)

Dear 各部門種子：

除了去試用Richard之前說的，MTK內部的GGHP server之外，等Toby提供SOP之後，也請去測試Jungle的server。
請儘量在兩週內Sep 18之前搞懂幾件事：
a.	git基本命令的使用方式和意義 (init, clone, add, commit, status, diff, branch, checkout, merge, rebase, 
    log, fetch pull, push, remote, tag)
b.	git add, git commit, git push的差異
c.	Android使用repo來管理多個git repository的觀念，以及repo的基本命令用法
d.	想像一些你在P4上常做的事，試著找出在git/gerrit/repo上面要怎麼做。

//---------------------------------------------------------------
//---------------------------------------------------------------
ssh eddie.huang@gerrit4.labcollab.net -p 9418

//---------------------------------------------------------------
&&&& VSB branch name
//---------------------------------------------------------------
In jb-mr1-release (MTK BSP) branch
In jb-release (AOSP) branch

//---------------------------------------------------------------------
//---------------------------------------------------------------------
sign off by

git commit --signoff
git commit -s

acked by

git commit --amend -s

//---------------------------------------------------------------------
//---------------------------------------------------------------------
 stage(index) => git add 後, 存放 index

 git push [remote-name] [branch-name]
 
 git checkout -- <filename> => 使用 HEAD 中最新內容換掉工作目錄中文件
 git checkout <commit> -- <file> => 更新某個 commit file
 
 Reset 應用
 Unstaging : 取消 Staged area 的更動：
$ git reset HEAD readme.txt
$ git reset HEAD

Working directory 改壞了，全部重來：
$ git reset --hard HEAD

Undo commit – 退回前一版，但不動 Working directory：
$ git reset HEAD^
$ git reset --soft HEAD^

//---------------------------------------------------------------------
&&&& git delete white space
//---------------------------------------------------------------------
So, for example, if we want to clean up all whitespace written by us, we can first revert all our changes by:

$ git diff --binary <Google’s ToT commit> HEAD | git apply -R

Then do apply our change again with “--whitespace=fix” option:

$ git diff --binary <Google’s ToT commit> HEAD | git apply --whitespace=fix

//---------------------------------------------------------------------
//---------------------------------------------------------------------
GIT_CONFIG_NOSYSTEM=1 HOME=/dev/null git

//---------------------------------------------------------------------
//---------------------------------------------------------------------
"repo upload -t"  will use your current branch name as the label on gerrit.

git branch -m oak-drm-tot
repo upload -cbr -t .

//---------------------------------------------------------------------
&&&& git add reviewer
//---------------------------------------------------------------------
git push cros HEAD:refs/for/chromeos-3.18%r=a@a.com,cc=b@o.com

//---------------------------------------------------------------------
&&&& Delete remote database
//---------------------------------------------------------------------
git push origin :mediatek/upstream_3.17-rc1

//---------------------------------------------------------------------
//---------------------------------------------------------------------
如ocs?通，我???您?要?明一下操作步?：
1.	Create new repos & branch (done)
2.	Clone alps/kernel-4.4 to local
3.	Create local branch
4.	Branch filter(rewrite local branch history)
Key command：git filter-branch -f --prune-empty --subdirectory-filter <folder_name>
5.	Add remote of new repo
6.	Push rewritten local branch to the new repo 

//---------------------------------------------------------------------
&&&& Missing change-id
//---------------------------------------------------------------------
Link git hook
In mediatek/kernel/.git/hooks folder, type
ln -s /mtkoss/git/hooks/wcp2/GGHP/commit-msg

//---------------------------------------------------------------------
//---------------------------------------------------------------------
repo forall -c 'git log --author=richard.sun@mediatek.com'
repo forall -c 'pwd; git whatchanged --since="5/2/2018"; echo -----------------------------------------------------------------'

