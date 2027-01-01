---
layout: default
title: "Linux VPS 进程突然没了？用 journalctl 查 OOM Killer"
description: "用内核日志和服务状态判别内存耗尽与普通应用崩溃。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Linux VPS 进程突然没了？用 journalctl 查 OOM Killer

服务跑一会儿就退出，没有应用错误日志，服务器重启后暂时好了。此时别先把重启脚本设成每分钟跑一次，先看操作系统有没有杀掉进程。

## 从只读日志开始

在采用 systemd 的 Linux 上运行（部分日志需要管理员权限）：

```bash
free -h
journalctl -k -b --no-pager | grep -Ei 'oom|out of memory|killed process'
journalctl -u your-service --since "1 hour ago" --no-pager
```

服务名替换为自己维护的 unit 名称。内核日志中出现明确的 OOM 记录，并与服务退出时间一致，才是比较强的证据。当前 `free -h` 很宽松不代表故障时也宽松。容器还可能因为 cgroup 限额触发内存问题，检查容器限制与退出状态。

## 下一步不是盲目扩容

查看是一次突发流量、并发任务、缓存还是持续增长。可以先降低自己应用的并发并记录效果，再调整内存配置。需要扩容时根据测得的峰值和业务增长留余量。别清除日志或把所有进程设为不受内存回收影响。

参考：[systemd journalctl 官方手册](https://www.freedesktop.org/software/systemd/man/latest/journalctl)。
