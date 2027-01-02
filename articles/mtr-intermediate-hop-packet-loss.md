---
layout: default
title: "MTR 中间一跳丢包 90%，为什么最终网站正常？"
description: "比较最终目标和中间路由节点的响应，避免误判 ICMP 限速为线路丢包。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# MTR 中间一跳丢包 90%，为什么最终网站正常？

看到 MTR 某个节点丢包 90%，很容易觉得网络坏得厉害。但路由器转发业务流量和回复诊断探测是两件事。某个中间节点可能限制 ICMP 响应，后面的节点却正常。

## 看终点再回头看路径

有 mtr 的 Linux 环境，可对自己获准测试的公开目标做低频、短时间诊断：

```bash
mtr -r -c 10 example.com
```

若中间第三跳丢包高，第四跳到最终目标都低，通常不能据此定性业务流量丢失。若从第三跳之后各跳持续高丢包且终点也高，路径异常值得进一步调查，但仍需用真实 HTTPS 请求核对。地址隐藏、不同方向路由、均衡路径都可能影响探测统计。

## 把 HTTP 和探测放一起看

```bash
curl -I --connect-timeout 8 --max-time 15 https://example.com/
```

连续少量对照，记录成功率和时间段，而不是只贴单次屏幕截图。ICMP 可能被对端限制，真实应用可访问时不必要求每一跳都有响应。

参考 [MTR 项目说明](https://github.com/traviscross/mtr)，相关 [晚高峰延迟与丢包](https://docs.joytun.net/network-troubleshooting/articles/evening-network-latency-packet-loss.html) 和 [curl 分阶段耗时](https://docs.joytun.net/network-troubleshooting/articles/curl-dns-tcp-tls-ttfb-speed-test.html)。
