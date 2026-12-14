---
title: "资讯雷达 2026-12-15｜Steam 短档 02:00 收、Trezor 11.4 万客户泄露、DeepSeek-v4.1-Flash 上榜"
author: OxYGC
date: 2026-12-15 00:26:00 +0800
last_modified_at: 2026-12-15 00:26:00 +0800
permalink: /posts/info-radar-2026-12-15/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam特卖, 开发者安全, GitHub, AI, 币圈]
description: "2026-12-15 凌晨取数：25 源里 13 源正常、1 源空、11 源连不上，取回 171 条、去重后 144 条。最紧的是 Steam 短档三款 02:00 收（约 1.6 小时）；安全侧 Trezor 物流伙伴泄露扩至 11.4 万客户、Bamboo 停提现、Velocity 永续 DEX 12-31 关停；恐惧贪婪指数 6（极度恐惧）。"
---

本篇是 2026-12-15 的**当日唯一一份**，取数时间 **00:19–00:27（北京时间）**，覆盖 12-14 午间之后的约 12 小时变化：**25 源里 13 源正常、1 源可达但无在架限免、11 源连不上，取回 171 条、去重后 144 条**。境外行情与部分币圈接口仍是整批连不上（`000`），所以本篇继续不报 BTC / ETH 实时价，只有 alternative.me 的情绪指数可取；Epic 本轮只返回一条「Mystery Game 2 - Holiday Sale 2026」占位（原价与折后价都是 0），不算在架限免。最紧的一条是 Steam 三款短档 **02:00 收**，从取数时刻算只剩约 1.6 小时。

## 值得看（4）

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
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Trezor 物流泄露扩至 11.4 万客户</strong></td>
<td style="padding:9px 8px 9px 0;">警惕冒充客服的钓鱼邮件与电话，只认官方公告</td>
<td style="padding:9px 8px 9px 0;">Trezor / PANews 原文</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">12-31</td>
<td style="padding:9px 8px 9px 0;"><strong>Velocity 永续 DEX 关停</strong></td>
<td style="padding:9px 8px 9px 0;">先把仓位与资金提出来，别等最后一天</td>
<td style="padding:9px 8px 9px 0;">PANews 原文</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">12-18 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 长档（GTA V 半价等）</strong></td>
<td style="padding:9px 8px 9px 0;">不急，别和今晚 02:00 的短档搞混</td>
<td style="padding:9px 8px 9px 0;">Steam 商店页</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">Steam 截止由官方 <code>featuredcategories</code> 的 <code>discount_expiration</code>（UTC）换算为北京时间；Trezor 与 Velocity 的时点以各自公告为准，媒体转述只作线索。</p>
</div>

