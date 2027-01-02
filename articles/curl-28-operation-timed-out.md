---
layout: default
title: "curl (28) Operation timed out：连接超时和总耗时超时怎么区分？"
description: "检查 connect-timeout 与 max-time、HTTP 状态以及 TCP/TLS 耗时。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# curl (28) Operation timed out：连接超时和总耗时超时怎么区分？

curl 报错 28 表示某个超时条件达到，并没有直接告诉你是 DNS、握手还是下载慢。先从两类时间限制着手。

```bash
curl -sS -o /dev/null --connect-timeout 5 --max-time 15 \
  -w 'dns=%{time_namelookup} connect=%{time_connect} tls=%{time_appconnect} start=%{time_starttransfer} total=%{time_total}\n' \
  https://example.com/
```

在自己的正常网络与获准目标上运行。示例分别给连接阶段和整个请求限制时间。连接阶段包括解析及建立所需连接，完成后仍受整体时间限制。如果没有成功建立 TLS，相关时间字段可能为零，不等于性能非常快。

## 用错误位置选下一步

- 解析阶段超时：对公开域名检查系统 DNS。
- TCP/TLS 建立失败：核对地址、证书、代理设置与网络状态，别关闭证书验证。
- 收到首字节后整体超时：看响应体大小、服务器发送速度和本地网络吞吐。
- 只有一个业务接口超时：优先与该服务状态及请求类型对照。

参考 [curl 手册](https://curl.se/docs/manpage.html)；更完整的指标意义见 [curl 时间拆分](https://docs.joytun.net/network-troubleshooting/articles/curl-dns-tcp-tls-ttfb-speed-test.html)。不要对有副作用的请求无限重试。
