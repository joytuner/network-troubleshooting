---
layout: default
title: "一上传文件，全家网络都卡？用负载前后的 Ping 检查 Bufferbloat"
description: "对比空闲和上传时延迟，定位队列积压与 Wi-Fi 干扰。"
date: 2027-01-01
last_modified_at: 2027-01-01
---

# 一上传文件，全家网络都卡？用负载前后的 Ping 检查 Bufferbloat

视频会议没掉线，但家人上传照片之后声音突然断续，测速下载却仍有几十兆。这个症状值得先看延迟，而不是只看带宽。

## 做一次空闲与负载对照

找一台接入家庭网络的电脑，同时打开两个终端。先从系统网络详情找到自己的默认网关，用两个 Ping 分别观察网关与一个允许 ICMP 的公开测试目标（替换示例网关及远端地址）。

```bash
ping 192.168.1.1
ping 192.0.2.10
```

先记录一分钟空闲时的响应；再用自己有权限的云盘上传一个较大的文件，记录同样时长。192.0.2.10 是文档占位 IP，务必换成自己的真实测试目标。Windows 的 ping 默认只发送四次，可加 -t 持续运行，Ctrl+C 停止。

## 如何判断

网关也出现延迟尖峰：优先换有线连接复测、检查信道或设备 CPU。网关正常而远端延迟大幅跳增：有可能是出口上行队列堆积。ICMP 本身可能被低优先级处理，因此还要同时观察真实通话或 HTTPS 请求。路由器支持 SQM 时，可以根据实际带宽逐渐调整整形值，每次只修改一个参数，保留回退配置。

不要把任意一次 100ms 认定为故障；有意义的是在同一目标、同一接入下的负载差异。

## 参考与延伸

- [官方文档或技术标准](https://www.rfc-editor.org/rfc/rfc7567)
- [浏览器出现 HTTP 407 Proxy Authentication Required：怎样检查代理认证](https://joytuner.github.io/network-troubleshooting/articles/http-proxy-407-auth.html)
