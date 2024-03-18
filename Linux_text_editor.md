# VI
* как выйти из программы?
  * нажимаем ESC затем
  * :wq - выход с сохранением изменений
  * :q! - выход без сохранением изменений
  * :q - выход
* i - режим вставки
* http://kryukov.biz/wiki/Vi

# MC
* mc -e <path to file>
   * Alt-n  show line number
   * Ctrl-s  syntax highlight
      * add syntax highlight for system verilog
          * whereis mc
          * edit <path to mc directory>/syntax/Syntax
          ```txt
          file ..\*\\.(?i:v|sv|vh|svh)$ Verilog\sDevice\sDescription
          ``` 
