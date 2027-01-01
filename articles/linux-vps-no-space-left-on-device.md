---
layout: default
title: "VPS 磁盘明明还有空间却报 No space left on device？看 inode"
description: "用 df、du 和 inode 使用率判断 Linux 空间耗尽原因。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# VPS 磁盘明明还有空间却报 No space left on device？看 inode

服务器写不了日志、数据库报 No space left on device，有时候不是容量真的用完了，而是文件系统可用的 inode 耗尽，尤其是产生大量小文件的缓存或者临时目录。

## 先做只读检查

```bash
df -h
df -i
du -sh /var/log
```

df -h 查看文件系统的数据块容量，df -i 查看 inode 使用情况。不要只看根目录的总容量；应用可能写在另外一个挂载点，而报错来自该挂载点。

在知道可疑的目录后，可以用 du -sh 指定目录范围查看，而不是直接遍历全盘。大目录扫描可能消耗 I/O，正在提供服务的机器要避免高峰时这样做。

## 常见两种情况

- Space Usage 接近满：检查日志轮转、镜像、缓存、历史备份与数据库目录。
- IUse% 接近满但容量还很多：优先找大量小文件来源，理解程序为什么产生它们。

清理以前先确认文件归属、保留期限以及是否被正在运行的进程使用。重要数据需要有备份。不要直接运行 rm -rf /var/log 或删除数据库目录，更别用清空系统目录来“试一下”。

恢复空间之后重新检查 df，确认应用真的能写入，并调整日志轮转和磁盘监控策略，避免过几天再次故障。

参考：[GNU Coreutils 文件空间使用](https://www.gnu.org/software/coreutils/manual/coreutils.pdf#page=164)。
