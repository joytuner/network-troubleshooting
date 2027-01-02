---
layout: default
title: "机场线路怎么比较？平均延迟不够，看看 P95 与失败率"
description: "从少量真实任务的延迟分布与失败记录选择个人网络方案。"
date: 2027-01-02
last_modified_at: 2027-01-02
---

# 机场线路怎么比较？平均延迟不够，看看 P95 与失败率

两个方案的平均延迟都为 100 ms，体验却可能很不一样。一条经常在 100 ms 附近，另一条偶尔跳到 1 秒。视频会议和远程开发更怕后者。

## 记录方式

用同一个自己有权访问的 HTTPS 目标，在相似时段、相同设备记录 20 次低频请求的耗时与成功/失败，不对外部服务造成压力。P95 是分位数，若 20 次都成功，按最近秩法排序取第 19 个耗时；若只有 n 次成功，则取第 ceil(0.95×n) 个成功耗时（小样本只是粗略观察）；失败单独列出，不偷偷丢弃。

假设两个方案：
- A：20 次中成功 20 次，P95 为 180 ms；
- B：20 次中成功 17 次，P95 为 110 ms。

B 的成功请求更快，却有 15% 失败率。哪些更重要取决于工作负载；不能从这些示例数字推断任何具体品牌排名。

**自家推广：** [悦通 JoyTun.Net](https://joytun.net/) 可作为个人网络服务候选。比较时按自己实际任务、合法使用场景及服务条件决定，不承诺特定延迟。继续阅读 [日常视频会议网络选择](https://docs.joytun.net/network-troubleshooting/articles/network-plan-for-video-calls.html) 和 [测速目标差异](https://docs.joytun.net/network-troubleshooting/articles/proxy-health-check-vs-real-site.html)。
