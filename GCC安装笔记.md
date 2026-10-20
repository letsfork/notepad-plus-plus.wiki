# 在 Windows 上用 MSYS2 + GCC 从源码构建 Notepad++（含安装包制作）

> 本文记录一次**实际验证通过**的完整流程：在 Windows 上使用 MSYS2 的 MinGW-w64 GCC 编译
> **Notepad++ v8.8.8**（x64），并额外打包成 NSIS 安装程序。
>
> 适用读者：不想/不能安装 Visual Studio C++ 工作负载，希望用纯开源工具链在 Windows 上构建 Notepad++ 的人。

---

## 目录

- [0. TL;DR —— 一次性命令清单](#0-tldr--一次性命令清单)
- [1. 环境与版本](#1-环境与版本)
- [2. 为什么不用 Visual Studio](#2-为什么不用-visual-studio)
- [3. 安装 MSYS2 并配置代理](#3-安装-msys2-并配置代理)
- [4. 安装编译工具链](#4-安装编译工具链)
- [5. 选择正确的终端（最关键的一步）](#5-选择正确的终端最关键的一步)
- [6. 验证工具链](#6-验证工具链)
- [7. 获取源码](#7-获取源码)
- [8. 编译](#8-编译)
- [9. 构建参数说明](#9-构建参数说明)
- [10. 产物与运行](#10-产物与运行)
- [11. 打包成安装程序（NSIS）](#11-打包成安装程序nsis)
- [12. 故障排查](#12-故障排查)
- [13. 32 位 / ARM64 构建](#13-32-位--arm64-构建)
- [附录 A：目录结构速查](#附录-a目录结构速查)
- [附录 B：本文验证过的版本组合](#附录-b本文验证过的版本组合)

---

## 0. TL;DR —— 一次性命令清单

假设 MSYS2 已装好、路径无空格、代理已配置。全部在 **`MSYS2 MINGW64`** 终端里执行：

```bash
# 1) 更新系统 + 装工具链
pacman -Syu                                   # 中途提示关终端就关掉重开，再执行一次
pacman -S --needed mingw-w64-x86_64-gcc mingw-w64-x86_64-make mingw-w64-x86_64-nsis

# 2) 取源码（指定 tag 的浅克隆）
cd /c/Users/Administrator/AIProjects
git clone --depth 1 --branch v8.8.8 \
  https://github.com/notepad-plus-plus/notepad-plus-plus.git npp
cd npp

# 3) 生成版本头文件（绕开 makefile 的 pre-build bug）
cd PowerEditor/src && cmd //c NppLibsVersionH-generator.bat && cd ../..

# 4) 编译 x64 Release
cd PowerEditor/gcc
mingw32-make binary 2>&1 | tee /c/Users/Administrator/AIProjects/npp/build.log

# 5) 打安装包
cd ../installer
mkdir -p build && makensis localSetup-x64.nsi
```

产物：

| 产物 | 路径 |
|---|---|
| 可执行文件（便携版目录） | `PowerEditor\gcc\bin.x86_64\notepad++.exe` |
| 安装程序 | `PowerEditor\installer\build\npp.8.8.8.selfbuilt.x64.exe` |

---

## 1. 环境与版本

| 组件 | 版本 | 说明 |
|---|---|---|
| 操作系统 | Windows 10 / 11 **x64** | 32 位构建见第 13 节 |
| MSYS2 | runtime 3.6.x | 提供 bash / pacman / 基础 POSIX 工具 |
| GCC | **16.2.0**（`mingw-w64-x86_64-gcc`） | 需支持 C++20（8.8.8 使用 `-std=c++20`） |
| GNU make | `mingw-w64-x86_64-make` | 命令名是 `mingw32-make` |
| binutils | 随 GCC 包附带 | 提供 `windres`（编译 `.rc` 资源必需） |
| NSIS | 3.13（`mingw-w64-x86_64-nsis`） | 仅制作安装包时需要，编译不依赖 |
| Notepad++ 源码 | **v8.8.8** | 新的 tag（如 8.9.x）可能不再支持 GCC 路线，见第 8.4 节 |

> **路径要求**：整个工程路径**不能包含空格**（makefile 有显式检查，外部构建时会直接报错）。
> 本文使用 `C:\Users\Administrator\AIProjects\npp`，合法。

---

## 2. 为什么不用 Visual Studio

Notepad++ 官方构建要求 **Visual Studio 2022 17.5+ 的 v143 工具集**。如果机器上的 Visual Studio
没有安装「使用 C++ 的桌面开发」工作负载，会出现一连串**看起来完全不相干**的报错：

| 现象 | 真实原因 |
|---|---|
| `无法找到 v143/v142 的生成工具` | 没有任何 MSVC 平台工具集被注册 |
| `无法找到项目文件"X"中引用的平台"Win32/x64/ARM64"` | `MSBuild\Microsoft\VC\v160\Platforms` 目录整体缺失，导致工程配置枚举失败 |
| `The BaseOutputPath/OutputPath property is not set for project ... Configuration='Release' Platform='x64'` | `OutDir` 的唯一来源 `Microsoft.Cpp.MSVC.Toolset.Common.props` 从未被导入 → `OutDir`/`OutputPath` 为空 → `Microsoft.Common.CurrentVersion.targets` 判定配置非法 |

后两条是**连带现象**，不是独立问题。换 Notepad++ 版本、改 vcxproj 都无效——根因是缺编译器。

另外，较新的 Notepad++ 源码使用 `std::format`（`#include <format>`），该头文件在
**VS2019（v142）中根本不存在**，所以 VS2019 这条路从根本上走不通。

**结论**：要么给 Visual Studio 补装 C++ 工作负载，要么走本文的 GCC 路线。

---

## 3. 安装 MSYS2 并配置代理

### 3.1 安装 MSYS2

从 <https://www.msys2.org/> 下载安装包，默认装到 `C:\msys64`。

### 3.2 配置系统代理（v2rayN 混合端口）

如果 `pacman` 下载缓慢或超时，需要让 MSYS2 的 shell 走代理。
v2rayN 的「混合端口」同时监听 HTTP 与 SOCKS5（默认 `10808`），所以两个协议可以指向同一个端口。

**创建 `/etc/profile.d/proxy.sh`**（一次配置，对所有 MSYS2 shell 生效）：

```bash
cat << 'EOF' > /etc/profile.d/proxy.sh
# MSYS2 自动代理 (v2rayN Mixed Port)
export http_proxy="http://127.0.0.1:10808"
export https_proxy="http://127.0.0.1:10808"
export all_proxy="socks5://127.0.0.1:10808"
export HTTP_PROXY="http://127.0.0.1:10808"
export HTTPS_PROXY="http://127.0.0.1:10808"
export ALL_PROXY="socks5://127.0.0.1:10808"
export no_proxy="localhost,127.0.0.1"
export NO_PROXY="localhost,127.0.0.1"
EOF
```

要点：

- 文件放在 `/etc/profile.d/` 下，**只对新开的 shell 生效**。写完要么关掉终端重开，要么手动 `source /etc/profile.d/proxy.sh`。
- 大小写各写一份：`curl`/`wget`/`git` 读小写，部分程序只认大写。
- `no_proxy`/`NO_PROXY` 一定要包含 `localhost,127.0.0.1`，否则本地回环也会被代理，可能出现奇怪的回环失败。
- `pacman` 底层使用 libcurl，会读取 `http_proxy`/`https_proxy`，因此上面的配置对 `pacman` 生效。

**验证代理是否生效**：

```bash
env | grep -i proxy
curl -sI https://mirror.msys2.org | head -1      # 期望：HTTP/2 200 或 HTTP/1.1 200
```

如果 `pacman` 仍然不走代理（企业网关/透明代理环境），可显式指定下载器。
编辑 `/etc/pacman.conf`，取消注释并改成：

```ini
XferCommand = /usr/bin/curl -L -C - -f --retry 5 -o %o %u
```

`curl` 会读取上面导出的环境变量，等价于显式走代理。

> 注意：这个代理配置**只影响 MSYS2 的 shell**，不影响 cmd / PowerShell / Visual Studio。

---

## 4. 安装编译工具链

```bash
# 全量更新（新装的 MSYS2 建议先做；中途可能要求关闭终端，关掉重开再跑一次）
pacman -Syu

# 编译必需
pacman -S --needed mingw-w64-x86_64-gcc mingw-w64-x86_64-make

# 仅制作安装包时需要
pacman -S --needed mingw-w64-x86_64-nsis
```

各包作用：

| 包名 | 提供 | 是否必需 |
|---|---|---|
| `mingw-w64-x86_64-gcc` | `g++`、`gcc`、`windres`、binutils | ✅ 编译必需 |
| `mingw-w64-x86_64-make` | `/mingw64/bin/mingw32-make` | ✅ 编译必需 |
| `mingw-w64-x86_64-nsis` | `/mingw64/bin/makensis` | 仅打包需要 |
| `mingw-w64-x86_64-clang` | `clang++` | 可选，替代 GCC（见 9.3） |

安装体积约 300 MB（GCC）+ 10 MB（NSIS）。

---

## 5. 选择正确的终端（最关键的一步）

MSYS2 有 **三个互不相通的环境**，各自有独立的 `/bin` 与工具链，PATH 也不一样。
**装错的包在错的终端里就是"命令找不到"**，这是最容易踩的坑。

| 启动菜单项 | 工具链目录 | 运行时 | 适用 |
|---|---|---|---|
| **MSYS2 MINGW64** | `/mingw64/bin`（`mingw-w64-x86_64-*` 包） | MSVCRT | ✅ **本文使用** |
| **MSYS2 UCRT64** | `/ucrt64/bin`（`mingw-w64-ucrt-x86_64-*` 包） | UCRT | 也可以，但要装 `ucrt` 版包 |
| MSYS2 CLANG64 | `/clang64/bin` | UCRT | 用 clang 时 |
| MSYS2 MSYS | `/usr/bin` | MSYS | ❌ 没有 MinGW GCC，不要用它编译 |

判断当前在哪个环境：

```bash
echo $MSYSTEM          # 期望输出 MINGW64
echo $PATH | tr ':' '\n' | head -3
```

典型误区：在 **UCRT64** 终端里执行 `pacman -S mingw-w64-x86_64-gcc`，装完后 `which g++` 仍然找不到——
因为包装进了 `/mingw64/bin`，而 UCRT64 的 PATH 里只有 `/ucrt64/bin`。

```bash
# 两种修法：
# a) 直接换用 "MSYS2 MINGW64" 终端（推荐，零成本）
# b) 留在 UCRT64，改装 ucrt 版工具链
pacman -S --needed mingw-w64-ucrt-x86_64-gcc mingw-w64-ucrt-x86_64-make
```

也可以用命令行直接启动指定环境：

```bat
C:\msys64\msys2_shell.cmd -mingw64
```

---

## 6. 验证工具链

```bash
which g++ mingw32-make windres
g++ --version
g++ -dumpmachine
```

期望输出（版本号可不同）：

```text
/mingw64/bin/g++
/mingw64/bin/mingw32-make
/mingw64/bin/windres
g++.exe (Rev6, Built by MSYS2 project) 16.2.0
...
x86_64-w64-mingw32
```

**`g++ -dumpmachine` 必须输出 `x86_64-w64-mingw32`**。
makefile 用它来决定 `TARGET_CPU`（`x86_64` 或 `i686`），进而决定产物目录名。
若这里为空，make 会直接报 `TARGET_CPU detection failed`。

---

## 7. 获取源码

```bash
cd /c/Users/Administrator/AIProjects

# 方式一：浅克隆指定 tag（推荐，体积小、版本固定）
git clone --depth 1 --branch v8.8.8 \
  https://github.com/notepad-plus-plus/notepad-plus-plus.git npp
cd npp

# 方式二：已有仓库切 tag
git fetch --tags
git stash -u                 # 有本地改动先存起来
git checkout v8.8.8
```

确认当前版本：

```bash
git describe --tags --always     # 期望：v8.8.8
git status --short               # 期望：无输出（工作区干净）
```

> **版本选择建议**：v8.8.8 已验证可用。更新的 tag 若不支持 GCC 路线（上游曾讨论移除
> `PowerEditor/gcc` 下的 makefile），请先检查仓库中是否仍存在 `PowerEditor/gcc/makefile`。

---

## 8. 编译

### 8.1 标准流程（已知会踩一个 bug，先看 8.2）

```bash
cd /c/Users/Administrator/AIProjects/npp/PowerEditor/gcc
mingw32-make
```

默认目标 `all` 会依次执行：pre-build 事件 → 编译 Scintilla 静态库 → 编译 Lexilla 静态库 →
编译并链接 `notepad++.exe` → 复制运行时数据文件。

### 8.2 ⚠️ v8.8.8 的 pre-build 事件 bug

在 **MSYS/bash** 环境下，makefile 会走"有正经 shell"这个分支，其中 pre-build 命令写成：

```makefile
# PowerEditor/gcc/makefile:210
PREBUILD_EVENT_CMD := cmd //C "cd PowerEditor/src && NppLibsVersionH-generator.bat"
```

`cd PowerEditor/src` 是相对**仓库根目录**的路径，但 make 是在 `PowerEditor/gcc` 里执行的，
于是立刻失败，报一串**乱码**（GBK 编码的"系统找不到指定的路径。"），构建中止：

```text
Executing pre-build events...
ϵͳҲ▒▒▒ָ▒▒▒·▒▒▒▒
mingw32-make: *** [makefile:252: pre-build-event] Error 1
```

对比 `makefile:219`（纯 Windows/cmd 分支）写的是正确的 `cd ..\src`——这是上游的疏漏。

这一步的作用只是生成 `PowerEditor/src/NppLibsVersion.h`（记录 Scintilla / Lexilla / Boost 版本号，
供「关于」对话框显示）。该头文件在代码里是**可选**的（`AboutDlg.cpp` 用 `__has_include` 保护），
缺了不影响编译。

**解决方案 A：手动生成 + 指定 `binary` 目标（不改任何文件，推荐）**

```bash
# 在正确的目录里生成头文件
cd /c/Users/Administrator/AIProjects/npp/PowerEditor/src
cmd //c NppLibsVersionH-generator.bat
cat NppLibsVersion.h            # 应看到三个 #define 版本号

# 跳过 pre-build-event，直接构建
cd ../gcc
mingw32-make binary 2>&1 | tee /c/Users/Administrator/AIProjects/npp/build.log
```

`binary` 目标包含 Scintilla、Lexilla、可执行文件和 data 拷贝，唯一跳过的就是那个 pre-build 事件。

**解决方案 B：一行补丁修好，之后 `mingw32-make` 一条命令搞定**

```bash
cd /c/Users/Administrator/AIProjects/npp
sed -i 's|cd PowerEditor/src|cd ../src|g' PowerEditor/gcc/makefile
git diff --stat          # 只有 1 个文件 1 行改动
```

撤销：`git checkout -- PowerEditor/gcc/makefile`

### 8.3 成功标志

```text
+++ x86_64 release : /c/Users/Administrator/AIProjects/npp/PowerEditor/gcc/bin.x86_64/notepad++.exe +++
```

编译过程会刷出**上千行** `+ compiling ...`，`-Wconversion` 还会产生大量警告，**都属正常**
（release 配置没有 `-Werror`，警告不影响产物）。只有 `error:` 才需要处理。

耗时参考：普通 8 核机器约 5~15 分钟，makefile 会按 `NUMBER_OF_PROCESSORS` 自动并行，不需要手动 `-j`。

### 8.4 换版本后务必清理

不同版本之间的目标文件名相同，残留的 `.o` 会导致"改了什么却不起作用"的怪现象：

```bash
cd PowerEditor/gcc
mingw32-make fullclean
rm -rf bin.x86_64 bin.x86_64.build bin.x86_64-debug bin.x86_64-debug.build
```

---

## 9. 构建参数说明

### 9.1 常用变量

| 命令 | 作用 | 产物目录 |
|---|---|---|
| `mingw32-make` | Release 构建（默认） | `bin.x86_64` |
| `mingw32-make DEBUG=1` | Debug 构建（`-Og -g -Wall -Wpedantic`） | `bin.x86_64-debug` |
| `mingw32-make VERBOSE=1` | 打印每条完整编译/链接命令 | 同上 |
| `mingw32-make TARGET_CPU=x86_64` | 强制 64 位（multilib 工具链时用） | `bin.x86_64` |
| `mingw32-make TARGET_CPU=i686` | 强制 32 位（需 `-m32` 支持） | `bin.i686` |

### 9.2 清理目标

| 命令 | 清理内容 |
|---|---|
| `mingw32-make clean` | `bin.x86_64.build/`（本工程目标文件） |
| `mingw32-make sciclean` | Scintilla 中间产物 |
| `mingw32-make lexclean` | Lexilla 中间产物 |
| `mingw32-make fullclean` | 以上全部 + 输出目录 `bin.x86_64/` |

### 9.3 用 Clang 编译（可选）

```bash
pacman -S --needed mingw-w64-x86_64-clang
mingw32-make CXX=clang++ 
```

makefile 检测到 `CXX=clang++` 会自动追加一堆 `-Wno-*` 参数以适配 Clang 的警告集。
还可以叠加 `CLANGANALYZE=1` 跑静态分析。

### 9.4 编译器默认参数（v8.8.8）

| 参数 | 值 | 位置 |
|---|---|---|
| C++ 标准 | `-std=c++20` | `makefile:45` |
| 关键宏 | `UNICODE _UNICODE OEMRESOURCE NOMINMAX _WIN32_WINNT=_WIN32_WINNT_WIN7 …` | `makefile:49` |
| Release 优化 | `-O3 -Wconversion` | `makefile:61` |
| 链接 | `-municode -mwindows`（链接规则另外追加 `-static`） | `makefile:51`、`makefile:259` |

`NOMINMAX` 的存在很重要——它避免了 `windows.h` 的 `max`/`min` 宏与 C++ 标准库冲突
（这正是 8.4.6 那类老版本在新 GCC 下容易报错的原因）。

---

## 10. 产物与运行

### 10.1 便携版目录

`PowerEditor\gcc\bin.x86_64\` 是一个**完整的绿色便携版**，直接双击 `notepad++.exe` 即可运行。
目录内容：

```text
bin.x86_64/
├── notepad++.exe                 # 静态链接，不依赖任何 MinGW DLL
├── doLocalConf.xml               # ← 便携模式标记（见下）
├── config.xml                    # 首次运行后生成
├── langs.model.xml / stylers.model.xml / shortcuts.xml / contextMenu.xml
├── change.log / readme.txt
├── autoCompletion/  functionList/  localization/  themes/  userDefineLangs/
└── ...
```

### 10.2 关于 `doLocalConf.xml`

该文件存在时，Notepad++ 进入**便携模式**：配置写入 exe 同目录的 `config.xml`。
把它**放到只读位置（如 Program Files）会存不了配置**。想切回"配置写 `%APPDATA%\Notepad++`"
的常规行为，删掉这个文件即可。

### 10.3 验证构建结果

打开 Notepad++ → 菜单 `?` → `About Notepad++`，可以看到 Scintilla / Lexilla 版本号——
这些值来自第 8.2 节生成 `NppLibsVersion.h` 时检测的结果。若显示 `N/A`，说明头文件没生成成功。

---

## 11. 打包成安装程序（NSIS）

### 11.1 为什么编译不会自动产出安装包

Notepad++ 的"编译"和"打包"是两条独立流水线：

| 环节 | 工具 | 产出 |
|---|---|---|
| 编译 | GCC（第 8 节） | `PowerEditor\gcc\bin.x86_64\`（便携目录） |
| 打包 | **NSIS** + 发版专用预编译组件 | `npp.x.x.x.Installer.x64.exe` |

官方的 `PowerEditor/installer/nppSetup.nsi` **无法直接用于个人构建**，因为它需要一个发版机才有的
中间目录 `PowerEditor\bin64\`，其中包含从其他仓库编译出来的二进制：

- `NppShell.msix`、`NppShell.x64.dll`（右键菜单外壳扩展）
- `plugins\NppExport` / `mimeTools` / `NppConverter`
- `updater\GUP.exe`、`libcurl.dll`
- 以及代码签名证书（`packageAll.bat` 里的 `signtool` 流程）

源码树里没有 `PowerEditor\bin64\` 目录，所以官方 `.nsi` 必然报 `File: file not found`。

### 11.2 方案一（推荐）：用附带的精简安装脚本

仓库中已附带 `PowerEditor/installer/localSetup-x64.nsi`，它把 `..\gcc\bin.x86_64` 全量打包，
并提供安装向导、控制面板卸载项、开始菜单/桌面快捷方式：

```bash
pacman -S --needed mingw-w64-x86_64-nsis

cd /c/Users/Administrator/AIProjects/npp/PowerEditor/installer
mkdir -p build
makensis localSetup-x64.nsi
```

成功输出：

```text
Processing script file: "localSetup-x64.nsi" (ACP)
Output: ".\build\npp.8.8.8.selfbuilt.x64.exe" - 0 error(s)
```

脚本行为：

- 递归打包 `..\gcc\bin.x86_64\*` 到 `$PROGRAMFILES64\Notepad++`
- 写入 `HKLM\...\Uninstall\Notepad++` 卸载信息（控制面板可见）
- 生成卸载程序、开始菜单与桌面快捷方式
- 安装时删除 `doLocalConf.xml`，让配置走 `%APPDATA%`（想保留便携行为就注释掉那一行）
- 只在 64 位系统安装（`${RunningX64}` 检查）

常用改动：脚本顶部的 `!define APPVERSION` / `!define SOURCEDIR`
（打调试版就改成 `..\gcc\bin.x86_64-debug`）。

### 11.3 ⚠️ NSIS 脚本的编码陷阱

makensis 默认按**系统 ANSI 代码页（ACP）**解析脚本。若脚本是无 BOM 的 UTF-8 且含中文，
第一处非 ASCII 字节就报错：

```text
Processing script file: "localSetup-x64.nsi" (ACP)
Bad text encoding: localSetup-x64.nsi:2
Error in script "localSetup-x64.nsi" on line 2 -- aborting creation process
```

两种解决办法：

1. **保持脚本纯 ASCII**（本文附带脚本就是这么写的）。安装向导的界面文字仍是中文，
   因为 `!insertmacro MUI_LANGUAGE "SimpChinese"` 从 NSIS 自带的 `SimpChinese.nlf` 加载，与脚本编码无关。
2. **给脚本加 UTF-8 BOM**（VS Code / Notepad++ 另存为「UTF-8 with BOM」），NSIS 见到 BOM 就按 UTF-8 解析。

推荐第 1 种：构建脚本没必要为几句提示语引入编码地雷。

### 11.4 方案二：官方安装包 + 覆盖 exe

如果更想要官方安装包里的**完整组件**（外壳扩展、内置插件、Plugins Admin、updater）：

1. 从官网下载对应版本的 `npp.8.8.8.Installer.x64.exe` 并安装
2. 用自编译的 `notepad++.exe` 覆盖 `C:\Program Files\Notepad++\notepad++.exe`
3. 关闭自动更新（否则会把你的 exe 换回官方版）

前提：**版本必须一致**（8.8.8 对 8.8.8），否则插件 ABI / 配置格式可能不兼容。

---

## 12. 故障排查

| 报错 / 现象 | 原因 | 解决 |
|---|---|---|
| `which: no g++ in (...)` | 在 UCRT64/MSYS 终端里，但装的是 `mingw-w64-x86_64-*` 包 | 换用 **MSYS2 MINGW64** 终端（第 5 节） |
| `make: *** TARGET_CPU detection failed` | `g++` 不在 PATH | 同上；或检查 `echo $MSYSTEM` |
| `checking for ... spaces` / `SPACES_ERROR` | 工程路径含空格 | 移到无空格路径 |
| `Executing pre-build events...` 后出现 GBK 乱码 + `Error 1` | makefile 的 pre-build 路径 bug | 见 8.2（手动生成头文件 + `mingw32-make binary`） |
| `Bad text encoding: xxx.nsi:N` | NSIS 按 ACP 读无 BOM 的 UTF-8 脚本 | 见 11.3 |
| 大量 `-Wconversion` / `-Wsign-conversion` 警告 | release 配置默认开启，且无 `-Werror` | **忽略即可** |
| 改了代码但行为没变 | 残留旧 `.o`（切过版本/分支） | `mingw32-make fullclean` 后重编（8.4） |
| 编译能过但「关于」里版本号显示 N/A | `NppLibsVersion.h` 未生成 | 手动跑 `NppLibsVersionH-generator.bat`（8.2） |
| `File: no files found matching "..\gcc\bin.x86_64\*.*"` | 打包时源目录路径错 / 尚未编译 | 先确认 `ls PowerEditor/gcc/bin.x86_64/notepad++.exe` 存在，并在 `PowerEditor/installer` 目录下执行 makensis |
| `pacman` 下载极慢 / 超时 | 未走代理 | 见第 3 节 |

---

## 13. 32 位 / ARM64 构建

### 13.1 32 位（i686）

需要 **MSYS2 MINGW32** 终端 + i686 工具链：

```bash
pacman -S --needed mingw-w64-i686-gcc mingw-w64-i686-make
cd /c/Users/Administrator/AIProjects/npp/PowerEditor/gcc
mingw32-make binary
```

产物在 `bin.i686/`。注意两点：

- makefile 会检查 `%windir%\system32\SensApi.dll` 是否存在——32 位 MinGW 缺少 `SensApi` 的导入库，
  需要现场用 `gendef` + `dlltool` 生成（`makefile:118-129`）。
- 32 位安装包需要把 `localSetup-x64.nsi` 里的 `$PROGRAMFILES64` 改成 `$PROGRAMFILES`，
  并去掉 `${RunningX64}` 检查。

### 13.2 ARM64

GCC 路线**不支持** ARM64。ARM64 只能走 Visual Studio 2022（`v143` + ARM64 生成工具）。
好消息是 8.8.8 的 makefile 只接受 `x86_64` 和 `i686` 两种 `TARGET_CPU`，会直接报
`<cpu> build is unsupported`。

---

## 附录 A：目录结构速查

```text
npp/
├── BUILD.md                      # 上游构建说明（含 GCC 章节）
├── BUILD-GCC-MSYS2.md            # 本文档
├── PowerEditor/
│   ├── src/                      # 主程序源码
│   │   ├── NppLibsVersionH-generator.bat   # 生成 NppLibsVersion.h
│   │   └── NppLibsVersion.h                # 生成产物（不入库）
│   ├── gcc/
│   │   ├── makefile              # GCC 构建入口
│   │   ├── gcc-fixes.h           # GCC 专用兼容补丁（-include 强制包含）
│   │   ├── bin.x86_64/           # ← 便携版输出
│   │   └── bin.x86_64.build/     # 中间目标文件
│   └── installer/
│       ├── nppSetup.nsi          # 官方安装包脚本（个人构建不可用）
│       ├── packageAll.bat        # 官方发版流水线（签名+三架构）
│       ├── localSetup-x64.nsi    # 本文用的精简安装包脚本
│       └── build/                # ← 安装包输出
├── scintilla/                    # Scintilla 源码（含 win32/makefile）
├── lexilla/                      # Lexilla 源码（含 src/makefile）
└── boostregex/                   # 内置 Boost.Regex（含 nppSpecifics_mingw.mak）
```

## 附录 B：本文验证过的版本组合

| 项目 | 值 |
|---|---|
| Notepad++ 源码 | `v8.8.8` |
| MSYS2 环境 | MINGW64 |
| GCC | 16.2.0 (`Rev6, Built by MSYS2 project`) |
| 目标三元组 | `x86_64-w64-mingw32` |
| make | `mingw32-make`（`mingw-w64-x86_64-make`） |
| NSIS | 3.13-2（`mingw-w64-x86_64-nsis`） |
| 构建命令 | `mingw32-make binary` |
| 产物 | `bin.x86_64/notepad++.exe`、`build/npp.8.8.8.selfbuilt.x64.exe` |
| 代理 | v2rayN 混合端口 `127.0.0.1:10808`（HTTP + SOCKS5 同端口） |
