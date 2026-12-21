# LibreTV 便携版

一个 Windows 桌面客户端外壳，把开源项目 **LibreTV**（Next.js 版，上游 [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)）包装成「解压即用 / 一键安装」的本地观影工具。

> **版本说明**：本项目版本号（当前 v2.22.3）是 Windows 外壳与下载增强层的迭代版本号，**不是**上游 LibreTV 的版本号。发布包内 `runtime/package.json` 记录的上游代码基线为 `2.22.0`；上游仓库目前已更新至 v2.24.4。

本仓库只包含**外壳与增强层的说明文档**，不包含影片、不含视频文件、不存储任何内容。播放与下载的内容全部来自用户在客户端里自行配置的第三方公开采集接口。

## 下载最新版

当前最新 Release：**v2.22.3**（2026-12-20）。

- [LibreTV-Setup-2.22.3.exe](https://github.com/ziyoubuzizai/libretv-portable/releases/download/v2.22.3/LibreTV-Setup-2.22.3.exe)：安装版，双击安装并自动创建快捷方式，可在系统设置中卸载。
- [LibreTV-Portable-2.22.3.zip](https://github.com/ziyoubuzizai/libretv-portable/releases/download/v2.22.3/LibreTV-Portable-2.22.3.zip)：便携版，解压后运行 `LibreTV/LibreTV.exe`。
- [SHA256SUMS.txt](https://github.com/ziyoubuzizai/libretv-portable/releases/download/v2.22.3/SHA256SUMS.txt)：校验值文件。
- [Release 页面与更新说明](https://github.com/ziyoubuzizai/libretv-portable/releases/tag/v2.22.3)

## 功能

- **免安装**：自带 Node 运行时与 ffmpeg，解压后双击 `LibreTV.exe` 即可运行，不依赖系统环境。
- **桌面入口自动登录**：首次启动如无自定义密码会自动生成本机密码，并通过桌面应用入口完成本地自动登录。
- **后台下载入口（v2.22.1 新增，v2.22.2 优化）**：右上角蓝色圆形下载按钮点击后在当前窗口内全屏打开后台下载页，不另开窗口；点「返回影视」或按 Esc 返回，播放不中断；打开时锁住主页滚动（隐藏主页滚动条并按宽度补偿，关闭后恢复原滚动位置），下载页滚动不影响主页；按钮右上角角标实时显示下载中/排队的任务数（旧版「服务器下载」抽屉已取消）。
- **下载并发可配置**：`config.ini` 支持 `MaxJobs=18`、`Threads=12`，也可按机器性能调整。
- **单任务取消**：排队中、下载中、合并中的任务均可在后台下载页取消。
- **断点续传修复（v2.22.3）**：`progress.json` 采用原子写入并按实际写入 `stream.ts` 的字节续传，首片校验兼容查询参数变化，异常退出或重启后可稳定从断点继续。
- **本地界面样式**：包含桌面壁纸与浅色毛玻璃控件样式，覆盖首页、搜索结果、播放页、剧集面板和详情弹窗。
- **服务端下载**：下载由本机服务执行（ffmpeg 拉流并落盘），支持失败重试与任务去重。
- **内置源**：默认携带 12 个点播源与 6 个直播源，可在界面中查看与切换。
- **默认仅本机监听**：默认绑定 `127.0.0.1`；如需局域网访问，可在 `config.ini` 中设置 `LanMode=1`。
- **地址解析**：自动把第三方「分享页」HTML 解析成真实 m3u8，并带上 UA / Referer。
- **托盘常驻**：打开界面、重启服务、停止服务、打开下载目录和退出。

## 目录结构

```text
LibreTV/
├─ LibreTV.exe            客户端外壳（C# WinForms，自编译）
├─ config.ini             端口、下载目录、并发数和局域网开关
├─ runtime/
│  ├─ server.js           增强层：反向代理、下载队列、地址解析、自动登录和静态样式
│  ├─ dl-client.js        注入到页面的后台下载入口（角标 + 当前窗口内的后台下载面板）
│  ├─ desktop-bg.css      本地外观样式
│  ├─ desktop-bg.jpg      默认桌面背景
│  ├─ sources.json        默认点播源
│  └─ live-sources.json   默认直播源
├─ node/                  内置 Node 运行时
├─ tools/ffmpeg/          内置 ffmpeg
└─ uninstall.exe          卸载入口（安装版）
```

## 安装 / 使用

**方式一：安装包（推荐）**

下载 `LibreTV-Setup-2.22.3.exe`，双击运行，选择安装目录，装完自动创建快捷方式。
卸载时运行安装目录下的 `uninstall.exe`，或在「设置 → 应用」中找到 `LibreTV 便携版`。

**方式二：便携版**

下载 `LibreTV-Portable-2.22.3.zip`，解压后进入 `LibreTV` 目录，双击 `LibreTV.exe`。

服务默认监听 `http://127.0.0.1:8080`，端口、下载目录、并发数或局域网开关可在 `config.ini` 中修改，修改后重启客户端生效。

## 校验

```powershell
certutil -hashfile LibreTV-Setup-2.22.3.exe SHA256
certutil -hashfile LibreTV-Portable-2.22.3.zip SHA256
```

v2.22.3 的 SHA256 为：

```text
53bd4b77df0dc4d46db41a68cdf9981687ea0c70760cdd5d94ecaffcc6cde872  LibreTV-Portable-2.22.3.zip
4f7e0c67c3df752f34de10133c13f6be0204163c65490ccc803257e7b3d981bf  LibreTV-Setup-2.22.3.exe
```

## 免责声明

- 本软件是本地客户端工具，**不提供、不存储、不分发任何影视内容**。
- 所有播放/下载内容均来自用户自行配置的第三方公开接口，与本项目无关。
- 请勿将本软件用于商业分发或侵权用途；因使用第三方接口产生的任何版权问题，由使用者自行承担。
- 本项目仅用于个人学习与技术研究（WinForms 外壳、本地代理、下载队列实现）。

## 上游与许可

- 上游开源项目：[LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV)（采用 AGPL-3.0 许可证）。本项目是在其基础上的 Windows 桌面外壳封装与本地下载增强修改版。
- 内置 Node.js 遵循 MIT 许可证；ffmpeg 遵循其自带构建对应的 LGPL / GPL 许可证，版权归各自社区所有。
- 本仓库目前仅包含说明文档与 Release 二进制包，不含修改后的服务端源码文件。

## 致谢

- [LibreSpark/LibreTV](https://github.com/LibreSpark/LibreTV) —— 上游开源项目
- ffmpeg、Node.js 及各自的开源社区
