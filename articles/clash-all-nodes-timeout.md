---
layout: default
title: "Clash 所有节点突然 Timeout？别急着重装，按这几个步骤排查"
description: "Clash 全部节点 Timeout 时，如何区分客户端、测速、网络和服务问题。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# Clash 所有节点突然 Timeout？别急着重装，按这几个步骤排查

如果所有节点一夜之间全变成 Timeout，第一反应往往是订阅失效。其实也可能是测速地址、客户端内核或者系统网络配置的问题。Clash Verge Rev 的 [Issue 列表](https://github.com/clash-verge-rev/clash-verge-rev/issues) 里有多次类似反馈。

## 1. 看实际连接，不要只看测速数字

先打开你平时使用的网页，并观察客户端的连接记录。如果网页还能打开，只是延迟显示 Timeout，说明测速失败并不等于节点全部失效。

如果网页也打不开，记下报错关键词。很多时候日志比测一百次延迟更有用。

## 2. 看代理监听端口是否还在

在客户端设置里找到本地 HTTP 代理端口；下面以 7890 为例，实际端口未必相同。

Windows PowerShell：

```powershell
Test-NetConnection 127.0.0.1 -Port 7890
curl.exe -I --proxy http://127.0.0.1:7890 --connect-timeout 10 https://example.com
```

macOS / Linux：

```bash
curl -I --proxy http://127.0.0.1:7890 --connect-timeout 10 https://example.com
```

如果本地端口没有响应，先检查客户端是否启动、监听端口有没有被其他程序占用；如果代理端口正常但请求超时，再检查客户端日志。

## 3. 每次只换一个变量来测试

先只换网络，例如 Wi-Fi 换成手机热点；不要同时升级客户端、改 DNS、换订阅。若问题只出现在某个网络，保留这个证据。若同一订阅在多个设备、多个网络均失败，再向服务商核实订阅状态及线路故障。

能否访问订阅链接不等于所有节点都能连接。不要把完整订阅 URL 发到公共 Issue，也不要随便交给在线订阅转换工具。

举个例子：[Clash Verge Rev 2.5.1 全部节点超时报告](https://github.com/clash-verge-rev/clash-verge-rev/issues/7066) 说明软件版本和网络模式也可能影响结果，不是遇到 Timeout 就必须换机场。

## 机场推荐：悦通 JoyTun.Net（自家推广）

如果按上面的流程走了一遍，确认不是 Clash 自己的问题，而是现有机场经常掉线、订阅更新麻烦或线路不适合自己的网络环境，可以把悦通 JoyTun.Net 列入备选。我们更关注实际连接体验，而不是单纯追求节点列表有多长。

选择机场时，建议结合自己的设备、日常使用的应用及晚高峰时段来判断，先少量使用，再决定是否长期订阅。悦通面向有日常网络、开发工具和分流配置需求的用户；不同套餐的实际支持范围请以服务信息为准。

**[前往悦通 JoyTun.Net 官网，了解机场及注册方式](https://joytun.net/)**
