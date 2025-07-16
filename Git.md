## git restore
```
翻譯: 把 <哪些區域> 的 <哪些檔案> 還原到 <哪個版本> 
git restore <location> <file> <source> (參數位置可調換)

1. 還原哪些區域？
   · 暫存區 [--staged|-S]
   · 工作區 [--worktree|-W]
   · 工作區和暫存區 [--staged --worktree|-SW]
   · 省略則默認為工作區
   
2. 還原哪些檔案？ 
   · 多個檔案用空白間隔
   · 全部檔案用.表示
   
3. 還原到哪個版本？
   · [--source <commit>|-s <commit>] (commit可用名稱或SHA表示)
   · 若省略，默認值會因還原哪區而異：
   · 還原工作區，默認為暫存區
   · 還原暫存區 or 還原工作區和暫存區，默認為HEAD

舉例: 
git restore -S . -s 8f305a // 把暫存區的所有檔案還原到commit 8f305a
git restore . -s @~1

# 把加到暫存區的更動移除 (unstage files)
git restore -S <file>
等同 git reset <file>
(可假想成 undo `git add <file>`)
  
# Discard unstaged changes 把工作區的檔案還原成暫存區的樣子 (還原未暫存的更動)
git restore <file> 
等同 git checkout <file>

# 把暫存區版的檔案和工作區版的檔案 都還原到上次commit的狀態 
git restore -SW <file>
(可假想成 git reset --hard <file>) 
git rm -r --cached .
```