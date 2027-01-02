---
layout: default
title: "VPS CPU 只有 10%，Load Average 却很高？先看 I/O 等待"
description: "用 uptime、vmstat 和进程状态区分运行队列与阻塞任务。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# VPS CPU 只有 10%，Load Average 却很高？先看 I/O 等待

Linux VPS 上 CPU 使用率不高，但 load average 持续升高，有可能是 I/O 阻塞。Linux 的 load 包含可运行任务和不可中断睡眠任务，并不是简单的 CPU 百分比。

```bash
uptime
nproc
vmstat 1 5
ps -eo stat,pid,comm | awk '$1 ~ /^D/'
```

只读操作，不访问其他用户的敏感进程参数。vmstat 中 r 是运行队列，b 是阻塞进程，wa 为 I/O wait；第一行常是自启动以来平均值，重点看后续间隔数据。若 r 长期超出逻辑 CPU 数且 CPU 忙，可能是计算压力；若 b 较高、磁盘等待明显，则应查存储与业务请求。

生产环境不要看到 D 状态就随意杀进程，先查看服务日志、磁盘容量和云厂商状态。负载的阈值应结合 CPU 数以及应用延迟，不能凭某个数字宣布 VPS 过载。

参考 [Linux proc 文档](https://docs.kernel.org/filesystems/proc.html)；相关 [VPS inode 耗尽](https://docs.joytun.net/cloud-vps-guide/articles/linux-vps-no-space-left-on-device.html)、[systemd 重启循环](https://docs.joytun.net/cloud-vps-guide/articles/systemd-restart-loop-journalctl.html)。
