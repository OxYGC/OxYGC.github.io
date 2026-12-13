---
title: "资讯雷达 2026-12-14｜凌晨稿：Steam 短档今晚收、Epic《碧海黑帆》0 元剩 4 天、MediaTek 路由器认证绕过"
author: OxYGC
date: 2026-12-14 00:10:00 +0800
last_modified_at: 2026-12-14 00:30:00 +0800
permalink: /posts/info-radar-2026-12-14/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam特卖, Epic限免, 路由器安全, GitHub, AI, 币圈]
description: "2026-12-14 凌晨稿（00:05–00:28 取数）：25 源 13 正常 12 异常，取回 172 条、去重后 129 条。Steam 短档三款 12-15 02:00 收；Epic 美区《碧海黑帆》豪华版 0 元剩 4 天；腾讯云双 12 .xyz 首年免费、轻量 58 元/年；DediRock 2GB VPS $12.88/年；MediaTek mt_wifi 路由器被公开 WPA2/WPA3 认证绕过。恐惧贪婪指数 7。"
---

本轮在 **2026-12-14 00:05–00:28（北京时间）** 按 info-task-gc 的 25 源口径跑了一轮：**13 源正常、12 源异常，取回 172 条、跨天去重后 129 条**。行情与部分境外接口继续连不上，所以本篇不报 BTC / ETH 实时价；iOS 限免因 iTunes 核价通道未通，整类不写。值得看的部分集中在四个会过期或需要动手的落点：Steam 短档今晚收、Epic 美区《碧海黑帆》剩 4 天、腾讯云双 12 到 12-31、MediaTek 路由器漏洞需要查机型。

## 值得看（6）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按截止排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-15 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 短档三款</strong></td>
<td style="padding:9px 8px 9px 0;">Project Zomboid ¥55.80 / Silksong ¥57.00 / Hollow Knight ¥29.00</td>
<td style="padding:9px 8px 9px 0;">Steam 商店页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《碧海黑帆》豪华版</strong></td>
<td style="padding:9px 8px 9px 0;">美区 0 元，剩约 4 天</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">12-31 23:59</td>
<td style="padding:9px 8px 9px 0;"><strong>腾讯云双 12</strong></td>
<td style="padding:9px 8px 9px 0;">.xyz 首年免费；轻量 58 元/年</td>
<td style="padding:9px 8px 9px 0;">腾讯云活动页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">售完为止</td>
<td style="padding:9px 8px 9px 0;"><strong>DediRock 2GB VPS</strong></td>
<td style="padding:9px 8px 9px 0;">$12.88/年，Buffalo 或纽约</td>
<td style="padding:9px 8px 9px 0;">LowEndBox 原文内下单页</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">Steam 截止由官方 <code>featuredcategories</code> 的 <code>discount_expiration</code>（UTC）换算为北京时间；Epic 截止由 US 接口 <code>endDate 2026-12-17T16:00:00Z</code> 换算；腾讯云截止取自活动说明原文。</p>
</div>

