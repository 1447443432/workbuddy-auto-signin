# 问题记录

## 2026-12-01 · Windows 定时签到报 `HELPER_PROTOCOL`

**现象**　WorkBuddy 更新后，每日签到和成长轮询都在本地凭据检查阶段失败。`signin.log` 记录 `AUTH_ERROR / HELPER_PROTOCOL`，任务计划程序却显示退出码 `0`。当时任务通过 PowerShell 启动 `pythonw.exe`，计划程序看到的是外层进程的退出结果。

**原因**　任务固定使用安装根目录下的 `WorkBuddy.exe`。现场的 WorkBuddy 5.12 系列采用分版本安装布局，根目录下的程序是启动器，实际的 Electron 程序位于 `versions/<版本>/WorkBuddy-app.exe`。旧路径无法返回签到脚本需要的凭据助手响应。

**修复**　Windows 默认自动识别安装目录。发现新版布局时优先使用 `activation.record` 指定的实际程序，记录缺失或目标不存在时按版本号查找。`WORKBUDDY_EXE` 仍可手动指定实际程序或启动器。识别失败时，静默任务及多账号汇总会在日志中保留错误原因。本机两个任务已恢复为直接运行脚本，使用默认发现。

**验证**　WorkBuddy 5.12.2 上，自动发现、手动指定启动器、手动指定实际程序三种方式均通过 `doctor`。只读签到状态查询返回 HTTP 200，重跑成长轮询返回 `ALREADY`，成长中心正常处理。相关测试共 153 项通过。
