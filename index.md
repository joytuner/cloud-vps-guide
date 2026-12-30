---
layout: default
title: "云服务器与 VPS 实战"
description: "Linux 服务器、SSH、VPS、备份、服务部署和网络诊断。"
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

后续将按真实技术问题持续补充独立教程；本文档的示例可独立使用。

维护者：[悦通 JoyTun.Net](https://joytun.net/) · [反馈技术问题](https://github.com/joytuner/cloud-vps-guide/issues)
