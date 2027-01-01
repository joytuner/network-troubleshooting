---
layout: default
title: "网页能打开，大文件上传却卡死？排查路径 MTU"
description: "用禁止分片的 IPv4 ping 和小包对照，定位大包路径问题。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# 网页能打开，大文件上传却卡死？排查路径 MTU

如果小网页能打开、附件上传一直转圈，先别认定线路带宽不够。路径 MTU 是沿途链路能承载的最大 IP 包；隧道还可能增加额外头部。如果必要的 ICMP 反馈被阻断，较大的数据包可能反复丢失。

## 先找可以响应 ping 的目标

选择你有权限测试、且已知允许 ICMP 的服务器。在 Windows 命令提示符运行：

```cmd
ping -4 -f -l 1472 192.0.2.10
ping -4 -f -l 1400 192.0.2.10
ping -4 -f -l 1200 192.0.2.10
```

192.0.2.10 是文档占位地址，请替换为自己的目标。普通 IPv4 无选项时 ICMP 数据长度加 28 字节是 IP 包大小，1472 对应 1500。Linux 的 iputils 可使用 `ping -4 -M do -s 1400 目标`。如果大包明确提示需分片、小包成功，继续缩小区间记录；若所有包都超时，不能据此认定 MTU。

## 怎么确认真的是上传问题

同一个小文件和一个稍大的测试文件，在直连与已获许可的网络路径各尝试一次，保持目标、设备与时间接近。小包 ICMP 结果只是线索，不代表 HTTP 客户端一定走同一路径。若有权限管理自己的隧道，再参考该客户端文档调整实际 MTU 并记录旧值、回滚方式。不要随意把路由器的全局 MTU 改成极小数字。

延伸：[curl 分阶段测速](curl-dns-tcp-tls-ttfb-speed-test.md)；[Microsoft Test-Connection 文档](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.management/test-connection)
