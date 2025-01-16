# почистить локальный репозиторий от осиротевших веток

git remote prune origin

# Решение конфликта
```bash
 * branch              debug-gpu-and-fctrl -> FETCH_HEAD
hint: You have divergent branches and need to specify how to reconcile them.
hint: You can do so by running one of the following commands sometime before
hint: your next pull:
hint: 
hint:   git config pull.rebase false  # merge (the default strategy)
hint:   git config pull.rebase true   # rebase
hint:   git config pull.ff only       # fast-forward only
hint: 
hint: You can replace "git config" with "git config --global" to set a default
hint: preference for all repositories. You can also pass --rebase, --no-rebase,
hint: or --ff-only on the command line to override the configured default per
hint: invocation.
fatal: Need to specify how to reconcile divergent branches.

user@DESKTOP-4HR43AK:~/test/module/fpga/prj/protoboard$ git pull origin debug-gpu-and-fctrl --rebase
```


# клонирование репозитория с определенным SSH ключем
* https://ralphjsmit.com/git-custom-ssh-key
* example:
   * git clone --config core.sshCommand="ssh -i /home/v.halavachenka/work/vicg42-github/_ssh_key/github_ssh_id_rsa" git@github.com:vicg42/pyuvm-test.git

# Создание ветки и переключение на неё
* git checkout -b <branch_name>

# Rename branch
* `git branch -m <oldBranchName> <newBranchName>`
* `git push origin :<oldBranchName>`
* `git push --set-upstream origin <newBranchName>`

* If you are on the branch you want to rename:
* git branch -m new-name

* If you are on a different branch:
* git branch -m old-name new-name

* Delete the old-name remote branch and push the new-name local branch:
* git push origin :old-name new-name

* Reset the upstream branch for the new-name local branch:
* Switch to the branch and then:
* git push origin -u new-name

# Git config
* git config --list
* git config --global user.name "v.golovachenko"
* git config --global user.email "v.golovachenko@sparklab.by"
# Repo
* https://source.android.com/setup/develop

# git log aliases
log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all --stat

# My Git config (work)
```
git config --global user.name "v.halavachenka"
git config --global user.email "???"
git config --global alias.logg "log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all --stat"
```

# My Git config (github)
```
git config --global user.name "vicg42"
git config --global user.email "vicg42@gmail.com"
git config --global alias.logg "log --graph --abbrev-commit --decorate --date=relative --format=format:'%C(bold blue)%h%C(reset) - %C(bold green)(%ar)%C(reset) %C(white)%s%C(reset) %C(dim white)- %an%C(reset)%C(bold yellow)%d%C(reset)' --all --stat"
```


# TAG
* добавить tag
  * git tag -a <tag_name> -m "my version 1.4"
  * git push origin <tag_name>
* удалить tag
  * git tag --delete <tag_name>
  * git push --delete origin <tag_name>
* более подробно о git tag (https://devconnected.com/how-to-delete-local-and-remote-tags-on-git/)

# Закоммитить только сообщение
git commit --allow-empty -m "build-20200629141234"

# "git status" without untracked files
* git status -uno

# Показать все файлы находящиеся под контроллем git
* git ls-tree -r master --name-only

# MERG
* git branch 
  * *sdcard
  * master
* git checkout master (переключиться на ветку, в которую вы хотите мержить) 
* git merge --no-ff sdcard  (мержим ветку sdcard в master) 

# Показать всю историю файла (включая историю переименований).
* git log --follow -p -- <файл>

# Показать всю историю
* git log --all --graph

# commit всего измененного
* git commit -a -m "некая запись"

# добавить все изменения
* git add .

# отменить все изменения
* git checkout .

# перенести файл в другой каталог
git mv file.txt new_dir/txt

# удалить файл
git rm file.txt

# удалить каталог
git rm -r tmp_files

# удаленный репозиторий
* Просмотр адреса: git remote -v
* git push origin master
* git pull origin
* добавление удаленного репозитория: git remote add [remote-name] https://github.com/paulboone/ticgit
* Получение изменений из удалённого репозитория: git fetch [remote-name]
* remote branch delete
```bash
git push origin -d gpu-copy-sprite-from-mcu-cb
```

# Список веток
git show-branch -a --list
