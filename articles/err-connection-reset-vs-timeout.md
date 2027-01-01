---
layout: default
title: "ERR_CONNECTION_RESET 和 ERR_CONNECTION_TIMED_OUT 有什么区别？"
description: "从浏览器报错、TCP 连接、TLS 握手到实际 HTTP 响应，逐层判断网络故障。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# ERR_CONNECTION_RESET 和 ERR_CONNECTION_TIMED_OUT 有什么区别？

两个错误看起来都像“网络不通”，但含义并不相同。`ERR_CONNECTION_RESET` 通常说明已经建立或正在建立的连接被重置，`ERR_CONNECTION_TIMED_OUT` 则表示等待某个网络阶段的结果超过期限。单看错误字符串，不能知道究竟由谁触发。

## 先做一个最小对照

在自己的电脑上执行：

```bash
curl -I --connect-timeout 8 --max-time 20 https://example.com/
curl -v --connect-timeout 8 --max-time 20 https://example.com/
```

Windows 建议用 curl.exe。观察输出停止的位置：

1. 如果域名无法解析，先看 DNS。
2. 如果一直停在 Trying，可能是 TCP 连接未建立。
3. TCP 已连接且 TLS 握手中断，需要检查代理、证书链、网络设备等。
4. TLS 已完成，随后收到重置或响应超时，检查 HTTP 层或远端服务。

不要把完整 verbose 日志上传到论坛，因为其中可能包含请求头、代理信息、Cookie 或其他凭据。也不要加 -k 强行忽略证书错误作为常规解决办法。

## 如何判断是否和线路有关？

在仅改变网络这一项的前提下复测，比如从 Wi-Fi 切至手机热点，同时检查另一个公开网站是否正常。若错误只在某个应用出现，还要检查应用与浏览器是否使用同一套代理设置。针对持续重置问题，记录发生时间、客户端版本和失败阶段，再提交给服务商。

如果已经排除本地设置和目标站点故障，正在寻找新的网络服务，可以了解 **[悦通 JoyTun.Net](https://joytun.net/)**。这是本项目维护方的自家推广，适合想比较实际连通性和长期使用体验的人，不能保证更换线路就解决所有连接错误。

参考：[curl 官方手册](https://curl.se/docs/manpage.html)。