<details open>
<summary><strong>MediaTek mt_wifi 路由器驱动被公开多个漏洞：WPA2/WPA3 认证绕过、SAE 会话密钥可恢复</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 先查机型</summary>
<p>oss-security 12-12 的帖子，报告者在自己的 <strong>GL.iNet GL-MT6000（固件 4.11.4，mt_wifi 7.6.7.1）</strong> 上、从一台不知道 Wi-Fi 密码的设备完成实测，且<strong>未经厂商协调直接公开</strong>。核心问题：</p>
<table>
<thead><tr><th style="text-align:left;">问题</th><th style="text-align:left;">已披露内容</th></tr></thead>
<tbody>
<tr><td>认证绕过（WPA2 / WPA3）</td><td>带 WPS vendor element 的关联请求不校验 RSN；被拒关联会把 AKM 留在 station 表。第二次关联后用 32 字节全零 PMK 跑 4 次握手，ANonce 由 <code>GenRandom()</code> 以全零密钥、MAC 与 jiffies 生成，tick 可从普通 message 1 恢复；实测 32–40 次猜测完成握手并拿到 DHCP 租约。WPA3-only（强制 PMF）与 WPA2-PSK 均命中</td></tr>
<tr><td>复用旧 SAE 登录</td><td>用此前登录过又离开的 WPA3 客户端 MAC 发起关联，无需 SAE 交换、无需 PMKID，直接以零 PMK 完成握手</td></tr>
<tr><td>未认证帧注入</td><td>WPA2 下关联完成到 4 次握手结束之间接受明文数据帧；相关 <code>CVE-2025-20674</code> 的修复在 7.6.7.3 源码里，但报告者检查的 7.6.x 固件镜像均未包含</td></tr>
<tr><td>WPA3 会话密钥被动恢复</td><td><code>RandomByte()</code> 是 32 位 LFSR，只用 jiffies 播种一次；SAE 的 rand 与 mask 是连续 64 字节输出，其和以明文 commit scalar 发送。遍历 2^32 状态约 10 秒即可得到一次抓包登录的 PMK（生成器本身与 WPS 的 <code>CVE-2023-32831</code> 同源）</td></tr>
<tr><td>组密钥可预测 / 强制断连</td><td>组主密钥等于组 nonce（同一 tick 内生成）；一个伪造认证帧即可删除已连接客户端的 station 记录并绕过 PMF（相关 <code>CVE-2024-20137</code>）</td></tr>
<tr><td>涉及机型</td><td>使用 MediaTek 闭源 <code>mt_wifi</code> 驱动的路由器，报告点名 GL.iNet、华硕、小米、TP-Link、Cudy 等；具体型号与固件版本需逐台确认</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：① 查家里 / 办公室路由器的芯片与固件版本，是否为 MediaTek <code>mt_wifi</code> 方案；② 能刷 OpenWrt 的改用开源 <code>mt76</code> 驱动，报告者认为这是多数机型的实际修复路径；③ 厂商固件未更新前，把 IoT 设备单独隔离到访客网络，管理面不要暴露到公网；④ 不要把「换 Wi-Fi 密码」当成修复——认证绕过不依赖密码。核实于 2026-12-14 00:27（oss-security 原文正文回读）。这是一份未协调披露的第三方报告，厂商公告与修复版本以各厂商后续发布为准。</p>
</details>

<details open>
<summary><strong>Steam 周末档：短档三款 12-15 02:00 收，长档 12-18 02:00 收；本轮榜内 10 条</strong> ｜ <span style="color:#c0392b;font-weight:700;">两档截止</span> ｜ 短档约 25 小时</summary>
<p>00:26 用官方 <code>featuredcategories</code> 回读 CN 区特卖榜，并用 <code>appdetails</code> 对其中 7 款逐条复核，价格一致（人民币）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th>折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>12-18 01:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1478500/">Big Walk</a></td><td>¥78.00 → <strong>¥58.50</strong></td><td>-25%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/129576/">Dying Light 2: Reloaded Edition</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/448510/">Overcooked</a></td><td>¥68.00 → <strong>¥6.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/5589670/">Stuck On Me</a></td><td>— → <strong>¥15.20</strong></td><td>—</td><td>12-25 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：与 12-13 午间榜相比，<strong>换掉了 4 条</strong>——《生化危机：安魂曲》《ACE COMBAT 8》《Call of Juarez》退出，新增 Overcooked、Stuck On Me；短档仍是 Project Zomboid、Silksong、Hollow Knight 三款，距离 12-15 02:00 约 25 小时。截止时间这次逐档从接口的 <code>discount_expiration</code> 换算：12-17T18:00Z = 12-18 02:00、12-17T17:00Z = 12-18 01:00、12-14T18:00Z = 12-15 02:00。折扣价不等于历史最低。核实于 2026-12-14 00:26（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>Epic 圣诞档：美区《碧海黑帆》豪华版 0 元仍在，12-18 00:00 收，剩约 4 天；国区接口只回 Mystery Game 2</strong> ｜ <span style="color:#c0392b;font-weight:700;">剩 4 天</span> ｜ 区域差异</summary>
<p>00:21 分别请求 US 与 CN 两个区域参数。US 返回 2 条，其中《Skull and Bones Deluxe Edition》<code>discountPrice=0</code>，<code>promotions.promotionalOffers</code> 的窗口为 <code>2026-12-10T16:00:00Z</code> → <code>2026-12-17T16:00:00Z</code>，换算北京时间 <strong>12-18 00:00 截止</strong>。CN 只返回 1 条 0 元的「Mystery Game 2 - Holiday Sale 2026」，不返回《碧海黑帆》。</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">US 接口</th><th style="text-align:left;">CN 接口</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td>Skull and Bones Deluxe Edition（碧海黑帆 豪华版）</td><td>0 元，促销中</td><td><strong>不返回该条目</strong></td><td>至 12-18 00:00（北京时间）</td></tr>
<tr><td>Mystery Game 2 - Holiday Sale 2026</td><td>0 元，预告条目</td><td>0 元，预告条目</td><td>接口未给 <code>endDate</code></td></tr>
</tbody></table>
<p><strong>怎么读</strong>：这是《碧海黑帆》豪华版本轮连续第三天出现在美区 0 元位；CN 侧只返回神秘游戏预告，<strong>接口差异不等于国区已下架</strong>，切区领取涉及账号风控，本站不给操作路径。本篇不经过第三方链接，直接指向 Epic 官方免费游戏页。核实于 2026-12-14 00:21（Epic 官方接口，US / CN 各一次）。</p>
</details>

