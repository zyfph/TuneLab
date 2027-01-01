# 调参实验室 TuneLab · 更新分发（轻壳版）

本仓库是桌面版 TuneLab 的**更新分发源**。2.3 起采用轻壳架构：安装包只有 0.2MB
（C# 轻启动器 + 系统 Edge 呈现网页界面），日常更新只下载一个约 190KB 的**网页更新包**
（`tunelab-app-x.y.z.zip`），不再整包重装。

## 仓库里有什么

| 文件 | 用途 | 大小 |
|---|---|---|
| `TuneLab-2.3.0-Setup.exe` | 安装器（轻壳整包，含启动器 + 当前版网页文件） | 0.2 MB |
| `tunelab-app-2.3.0.zip` | **轻量版更新包**（应用内更新自动下载的就是它） | 0.2 MB |
| `updates/latest.json` | 更新清单（版本号、更新包地址、SHA256） | 1 KB |

## 怎么安装

1. 下载 `TuneLab-2.3.0-Setup.exe`，双击安装（约 0.5MB，不需要管理员权限，
   不需要另装浏览器——真机调参使用系统 Edge，Win10/11 自带）。
2. Windows 提示「未知发布者」属正常（未买代码签名证书）：点「更多信息 → 仍要运行」。
3. 装完双击 TuneLab：启动器在本地起一个小服务并用 Edge 打开应用窗口；**关掉窗口
   应用只是退到后台**，右下角托盘「TuneLab 服务运行中」→ 右键可「打开 TuneLab／
   运行自检／退出 TuneLab 服务」。

## 怎么更新（应用内，两步）

1. 打开 TuneLab → 页脚「检查更新」（启动约 3 秒也会自动检查一次，设置里可关）。
2. 发现新版本 →「立即更新」→ 自动下载**约 190KB 的轻量更新包** → SHA256 校验 →
   内置服务替换文件 → 页面自动刷新。**全程不用重装、不用等大包下载。**

- **没有网也能更新**：把新版 `tunelab-app-x.y.z.zip` 手动放进安装目录 `updates`
  文件夹也可以；重大版本（换安装器那种）才需要重新下载 Setup 覆盖安装。
- **隐私**：仅在检查与下载更新时访问 GitHub，不上传任何数据。

## 卸载

开始菜单 → TuneLab → 「卸载 调参实验室 TuneLab」；或运行安装目录里的
`Uninstall.exe`；或 Windows 设置 →「应用」→ TuneLab。升级保留 `updates\` 与
`profile\`（你的设置），卸载才会清掉。

## 给维护者：发版流程（顺序不能反）

1. 本地 `python tools/build-light.py`，得到新 `tunelab-app-x.y.z.zip`，记录 SHA256 与字节数。
2. 先把新更新包传到本仓库**根目录**，确认 raw 地址能下载。
3. 再更新 `updates/latest.json`（`latest`/`notes`/`files[0].{version,url,sha256,size}`，
   `url` 用 raw 直链，`sha256` 与新 zip 逐字一致）。
4. 如需换安装器（启动器升级/重大版本）：同法先传新 Setup exe，再改 README 表格。

## 换源（高级）

安装目录放一个 `update-url.txt`（非空首行为合法 http/https 的 latest.json 地址），
更新源即指向镜像或内网；删除该文件恢复默认 GitHub 源。
