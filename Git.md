# Alias
* set
   * git config --global alias.logg log --pretty=format:"%h %ad [%cn] | %s%d " --date=short --graph --stat --decorate=short
* get list
   * git config --list

# MERG
* git branch 
  * *sdcard
  * master
* git checkout master 
* git merge --no-ff sdcard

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

# Просмотр адреса к удаленного репозитория
git remote -v

# удаленный репозиторий (PUSH)
git push origin master

# удаленный репозиторий (PULL)
git pull