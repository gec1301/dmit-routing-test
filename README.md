# DMIT路由测试：CN2 GIA 三网回程低延迟，年付低至 $36.9 起

每次想给国内业务找一台靠谱的海外 VPS，搜来搜去都会撞见同一个名字——DMIT。但真正让我下定决心反复购买的，从来不是它的广告语，而是它那条据说"晚高峰也稳"的 CN2 GIA 回程。问题是，广告都说自己稳，到底稳不稳，得自己测一遍才算数。这篇就把我这些年攒下的 DMIT 路由测试方法、回程走向、各档套餐价格和能用上的优惠码一次说清楚，省得你再到处翻。

## 为什么要做 DMIT 路由测试

很多人买 VPS 只看配置和价格，结果买回来一用发现晚高峰卡成 PPT。问题往往不在 CPU，而在路由。一台洛杉矶机器，回程要是走普通 163 线路（AS4134），晚高峰被挤爆太正常；要是能走 CN2 GIA（AS4809）或 9929，那体验完全不是一个量级。

DMIT 的卖点恰恰就在线路。它的三个机房——洛杉矶（LAX）、香港（HKG）、东京（TYO）都提供 Premium（CN2 GIA）、Eyeball（CMIN2/CMI）、Tier 1（无中国优化）三档网络，外加针对高防需求的 Premium Secure（CN2 GIA + CFMT）。不同档位路由天差地别，价格也差好几倍。所以下单前做一次 DMIT 路由测试，是性价比最高的一步——免费，但能省下一年踩坑的钱。

## DMIT 路由测试怎么做：三件套

我自己测路由基本就靠这三样东西，够用了。

**第一件：官方 Looking Glass。** 地址是 `https://lg.dmit.sh`，这是 DMIT 自己搭的网络诊断面板，能在网页上直接 Ping、Traceroute、MTR，甚至跑 iperf3 测带宽。重点是——它测的是从 DMIT 服务器出发、打到目标 IP 的回程，正好对应国内用户访问海外 VPS 的反向链路，最有参考价值。

**第二件：国内测速网站。** 我常用 itdog.cn 和 ipip.net 的 Traceroute 工具，输入 DMIT 各节点的测试 IP，就能看到从国内三网到 DMIT 的去程路由。去程、回程两边一对照，线路走向心里就有谱了。

**第三件：SSH 登录后的脚本。** 买了机器之后，登录上去跑 `mtr` 或者一键脚本（比如 Best Trace、btrace），看真实回程的 AS 路径。看到 `59.43.x.x` 就是 CN2 GIA，`AS9929` 是联通精品网，`AS58453` 是 CMI/CMIN2，`AS4134/AS163` 是普通 163，`AS4837` 是联通普通网。一眼就能判断 DMIT 路由测试结果是不是真值那个价。

## DMIT 各节点测试 IP 一览

为了让你不用再翻文档，我把 Looking Glass 里能直接用的测试 IP 整理出来。拿这些 IP 去 Ping、去 Traceroute，比看任何评测都直观。

| 机房 / 线路 | 网络档位 | 测试 IP | Looking Glass 入口 |
| --- | --- | --- | --- |
| 洛杉矶 LAX.Pro | Premium CN2 GIA | 154.17.2.2 | `lg.dmit.sh/?server=1` |
| 洛杉矶 LAX.EB | Eyeball CMIN2 | （见 LG） | `lg.dmit.sh/?server=lax-eb` |
| 洛杉矶 LAX.sPro | Premium Secure CN2 GIA+CFMT | （见 LG） | `lg.dmit.sh/?server=4` |
| 洛杉矶 LAX.T1 | Tier 1 | 174.136.204.135 | `lg.dmit.sh/?server=3` |
| 香港 HKG.Pro | CN2 GIA + 9929 + CMI | 103.117.100.199 | `lg.dmit.sh/?server=5` |
| 香港 HKG.T1 | Tier 1 | 154.12.176.28 | `lg.dmit.sh/?server=7` |
| 东京 TYO.Pro | CN2 GIA + 9929 + CMI | 154.12.190.32 | `lg.dmit.sh/?server=8` |
| 东京 TYO.T1 | Tier 1 | 154.31.112.5 | `lg.dmit.sh/?server=10` |

