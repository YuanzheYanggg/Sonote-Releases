# Sonote for macOS

Sonote 将录音和视频转写成可检索的日报，支持按说话人核对原话、回顾讨论和整理待办。

[下载最新正式版](https://github.com/YuanzheYanggg/Sonote-Releases/releases/latest) · [查看历史版本](https://github.com/YuanzheYanggg/Sonote-Releases/releases)

## 安装

适用于配备 Apple Silicon 的 Mac，最低系统版本为 macOS 13。请下载文件名以 `-arm64.dmg` 结尾的安装包。GitHub 自动生成的 Source code 压缩包只包含本发布仓库的说明与发布配置。

1. 下载 DMG 和对应的 `.dmg.sha256` 文件，在下载目录执行 `shasum -a 256 -c Sonote-<版本号>-arm64.dmg.sha256`，将占位符替换为实际版本号。
2. 升级前先备份数据，等任务完成后退出旧版。打开 DMG，将 Sonote 拖入「应用程序」，升级时选择「替换」。
3. 第一次启动需联网配置运行环境。语音模型可在「设置 → 录音转写」中按需下载。

当前安装包使用临时签名，未经 Apple 公证，macOS 可能会拦截首次启动。

## 应用内更新

打开「设置 → 本机状态 → 检查更新」。如果早期版本无法检测更新，可将下面的地址填入「更新源 → 自定义清单地址」，保存后重新检查。

```text
https://github.com/YuanzheYanggg/Sonote-Releases/releases/latest/download/latest.json
```

本仓库只用于分发 Sonote。下载更新无需 GitHub 账号。