<details open>
<summary><strong>Steam 短档三款 12-15 02:00 收：Project Zomboid、Silksong、Hollow Knight，约剩 1.6 小时</strong> ｜ <span style="color:#c0392b;font-weight:700;">短档约 1.6 小时</span> ｜ 榜内 10 条</summary>
<p>00:22 用官方 <code>featuredcategories</code> 回读 CN 区特卖榜，价格与截止均按接口字段换算（人民币）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th>折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/448510/">Overcooked</a></td><td>¥68.00 → <strong>¥6.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1478500/">Big Walk</a></td><td>¥78.00 → <strong>¥58.50</strong></td><td>-25%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3764200/">Resident Evil Requiem</a></td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>12-18 01:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/5589670/">Stuck On Me</a></td><td>¥19.00 → <strong>¥15.20</strong></td><td>-20%</td><td>12-25 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：与昨天午间榜相比，前三名短档没变，长档仍是 12-18 02:00 收；《Overcooked》回到 -90% 档、¥6.80 是榜内最低价。短档三款离 02:00 只剩约 1.6 小时，折扣价不等于历史最低，按需买、别为凑单囤。核实于 2026-12-15 00:22（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>开发 · AI：DeepSeek-v4.1-Flash-1214 冲上 HN 951 分、Antigravity CLI 被曝 3.5 小时写 287GB、HCP Terraform 周末后仍宕机</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>三条与开发者直接相关的信号，只记事实与来源：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://api-docs.deepseek.com/zh-cn/updates/">DeepSeek-v4.1-Flash-1214</a></td><td>HN 951 分 / 480 评，官方更新页发布；OpenRouter 上也已挂出同版本条目</td><td>HN 12-14 12:40 UTC</td></tr>
<tr><td><a href="https://github.com/google-antigravity/antigravity-cli/issues/1641">Antigravity CLI 写盘异常</a></td><td>Issue 称 25 MB 的后台任务日志在约 3.5 小时内写了 287 GB，HN 282 分 / 131 评</td><td>GitHub Issue 12-14 10:40</td></tr>
<tr><td><a href="https://status.hashicorp.com">HashiCorp HCP Terraform 宕机</a></td><td>周末后仍未恢复，HN 200 分 / 122 评，恢复时间以状态页为准</td><td>HashiCorp Status 12-14 12:58</td></tr>
<tr><td><a href="https://tadhglewis.dev/github-sponsors-not-paid/">GitHub Sponsors 未支付开源作者</a></td><td>HN 1116 分 / 162 评，称仍有数千美元未打给开源开发者</td><td>HN 12-14 11:52 UTC</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/808.htm">快手可灵 Kling 4.5 Preview</a></td><td>45 秒直出、新增样片模式，会员抢先体验</td><td>IT之家 12-14 15:11</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：DeepSeek 那条是版本发布 + 社区热度，实际能力以官方文档为准；Antigravity 的 287GB 目前只有 Issue 与媒体报道，官方未回应，真要用先放测试盘；HCP Terraform 若影响你的 CI，先看状态页再决定是否切本地 runner。核实于 2026-12-15 00:24（HN Algolia、GitHub Issue 标题、IT之家 RSS、状态页）。</p>
</details>

<details open>
<summary><strong>币圈资产安全：Trezor 物流伙伴泄露扩至 11.4 万客户、Bamboo 停提现涉 1840 万美元、Velocity 永续 DEX 12-31 关停</strong> ｜ <span style="color:#c0392b;font-weight:700;">资产安全</span> ｜ 有截止</summary>
<p>三条都会影响在用资产的可得性或安全边界，按「公告能确认的范围」写：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">已披露内容</th><th style="text-align:left;">处置</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-14-trezor-shipping-partner-leak-widens-include-114000-customers-455151">Trezor 物流伙伴数据泄露</a></td><td>波及客户数扩至 114,000 名，泄露的是物流侧信息，不是私钥</td><td>警惕冒充客服的钓鱼邮件 / 电话，别在非官方页面输入助记词</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-14-bamboo-halts-withdrawals-455095">Bamboo 停止提现</a></td><td>进入自愿管理程序，约 1840 万美元用户资金受影响</td><td>以官方后续公告为准，不要在非官方渠道「付费追回」</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a2754f-2012-757b-a6e0-d09fba8ad5e3">Velocity 永续 DEX 关停</a></td><td>宣布 12 月 31 日关停</td><td>先把仓位与资金提出来，别拖到最后一天</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-14-etherscan-microsoft-exploitation-vulnerabilities-455127">Etherscan 称部分服务器被利用微软漏洞</a></td><td>攻击者利用两个微软漏洞，影响范围以官方说明为准</td><td>与钱包资产无直接等同关系，但别在异常页面签名</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27517-62c6-77aa-8c36-dfe36a34be79">2026 年加密盗窃近 90 亿美元</a></td><td>报告称创历史新高，AI 加速攻击</td><td>只作背景，不构成任何操作建议</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：Trezor 这条关键在「泄露的是物流信息，不是私钥」，别被标题吓到把助记词交出去；Bamboo 已进入自愿管理，任何声称能「代追回」的都是二次诈骗。本篇不连钱包、不签名、不给买卖建议。核实于 2026-12-15 00:25（TheBlock RSS 与 PANews RSS 标题与时间，未逐字回读正文细则）。</p>
</details>

