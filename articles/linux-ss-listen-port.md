---
layout: default
title: "VPS 服务已经启动但端口连不上？用 ss 查监听地址"
description: "从服务监听、云防火墙和实际网络路径三层定位连接故障。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# VPS 服务已经启动但端口连不上？用 ss 查监听地址

在 VPS 上 systemctl 显示 active，外面却访问不了网页，先看进程是否真的在正确的地址和端口监听。active 只表示服务管理器认为单元处于运行状态。

## 服务器本地测试

```bash
ss -ltnp
curl -I --connect-timeout 5 http://127.0.0.1:8080/
```

替换为你控制的服务端口。如果只监听 127.0.0.1，外部无法直接连接该监听器，这是正常的。如果服务应由反向代理对外开放，检查反向代理而不是把应用直接绑到公网。

## 区分本地与远程

本地 curl 成功之后，从有权限的客户端测试该服务实际公开的地址和端口。检查 VPS 云防火墙、系统防火墙和应用自身认证。切忌临时打开所有入站端口；如果需要开放，仅针对指定端口和必要来源，优先使用 TLS、认证和已有管理策略。

若 ss 无法显示进程名，可能需要合适的读取权限。不要把监听列表中内部服务端口全量贴到公开频道。

## 参考与延伸

- [官方文档或技术标准](https://man7.org/linux/man-pages/man8/ss.8.html)
- [systemd 服务反复重启：journalctl 先找第一条异常](https://joytuner.github.io/cloud-vps-guide/articles/systemd-restart-loop-journalctl.html)