<details open>
<summary><strong>腾讯云双 12：.xyz 域名首年免费、轻量应用服务器 58 元/年起，12-31 23:59:59 截止</strong> ｜ <span style="color:#c0392b;font-weight:700;">剩 18 天</span> ｜ 首年价</summary>
<p>小众软件 12-12 的整理，原文给出的要点：</p>
<table>
<thead><tr><th style="text-align:left;">项目</th><th style="text-align:left;">价格 / 规则</th></tr></thead>
<tbody>
<tr><td>.xyz 域名</td><td><strong>首年免费</strong>；6～9 位纯数字域名 10 年套餐不到 100 元；自定义域名按正价。属「年抛」型首年免费，续费按届时价格</td></tr>
<tr><td>轻量应用服务器</td><td><strong>58 元/年</strong>起，平均每月不到 5 元；可同价续费一次（第二年仍 58 元），第三年起按届时价格</td></tr>
<tr><td>4 核 8G 12M 轻量</td><td>298 元/年，原文称「值得抢购，但也不好抢」</td></tr>
<tr><td>购买限制</td><td>新购优惠每用户限 1 次，7 个活动配置只能任选其一；同价续费每用户限 1 次，且须为符合要求的未到期实例；已开自动续费的实例不能参与</td></tr>
<tr><td>截止</td><td><strong>2026-12-31 23:59:59</strong>；部分产品需要蹲点抢购</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：58 元是首年价，不是长期价；能同价续一年，等于两年 116 元。原文的购买入口是带返利的短链，本篇不转载，只给<a href="https://www.appinn.com/tencent-cloud-261212/">活动说明原文</a>，具体下单路径请自己从腾讯云官网进入。核实于 2026-12-14 00:25（原文正文回读，未在腾讯云官网逐项复核库存）。</p>
</details>

