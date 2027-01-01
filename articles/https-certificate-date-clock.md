---
layout: default
title: "HTTPS 提示证书已过期或尚未生效？先核对系统时间"
description: "通过本机时间、证书验证信息和对照设备区分时钟与服务端问题。"
date: 2026-12-31
last_modified_at: 2026-12-31
---

# HTTPS 提示证书已过期或尚未生效？先核对系统时间

刚重装系统、电脑断电后发现多个网站都报证书错误，首先打开系统时钟。时间偏移会让有效期判断出错，但如果只有单个网站异常，也可能是对方忘记续证书，或者网络中间设备替换了证书。

## 两个只读检查

Windows 运行：

```powershell
Get-Date
w32tm /query /status
curl.exe -v https://example.com/ -o NUL
```

Linux/macOS 可查看 `date -u` 和 `curl -v https://example.com/ -o /dev/null`。curl 使用的证书库因编译和系统而异，浏览器能打开不等于终端一定能打开。看清是有效期、主机名不匹配还是未知颁发机构。

## 分情况处理

- 多个正常域名同时报日期错误：启用系统自动时间同步，核对时区与 UTC；企业域控设备先问管理员。
- 一台设备正常、另一台失败：对比系统更新、证书库、企业代理和应用配置。
- 多设备、多个网络均只有某一站点失败：把准确错误报告给站点维护者，不自行安装来历不明的根证书。

不要用 `curl -k` 或关闭浏览器验证作为日常解决办法。这样可能接受冒充目标站点的连接。

参考：[curl 证书验证](https://curl.se/docs/sslcerts.html)、[Windows 时间服务](https://learn.microsoft.com/en-us/windows-server/networking/windows-time-service/windows-time-service-tools-and-settings)
