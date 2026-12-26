# Lirvessa

Lirvessa（原名 Lofira）是面向游戏开发者和美术设计师的 Windows 素材管理工具。你可以用文件夹、标签、颜色和收藏整理图片，导入时可以选择托管副本或引用原文件。

## 下载与更新

请从 [Lirvessa 发布页](https://github.com/gaolei0001/Lirvessa-Releases/releases) 选择版本。标有 Pre-release 的版本仅建议用测试副本体验。日常使用请等待正式版发布，再从[最新稳定版](https://github.com/gaolei0001/Lirvessa-Releases/releases/latest)下载。

| 版本 | 在 Assets 中选择 |
| --- | --- |
| Lirvessa 安装版发布后 | `Lirvessa-v版本号-win64-setup.exe` |
| 历史 Lofira rc.7 和 rc.8 | `Lofira-v版本号-win64-setup.exe` 或原版 ZIP |

历史版本保留原文件名和签名。其余附件供更新、校验和版本查询使用。GitHub 自动生成的 Source code 压缩包只含说明文件。

## 从 Lofira 切换

旧客户端使用原来的更新地址和签名清单。首次切换请在 Lirvessa 安装版发布后手动安装。

1. 等待写入结束，退出旧客户端，备份整个素材库文件夹。引用模式下的原文件需要另行备份。
2. 将 Lirvessa 安装到独立目录，避免覆盖旧程序。打开已有素材库时，选择完整的 `.lofira` 文件夹，无需改名。
3. 新建素材库默认使用 `.lirvessa` 文件夹。请勿用新旧客户端同时打开同一个库。

后续可在「设置 → 关于 Lirvessa」检查更新。客户端会校验更新清单和下载包的数字签名。手动下载时，可用 PowerShell 的 `Get-FileHash` 与该版本的 `SHA256SUMS.txt` 比对。

支持 Windows 10 或 11 x64，需要 [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/)、系统媒体组件和 Universal CRT。Windows 程序尚未签署 Authenticode，请保持系统安全防护开启。