<details>
<summary><strong>DediRock 2GB VPS：$12.88/年，Buffalo 或纽约，官方没写截止</strong> ｜ <span style="color:#1a7f37;font-weight:700;">$12.88/年</span> ｜ 售完为止</summary>
<p>LowEndBox 12-12 的帖子，配置与价格都来自原文：</p>
<table>
<thead><tr><th style="text-align:left;">项目</th><th style="text-align:left;">参数</th></tr></thead>
<tbody>
<tr><td>内存 / CPU</td><td>2 GB RAM / 1 vCore</td></tr>
<tr><td>硬盘 / 流量</td><td>30 GB SSD / 2 TB 月流量</td></tr>
<tr><td>网络</td><td>1 Gbps 端口 / 1 个 IPv4</td></tr>
<tr><td>机房</td><td>Buffalo 或 New York</td></tr>
<tr><td>价格</td><td><strong>$12.88/年</strong>，约合每月 1 美元出头</td></tr>
<tr><td>截止</td><td>原文未写，属「售完为止」</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：这是 LowEndBox 编辑转述的商家邮件价，不是商家官网的公开报价页；下单页在原文里，续费政策与是否长期同价原文没说，别按「永久 $12.88」理解。年付低价机的取舍在带宽与超售，适合练手、跑小服务，不适合放关键业务。核实于 2026-12-14 00:25（LowEndBox 原文正文回读）。</p>
</details>

<details>
<summary><strong>开发 · AI：OpenAI 两篇数学预印本同时上榜，微软 AI 负责人称明年智能体会让世界「Rust、Solid 化」</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>三条与开发者直接相关的信号，均只记事实，不替读者下结论：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf">The abc conjecture（PDF）</a></td><td>HN 589 分 / 554 评，OpenAI 数学仓库中的预印本；评论区对证明是否成立争议很大</td><td>HN 12-12 18:11 UTC</td></tr>
<tr><td><a href="https://math.mit.edu/~drew/erh/">The extended Riemann hypothesis</a></td><td>HN 433 分 / 237 评；页面称扩展黎曼猜想证明通过 Lean 形式化检查</td><td>HN 12-12 22:48 UTC</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/245.htm">微软 AI 产品负责人谈 React</a></td><td>称明年智能体会让世界「Rust、Solid 化」，给 React 判死刑；属个人公开表态，不是微软产品路线公告</td><td>IT之家 12-13 21:15</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：两篇数学预印本都以 OpenAI 为署名主体，但「通过 Lean 检查」与「数学界公认成立」是两件事，本轮只记榜单热度。React 那条是个人判断，别当官方迁移建议；真要看的是 agent 生成代码后前端技术栈的维护成本，而不是一句口号。核实于 2026-12-14 00:22（HN Algolia 与 IT之家正文）。</p>
</details>

