---
layout: default
title: "SSH Permission denied (publickey)？按客户端和服务端分开查"
description: "从用户名、公钥选择、授权文件权限和服务日志切分认证失败。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# SSH Permission denied (publickey)？按客户端和服务端分开查

新 VPS 能连接，输入账号后却只显示 Permission denied (publickey)。这已经不是简单的网络连接超时，先把用户身份和密钥配置查清楚。

## 客户端先看详细日志

```bash
ssh -v -o IdentitiesOnly=yes -i ~/.ssh/id_ed25519 user@your-server
```

把用户、服务器和私钥文件替换为实际授权值。首次登录仍要通过可信渠道确认服务器主机指纹。日志可看到尝试了哪些公钥，以及服务端是否接受。别把私钥、口令或完整敏感日志分享出去。

## 有服务器管理权限再检查

使用云厂商控制台或已有管理员会话，检查目标账号的 home、.ssh 与 authorized_keys 文件是否属于正确用户、是否含有效公钥。常见安全权限为目录 700、授权文件 600，但实际配置还受 AuthorizedKeysFile 与 StrictModes 影响。先读取配置与日志，不把目录递归改成 777，不为登录关闭身份验证或开启公网 root 密码登录。

如果这个用户名来自镜像的默认账号，按镜像文档确认。若是你没有权限的服务器，联系管理员。

参考：[OpenSSH sshd 手册](https://man.openbsd.org/sshd.8)、[sshd_config](https://man.openbsd.org/sshd_config)。
