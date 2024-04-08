# Shortcut
* Ctrl + ` : To Focus on Integrated Terminal
* Ctrl + 0 : To Focus on Explorer
* Ctrl + 1 : To Focus on Editor (If editor-2 command would be ctrl+2)
* Ctrl + Alt + PageUp : Terminal: scroll up
* Ctrl + Alt + PageDown : Terminal: scroll down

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
* DEBUG настройка (./vscode/launch.json)
```
{
    // Use IntelliSense to learn about possible attributes.
    // Hover to view descriptions of existing attributes.
    // For more information, visit: https://go.microsoft.com/fwlink/?linkid=830387
    "version": "0.2.0",
    "configurations": [
        {
            "name": "gcc - Build and debug active file",
            "type": "cppdbg",
            "request": "launch",
            "program": "${workspaceRoot}/build/tpl",
            "args": [
                // "-i ../samples/dev/generated_data/...",
                // "--ai ../samples/dev/generated_data/015_640x480_RAW_16BIT_128.raw",
                // "-i ../samples/dev/airoit/chessboard-16x10-320x240-gimp-gradient-main25-16b.raw",
                // "--ai ../samples/dev/airoit/chessboard-16x10-320x240-gimp-gradient-main25-16b.raw",
                // "-i ../samples/dev/airoit/city-640x480-16b.raw",
                // "--ai ../samples/dev/airoit/city-640x480-16b.raw",
                // "-i ../samples/dev/roi_scaler/city-640x480-16b.raw",
                // "--ai ../samples/dev/roi_scaler/city-640x480-16b.raw",
                // "-i ../samples/dev/roi_scaler/10x10-gimp-gradient-16b.raw",
                // "--ai ../samples/dev/roi_scaler/10x10-gimp-gradient-16b.raw",
                // "-m ../samples/dev/roi_scaler/dataDescription.toml",
                // "-p ../samples/dev/roi_scaler/pipelineSetting.toml",
                // "-o ../test/roi_scaler/pipline_out.raw",
                // "--ao ../test/roi_scaler/result_sct.raw",
                // "-i ../test/roi_scaler/city-640x480-16b.raw",
                // "--ai ../test/roi_scaler/city-640x480-16b.raw",
                // "-m ../test/roi_scaler/cfg_dataDescription.toml",
                // "-p ../test/roi_scaler/city-640x480-16b-scale0.69-systemc-model.toml",
                // "-o ../test/roi_scaler/pipline_out.raw",
                // "--ao ../test/roi_scaler/result_sct.raw",
                // "-v 1",
                // "-d roi_scalerht",
                // "-d roi_scalervt",
                // "-t",
                // "-b roi_scalerht",
                // // "-b roi_scalervt",

                "-i ../samples/dev/roi_binning/10x10-gimp-gradient-16b.raw",
                "--ai ../samples/dev/roi_binning/10x10-gimp-gradient-16b.raw",
                "-m ../samples/dev/roi_binning/dataDescription.toml",
                "-p ../samples/dev/roi_binning/pipelineSetting.toml",
                "-o ../test/roi_binning/pipline_out.raw",
                "--ao ../test/roi_binning/result_sct.raw",
                "-v 1",
                "-d roi_binningt",
                "-t",
                "-b roi_binningt",


                "-f 0",
                "-f 6",
            ],
            //"stopAtEntry": true,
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
        },
        {
            "name": "Python: Current File",
            "type": "python",
            "request": "launch",
            "program": "${file}",
            "console": "integratedTerminal",
            "args": [
                "-i/home/v.halavachenka/work/hlm-head/samples/dev/roi_binning/10x10-gimp-gradient-16b.png",
                "-c/home/v.halavachenka/work/hlm-head/samples/dev/roi_binning/pipelineSetting.toml",
                "-o/home/v.halavachenka/work/hlm-head/samples/dev/roi_binning/ttt.png",
                "-v"
            ],
            "justMyCode": true
        }
    ]
}
```
