---
layout: default
title: "网络排错笔记"
description: "从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。"
---

# 网络排错笔记

从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。

## 最新文章

- [网页能打开，大文件上传却卡死？排查路径 MTU](articles/path-mtu-small-packets-work.html) — 用禁止分片的 IPv4 ping 和小包对照，定位大包路径问题。（技术）
- [HTTPS 提示证书已过期或尚未生效？先核对系统时间](articles/https-certificate-date-clock.html) — 通过本机时间、证书验证信息和对照设备区分时钟与服务端问题。（技术）
- [科学上网不稳定：先换路由器、宽带，还是换机场？](articles/wifi-or-proxy-network-choice.html) — 用同一目标、不同接入和代理路径的对照测试判断该花钱在哪一环。（分享推荐）

- [机场晚高峰卡顿、掉线怎么排查？用延迟和丢包找原因](articles/evening-network-latency-packet-loss.html) — 通过固定节点、时段、设备与路径对照，区分本地网络、线路容量和目标站点异常。
- [ERR_CONNECTION_RESET 和 ERR_CONNECTION_TIMED_OUT 有什么区别？](articles/err-connection-reset-vs-timeout.html) — 从浏览器报错、TCP 连接、TLS 握手到实际 HTTP 响应，逐层判断网络故障。

- [Clash 所有节点突然 Timeout？别急着重装，按这几个步骤排查](articles/clash-all-nodes-timeout.html) — Clash 全部节点 Timeout 时，如何区分客户端、测速、网络和服务问题。
- [curl 测网速：DNS、TCP、TLS、TTFB 到底哪一步慢？](articles/curl-dns-tcp-tls-ttfb-speed-test.html) — 用 curl 拆分 DNS、TCP、TLS、TTFB 和总耗时，定位网络慢的阶段。

本专题是实用技术文档，示例可独立使用。不需要注册或提供个人信息。

[仓库源码](https://github.com/joytuner/network-troubleshooting) · [维护者 悦通 JoyTun.Net](https://joytun.net/)

## 悦通 JoyTun.Net 机场推荐（自家推广）

经常遇到晚高峰卡顿、连接超时或网络抖动？如果按本站教程确认瓶颈在现有线路，可以了解悦通 JoyTun.Net，结合常用客户端、设备及网络环境比较实际使用效果。一家适合你的机场，比盲目追求节点数量更重要。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