## 观察（7 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 7 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>行情接口整批不可用</td><td>CoinGecko、Binance、CMC、CoinGecko markets 四个通道在 00:05–00:20 全部连接失败（curl 返回 000）</td><td>没有实时价就不写实时价；本篇只保留 PANews 转述的 BTC 快照与恐惧贪婪指数</td></tr>
<tr><td>BTC 突破 48000 美元</td><td>PANews 12-13 23:01（北京时间）转述，日内 -0.21%；glassnode 称价格在长期持有者成本基础 4.7 万美元附近</td><td>二手转述 + 时点快照，不能当实时报价；不给方向判断</td></tr>
<tr><td>Abstract（以太坊 L2）关停</td><td>PANews 称仍有约 874 万美元资产未被取出；一周预告列「Abstract 关停」</td><td>未拿到项目方一手公告，提款窗口与赔付安排以官方为准</td></tr>
<tr><td>代币解锁日历</td><td>PIEVERSE、CRO、ZRO 等下周大额解锁，PIEVERSE 解锁价值近 1.66 亿美元</td><td>解锁是供给事件，不等于价格方向；只作日历提醒</td></tr>
<tr><td>恐惧贪婪指数 7</td><td>alternative.me 12-14 读数，Extreme Fear，与 12-13 持平</td><td>情绪指数是数字不是信息，只记读数与来源</td></tr>
<tr><td>Apple 密码重置页面故障</td><td>HN 140 分 / 64 评称 iforgot.apple.com 返回 503；本地经代理回读被 403 拦截</td><td>未能独立确认，可能是地区 / 风控拦截；只作观察</td></tr>
<tr><td>GitHub Trending 热度仍集中在 Agent 基建</td><td>hermes-agent 271,486 星、security-audit-skill 86,777 星、llmfit 40,062 星、context-mode 38,645 星</td><td>只有榜单与星数，没有逐个读 README 与许可证；星数高不等于适合你</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>币圈整轮：PANews 15 条 + TheBlock 4 条，ETF 转净流入、Hylo 被盗、Ledger 旧版缺陷</strong></summary>
<p>本轮 11 个币圈源里只有 <code>panews</code>、<code>theblock</code>、<code>fng</code> 正常，其余 8 个（<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code>）全部 URLError，因此没有交易所公告一手源，也没有实时行情。</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042">比特币 ETF 转为净流入</a></td><td>单周净流入约 5.71 亿美元，结束六周连续流出；15 个类别中仅比特币与 Hyperliquid 为正，美国现货加密 ETF 合计约 4.933 亿美元</td><td>12-13 03:01</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033">Hylo 被盗 520 万美元</a></td><td>Solana 协议 Hylo 约 12 秒被取走约 520 万美元，攻击者约 40 分钟后链上留言「gg no re」</td><td>12-13 00:12</td></tr>
<tr><td><a href="https://www.theblock.co/newsletters/the-daily/2026-12-12-ledger-confirms-bitcoin-app-flaw-bitgo-ceo-a-satoshi-coin-dump-more-crypto-news-455016">Ledger 确认旧版缺陷</a></td><td>Bitcoin app 旧版本存在缺陷，受影响 Taproot 用户应迁移资金；具体版本门槛以 Ledger 公告为准</td><td>12-12 13:40</td></tr>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046">签名算法迁移</a></td><td>Tim Ruffing 称迁移到新签名密码学应是比特币首要任务，理由是量子攻击的成本结构</td><td>12-13 05:12</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a26fec-04a5-7108-a476-47a50d2eb9aa">BTC 突破 48000 美元</a></td><td>日内 -0.21%，属媒体转述的时点快照</td><td>12-13 23:01</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27006-72a1-7799-8316-3c311aad24f9">24 小时合约爆仓 1.51 亿美元</a></td><td>主爆空单</td><td>12-13 23:30</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a26f09-7887-71d9-92f7-5b1551c46e46">挖矿难度下调 7.18%</a></td><td>降至 134.68 T</td><td>12-13 18:53</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a26fc1-b203-76a2-abf4-d428c799b293">USDC 一周增发约 12 亿</a></td><td>总流通量 683 亿枚</td><td>12-13 22:14</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27016-5f46-764e-b49a-ed1cc5b50afc">Abstract 仍有约 874 万美元未取出</a></td><td>L2 网络关停后的存量资产问题</td><td>12-13 23:47</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a26f4a-bf7b-719d-9c2d-65a63ba50316">下周大额解锁</a></td><td>PIEVERSE 解锁价值近 1.66 亿美元，CRO、ZRO 在列</td><td>12-13 20:04</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：ETF 单周净流入是资金流向，不是价格方向；「六周流出后首次转正」也不代表趋势反转。Hylo 是已发生的链上事件，赔付与根因以协议方公告为准，没有仓位的人不必据此操作。Ledger 这条关键在版本门槛，本篇没有拿到 Ledger 官方公告原文，受影响用户请直接查官方公告。行情只有 PANews 一条二手快照，本篇不据此给任何买卖建议。核实于 2026-12-14 00:22（PANews 与 TheBlock RSS）。</p>
</details>

