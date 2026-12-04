# 命令行下载指南

Windows 入口通过 SSH 调用 Ubuntu 下载脚本，再用 SCP 取回成品。Ubuntu 也可以直接运行 Bash 脚本。

## Windows 快速开始

在 Windows 的仓库根目录打开 PowerShell 5.1 或更高版本，并安装 OpenSSH 客户端（`ssh` 和 `scp`）。启动 Ubuntu 虚拟机，确保 SSH 服务正在运行，Windows 的 OpenSSH 配置中已有可登录这台虚拟机的 `ubuntu` 别名。本仓库的实验环境用 VirtualBox NAT 将 Windows 的 `127.0.0.1:2222` 转发到 Ubuntu 的 TCP `22`。[SSH 路径实验](experiments/04-ssh-transfer-paths.md)

在 Ubuntu 上按下节安装下载依赖，并将仓库放在 `~/bilibili-network`。Ubuntu 需要能访问 B 站。先在 Windows 运行以下命令确认 SSH 登录和脚本路径。

```powershell
ssh ubuntu '(test -f ~/bilibili-network/scripts/download/download-bilibili.sh || test -f ~/bilibili-network/download-bilibili.sh) && echo ready'
```

看到 `ready` 后运行下载命令。

```powershell
# 默认下载 P1
.\scripts\download\download-bilibili.ps1 BV1Fb4111732

# 指定分 P 和仓库外的输出目录
.\scripts\download\download-bilibili.ps1 BV1Fb4111732 -Part 1 -OutputDirectory "$HOME\Downloads\bilibili-network\demo"
```

成品默认保存在 Windows 的 `下载` 文件夹下的 `bilibili-network` 子目录，通常是 `%USERPROFILE%\Downloads\bilibili-network`。脚本接收 BV 号，用 `-Part` 指定分 P，用 `-OutputDirectory` 指定保存位置，成品命名为 `BV号_p编号.mp4`。

Windows 入口通过 `ssh ubuntu` 调用 Ubuntu 脚本，再用 `scp` 取回 MP4。Ubuntu 端保留副本，路径为 `~/Downloads/bilibili-network/windows-<运行标识>/` 下的同名文件。Windows 目标已存在时，入口提示并正常退出，保留原文件。下载或传输失败时会报告失败阶段并返回非零状态，未完成的本地传输文件会清理。

### 批量清单

用 `-ListPath` 读取 UTF-8 文本清单。每行写一个 BV 号，后面可用空格或制表符加分 P 编号。没有行内编号时，使用命令行的 `-Part`，省略该参数时使用 P1。空行及以 `#` 开头的整行注释会被跳过。

```text
# videos.txt
BV1Fb4111732 1
BV1Fb4111732
```

```powershell
$out = Join-Path $HOME 'Downloads\bilibili-network\batch'
.\scripts\download\download-bilibili.ps1 -ListPath .\videos.txt -OutputDirectory $out
```

清单按行执行。重复项或已有成品会列入 `Existing`，失败的行会列入 `Failed`，其余行继续执行。末尾按原行号列出 `Saved`、`Existing` 和 `Failed`。有失败时，批次结束后返回非零状态。

失败后，先按汇总修正清单中的无效行，或解决 Ubuntu 下载、SCP 连接错误，再用原清单和原输出目录重跑。已完成的 MP4 会跳过，失败的条目从头下载。传输使用独立的 `.part` 文件，SCP 成功且收到数据后才保存为成品。异常退出留下的 `.part` 不会被视为已有 MP4。

```powershell
.\scripts\download\download-bilibili.ps1 -ListPath .\videos.txt -OutputDirectory $out
```

实际下载会分别输出 `Ubuntu download and merge` 和 `SCP retrieval` 的耗时。已有成品直接跳过，无需连接 Ubuntu。[第二版计时与验收](experiments/07-download-timing.md)

## Ubuntu 直接下载

在 Ubuntu 安装 FFmpeg 和 Python 虚拟环境，再安装实测用的 `yt-dlp`。

```bash
sudo apt update
sudo apt install ffmpeg python3-venv curl
tools_dir="$HOME/.local/share/bilibili-network"
python3 -m venv "$tools_dir/venv"
"$tools_dir/venv/bin/python" -m pip install yt-dlp==2026.10.26
```

脚本先查找 `PATH` 上的 `yt-dlp` 和 `ffmpeg`，再分别查找 `$tools_dir/venv/bin/yt-dlp` 和 `$tools_dir/bin/ffmpeg`。Ubuntu 的 `ffmpeg` 软件包也提供 `ffprobe`。如使用实验中的静态 FFmpeg，将 `ffmpeg` 和 `ffprobe` 放在 `$tools_dir/bin`，并加入 `PATH` 后再执行下面的 `ffprobe` 命令。[FFmpeg 静态构建](https://johnvansickle.com/ffmpeg/)

在 Ubuntu 的仓库根目录运行。

```bash
# 默认下载 P1 到 ~/Downloads/bilibili-network
bash ./scripts/download/download-bilibili.sh BV1Fb4111732

# 指定分 P 和输出目录
bash ./scripts/download/download-bilibili.sh --part 1 --output "$HOME/Downloads/bilibili-network/demo" \
  'https://www.bilibili.com/video/BV1Fb4111732/'

ffprobe -v error -show_entries stream=codec_name,codec_type,width,height -of json \
  "$HOME/Downloads/bilibili-network/demo/BV1Fb4111732_p1.mp4"
```

Bash 脚本接收 BV 号、`bilibili.com/video/BV…` 视频页链接，或直接跳转到该类页面的 `b23.tv` 短链接。用 `-p` 或 `--part` 指定分 P，省略时下载 P1，链接内的 `p` 参数会被忽略。用 `-o` 或 `--output` 指定输出目录。

脚本忽略本机 yt-dlp 配置，匿名选择 360p 格式，并在需要时用 FFmpeg 合并音视频。若目标已存在、没有匿名可用的 360p，或下载与合并失败，脚本会提示并返回非零状态。更多选项见 `bash ./scripts/download/download-bilibili.sh --help`。

## Windows 端到端验收

2026-11-20 在 Windows 游戏本上，通过 `ssh ubuntu` 下载 `BV1Fb4111732` 的 P1 到新建的本地目录。Windows 与 Ubuntu 的 MP4 均为 36,881,744 字节，SHA-256 均为 `5d1f9fdd32d7aeec7b195f169381f8ae43a9028770044bd19777696961346c6e`。`ffprobe` 读到 H.264 640 × 360 视频和 AAC 音频，时长约 634.57 秒。相同命令再次运行时提示 `Already exists. Keeping:`，本地文件的大小、修改时间和 SHA-256 均保持一致。