实测下来大致是这样的：LAX.Pro 走 CN2 GIA，国内电信 ping 普遍 150–180ms，联通 130–160ms，移动 130–150ms，丢包 0%；HKG.Pro 三网回程 CN2 GIA + 9929 + CMI，延迟 20–50ms，对延迟敏感的业务（游戏、API、实时通信）几乎是首选；TYO.Pro 大约 50–64ms，电信走 CTG/CN2 GIA，移动走 CMI。Tier 1 系列就别指望中国优化了，价格便宜但晚高峰会"原形毕露"，适合给海外用户用。

如果你懒得自己测，直接去 👉 [DMIT 官方 Looking Glass](https://bit.ly/DMIt) 点开就能看到各节点的实时 Ping、Traceroute 和 MTR 数据。

## DMIT 套餐价格与配置对比

路由再好，也得对得上预算和需求。DMIT 的产品分三档网络、三大机房，组合下来选择不算少。下面这张表是我整理的、目前能在 DMIT 上买到的主流套餐，价格和配置都来自官方 Cloud Instance 页面和近期补货信息。

| 套餐 | 机房 / 线路 | CPU | 内存 | 存储 | 流量 / 端口 | 起售价 | 购买 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| LAX.Pro.WEE | 洛杉矶 / CN2 GIA | 1 vCore | 1GB | 20GB SSD | 500GB / 500Mbps | $36.9/年 | [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=183) |
| LAX.Pro.MALIBU | 洛杉矶 / CN2 GIA | 1 vCore | 1GB | 20GB SSD | 1TB / 1Gbps | $49.9/年 | [立即购买](https://www.dmit.io/aff.php?aff=13832&pid=186) |
| LAX.Pro.STARTER | 洛杉矶 / CN2 GIA | 2 vCore | 2GB | 80GB SSD | 3TB / 10Gbps | $29.90/月 | [立即购买](https://bit.ly/DMIt) |
| LAX.Pro.MINI | 洛杉矶 / CN2 GIA | 4 vCore | 4GB | 80GB SSD | 5TB / 10Gbps | $58.88/月 | [立即购买](https://bit.ly/DMIt) |
| LAX.EB.STARTER | 洛杉矶 / CMIN2 | 2 vCore | 2GB | 80GB SSD | 5TB / 10Gbps | $29.90/月 | [立即购买](https://bit.ly/DMIt) |
| HKG.Pro.STARTER | 香港 / CN2 GIA+9929+CMI | 1 vCore | 2GB | 40GB SSD | 800GB / 1Gbps | $79.90/月 | [立即购买](https://bit.ly/DMIt) |
| TYO.Pro.STARTER | 东京 / CN2 GIA+9929+CMI | 1 vCore | 2GB | 40GB SSD | 500GB / 1Gbps | $39.90/月 | [立即购买](https://bit.ly/DMIt) |
| LAX.T1.STARTER | 洛杉矶 / Tier 1 | 1 vCore | 2GB | 40GB SSD | 4TB | $12.90/月 | [立即购买](https://bit.ly/DMIt) |

怎么挑？一句话版本：预算紧、想要 CN2 GIA 体验，选 LAX.Pro.WEE，$36.9/年是 DMIT 入门 CN2 GIA 最低门槛；想要高带宽、不挑线路，LAX.EB 系列 CMIN2 性价比反而更高；做面向国内用户的低延迟业务，HKG.Pro 或 TYO.Pro 才是正解；纯海外业务、不在意中国线路，LAX.T1 把成本压到最低。

## 2026 年还能用的 DMIT 优惠码

DMIT 的优惠码分两类：循环折扣（recurring，每次续费都打折）和一次性折扣（non-monthly，仅前若干个周期有效）。我个人更偏爱前者，长期能省。下面这些是 2026 年仍在流传、可在 DMIT 下单页"Apply Promo Code"里直接填的码，按需取用。

| 优惠码 | 适用范围 | 折扣力度 | 说明 |
| --- | --- | --- | --- |
| `2025-XMAS-LAX-PRO-EB-ANNUALLY-STARTER-AND-HIGHER-15OFF-RECURRING` | LAX Pro/EB 年付 STARTER 及以上 | 15% 循环折扣 + 10% 账户金返还（分 12 个月） | 合计约 25%，目前最香 |
| `2025-XMAS-LAX-PRO-EB-10-OFF-RECURRING` | LAX Pro/EB 全系（含 WEE/TINY/Pocket） | 10% 循环 + 5% 返现 | 适合买特价小套餐 |
| `LAX-EB-LAUNCH-NON-MONTHLY-RECURRING-20OFF` | LAX EB 非月付 | 20% off，封顶 8 个周期 | 抢 EB 入门款首选 |
| `202510_HKG_TYO_PRO_20OFF_RECURRING` | HKG Pro / TYO Pro | 20% 循环，封顶 8 个周期 | 香港、东京 Premium 都能用 |
| `202510_HKG_TYO_T1_30OFF_RECURRING` | HKG T1 / TYO T1 WEE | 30% 循环 | 想要便宜 T1 的话 |
| `Lite-Annually-Recur-30OFF` | Standard 年付 | 30% 循环 | 长期持有最划算之一 |

需要提醒一句：优惠码一般不适用特价产品（像 LAX.Pro.WEE 这种本身就是补货特价的，常常叠不了码），下单前最好在购物车试一下，能叠加就叠，不能就老实按标价付——毕竟 WEE 这个 $36.9/年的价格本身已经是地板价了。所有套餐和优惠码都在 👉 [DMIT 官方活动页](https://bit.ly/DMIt) 找得到入口。

## DMIT 路由测试常见问题

**Q：DMIT 路由测试看到 59.43 的 IP 是什么意思？**
A：59.43 段是电信 CN2 GIA 的骨干 IP（AS4809），Traceroute 里出现它基本就能确认走的是 CN2 GIA Premium 线路，延迟通常 130–160ms，丢包率极低。这是 DMIT Pro 系列的核心卖点。

**Q：为什么我的 LAX.EB 测出来不是 CN2 GIA？**
A：因为 LAX.EB 是 Eyeball 档，走的是移动 CMIN2 / 联通 9929 / 电信 CMI 的混合优化，并不是纯 CN2 GIA。想要 CN2 GIA 必须选 Pro 系列，别买错档位。

**Q：Looking Glass 测的是去程还是回程？**
A：DMIT 官方 Looking Glass（lg.dmit.sh）测的是从 DMIT 服务器出发打向你指定 IP 的路由，也就是回程——对应国内用户访问 VPS 的方向。如果你想测去程（国内到 DMIT），用 itdog.cn 或 ipip.net 输入 DMIT 的测试 IP。

**Q：Tier 1 套餐做 DMIT 路由测试有意义吗？**
A：意义不大。T1 不做中国优化，回程大概率走 163 或国际 transit，晚高峰容易抽风。它适合海外用户访问、纯海外业务，别指望国内体验。

**Q：DDoS 高防选哪一档？**
A：DMIT 有 Premium Secure（LAX.sPro），在 CN2 GIA 基础上叠加 Cloudflare Magic Transit，宣称防护能力 5Tbps+。如果你的服务容易被攻击，直接上 sPro，比事后被打下线再补救划算。

## 写在最后

DMIT 路由测试这件事，听起来有点技术，其实就三个动作：开 Looking Glass、Ping 测试 IP、跑一遍 Traceroute 看 AS 路径。十分钟的测试，能帮你避开一年"晚高峰卡到怀疑人生"的坑。把它和套餐档位、优惠码组合起来看，你会发现 DMIT 不是便宜，而是"花对钱能买到对的路由"——这才是它真正的价值。

如果你也准备入手，建议先去 👉 [DMIT 官网](https://bit.ly/DMIt) 把 Looking Glass 数据扫一遍，再结合上面的套餐表和优惠码下单，省心也省钱。
