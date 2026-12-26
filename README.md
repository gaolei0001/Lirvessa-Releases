# Lofira

Lofira 是面向游戏开发者和美术设计师的 Windows 素材管理工具。可以按文件夹、标签、颜色和收藏整理图片，在独立素材库中浏览和搜索。导入时可选择托管副本或引用原文件。

## 下载与更新

请在 [Releases](https://github.com/gaolei0001/Lofira-Releases/releases) 查看版本记录。日常使用请选择没有 Pre-release 标记的正式版。首次正式发布后，[最新稳定版](https://github.com/gaolei0001/Lofira-Releases/releases/latest) 将自动指向最新正式发行。若只有预发布版，请仅使用测试副本体验。

| 用途 | 在 Assets 中选择 | 使用方法 |
| --- | --- | --- |
| 安装版 | Lofira-v版本号-win64-setup.exe | 安装到当前用户目录，升级时保留原位置 |
| 免安装版 | Lofira-v版本号-win64.zip | 完整解压到独立可写目录，保留 Lofira.portable，双击 Lofira.exe |

其余文件供更新器、校验和版本查询使用。GitHub 自动生成的 Source code 压缩包只包含本页说明。请勿将安装版和免安装版解压到同一目录。

支持 Windows 10 或 11 x64，需要 [WebView2 Evergreen](https://developer.microsoft.com/microsoft-edge/webview2/)、系统媒体组件及 Universal CRT。请保持 Windows 安全防护开启。用 PowerShell 的 Get-FileHash 对照对应版本 SHA256SUMS.txt。客户端会验证更新清单和包的数字签名。Windows 程序尚未签署 Authenticode。

在「设置 → 关于 Lofira」检查更新。预发布版可升级到同系列后续候选版或正式版，正式版仅接收稳定更新。升级前请等待写入结束，退出后备份完整素材库，另行备份引用的原文件。

每个版本的说明、下载、校验值与 version.json 均随对应 Release 保存。已发布的包不原位替换。
