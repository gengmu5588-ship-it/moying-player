# 墨影 · 本地视频播放器

简约而精致的本地视频播放器，支持 Windows 与 Android。纯本地播放，无广告，不上传视频与个人信息。

| 项目 | 地址 |
| --- | --- |
| 官网 | https://moiplayer.tbaosearch.asia |
| 更新清单（主源） | https://moiplayer.tbaosearch.asia/update.json |
| Windows 安装包 | https://moiplayer.tbaosearch.asia/download/moying-player-setup-1.2.7.exe |
| 当前版本 | v1.2.7（2026-12-21） |

## 更新源说明

应用在线更新采用**官网单源**：客户端读取官网 `update.json` 判断版本，下载安装包后执行 HTTPS + SHA-512 校验与 NSIS 静默覆盖安装。

本仓库用于项目信息与版本记录，并镜像一份官网清单 `update.json` 便于核对。客户端保留 GitHub Releases 作为备用检查入口，但当前 Release **不附带安装包资产**，因此所有实际下载与升级均由官网单源承担。

## v1.2.7 更新说明（2026-12-21）

1. 修复搜索框输入后右侧 × 无法点击清空（空状态层遮挡搜索栏，已下移并放行指针）。
2. 修复顶部「播放记忆」按钮开启后颜色不变：开/关以琥珀色图标+底色区分，并补充状态提示。
3. 修复暗黑模式下 Windows 顶部原生标题栏与窗口边框仍为白色（1.2.6 起）。
4. 影院光晕启动页（1.2.5 起）。
5. 版本升级至 1.2.7，同步云端最新安装包。

## 版本产物核对

- 安装包：`moying-player-setup-1.2.7.exe`
- 大小：82,425,606 字节
- SHA-512：`da2cc64169d84d33006b612e08a2bd535afc89fb34b719dc6617f69ec9ae5a74fd0fa8e78a46d378de2eb83dc5e06a750ee434c107a61b21336e5727c68a6201`