<details open>
<summary><strong>产品与政策快讯：数字人民币 DCID 上线、欧盟放行法国未成年人社媒禁令、Stack Overflow CEO 否认平台消亡</strong> ｜ <span style="color:#6b7280;font-weight:700;">快讯</span> ｜ 无截止</summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/041/805.htm">数字人民币身份 DCID 上线</a></td><td>将分批向用户开放，属身份体系更新，具体入口以官方为准</td><td>12-14 22:58</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/802.htm">欧盟放行法国未成年人社媒禁令</a></td><td>15 岁以下用户将受限，落地细则待法国公布</td><td>12-14 22:40</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/811.htm">Stack Overflow CEO 回应「平台消亡」</a></td><td>称已为 AI 打造专属编程社区，否认正在消亡</td><td>12-14 23:43</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/784.htm">华为云：TOP30 车企 95% 选择华为云</a></td><td>承载联网车辆数超 7000 万</td><td>12-14 22:10</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/798.htm">SpaceX Starbase 超算园区</a></td><td>称投资超 240 亿美元，自建燃气发电、不依赖公共电网</td><td>12-14 22:22</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：DCID 这条是身份体系更新，别和支付 App 的普通升级混为一谈；欧盟那条只到「放行」，具体限制范围以法国官方文本为准；Stack Overflow 的表态是公关回应，不等于流量数据好转。核实于 2026-12-15 00:25（IT之家 RSS 标题与时间）。</p>
</details>

## 观察（5 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 5 条优惠与限免</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">价格 / 规则</th><th style="text-align:left;">存疑原因</th></tr></thead>
<tbody>
<tr><td><a href="https://lowendbox.com/blog/i-heard-a-rumor-about-godlike-host-their-2gb-kvm-vps-for-1-83-month-first-year-offer-is-going-away/">Godlike.Host 2GB KVM VPS</a></td><td>首年 <strong>$1.83/月</strong>，LowEndBox 称该首年优惠即将结束</td><td>只有媒体转述，未回厂商页核续费价、库存与确切截止</td></tr>
<tr><td><a href="https://www.idcspy.com/171805.html">阿里云 AI 年终大促</a></td><td>万小智轻量版 <strong>9.9 元/月起</strong>；轻量版 + 域名 <strong>100 元/年</strong></td><td>来自美国主机侦探转述，未回阿里云活动页核最终价与购买限制</td></tr>
<tr><td><a href="https://www.appinn.com/pal98-hd/">《仙剑奇侠传 98 柔情版》高清重制</a></td><td>第三方<strong>免费下载</strong>，手机也能玩</td><td>昨日已报；非官方重制，版权与兼容性自担</td></tr>
<tr><td><a href="https://www.idcspy.com/171765.html">NovixLink 美国住宅 IP</a></td><td><strong>5.99 加元/月起</strong>，9929 + CMIN2 回程</td><td>补货型商品库存不稳，优惠码时效强，下单前回官网验价</td></tr>
<tr><td><a href="https://www.idcspy.com/171730.html">Evoxt 优惠码整理</a></td><td>2026 年 Evoxt VPS 优惠码 / 推荐码汇总</td><td>优惠码时效性强，未逐条验证可用性</td></tr>
</tbody></table>
<p><strong>边界</strong>：以上都只到「值得看一眼」，未回官方页确认的项不升 ⭐；兑现动作由你本人完成，本篇不代注册、不代下单。核实于 2026-12-15 00:21（LowEndBox / 美国主机侦探 / 小众软件 RSS 标题）。</p>
</details>

