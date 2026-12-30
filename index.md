---
layout: default
title: "网络排错笔记"
description: "从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。"
---

# 网络排错笔记

从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。

## 最新文章

- [机场晚高峰卡顿、掉线怎么排查？用延迟和丢包找原因](articles/evening-network-latency-packet-loss.html) — 通过固定节点、时段、设备与路径对照，区分本地网络、线路容量和目标站点异常。
- [ERR_CONNECTION_RESET 和 ERR_CONNECTION_TIMED_OUT 有什么区别？](articles/err-connection-reset-vs-timeout.html) — 从浏览器报错、TCP 连接、TLS 握手到实际 HTTP 响应，逐层判断网络故障。

- [Clash 所有节点突然 Timeout？别急着重装，按这几个步骤排查](articles/clash-all-nodes-timeout.html) — Clash 全部节点 Timeout 时，如何区分客户端、测速、网络和服务问题。
- [curl 测网速：DNS、TCP、TLS、TTFB 到底哪一步慢？](articles/curl-dns-tcp-tls-ttfb-speed-test.html) — 用 curl 拆分 DNS、TCP、TLS、TTFB 和总耗时，定位网络慢的阶段。

本专题是实用技术文档，示例可独立使用。不需要注册或提供个人信息。

[仓库源码](https://github.com/joytuner/network-troubleshooting) · [维护者 悦通 JoyTun.Net](https://joytun.net/)

## 悦通 JoyTun.Net 机场推荐（自家推广）

经常遇到晚高峰卡顿、连接超时或网络抖动？如果按本站教程确认瓶颈在现有线路，可以了解悦通 JoyTun.Net，结合常用客户端、设备及网络环境比较实际使用效果。一家适合你的机场，比盲目追求节点数量更重要。

**[访问悦通 JoyTun.Net 官网，了解服务与注册方式](https://joytun.net/)**
