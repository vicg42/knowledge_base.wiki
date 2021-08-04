# Показать номера окон
* CTRL+B, q

# To get a list of the currently running sessions
* tmux ls
# Подключиться к сесси
* tmux attach-session -t 0
# Убить сессию
* tmux kill-session -t 0

# Одновременное выполнение команды в нескольких окнах (pans)
* разделить экран на 2 окна
  * CTRL+B, %
* в 1 окне mc -v ./test0.txt
* в 2 окне mc -v ./test1.txt
* далее включения синхронизации
  * CTRL+B, :
  * :setw synchronize-panes on
* делаем прокрутку вверх/низ стрелками
* далее включения синхронизации
  * CTRL+B, :
  * :setw synchronize-panes off

# TMUX Save/Restore session
* https://andrewjamesjohnson.com/restoring-tmux-sessions/
* usage:
   * Ctrl-b Ctrl-s : save session
   * Ctrl-b Ctrl-r : restore session

# TMUX Auto start
* mc -e ./profile
* add to end
[ -z "$TMUX"  ] && exec tmux


## Windows
* В строке состояния * отмечено текущее окно
* **ctrl + b + c** - create new window
   * **ctrl + b + ,** - rename window
   * **ctrl + b + w** - list current windows
   * **ctrl + b + p** - select privious window
   * **ctrl + b + n** - select next window
## Panes
* **ctrl + b + %** - split current window verticaly [у меня перенастроено на "|"]
* **ctrl + b + "** - split current window horzontal [у меня перенастроено на "-"]
* **ctrl + b + x** - kill current pane

## Sessions
* **ctrl + b + s** - Display an interactive session list
* **ctrl + b + (** - Switch to the previous session
* **ctrl + b + )** - Switch to the next session
* **ctrl + b + $** - rename sessions

## Option
* **ctrl + b + :** - переключение в командный режим
   * list-command
* **ctrl + b + ?** - список bind-key