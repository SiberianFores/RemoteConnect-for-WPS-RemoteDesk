[Uploading README.md…]()
# RemoteConnect

> 让一台 Windows 电脑**开机后无人值守、随时可被远程连接**的小工具。
> 专为「WPS 远程桌面」这类**只能跑在桌面会话里的窗口程序**设计：窗口没了就自动拉起来，机器睡不了、断不了。

[![PowerShell](https://img.shields.io/badge/PowerShell-5.1%2B-blue.svg)](https://learn.microsoft.com/powershell/)
[![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4.svg)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

**作者：SiberianFores** ｜ **联系邮箱：[781028500@qq.com](mailto:781028500@qq.com)**

---

## 目录

- [先说结论：能做到什么、做不到什么](#先说结论能做到什么做不到什么)
- [工作原理](#工作原理)
- [快速开始](#快速开始)
- [配置说明](#配置说明)
- [成为一台"随时能连"的机器（关键）](#成为一台随时能连的机器关键)
- [常见问题](#常见问题)
- [卸载](#卸载)
- [安全提醒](#安全提醒)
- [原创性与免责声明](#原创性与免责声明)

---

## 先说结论：能做到什么、做不到什么

很多人（包括提出这个需求的人）想要的是：
> 电脑一按电源，**还没进桌面**，远程软件就能被连上；而且**对方不用点"同意"**。

这里面混着三件事，必须分开说，否则一定踩坑：

| 需求 | 是否可行 | 说明 |
|---|---|---|
| ① 窗口被关掉/崩溃后，自动重新打开 | ✅ **完全可行** | 本工具的核心功能，已在真实机器上验证 |
| ② 电脑重启后，不用人工点任何东西就能恢复可连 | ✅ **可行，但必须开启"自动登录"** | Windows 的图形窗口只能存在于"已登录的桌面会话"里；不登录就没有桌面。开启自动登录后，开机即自动进入桌面，再由本工具拉起窗口 |
| ③ 连"登录界面"都还没进就能被远控 | ⚠️ **本工具做不到，WPS 远程桌面也做不到** | 需要在登录界面就渲染画面的能力，只有自带 Windows 服务的远控软件（AnyDesk / 向日葵客户端 / ToDesk / RustDesk）才有。原因见 [docs/LIMITATIONS.md](docs/LIMITATIONS.md) |
| ④ 同一个账号就能控制所有电脑、对方无需点同意 | ⚠️ **取决于被远控软件本身** | 这是"无人值守（Unattended Access）"能力，属于远控软件的账号体系，不是外部程序能绕过的。WPS 远程桌面 = 向日葵内核，需要在**被控端**登录同一账号并把设备加入"我的设备"，是否仍需对方确认请以软件当前版本为准 |

**一句话总结**：
> 本工具负责"**窗口永远在、开机就起来、机器不睡觉**"；
> "**能不能连、要不要点同意**"由你用的远控软件决定。想在登录界面就能连，请用带服务的 AnyDesk 之类（本工具同样能守护它，见 [examples/config.anydesk.json](examples/config.anydesk.json)）。

---

## 工作原理

```
Windows 启动
   ↓
[自动登录]   ← 由 Set-AutoLogon.ps1 配置（密码用 LSA 机密保存，不写明文注册表）
   ↓
进入桌面会话
   ↓
[计划任务 RemoteConnect.Agent]  登录后 15 秒触发，隐藏窗口运行
   ↓
[守护进程] 每 10 秒检查一次目标窗口
   ├─ 窗口在  → 什么都不做（可选：还原最小化 / 置顶）
   └─ 窗口没了 → 按候选命令拉起程序 → 轮询确认窗口真的出现
                  └─ 成功后记住这条命令，以后优先用它
   ↓
[防睡眠] 通过 SetThreadExecutionState 占住唤醒请求，避免机器自动睡眠导致连不上
```

设计上的几个细节：

- **单实例互斥体**：不会出现多个守护进程抢着启动程序。
- **指数退避**：连续拉起失败会从 15 秒逐步退到 5 分钟，不会疯狂刷屏/刷 CPU。
- **只等"窗口真的出现"**才算成功——不轻信"进程已启动"。
- **启动命令用候选项 + 自动学习**：首次挨个试，成功的写进 `state.json`，下次直接用。
- **纯 PowerShell，无需编译、无第三方依赖**，Windows 10/11 自带即可运行，代码可逐行审阅。

---

## 快速开始

### 1. 下载

```powershell
git clone https://github.com/<你的用户名>/RemoteConnect.git
cd RemoteConnect
```

或直接下载 Release 里的 zip 解压。

### 2. 先自检（不装任何东西）

用记事本验证工具本身的逻辑是否正常：

```powershell
# 先关掉所有记事本窗口
powershell -ExecutionPolicy Bypass -File .\src\RemoteConnect.ps1 -Config .\examples\config.selftest.json -Once
```

看到 `启动成功，已找到窗口「xxx - 记事本」` 就说明守护逻辑没问题。

### 3. 安装守护（管理员）

最省事：**双击 `install.cmd`**（会自动请求管理员权限）。

或者用命令行：

```powershell
# 在"以管理员身份运行"的 PowerShell 中
cd RemoteConnect
powershell -ExecutionPolicy Bypass -File .\src\Install.ps1 -DisableSleep -StartNow
```

安装脚本会：复制程序到 `C:\ProgramData\RemoteConnect`、注册登录触发的计划任务、关闭自动睡眠、立即启动一次。

### 4. 验证启动命令（**重要，只需做一次**）

```powershell
# 先把 WPS 里的"远程桌面"窗口手动关掉，然后：
powershell -ExecutionPolicy Bypass -File "$env:ProgramData\RemoteConnect\agent\Test-Launch.ps1"
```

它会逐个试 `config.json` 里的候选命令，并告诉你**哪一条真的能把窗口拉起来**，成功的那条会被记为首选。

> 如果两条候选都失败：说明你这台机器上的 WPS 版本用了别的启动方式。
> 把常见的几种补进 `launch.candidates` 再试即可，格式见下一节。

### 5. 查看状态

```powershell
powershell -ExecutionPolicy Bypass -File "$env:ProgramData\RemoteConnect\agent\Get-Status.ps1"
```

---

## 配置说明

配置文件：`C:\ProgramData\RemoteConnect\config.json`（修改后重启计划任务生效）。

```jsonc
{
  "pollIntervalSeconds": 10,        // 检查间隔（秒）
  "startupDelaySeconds": 20,        // 登录后延迟多久开始守护

  "target": {
    "windowTitlePattern": "远程桌面",       // 窗口标题，正则
    "windowClassPattern": "Qt5QWindowIcon", // 窗口类名，正则（留空表示不限制）
    "processName": "wps",                   // 进程名（留空表示不限制）
    "graceSeconds": 30                      // 窗口消失多久后才动手（防止误判）
  },

  "launch": {
    "candidates": [                          // 按顺序尝试，成功即停
      {
        "name": "wps-sunlogin-addon",
        "file": "%LOCALAPPDATA%\\Kingsoft\\WPS Office\\*\\office6\\wps.exe",
        "arguments": [
          "Run",
          "-Entry=EntryPoint",
          "%APPDATA%\\Kingsoft\\wps\\addons\\pool\\win-x64\\sunlogin_*\\sunlogin.dll",
          "--host"
        ],
        "waitSeconds": 30
      }
    ]
  },

  "behavior": {
    "keepAwake": true,           // 阻止系统自动睡眠
    "keepDisplayOn": false,      // 阻止关屏（一般不需要）
    "bringToFront": false,       // 每次检查都把窗口激活（会抢焦点，慎用）
    "restoreIfMinimized": true,  // 窗口最小化时自动还原
    "backoffMaxSeconds": 300     // 失败重试的最大间隔
  },

  "logging": {
    "path": "%ProgramData%\\RemoteConnect\\logs",
    "maxFileMB": 5,
    "keepDays": 14
  }
}
```

要点：

- `file` / `arguments` / `workingDirectory` 里可以用 `%环境变量%`，**也可以用 `*` 通配符**（WPS 升级后版本号目录会变，用 `*` 就不用每次改配置）。
- `windowTitlePattern`、`windowClassPattern` 都是**正则**，可以用 `(记事本|Notepad)` 这种写法兼容中英文界面。
- 想换成别的远控软件？只改 `target` 和 `launch` 即可，参考 [examples/](examples)。

### 不确定窗口类名怎么办

```powershell
powershell -ExecutionPolicy Bypass -File .\src\Get-WindowList.ps1 -Filter 远程
```

会列出所有标题匹配的顶层窗口及其类名、进程名。

---

## 成为一台"随时能连"的机器（关键）

### 第 1 步：开启自动登录

没有这一步，重启后必须有人坐在电脑前输入密码，远程就是空谈。

```powershell
# 管理员 PowerShell
powershell -ExecutionPolicy Bypass -File "C:\ProgramData\RemoteConnect\agent\Set-AutoLogon.ps1" -Enable
```

密码会通过 **LSA 私有数据**保存（与 Sysinternals Autologon 同一机制），注册表里**不会出现明文密码**。

查看状态 / 关闭：

```powershell
.\Set-AutoLogon.ps1 -Status
.\Set-AutoLogon.ps1 -Disable
```

### 第 2 步：确认远程软件是"无人值守"模式

| 软件 | 登录界面可连 | 需要对方确认 |
|---|---|---|
| AnyDesk（安装为服务 + 设置无人值守密码） | ✅ | ❌ 不需要 |
| 向日葵客户端（安装版 + 无人值守） | ✅ | ❌ 不需要 |
| WPS 远程桌面 | ❌（无服务组件） | 视版本，可能需要在被控端点确认 |

**结论**：如果"必须登录界面就能连"，请用 AnyDesk / 向日葵客户端，并把本工具的配置换成对应示例——一样能保证它开机就在、崩了会自愈。

### 第 3 步：减少"重启后没人管"的意外

- 关闭 Windows 自动重启（组策略：`计算机配置 → 管理模板 → Windows 组件 → Windows 更新 → 对"已登录用户"自动更新`）。
- BitLocker / BIOS 密码 / 开机 PIN 无法被自动登录绕过——需要开机密码的机器，本方案无能为力。
- 笔记本合盖会睡眠：建议设置"合盖时不采取任何操作"，或长期插电。

---

## 常见问题

见 [docs/FAQ.md](docs/FAQ.md)。最常被问到的三个：

**Q：为什么非要自动登录？不能做成 Windows 服务吗？**
A：Windows 服务运行在 Session 0，那里没有桌面；图形窗口（包括 WPS 远程桌面）根本画不出来。能在登录界面显示画面的远控软件，靠的是"服务 + 自己实现登录界面渲染"，不是普通程序能做到的。

**Q：会不会拖慢电脑？**
A：每 10 秒枚举一次顶层窗口，开销可以忽略。拉起失败时会指数退避。

**Q：为什么要把密码交给这个脚本？**
A：为了让电脑自己登录。你可以选择**不使用**自动登录，代价是每次重启后需要人工登录一次。详见 [SECURITY.md](SECURITY.md)。

---

## 卸载

```powershell
# 保留配置和日志
powershell -ExecutionPolicy Bypass -File "C:\ProgramData\RemoteConnect\agent\Uninstall.ps1"

# 全部清理，并关闭自动登录
powershell -ExecutionPolicy Bypass -File "C:\ProgramData\RemoteConnect\agent\Uninstall.ps1" -RemoveAll -DisableAutoLogon
```

---

## 安全提醒

本项目解决的是"**无人值守**"问题，而无人值守天然意味着**安全性下降**：

- 自动登录后，**任何能接触到这台电脑的人都能直接进入桌面**。
- 请务必给远控软件设置强密码，并尽量只在内网 / VPN / 可信网络中使用。
- 强烈建议开启 BitLocker（防拆盘）并在物理上保管好设备。
- 详细威胁模型与加固建议：[SECURITY.md](SECURITY.md)

---

## 原创性与免责声明

- **作者 / 版权人**：SiberianFores（[781028500@qq.com](mailto:781028500@qq.com)）
- 本项目代码为**原创实现**，未复制任何第三方程序源码，未包含、未修改任何金山/WPS/向日葵/AnyDesk 的二进制文件。详见 [NOTICE.md](NOTICE.md)。
- 本项目与金山办公、贝锐（向日葵）、AnyDesk 等公司**没有任何隶属或背书关系**；相关名称与商标归各自所有者。
- **使用本程序造成的任何后果（包括但不限于数据丢失、无法登录、被他人远控、违反公司或平台规定）由使用者自行承担。** 完整条款见 [DISCLAIMER.md](DISCLAIMER.md) 与 [LICENSE](LICENSE)。

---

## 许可

[MIT](LICENSE) © 2026 SiberianFores <781028500@qq.com>