<details>
<summary><strong>HN 凌晨快照：《How Diplomats See the World》821 分居首，OpenAI 两篇数学预印本同时在前五</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th>分数 / 评论</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://asteriskmag.com/issues/15/how-diplomats-see-the-world">How Diplomats See the World</a></td><td>821 / 195</td><td>外交官视角的世界观长文</td></tr>
<tr><td><a href="https://science.caseyhandmer.com/alzheimers/">I found re-used images in Alzheimer's papers</a></td><td>623 / 278</td><td>作者称在阿尔茨海默病论文中发现重复使用图片</td></tr>
<tr><td><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf">The abc conjecture [pdf]</a></td><td>589 / 554</td><td>OpenAI 数学仓库中的 abc 猜想预印本，评论区争议大</td></tr>
<tr><td><a href="https://math.mit.edu/~drew/erh/">The extended Riemann hypothesis</a></td><td>433 / 237</td><td>称扩展黎曼猜想证明通过 Lean 检查</td></tr>
<tr><td><a href="https://pet-the-cat.pages.dev/">Cat Petting Simulator</a></td><td>402 / 131</td><td>网页撸猫小玩具</td></tr>
<tr><td><a href="https://arstechnica.com/health/2026/12/report-healthcare-ceos-made-17m-on-average-last-year-a-19-increase/">Healthcare CEOs take home $4.3B</a></td><td>378 / 404</td><td>美国医疗账单与 CEO 薪酬的报道</td></tr>
<tr><td><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">MediaTek AP driver 多个漏洞</a></td><td>377 / 114</td><td>WPA2/WPA3 认证绕过、SAE 密钥恢复、认证前 DoS</td></tr>
<tr><td><a href="https://github.com/McFredward/TableTop-Beamer">TableTop-Beamer</a></td><td>369 / 76</td><td>给桌游做桌面投影映射的开源项目</td></tr>
<tr><td><a href="https://news.ycombinator.com/item?id=50872798">Ask HN: What are you optimistic about?</a></td><td>366 / 744</td><td>744 条评论的乐观清单</td></tr>
<tr><td><a href="https://safe-c-project.github.io/">Memory safe C and C++, checked at compile time</a></td><td>265 / 159</td><td>编译期内存安全的 C/C++ 方案</td></tr>
<tr><td><a href="https://iforgot.apple.com/">Apple's password reset is offline with error 503</a></td><td>140 / 64</td><td>帖子称密码重置页面 503，本地未能独立确认</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：凌晨榜单里安全与数学各占一块，MediaTek 那条已单列在「值得看」。两篇数学预印本分数高、评论多，但分数是时点快照，12 小时内会轮换，不能当趋势结论。核实于 2026-12-14 00:22（HN Algolia 首页接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending 12-14 凌晨快照（11 个仓库，另过滤 1 个成人内容仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></td><td>271,486</td><td>「会长大的」Agent</td></tr>
<tr><td><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></td><td>211,493</td><td>让 Agent 按「最懒的资深工程师」思路做事</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>93,931</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>86,777</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/KeygraphHQ/shannon">KeygraphHQ/shannon</a></td><td>53,211</td><td>面向 Web 与 API 的 AI 渗透测试</td></tr>
<tr><td><a href="https://github.com/shiyu-coder/Kronos">shiyu-coder/Kronos</a></td><td>48,953</td><td>金融市场语言的基座模型</td></tr>
<tr><td><a href="https://github.com/AlexsJones/llmfit">AlexsJones/llmfit</a></td><td>40,062</td><td>一条命令找出本机能跑哪些模型</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>38,645</td><td>把工具输出移出上下文窗口的本地插件</td></tr>
<tr><td><a href="https://github.com/antoniaci/blackbird">antoniaci/blackbird</a></td><td>10,667</td><td>按用户名与邮箱搜社交账号的 OSINT 工具</td></tr>
<tr><td><a href="https://github.com/MervinPraison/PraisonAI">MervinPraison/PraisonAI</a></td><td>10,200</td><td>可自托管的 Python Agent 框架</td></tr>
<tr><td><a href="https://github.com/abhinavxd/libredesk">abhinavxd/libredesk</a></td><td>3,962</td><td>单二进制自托管客服台</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。与 12-13 午间快照相比，前四名未变但顺序互换：hermes-agent 升到第一，ponytail 第二，worldmonitor 超过 security-audit-skill。另一个今日新增星较高的仓库属成人内容聚合客户端，本站不列名、不给链接。核实于 2026-12-14 00:22（GitHub Trending 页面）。</p>
</details>

