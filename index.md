---
layout: default
title: "网络排错笔记"
description: "从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。"
last_modified_at: 2027-01-02
---

# 网络排错笔记

从 DNS、TCP、TLS 到 Clash 与网络质量，逐步找出连接异常的原因。

## 最新文章

- [MTR 中间一跳丢包 90%，为什么最终网站正常？](articles/mtr-intermediate-hop-packet-loss.html) — 比较最终目标和中间路由节点的响应，避免误判 ICMP 限速为线路丢包。（技术）
- [curl (28) Operation timed out：连接超时和总耗时超时怎么区分？](articles/curl-28-operation-timed-out.html) — 检查 connect-timeout 与 max-time、HTTP 状态以及 TCP/TLS 耗时。（技术）
- [机场线路怎么比较？平均延迟不够，看看 P95 与失败率](articles/network-latency-p95-average-choice.html) — 从少量真实任务的延迟分布与失败记录选择个人网络方案。（分享推荐）
- [科学上网看视频总缓冲？分清启动慢、画质下降和中途卡住](articles/proxy-video-buffering-throughput-time.html) — 利用正常合法视频应用自身指标对照信号、码率和连接稳定性。（经验与推荐）
- [Wi-Fi 显示 1200 Mbps，机场网页却很慢？链路速率不是实际网速](articles/network-wifi-router-link-speed-vs-internet.html) — 解释设备到路由器的协商速率与端到端有效吞吐的不同。（经验与推荐）

- [机场节点测速显示很快，实际网页却慢？测试地址并不等于日常网站](articles/proxy-health-check-vs-real-site.html) — 区分客户端健康检查的测试目标和真实应用连接表现。（经验与推荐）

- [一上传文件，全家网络都卡？用负载前后的 Ping 检查 Bufferbloat](articles/bufferbloat-upload-latency.html) — 对比空闲和上传时延迟，定位队列积压与 Wi-Fi 干扰。（技术）
- [浏览器出现 HTTP 407 Proxy Authentication Required：怎样检查代理认证](articles/http-proxy-407-auth.html) — 通过响应头、代理配置和本机测试分清代理认证与目标服务器登录。（技术）
- [视频会议、远程办公选网络服务：稳定比测速峰值更重要](articles/network-plan-for-video-calls.html) — 以真实会议、文件同步与长连接测试作为比较依据。（分享推荐）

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