<details>
<summary><strong>币圈整轮快照：F&amp;G 仍为 6（极度恐惧），TheBlock / PANews 12-14 全天要闻</strong></summary>
<p>情绪指数 <a href="https://alternative.me/crypto/fear-and-greed-index/">恐惧贪婪指数 6（Extreme Fear）</a>，与昨日持平。中心化交易所与行情接口本轮仍整批连不上，以下只记媒体转述，不报实时价：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源 / 时间</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/regulation/2026-12-14-tether-froze-3800-wallets-2026-7-2-billion-usdt-455309">Tether 2026 年冻结 3800+ 钱包</a></td><td>累计涉 72 亿美元 USDT</td><td>TheBlock 12-14 16:06</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a2752d-d871-71b5-9de5-bb74d915d4c2">Bybit 上线 USDG 现货</a></td><td>开放 USDG/USDT 等四个交易对</td><td>PANews 12-14 15:31</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-14-crypto-exchange-kraken-onchain-borrow-usdc-loans-bitcoin-455241">Kraken 推比特币抵押链上 USDC 借贷</a></td><td>基于 Ink 网络</td><td>TheBlock 12-14 15:16</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-14-dots-dont-panic-michael-saylor-strategy-bitcoin-ends-nine-week-losing-streak-455132">Strategy 再买 500 枚 BTC</a></td><td>约 2400 万美元，BTC 终结九周连跌</td><td>TheBlock 12-14 13:08</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a2752c-ce53-72ac-abbb-8dbcf9bf26d9">24 小时全网合约爆仓 1.69 亿美元</a></td><td>主爆多单</td><td>PANews 12-14 15:30</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27518-b531-741e-aefa-6d78b1f20a21">Strategy 持仓浮亏约 240 亿美元</a></td><td>最新市值约 400 亿美元</td><td>PANews 12-14 15:08</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-13-bitcoin-og-moves-186-million-btc-455073">沉睡六年 BTC 巨鲸转移 1.86 亿美元</a></td><td>链上转账，不代表卖出</td><td>TheBlock 12-14 04:34</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：F&amp;G 是情绪读数不是买卖信号；Tether 冻结与 Bybit 上新属已发生的运营动作，影响面以官方公告为准；爆仓与浮亏数字是时点快照，不据此给任何方向判断。核实于 2026-12-15 00:20（alternative.me、TheBlock 与 PANews RSS）。</p>
</details>

<details>
<summary><strong>HN 快照：GitHub Sponsors 1116 分居前，DeepSeek-v4.1-Flash 951 分紧随</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th>分数 / 评论</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://tadhglewis.dev/github-sponsors-not-paid/">GitHub Sponsors is still not paying thousands of dollars to open source devs</a></td><td>1116 / 162</td><td>开源赞助仍未足额打款</td></tr>
<tr><td><a href="https://api-docs.deepseek.com/zh-cn/updates/">DeepSeek-v4.1-Flash-1214</a></td><td>951 / 480</td><td>新版本发布，讨论热度高</td></tr>
<tr><td><a href="https://github.com/google-antigravity/antigravity-cli/issues/1641">Antigravity CLI: 287 GB written in ~3.5h</a></td><td>282 / 131</td><td>后台任务日志写入异常</td></tr>
<tr><td><a href="https://status.hashicorp.com">HashiCorp HCP Terraform is still down after the weekend</a></td><td>200 / 122</td><td>服务仍未恢复</td></tr>
<tr><td><a href="https://news.ycombinator.com/item?id=50890747">Ask HN: How do you deal with AI anxiety?</a></td><td>141 / 187</td><td>开发者对 AI 焦虑的讨论</td></tr>
<tr><td><a href="https://ainowinstitute.org/publications/research/same-gig-different-pay">Algorithmic Wage Experiments Destabilize Nursing</a></td><td>66 / 34</td><td>算法排班对护理行业的影响</td></tr>
<tr><td><a href="https://slissner.com/posts/has-the-tech-industry-just-gone-mad/">The tech industry is discarding fifty years of software engineering wisdom</a></td><td>64 / 64</td><td>对行业方法论的反思</td></tr>
<tr><td><a href="https://github.com/longbridge/gpui-kit/releases/tag/v1.0.0">GPUI Kit 1.0</a></td><td>39 / 7</td><td>Rust GUI 组件库发版</td></tr>
<tr><td><a href="https://status.cloud.microsoft/#2026-12-14">Service Degradation on Microsoft 365</a></td><td>45 / 7</td><td>微软 365 服务降级</td></tr>
<tr><td><a href="https://movq.de/blog/postings/2026-12-12/0/POSTING-en.html">Advent of NT4</a></td><td>80 / 22</td><td>把 NT4 跑起来的技术记录</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：分数是 00:24 的时点快照，12 小时内还会轮换；DeepSeek 与 Antigravity 两条都在「值得看」里单列，这里只看热度分布。核实于 2026-12-15 00:24（HN Algolia 首页接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending 12-15 凌晨快照（12 个仓库，另过滤 1 个成人内容仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></td><td>272,106</td><td>「会长大的」Agent</td></tr>
<tr><td><a href="https://github.com/Genymobile/scrcpy">Genymobile/scrcpy</a></td><td>157,619</td><td>安卓设备的投屏与控制</td></tr>
<tr><td><a href="https://github.com/heygen-com/hyperframes">heygen-com/hyperframes</a></td><td>103,393</td><td>开源 AI 视频编辑器</td></tr>
<tr><td><a href="https://github.com/Alishahryar1/free-claude-code">Alishahryar1/free-claude-code</a></td><td>79,797</td><td>多套 harness 的免费额度入口</td></tr>
<tr><td><a href="https://github.com/openai/openai-cookbook">openai/openai-cookbook</a></td><td>78,007</td><td>OpenAI API 示例集</td></tr>
<tr><td><a href="https://github.com/KeygraphHQ/shannon">KeygraphHQ/shannon</a></td><td>53,887</td><td>面向 Web 与 API 的 AI 渗透测试</td></tr>
<tr><td><a href="https://github.com/qbittorrent/qBittorrent">qbittorrent/qBittorrent</a></td><td>42,529</td><td>BT 客户端</td></tr>
<tr><td><a href="https://github.com/AlexsJones/llmfit">AlexsJones/llmfit</a></td><td>40,625</td><td>一条命令找出本机能跑哪些模型</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>40,070</td><td>把工具输出移出上下文窗口的本地插件</td></tr>
<tr><td><a href="https://github.com/openai/skills">openai/skills</a></td><td>29,734</td><td>Codex 的 Skills 目录</td></tr>
<tr><td><a href="https://github.com/horizon-rust/horizon">horizon-rust/horizon</a></td><td>12,540</td><td>用 Rust 重写的 Minecraft 26.3</td></tr>
<tr><td><a href="https://github.com/abhinavxd/libredesk">abhinavxd/libredesk</a></td><td>4,753</td><td>单二进制自托管客服台</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。与昨日午间快照相比，hermes-agent 与 scrcpy 仍在榜；今日新增星较高的仓库里仍有一个成人内容聚合客户端，本站不列名、不给链接。核实于 2026-12-15 00:24（GitHub Trending 页面）。</p>
</details>

