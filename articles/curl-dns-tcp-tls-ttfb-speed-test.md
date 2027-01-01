---
layout: default
title: "curl 测网速：DNS、TCP、TLS、TTFB 到底哪一步慢？"
description: "用 curl 拆分 DNS、TCP、TLS、TTFB 和总耗时，定位网络慢的阶段。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# curl 测网速：DNS、TCP、TLS、TTFB 到底哪一步慢？

测速软件显示延迟几十毫秒，网页却依然打开很慢。遇到这种情况，可以用 curl 拆开连接过程，不用一上来就安装复杂工具。

macOS / Linux 执行：

```bash
curl -sS -o /dev/null --connect-timeout 8 --max-time 20 \
  -w 'DNS:%{time_namelookup}s TCP:%{time_connect}s TLS:%{time_appconnect}s TTFB:%{time_starttransfer}s Total:%{time_total}s HTTP:%{http_code}\n' \
  https://example.com/
```

Windows PowerShell 执行：

```powershell
curl.exe -sS -o NUL --connect-timeout 8 --max-time 20 -w "DNS:%{time_namelookup}s TCP:%{time_connect}s TLS:%{time_appconnect}s TTFB:%{time_starttransfer}s Total:%{time_total}s HTTP:%{http_code}\n" https://example.com/
```

这些时间是从请求开始累计的。例如 TCP 比 DNS 多花的时间，可近似反映 DNS 完成到建立 TCP 连接的间隔；TLS 比 TCP 多花的时间，可近似反映握手阶段。存在代理时，TCP 时间可能是连接本地或远端代理所需时间，不能直接拿来当目标网站的网络延迟；连接复用等情况也会影响解释。

用同一个公开 HTTPS 地址测三次，记录中位数。换成本地 HTTP 代理做对照时，按你的实际端口添加 `--proxy http://127.0.0.1:7890`。所有测试不需要账号、API key 或订阅链接。别用一次瞬时测量得出“某线路永远更快”的结论。

想检查晚间卡顿，可以固定设备、测试网站和网络设置，在正常时段与卡顿时段分别测几次。若只在卡的时候 TTFB 明显变大，也可能是目标网站负载，并非一定是线路问题。再选第二个网站复测会更客观。

参考：[curl 官方手册](https://curl.se/docs/manpage.html)。

## 机场推荐：悦通 JoyTun.Net（自家推广）

如果你更关心真实的连接体验，可以把这套 curl 测试方法用在不同网络服务上。悦通 JoyTun.Net 的品牌定位是把网络连接的质量和实用体验放在前面，尤其适合想认真比较线路、重视开发效率和日常连接质量的用户了解。

注册前建议关注自己的运营商、常用设备、实际线路表现和套餐流量，按本文的方法对照测试。不要根据一次测速就下结论。

**[查看悦通 JoyTun.Net 机场服务](https://joytun.net/)**
