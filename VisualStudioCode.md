# https://medium.com/riow/vscode-show-full-path-in-title-bar-b0cb731b330
# Settings
* Editor: Render Whitespace - (all)
* Files: Trim Trailing Whitespace - on

# Keymap
* CTRL + ALT + U  - Change Case Commands
* CTRL + SHIFT + P  - Ввод команд для VS

# Используемые плагины
* Change-case (wmaurer) - (Change Case od worlds)
   * Выделяем слово
   * нажимаем CTRL+SHIFT+P набираем Change. Далее выбираем нужный тип изменений.
* Markdown Preview Enhanced
   * CTRL+k v
* DEBUG
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "SystemC-debug",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceRoot}/build/tpl",
            "args": [
                // "-i ../samples/dev/generated_data/...",
                // "--ai ../samples/dev/generated_data/black_frame.raw",
                "-i ../samples/dev/airoit/chessboard-16x10-320x240-gimp-gradient-main25-16b.raw",
                "--ai ../samples/dev/airoit/chessboard-16x10-320x240-gimp-gradient-main25-16b.raw",
                "-m ../samples/dev/airoit/dataDescription.toml",
                "-p ../samples/dev/airoit/pipelineSetting-roit.toml",
                // "-o ../build/results/pipline_out.raw",
                // "--ao ../build/results/result_sct.raw",
                "-o ../samples/dev/airoit/_result/pipline_out.raw",
                "--ao ../samples/dev/airoit/_result/result_sct.raw",
                "-t", //use this keys for show waveforms with gtkwave
                "-b airoit_scalerht", //airoit_firht firht firvt airoit_scalerht
                //---------------
                //debug printf
                //---------------
                "-v 1", //level of debug printf
                "-d airoit_scalerht", //module for debug printf
                // "-d airoit_firht", //module for debug printf
                "-f 0",
                "-f 2",
            ],
            "stopAtEntry": false,
            "cwd": "${workspaceRoot}/build/",
            "environment": [],
            "externalConsole": false,
            "MIMode": "gdb",
            "setupCommands": [
                {
                    "description": "Enable pretty-printing for gdb",
                    "text": "-enable-pretty-printing",
                    "ignoreFailures": true
                }
            ],
            // "preLaunchTask": "C/C++: gcc build active file",
            "miDebuggerPath": "/usr/bin/gdb"
        }
    ]
}
```