<details>
<summary><strong>来源健康度与失败明细</strong></summary>
<p><strong>正常（13）</strong>：<code>hn.algolia.com</code>（25 条）；<code>ithome.com/rss</code>（25 条）；<code>lobsters</code>（17 条）；<code>producthunt.com</code>（15 条）；<code>panewslab.com</code>（15 条）；<code>github.com/trending</code>（13 条，过滤 1 条成人内容）；<code>theblock.co</code>（11 条）；<code>store.steampowered.com/api</code>（10 条）；<code>idcspy.com</code>（7 条）；<code>lowendbox.com</code>（2 条）；<code>ruanyifeng.com</code>（2 条）；<code>appinn.com</code>（1 条）；<code>alternative.me</code>（1 条）。</p>
<p><strong>失败（11）</strong>：<code>v2ex</code>、<code>hf</code>、<code>binance</code>、<code>exstatus</code>、<code>cgmarkets</code>、<code>coingecko</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>appstore</code> 均报 URLError / <code>000</code>（境外域名本轮连不上）；<code>coindesk</code> 回 403。<strong>异常（1）</strong>：<code>epic</code> 可连通但只返回 1 条「Mystery Game 2 - Holiday Sale 2026」占位，原价与折后价均为 0，无在架限免。核实于 2026-12-15 00:19–00:27。</p>
</details>

<p><strong>四步口径</strong>：取数 → 验真 → 分级 → 存档与发布。本轮可连通子集取数 <code>SUMMARY fetched=171 fresh=144 sources=14 errors=1</code>，另有 11 源 URLError 未计入；验真重点复核 3 处——Steam 10 条价格与 3 档截止用 <code>featuredcategories</code> 回读并换算北京时间、F&amp;G 读数回 alternative.me、Epic 只按接口字段判定「无在架限免」。分级结果：<strong>🔥 1 组 / ⭐ 4 组 / 👀 5 组</strong>。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成；Pages 推送后以 Actions 与 sitemap 回读为准）。模型 <code>DeepSeek-V4.1-Flash</code>；本次任务未读取到平台精确回传的 token 与积分，Token 为会话估算值（输入约 15 万 / 输出约 1.5 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读取通过 GitHub API + 既有 git 凭据完成。</p>
<p><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。本篇是 2026-12-15 的当日唯一一份，同日再复跑只在本文件内更新，不新开文件。</p>
