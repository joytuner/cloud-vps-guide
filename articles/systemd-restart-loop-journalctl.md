---
layout: default
title: "systemd 服务反复重启：journalctl 先找第一条异常"
description: "查看退出码、重启次数与时间窗口，定位循环重启来源。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# systemd 服务反复重启：journalctl 先找第一条异常

服务重启时最后一行日志往往只是 Start request repeated too quickly，真正异常可能在几秒之前。尽量先收集证据，不重复 restart 覆盖现场。

```bash
systemctl status myapp.service --no-pager
systemctl show myapp.service -p Result -p ExecMainStatus -p NRestarts
journalctl -u myapp.service --since "-20 min" --no-pager
```

将 myapp.service 换成自己的真实服务名。根据时间从第一次异常看起，如果程序退出码非零，查它的参数、配置路径、依赖服务；权限错误则确认 service user 的访问权限。若内核杀进程，另看对应内核日志与资源情况。

## 修复验证

不要一开始调大 RestartSec 或取消启动限制，那会遮住问题。修正一个原因之后验证配置，再按维护窗口重启该服务，确认监听、健康检查和重启次数不再增长。 systemd 单元文件变更才需要对应的 daemon-reload。公开日志前去掉令牌与内部路径。

## 参考与延伸

- [官方文档或技术标准](https://www.freedesktop.org/software/systemd/man/latest/systemctl.html)
- [VPS 备份选快照还是文件级复制？先证明能恢复](https://joytuner.github.io/cloud-vps-guide/articles/vps-backup-snapshot-file-choice.html)
