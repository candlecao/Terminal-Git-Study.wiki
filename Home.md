# Welcome to the Terminal-Git-Study wiki!(GitHub Study/Learn)<br>
`cat`: short for concatenate<br>
`cd`: change directory<br>
> `cd ..`: to the parent directory

`ls`: show the files underneath
> `ls -a`: show all, even the hidden

`man` <a command of bash>: introduce the use of that command

`open -t`nameOfFile&suffix："-t" means to open with a default text editor<br>
`touch`&`madir`: touch主要用于创建空文件或者修改文件时间戳，而mkdir用于创建目录 

`git init`: to initialize the current dir as a git repository git init命令用于将当前目录初始化为一个新的Git仓库。执行这个命令后，Git会在当前目录中创建一个名为.git的子目录，这个子目录包含了初始化仓库所需的所有元数据。初始化后的目录称为Git仓库的工作目录，您可以在其中开始跟踪文件的变更、提交更新等<br>
`git add` path(or file) another_path(or another file)
> `git add .`: tell Git to take the current state of all the files in the current directory (and any subdirectories) and prepare to record that state in your next commit<br>
> **stage** the changes in the dir/in the corresponding path(s)

`git commit -m`"Commit message"` -m `"further description"<br>
`git clone`urlOfTheFork: down the online fork to local dir<br>
> u can also clone from SSH

`git fetch`: make sure my local copy is updated with my fork on git hub 
`git log`<br>
`git push`: for git hub<br>
> `git push -u origin`NameOfTheBranch
>> 1. then, the push request is synchronized with your online fork(after updating)！
>> 2. then, click on the green "Compare & pull request" button
>> 3. ...green "Creat pull request" button

`git pull`: for git hub<br>
`git reset --hard`<br>
`git branch`
> 1. it lists all the branches i have<br>
> 2. primarily, it prompts: * main. Just tell us the current branch like where we r<br>
>> * means i am currently on the main branch
> 3. recall: `git init` created the 1st branch<br>

`git branch`branch-name<br>
`git checkout`branch-name<br>
`git checkout -b`branch-name = `git branch `branch-name; `git checkout `branch-name<br>
`git diff`: compare the current branch/commit and the last...
> If you just run git diff, it will highlight all the current changes that are untracked. But you can also run things like git some-branch another-branch or git commit-id another-commit-id to compare the differences between different branches/commits/etc.

`git merge`branch-name<br> 
`pip show`the_name_of_a_package: check a package if it is installed 

How to quit an ongoing/internal status and return to the interactive status?<br>
(1)`control+c`: stop an ongoing program and quit(interrupt a process)<br>
(2)press `:` and input `q`<br>

## Others
`.`: current dir<br>
`..`: parent dir; a link to the parent dir<br>
`:wq`: when u enter a "vi" and u want to quit
## Other ShortCuts
Command + Shift + Period (.)--to show the hidden files
## How to turn a dir into a git dir?
1. `git status`
to check if some dir is git repository
2. `git init`(see above)
## How to turn off a git dir(disassociate a dir from the corresponding GitHub repository)?
1. `cd` to the target dir
2. execute `rm -rf .git` to remove the hidden .git directory and all of its contents
***
As to SSH:<br>
Please in dir:/Users/caojunjun/.ssh<br>
.ssh is a hidden folder, in which there r my private_key--id_rsa and public_key--id_rsa.pub<br>
U can run `cat` private Or public key to show them<br>
Never share others with your private key<br>