<details>
<summary><strong>IT之家凌晨要闻：苹果 2027 新品阵容、iOS 28 多任务、微软给 React 判死刑</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th>时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/041/263.htm">《白银之城》公测</a></td><td>乐元素 UE5 侦探开放世界，登陆 PC、PS5 与移动平台</td><td>12-14 00:00</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/262.htm">苹果 2027 AI 新品阵容</a></td><td>古尔曼称首款智能眼镜、HomeView 机器人版本等在列</td><td>12-13 23:54</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/261.htm">iOS 28 重塑多任务</a></td><td>古尔曼称苹果将在 iOS 28 重塑 iPhone 多任务体验</td><td>12-13 23:43</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/260.htm">iPhone 20 周年新品</a></td><td>古尔曼称是「史上最大规模阵容」</td><td>12-13 23:41</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/258.htm">《生化奇兵：典藏版》新史低</a></td><td>Steam 国区 24.12 元</td><td>12-13 23:25</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/256.htm">CS2 新加坡 Major 决赛</a></td><td>黑豹 3:1 Navi，队史首夺 Major 冠军</td><td>12-13 23:02</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/245.htm">微软 AI 负责人谈 React</a></td><td>称明年智能体会让世界「Rust、Solid 化」</td><td>12-13 21:15</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/243.htm">日本相机在中国市场暴跌</a></td><td>10 月出货量同比 -49%，近乎腰斩</td><td>12-13 20:53</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/237.htm">NASA 罗曼望远镜全景</a></td><td>银河中心 100 亿像素，收录超 3 亿颗恒星</td><td>12-13 20:19</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：苹果这一组全部来自古尔曼的爆料，属预告性质，不是苹果官方发布；「史上最大规模阵容」是转述措辞，别当产品清单。相机出货量 -49% 是单月单市场数据，不能外推成全年趋势。核实于 2026-12-14 00:22（IT之家 RSS 与正文回读）。</p>
</details>

<details>
<summary><strong>来源健康度与失败明细</strong></summary>
<p><strong>正常（13）</strong>：<code>hn.algolia.com</code>（23 条）；<code>ithome.com/rss</code>（25 条）；<code>lobste.rs/hottest.json</code>（17 条）；<code>panewslab.com</code>（15 条）；<code>producthunt.com</code>（15 条）；<code>github.com/trending</code>（12 条，过滤 1 条成人内容）；<code>store.steampowered.com/api</code>（10 条）；<code>theblock.co</code>（4 条）；<code>appinn.com</code>（2 条）；<code>lowendbox.com</code>（2 条）；<code>idcspy.com</code>（2 条）；<code>alternative.me</code>（1 条）；<code>ruanyifeng.com</code>（1 条）。</p>
<p><strong>失败（11）</strong>：<code>v2ex</code>、<code>hf</code>、<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code>、<code>appstore</code> 均报 URLError（代理通道对该域连接失败，curl 回 000）。<strong>异常（1）</strong>：<code>epic-store</code> CN 接口返回 0 条可解析限免，US 接口手工回读到《碧海黑帆》1 条。核实于 2026-12-14 00:05–00:28。</p>
</details>

<p><strong>四步口径</strong>：取数 → 验真 → 分级 → 存档与发布。本轮取数 <code>SUMMARY fetched=172 fresh=129 sources=25 errors=12</code>；验真重点复核 5 处——Steam 7 款价格用 <code>appdetails</code> 回读、3 档截止用 <code>discount_expiration</code> 换算；Epic 美区 <code>endDate</code> 换算到 12-18 00:00；腾讯云截止 12-31 23:59:59 取自原文；DediRock 配置与价格取自 LowEndBox 原文；MediaTek 漏洞细节取自 oss-security 正文。分级结果：<strong>🔥 0 / ⭐ 6 组 / 👀 7 组</strong>。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成；Pages 推送后回读）。模型 <code>DeepSeek-V4.1-Flash</code>；本次任务未读取到平台精确回传的 token 与积分，Token 为会话估算值（输入约 9.8 万 / 输出约 1.3 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。</p>
<p><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。本篇是 2026-12-14 的当日唯一一份，同日再复跑只在本文件内更新，不新开文件。</p>
