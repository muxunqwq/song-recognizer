# 听歌识曲（Song Recognizer）

Windows 免安装听歌识曲软件：后台自动识别电脑正在播放的歌曲，一键识别视频/直播中的背景音乐（抗人声/杂音增强）。

## 快速开始

1. 到右侧 [Releases](../../releases) 下载最新版压缩包
2. 解压后双击 SongRecognizer.exe
3. 播放音乐或视频即可自动识别；点「🎬 识别视频背景音乐」可识别视频里的 BGM

- 网页版面板：http://127.0.0.1:8756
- 系统要求：Windows 10/11（WebView2 Runtime，一般自带）
- 详细说明见压缩包内《使用说明.txt》

## 给 DeepSeek Harness 用户

Releases 里附有 dsh-music-recognizer-*.tgz 插件组合包：在 DSH 插件管理页安装，
即可在 AI 会话中问“这是什么歌”。安装后把插件配置中的 ackendDir 改为软件解压目录。

## 隐私

软件完全本地运行：录制的声音仅用于向 Shazam 查询歌曲指纹，识别历史保存在本地 history.jsonl。