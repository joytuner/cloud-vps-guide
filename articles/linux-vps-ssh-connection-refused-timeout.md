---
layout: default
title: "SSH Connection refused 与 Connection timed out：哪个是端口问题？"
description: "分清立即拒绝、超时、认证失败，并核对自己的服务器监听和访问规则。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# SSH Connection refused 与 Connection timed out：哪个是端口问题？

SSH 登录时几秒就被拒绝，与等到超时才失败的情况需要分开看。前者通常是 TCP 连接遭拒绝，后者可能是路径、过滤或目标无响应；两者都不能直接证明云服务器故障。

## 两端分别查

在有权访问的自己服务器上，可在客户端运行：

```bash
ssh -v -o ConnectTimeout=8 user@your-server.example
```

实际域名和账号不要公开。在云厂商授权控制台或现有可信登录中检查：

```bash
ss -lnt
systemctl status sshd
```

服务名也可能是 ssh，按发行版确定。看实际端口及监听地址是否符合原配置；再检查云防火墙、系统防火墙和自己的来源网络。不要直接开启所有端口或把认证改为无密码，尤其不要重启唯一可用的连接路径。

当连接已经建立而出现 Permission denied，才优先检查公钥和授权文件。主机密钥变化必须独立核验。参考 [OpenSSH ssh 手册](https://man.openbsd.org/ssh)，以及 [公钥认证失败](https://docs.joytun.net/cloud-vps-guide/articles/ssh-permission-denied-publickey.html)、[VPS 端口监听](https://docs.joytun.net/cloud-vps-guide/articles/linux-ss-listen-port.html)。
