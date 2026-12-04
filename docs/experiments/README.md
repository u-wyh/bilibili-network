# 网络实验索引

| 报告 | 实验与观察 |
| --- | --- |
| [01 · 首次手动下载](01-manual-download.md) | 在 Ubuntu 匿名下载公开视频，合并音视频流，并用 ffprobe 核验成品。 |
| [02 · B 站代理抓包](02-network-capture.md) | 在 Ubuntu 抓取下载期间的流量，观察到虚拟机向 Windows 代理发送明文 HTTP CONNECT，随后通过隧道进行 TLS 1.3 通信。 |
| [03 · HTTP、HTTPS 与 CONNECT](03-http-https-lab.md) | 在回环和 Host-Only 链路对照同一文件的 HTTP 与 HTTPS 下载，抓包可直接读到 HTTP 请求路径，也能看到 HTTPS 的 TLS 握手。 |
| [04 · NAT 转发与 Host-Only 直连](04-ssh-transfer-paths.md) | 核对两端 SSH 连接并测量 SCP 上传，确认 VirtualBox NAT 把 Windows 的 `2222` 转发到 Ubuntu 的 `22`，Host-Only 则直接连接 `22`。 |
| [05 · TCP 延迟](05-tcp-latency.md) | 在隔离客户端给出站流量增加 80 ms，Host-Only 的 TCP 建连中位数从 1.032 ms 升至 84.113 ms，下载总耗时也随之上升。 |
| [06 · 游戏本与 Ubuntu 的双向 SCP](06-local-ssh.md) | 在 NAT 和 Host-Only 上各测五轮上传与下载，本轮 Host-Only 上传中位耗时更短，NAT 下载中位耗时更短。 |
| [07 · 第二版下载计时与双路径取回](07-download-timing.md) | 分开计量真实下载与 SCP 取回，并复用同一 Ubuntu 成品对照两条取回路径，十次均通过 SHA-256 校验。 |
| [08 · TCP 丢包与传输恢复](08-tcp-loss-recovery.md) | 在隔离容器中测三档出站丢包并抓到 TCP 补段，再用单连接重置验证 curl 留下残片、重新请求可完整取回。 |
| [09 · HTTP 断点续传与 If-Range](09-http-range-resume.md) | 在相同断点对照三种 HTTP 恢复请求，确认 ETag 匹配时只取回缺失部分，旧 ETag 会得到完整的新文件。 |
| [10 · 游戏本到轻薄本的 SSH 传输](10-lightbook-ssh-transfer.md) | 用同一文件比较 Ubuntu Host-Only 与轻薄本 Tailscale 直连的 SCP 上传，并用 SSH 套接字和 Tailscale 状态验证路径。 |

[断点续传论文 PDF](../../papers/HTTP断点续传实验研究.pdf) · [返回项目首页](../../README.md)
