---
layout: default
title: "云服务器与 VPS 实战"
description: "Linux 服务器、SSH、VPS、备份、服务部署和网络诊断。"
last_modified_at: 2027-01-02
---

# 云服务器与 VPS 实战

Linux 服务器、SSH、VPS、备份、服务部署和网络诊断。

## SSH 登不上，先分清连接与认证

在自己的服务器上正常使用 SSH 时，可以临时加 -v 查看诊断日志：

```bash
ssh -v -o ConnectTimeout=10 user@your-server.example
```

如果提示连接超时，先检查服务器状态、端口及云防火墙规则；如果出现 Permission denied，则优先核对用户名、公钥和授权策略。不要为了排查随意开放所有端口，也不要关闭主机密钥验证。公开日志前应隐藏主机专用地址、账号和私钥信息。

## 文章索引

- [VPS CPU 只有 10%，Load Average 却很高？先看 I/O 等待](articles/linux-vps-load-average-cpu-io.html) — 用 uptime、vmstat 和进程状态区分运行队列与阻塞任务。（技术）
- [SSH Connection refused 与 Connection timed out：哪个是端口问题？](articles/linux-vps-ssh-connection-refused-timeout.html) — 分清立即拒绝、超时、认证失败，并核对自己的服务器监听和访问规则。（技术）
- [VPS 的 1 Gbps 和每月 1 TB 是一回事吗？网络成本选购指南](articles/vps-bandwidth-transfer-cost-choose.html) — 比较云主机端口带宽、月度流量、入站出站规则和实际总支出。（分享推荐）

- [VPS 服务已经启动但端口连不上？用 ss 查监听地址](articles/linux-ss-listen-port.html) — 从服务监听、云防火墙和实际网络路径三层定位连接故障。（技术）
- [systemd 服务反复重启：journalctl 先找第一条异常](articles/systemd-restart-loop-journalctl.html) — 查看退出码、重启次数与时间窗口，定位循环重启来源。（技术）
- [VPS 备份选快照还是文件级复制？先证明能恢复](articles/vps-backup-snapshot-file-choice.html) — 按恢复目标、数据库一致性和外部副本成本选择备份方案。（分享推荐）

- [SSH Permission denied (publickey)？按客户端和服务端分开查](articles/ssh-permission-denied-publickey.html) — 从用户名、公钥选择、授权文件权限和服务日志切分认证失败。（技术）
- [Linux VPS 进程突然没了？用 journalctl 查 OOM Killer](articles/linux-vps-oom-killed-journalctl.html) — 用内核日志和服务状态判别内存耗尽与普通应用崩溃。（技术）
- [VPS 怎么选地区？测速之前先确定业务与实际预算](articles/choose-vps-region-network-test.html) — 选择机房时同时考虑延迟、丢包、流量费、运维和数据位置。（分享推荐）

- [SSH 报 REMOTE HOST IDENTIFICATION HAS CHANGED？先验证服务器再登录](articles/ssh-remote-host-identification-changed.html) — 正确处理 SSH 主机密钥变更，避免为了登录关闭身份验证。
- [VPS 磁盘明明还有空间却报 No space left on device？看 inode](articles/linux-vps-no-space-left-on-device.html) — 用 df、du 和 inode 使用率判断 Linux 空间耗尽原因。

持续补充独立技术教程；本文档与文章中的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/cloud-vps-guide/issues)

## 悦通 JoyTun.Net 机场推荐（自家推广）

本站记录 VPS 与服务器实战。如果你另外有个人设备的网络访问和生产力连接需求，悦通 JoyTun.Net 提供另一类网络服务选择，可进官网了解适用场景；它并不是 VPS 主机或云服务器的替代品。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
