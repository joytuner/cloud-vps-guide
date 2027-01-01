---
layout: default
title: "SSH 报 REMOTE HOST IDENTIFICATION HAS CHANGED？先验证服务器再登录"
description: "正确处理 SSH 主机密钥变更，避免为了登录关闭身份验证。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# SSH 报 REMOTE HOST IDENTIFICATION HAS CHANGED？先验证服务器再登录

重新安装 VPS、迁移服务器以后，SSH 有时会提示远端主机身份发生改变，客户端阻止登录。这个检查很重要，它告诉你：现在接收连接的服务器所提供的主机密钥，和之前记录的不一样。

## 不要一上来就删除记录

确认服务器是不是刚重装、是否更换 IP，或者服务商有没有明确说明更换主机密钥。如果通过云控制台能直接访问服务器，应该从可信渠道核对实际的 SSH host key 指纹，而不是只相信终端报错里显示的新指纹。

在本地查看已记录的主机（示例）：

```bash
ssh-keygen -F your-server.example
```

如果独立核验后确认主机密钥确实合法变更，可以删除这一个主机的旧记录：

```bash
ssh-keygen -R your-server.example
```

如果使用了非默认 SSH 端口，要按实际保存格式核对，例如 [host]:2222。

再次连接时，核对新显示的指纹与先前通过可信渠道取得的指纹一致，再接受。若变更没有合理解释，停止连接并联系服务商，可能有 DNS/IP 错误、服务器替换或其他安全风险。

不要长期设置 StrictHostKeyChecking=no，也不要直接删掉整个 known_hosts。这些做法会损失其他服务器原有的安全保护。

参考：[OpenSSH ssh-keygen 手册](https://man.openbsd.org/man1/ssh-keygen.1)。
