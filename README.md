# 墨影 · 本地视频播放器

简约而精致的本地视频播放器，支持 Windows 与 Android。纯本地播放，无广告，不上传视频与个人信息。

| 项目 | 地址 |
| --- | --- |
| 官网 | https://moiplayer.tbaosearch.asia |
| 更新清单（主源） | https://moiplayer.tbaosearch.asia/update.json |
| Windows 安装包 | https://moiplayer.tbaosearch.asia/download/moying-player-setup-1.2.3.exe |
| 当前版本 | v1.2.3（2026-12-07） |

## 更新源说明

应用在线更新采用**官网单源**：客户端读取官网 `update.json` 判断版本，下载安装包后执行 HTTPS + SHA-512 校验与 NSIS 静默覆盖安装。

本仓库用于项目信息与版本记录，并镜像一份官网清单 `update.json` 便于核对。客户端保留 GitHub Releases 作为备用检查入口，但当前 Release **不附带安装包资产**，因此所有实际下载与升级均由官网单源承担。

## v1.2.3 更新说明（2026-12-07）

1. 播放器图标中间的双箭头改为红色，官网、安装包与启动页统一换新。
2. 修复「该视频无法播放」：视频文件被移动或重命名后自动按文件名与大小重新定位并续播，找不到时提供重新定位 / 系统播放器打开 / 移除记录。
3. 音量滑轨弹出后静默 3 秒无操作自动收起。
4. 多屏播放悬浮模式新增「边框吸附」开关，视频贴近窗口边缘自动吸附。
5. 版本升级至 1.2.3，同步云端最新安装包。

## 版本产物核对

- 安装包：`moying-player-setup-1.2.3.exe`
- 大小：82,598,913 字节
- SHA-512：`58a5ccc819bcc50ff2b03da87ae217e8315e5e8e4ecc23e7b22b195c63705e405ed7b81a15f789335f01b2de052fa3a5571793696b4a9ba7c7cc92fbbc2fe1fe`
