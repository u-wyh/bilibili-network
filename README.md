# B 站浏览与缓存

在 Windows 或 Linux 桌面浏览 B 站，将可缓存的视频保存为 MP4，并在应用里管理本地文件。

## 演示路线

使用允许缓存的视频，在桌面版打开视频页，选择分集、清晰度与目录。缓存结束后，在应用的本地缓存列表中找到该分集，可直接验证缓存文件和视频之间的对应关系。支持的平台与启动方式见下方的下载说明。

阅读源码可以沿 [桌面入口](app/main.py) → [缓存任务](app/cache_worker.py) → [本地索引](app/cache_library.py) 追踪这条流程。

## 下载桌面版

| 平台 | 下载 | 安装与启动 |
| --- | --- | --- |
| Windows x64 | [EXE 安装包](https://github.com/u-wyh/bilibili-network/releases/download/v0.1.2/Bilibili-Cache-Setup-v0.1.2-x64.exe) | 双击安装，从开始菜单打开。应用内预览需要 Microsoft Edge WebView2。 |
| Linux x64 | [tar.gz 压缩包](https://github.com/u-wyh/bilibili-network/releases/download/v0.1.3/bilibili-cache-linux-x64.tar.gz) | 解压后在图形桌面运行 `bash ./Bilibili-Download.sh`，需要 Python 3.10+ 和 venv。 |

首次安装运行组件需要联网。[发布记录与 SHA-256 校验文件](https://github.com/u-wyh/bilibili-network/releases)

## 缓存视频

1. 在应用里搜索视频或打开播放页。需要账号权限时，用顶部的 **登录 B 站** 登录。
2. 点击 **缓存当前视频**，或用 **选集缓存** 按列表序号批量选择分集。
3. 保存完成后，在 **本地缓存** 播放或删除 MP4。默认保存到系统下载目录下的 `bilibili-network/`。

<details>
<summary>批量选集、登录与播放说明</summary>

- 开启 **点击卡片直接缓存** 后，点击视频卡片就会入队。选集窗口支持全选和按序号选择区间，例如 98 到 110。
- 桌面版在本机合并 MP4，保留同名成品。缓存列表跨重启保留，删除文件需要确认。
- Windows 使用系统保护缓存账号的登录信息。WebView2 预览与缓存账号分别保存会话，预览要求登录时可在该页登录。Linux 跨重启保留缓存账号需要已解锁的 Secret Service 密钥环。
- 内置预览不能播放时，可以用 **用系统浏览器观看** 打开当前分集。[Linux 常见问题](docs/build-and-release.md#linux-常见问题)

</details>

请在法律允许或已获授权的范围内保存内容。 [使用说明与免责声明](docs/DISCLAIMER.md)

## 源码与文档

| 位置 | 用途 |
| --- | --- |
| [app/](app/) | 桌面应用源码，包括浏览界面、下载队列和本地缓存。 |
| [scripts/desktop/](scripts/desktop/) | 从源码启动桌面版的脚本。 [启动步骤](docs/build-and-release.md#从源码启动) |
| [scripts/download/](scripts/download/) | 命令行下载和通过 SSH/SCP 取回视频的脚本。 [命令行指南](docs/command-line.md) |
| [packaging/](packaging/) | Windows 安装包和 Linux 发布包的构建脚本。 [构建与发布](docs/build-and-release.md#打包) |
| [docs/](docs/) | [网络实验索引](docs/experiments/README.md)、[更新日志](docs/CHANGELOG.md)和[贡献指南](docs/CONTRIBUTING.md)。 |
| [papers/](papers/) | 项目实现论文和配套的 HTTP 断点续传实验论文。 |

## 论文

| 论文 | 阅读与源码 |
| --- | --- |
| B 站浏览与缓存工具的设计与实现 | [PDF](papers/B站浏览与缓存工具的设计与实现.pdf) · [LaTeX](papers/B站浏览与缓存工具的设计与实现.tex) |
| 基于强 ETag 的 HTTP 断点续传实验研究 | [PDF](papers/HTTP断点续传实验研究.pdf) · [LaTeX](papers/HTTP断点续传实验研究.tex) |

<details>
<summary>从 LaTeX 源码编译</summary>

在 `papers/` 目录运行以下命令。

```powershell
tectonic "B站浏览与缓存工具的设计与实现.tex"
tectonic "HTTP断点续传实验研究.tex"
```

也可以用 XeLaTeX 将每份源稿编译两次。需要 CTeX、TikZ 和 `arphic-ttf` 中文字体包。

</details>
