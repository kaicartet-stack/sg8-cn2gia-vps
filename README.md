# 搬瓦工新加坡 SG_8 三网 CN2GIA 套餐实测：EPYC 9005 硬件、路由走向与流媒体解锁全解析

搬瓦工近期推出新加坡 SG\_8 机房套餐，主打三网精品线路组合——CN2GIA + 9929 + CMIN2，入门门槛为每月 49 美元。本文从硬件跑分、三网测速、路由走向与流媒体解锁四个维度做一次完整实测，帮你判断这台机器是否值得入手。

---

## 套餐配置与价格

SG\_8 系列共提供六档配置，从 2G 内存一直延伸到 64G 内存，适合从个人项目到中大型业务的不同需求：

| 内存 | CPU | SSD | 流量 | 价格 | 购买 |
| --- | --- | --- | --- | --- | --- |
| 2G | 2核 | 40G | 500G/月 | $49/月 | [查看套餐](https://lihi2.me/vUseg) |
| 4G | 4核 | 80G | 1T/月 | $86/月 | [查看套餐](https://lihi2.me/vUseg) |
| 8G | 6核 | 160G | 2T/月 | $165/月 | [查看套餐](https://lihi2.me/vUseg) |
| 16G | 8核 | 320G | 4T/月 | $329/月 | [查看套餐](https://lihi2.me/vUseg) |
| 32G | 10核 | 640G | 6T/月 | $549/月 | [查看套餐](https://lihi2.me/vUseg) |
| 64G | 12核 | 1T | 8T/月 | $1059/月 | [查看套餐](https://lihi2.me/vUseg) |

如果你只是想低成本体验这条三网精品线路，2G 内存的入门款已经足够；需要跑建站、面板或多项目，则建议直接从 4G 或 8G 档起步。下单入口可参考此处的[搬瓦工 SG_8 官方活动页](https://lihi2.me/vUseg)。

---

## 硬件性能：Geekbench 6 与磁盘 IO

从处理器型号与跑分表现来看，机器搭载的是 AMD EPYC 9005（EPYC-Genoa）平台，磁盘读写同样处于第一梯队，整体硬件属于顶配水准。

```
Basic System Information:
---------------------------------
Uptime     : 0 days, 0 hours, 32 minutes
Processor  : AMD EPYC-Genoa Processor
CPU cores  : 6 @ 2944.468 MHz
AES-NI     : ✔ Enabled
VM-x/AMD-V : ❌ Disabled
RAM        : 7.8 GiB
Swap       : 1024.0 MiB
Disk       : 157.4 GiB
Distro     : Debian GNU/Linux 13 (trixie)
Kernel     : 6.12.90+deb13.1-amd64
VM Type    : KVM
IPv4/IPv6  : ✔ Online / ❌ Offline

IPv4 Network Information:
---------------------------------
ISP        : Cluster Logic Inc
ASN        : Unknown
Host       : IT7 Networks Inc
Location   : Los Angeles, California (CA)
Country    : United States

fio Disk Speed Tests (Mixed R/W 50/50) (Partition /dev/sda2):
---------------------------------
Block Size | 4k (IOPS)          | 64k (IOPS)
Read       | 296.69 MB/s (74.1k) | 2.98 GB/s (46.6k)
Write      | 297.48 MB/s (74.3k) | 2.99 GB/s (46.8k)
Total      | 594.17 MB/s (148.5k)| 5.98 GB/s (93.4k)

Block Size | 512k (IOPS)        | 1m (IOPS)
Read       | 7.56 GB/s (14.7k)   | 8.49 GB/s (8.2k)
Write      | 7.96 GB/s (15.5k)   | 9.05 GB/s (8.8k)
Total      | 15.53 GB/s (30.3k)  | 17.54 GB/s (17.1k)

Geekbench 6 Benchmark Test:
---------------------------------
Test        | Value
Single Core | 1852
Multi Core  | 8169
Full Test   | https://browser.geekbench.com/v6/cpu/18220233
```

---

## 三网测速与延时表现

测速方面，单线程千兆带宽可以稳定跑满，电信方向几乎没有可挑剔之处（本轮仅成功测出电信节点数据）：

![搬瓦工 SG_8 三网测速结果](./assets/img-fe3045046d.png)

再看三网延时：电信与移动表现都很理想，基本落在 70–80ms 区间；联通由于去程绕道日本，延时明显抬高，普遍在 100ms 以上。

![搬瓦工 SG_8 三网延时测试](./assets/img-da530e8f18.png)

---

## 三网路由走向分析

测试使用 IP 段：185.180.16.\*

```
去程：
联通：北京 4837 → 日本 4837 → 新加坡
电信：广东 CN2 → 香港 CTG → 新加坡
移动：广东 9808 → 香港 CMIN2 → 新加坡

回程：
电信 / 联通 / 移动 三网统一走 CN2GIA 回程
```

从走向上看，电信和移动两条线路都非常干净利落，属于一流水准；联通则因为去程绕行日本，体验上要打个折扣。不过三网回程全部走 CN2GIA，这一点相当漂亮，回程质量足以弥补联通去程的小瑕疵。

---

## 流媒体与 IP 解锁

IP 质量表现不错，主流的流媒体与区域服务基本都能顺利解锁，整体可以给到及格线以上的评价：

![搬瓦工 SG_8 流媒体解锁测试一](./assets/img-7ad1dbc514.png)

![搬瓦工 SG_8 流媒体解锁测试二](./assets/img-e56f74880a.png)

---

## 总结与选购建议

综合实测结果可以得出几点结论：

- **硬件**：EPYC 9005 平台 + 高速 NVMe，跑分与 IO 都在同价位前列；
- **线路**：电信、移动属于顶级水准，联通因绕日略显不足，但三网 CN2GIA 回程非常加分；
- **IP 质量**：解锁情况良好，常用服务基本无压力；
- **适用场景**：建站、长期项目部署、跨境访问代理等都很合适，是一台综合素质过硬的新加坡机型。

如果你的业务主要面向电信或移动用户，SG\_8 几乎是目前新加坡方向里最优的选择之一；而联通用户若对延时敏感，则需权衡绕日带来的额外 20–30ms。想直接上车的话，可以从[搬瓦工官方购买通道](https://lihi2.me/vUseg)进入挑选合适配置。
 
