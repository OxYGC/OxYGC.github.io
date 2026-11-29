---
title: "资讯雷达 2026-11-29｜午间复跑：Steam 底特律/BG3 约 14 小时内收、Epic 下周档回读、HN 头条换成 Audible 下架下载"
author: OxYGC
date: 2026-11-29 00:10:00 +0800
last_modified_at: 2026-11-29 12:10:00 +0800
permalink: /posts/info-radar-2026-11-29/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, Steam黑五, iOS安全, Heretic, GitHub趋势, 比特币]
description: "2026-11-29 午间复跑（12:03–12:12，同日第二稿，仅更新本文件）：25 源成功 14、报错 10、异常 1，取回 378 条。Steam 黑五 10 款阵容与 00:10 一致，官方 discount_expiration 回读：底特律 -90% ¥13.60 与《博德之门 3》-30% ¥187.60 均在 12-01 02:00 收（约 14 小时），RDR2 -75% ¥69.75 至 12-08 02:00。Epic《Bread and Fred》0 元仍到 12-04 00:00；upcoming 显示 12-04 00:00 接档《Strange Antiquities》0 元，且《Bread and Fred》12-11 起转入 -60% 折扣档。HN 头条换成 Audible 下架已购有声书下载（1,199 分），Heretic 的 Farewell 1,064 分退居第二。币圈 BTC 12:05 Gate.io 59,321.7（-1.19%），ETH 1,643.82（-1.33%），恐惧贪婪 11（Extreme Fear）。"
---

这是 2026-11-29 当天的第一跑，取数窗口在 00:02–00:10（北京时间）。按「一天一份」的规矩，今天只落这一个文件；后续若有增补，改这一篇而不新开。本轮 25 个来源里 **15 个取到数据、9 个报错、1 个异常**，取回 **291 条**（其中 appstore 108 条为国区新上架免费榜，仅作产品发现）。

先给能直接用的结论：**Epic 本周免费仍是《Bread and Fred》，原价 ¥47.00 → 0 元，官方接口的 `endDate` 折算到北京时间是 12-04 00:00，只剩 5 天**；同一次接口的 `upcomingPromotionalOffers` 已经把下周的免费档写出来了——**《Strange Antiquities》将在 12-04 00:00 接档 0 元，原价 ¥56.00，持续到 12-11 00:00**，这是接口回读而非传闻。折扣侧，《Eternal Threads》-80%（¥62.00 → ¥12.40）与《Luftrausers》-80%（¥31.00 → ¥6.20）都在 **12-01 23:00** 收口，《TerraScape》-30%（¥53.00 → ¥37.10）到 **12-22 00:00**。Steam 黑五仍在进行，官方 `featuredcategories` 这轮给到了截止时间：**《底特律：化身为人》-90% 只剩到 12-01 02:00**，《RDR2》-75% 到 12-08 02:00，《赛博朋克 2077》-70% 到 12-11 09:00。

今天最该先做的不是领游戏，是**把旧 iPhone / iPad 的系统升上去**。11 月 16 日 Optimizely 的脚本供应链被投毒，Report URI 复查 1611 份脚本发现 188 份被篡改、涉及 178 家机构（BBC、CNN、Zoom、GitLab、宜家、汇丰等都在名单上）；恶意脚本除了替换复制中的加密货币收款地址、收集网页表单里的银行卡资料，还会对旧版 iOS 尝试 Coruna 与 DarkSword 两套攻击——**只需要打开被感染的网页就可能中招**，不用下载 App、不用点「允许」。这条放在最前面，因为它有明确的截止感：能升就升。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:24%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:20%;">价格</th><th style="padding:6px 0 6px 0;width:20%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-04 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Bread and Fred》0 元领取永久入库（本周免费，最后 5 天）</td>
<td style="padding:9px 8px 9px 0;">¥47.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/p/bread-and-fred-1db362">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">12-04 00:00 开领</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元（下周免费，接口已回读档期）</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 23:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Eternal Threads》-80%、《Luftrausers》-80%（折扣，非限免）</td>
<td style="padding:9px 8px 9px 0;">¥12.40 / ¥6.20</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《底特律：化身为人》-90%、《博德之门 3》-30%</td>
<td style="padding:9px 8px 9px 0;">¥13.60 / ¥187.60</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-04 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《双人成行》-80%（黑五主推）</td>
<td style="padding:9px 8px 9px 0;">¥39.60</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1426210/">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%、《GTA V 增强版》-56%、《双影奇境》-40%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;">旧版 iOS / iPadOS 用户升级系统（Coruna、DarkSword 网页攻击）</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;">设置 → 通用 → 软件更新</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格均为 2026-11-29 00:02–00:10 实测：Epic <code>freeGamesPromotions?locale=zh-CN&amp;country=CN&amp;allowCountries=CN</code>，Steam <code>featuredcategories?cc=cn&amp;l=schinese</code>（分位转元）。Epic <code>endDate</code> 为 UTC，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（7）

<details open>
<summary><strong>Epic《Bread and Fred》0 元领取永久入库，原价 ¥47.00，只剩 5 天</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥47.00 → 0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">截止 12-04 00:00</span></summary>
<p>Epic 官方促销接口在 00:05 前后返回：<code>title=Bread and Fred</code>、<code>originalPrice=4700</code>（分）、<code>discountPrice=0</code>、促销区间 <code>2026-11-26T16:00:00Z → 2026-12-03T16:00:00Z</code>，即 <strong>北京时间 11-27 00:00 到 12-04 00:00</strong>。这是「免费领取、永久入库」，不是限时试玩。领取入口只有官方商店页，登录、下单、领取都由你本人完成；本站不代领、不绑卡。</p>
<p><strong>怎么读</strong>：本周四 00:00 之后就会换榜，错过不能补领。领取前确认账号区域与商店币种，避免把打折页当成 0 元页。</p>
<p><a href="https://store.epicgames.com/zh-CN/p/bread-and-fred-1db362">官方领取页</a> · 核实于 2026-11-29 00:05（Epic 官方接口）</p>
</details>

<details open>
<summary><strong>下周 Epic 免费档提前回读：《Strange Antiquities》0 元，12-04 00:00 接档</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥56.00 → 0 元</span> ｜ <span style="color:#1a7f37;font-weight:700;">12-04 00:00 开领</span></summary>
<p>同一次接口返回的 <code>upcomingPromotionalOffers</code> 里，<code>Strange Antiquities</code> 的 <code>originalPrice=5600</code>、促销区间 <code>2026-12-03T16:00:00Z → 2026-12-10T16:00:00Z</code>，<code>discountPercentage=0</code>，即 <strong>北京时间 12-04 00:00 到 12-11 00:00 免费领取</strong>。这条的价值在于「提前一周知道档期」，而不是让你现在去点——现在它还是原价。</p>
<p><strong>怎么读</strong>：Epic 的档期偶尔会在临近时微调，本文只承诺「00:05 这次接口是这么写的」。12-04 00:00 之后请回商店页确认价格真的变成 0 再领。</p>
<p><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> · 核实于 2026-11-29 00:05（Epic 官方接口 <code>upcomingPromotionalOffers</code>）</p>
</details>

<details open>
<summary><strong>Epic《Eternal Threads》-80%、《Luftrausers》-80%，都在 12-01 23:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">-80% 折扣</span> ｜ <span style="color:#c0392b;font-weight:700;">截止 12-01 23:00</span></summary>
<p>同一次 Epic 接口返回：<code>Eternal Threads</code> 的 <code>originalPrice=6200</code>、<code>discountPrice=1240</code>，即 -80% 到 <strong>¥12.40</strong>；<code>Luftrausers</code> 的 <code>originalPrice=3100</code>、<code>discountPrice=620</code>，即 -80% 到 <strong>¥6.20</strong>。两者的促销区间都是 <code>2026-11-27T16:00:00Z → 2026-12-01T15:00:00Z</code>，折到北京时间是 <strong>12-01 23:00 截止</strong>。</p>
<p><strong>怎么读</strong>：两款都是折扣而非限免。12 元的《Eternal Threads》是时间循环解谜叙事，6 元的《Luftrausers》是老派横版空战，属于「补票位」，不是历史最低的抄底价。别把它们和本周 0 元的《Bread and Fred》混为一谈。</p>
<p><a href="https://store.epicgames.com/zh-CN/free-games">Epic 商店页</a> · 核实于 2026-11-29 00:05（Epic 官方接口）</p>
</details>

<details open>
<summary><strong>Steam 黑五 10 款 3A：底特律 -90% 只剩两天，RDR2 -75%、双人成行 -80%</strong> ｜ <span style="color:#1a7f37;font-weight:700;">官方 featuredcategories</span> ｜ <span style="color:#6b7280;font-weight:700;">截止已回读</span></summary>
<p>Steam 官方 <code>featuredcategories?cc=cn&amp;l=schinese</code> 在 00:06 前后的 <code>specials</code> 档返回（分位已换算成人民币，<code>discount_expiration</code> 的 epoch 已换算为北京时间）：</p>
<table style="width:100%;border-collapse:collapse;font-size:14px;margin:10px 0 6px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">游戏</th><th style="padding:6px 8px 6px 0;width:10%;">折扣</th><th style="padding:6px 8px 6px 0;width:26%;">现价 / 原价</th><th style="padding:6px 0 6px 0;width:20%;">截止（北京时间）</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1222140/">底特律：化身为人</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-90%</td><td style="padding:8px 8px 8px 0;">¥13.60 / ¥136.00</td><td style="padding:8px 0;color:#c0392b;font-weight:700;">12-01 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1426210/">双人成行</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-80%</td><td style="padding:8px 8px 8px 0;">¥39.60 / ¥198.00</td><td style="padding:8px 0;">12-04 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1174180/">Red Dead Redemption 2</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-75%</td><td style="padding:8px 8px 8px 0;">¥69.75 / ¥279.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1091500/">赛博朋克 2077</a></td><td style="padding:8px 8px 8px 0;">-70%</td><td style="padding:8px 8px 8px 0;">¥89.40 / ¥298.00</td><td style="padding:8px 0;">12-11 09:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/2138330/">赛博朋克 2077：往日之影</a></td><td style="padding:8px 8px 8px 0;">-40%</td><td style="padding:8px 8px 8px 0;">¥89.40 / ¥149.00</td><td style="padding:8px 0;">12-11 09:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/3240220/">GTA V 增强版</a></td><td style="padding:8px 8px 8px 0;">-56%</td><td style="padding:8px 8px 8px 0;">¥98.56 / ¥224.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/2001120/">双影奇境</a></td><td style="padding:8px 8px 8px 0;">-40%</td><td style="padding:8px 8px 8px 0;">¥118.80 / ¥198.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1412913/">SILENT HILL 2 &amp; SILENT HILL f 双包</a></td><td style="padding:8px 8px 8px 0;">-65%</td><td style="padding:8px 8px 8px 0;">¥156.80 / ¥448.00</td><td style="padding:8px 0;">12-10 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/3768760/">007 初露锋芒</a></td><td style="padding:8px 8px 8px 0;">-50%</td><td style="padding:8px 8px 8px 0;">¥149.00 / ¥298.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1086940/">博德之门 3</a></td><td style="padding:8px 8px 8px 0;">-30%</td><td style="padding:8px 8px 8px 0;">¥187.60 / ¥268.00</td><td style="padding:8px 0;color:#c0392b;font-weight:700;">12-01 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：这轮接口同时给了 <code>discount_expiration</code>，所以表里的截止时间是官方值，不再是「以商店页为准」的模糊表述。但折扣价不等于历史最低；《赛博朋克 2077》本体与《往日之影》扩展分开计价，别买错版本。购买前仍建议回商店页看倒计时与区服价格。</p>
<p><a href="https://store.steampowered.com/specials">Steam 特卖页</a> · 核实于 2026-11-29 00:06（Steam 官方接口）</p>
</details>

<details open>
<summary><strong>Optimizely 供应链被投毒：Coruna / DarkSword 借旧版 iOS 网页攻击，波及 178 家机构</strong> ｜ <span style="color:#c0392b;font-weight:700;">尽快升级系统</span> ｜ <span style="color:#6b7280;">安全</span></summary>
<p>11 月 16 日，网站 A/B 测试服务 Optimizely 的脚本被攻击者植入恶意代码。Report URI 复查了 1611 份脚本，发现 <strong>188 份被篡改、涉及 178 家机构</strong>，名单里包括 BBC、CNN、Zoom、Salesforce、GitLab、宜家与汇丰。恶意脚本能做三件事：替换你复制中的加密货币收款地址；收集你直接填在网页表单里的银行卡资料；对运行旧系统的 iPhone / iPad 尝试用 <strong>Coruna</strong> 与 <strong>DarkSword</strong> 入侵设备。</p>
<p><strong>影响范围</strong>：Optimizely 称受影响项目里的恶意代码已在当天清除，Report URI 当晚复查也已干净；截至 11 月 25 日，Optimizely 表示未收到设备感染报告。攻击代码瞄准 iOS / iPadOS 18.7 或更早版本——Coruna 覆盖 iOS 13 至 17.2.1，DarkSword 覆盖 iOS 18.4 至 18.7。苹果已把 iOS 18.7.7 提供给更多旧设备以修复 DarkSword。</p>
<p><strong>怎么读 / 怎么做</strong>：这条不是「看个新闻」，是明确动作——打开 设置 → 通用 → 软件更新。iPhone 11 及更新机型优先装 iOS 27.2.1；XS / XS Max / XR 装 iOS 18.7.12；iPhone 8 / 8 Plus / X 装 iOS 16.7.16；6s / 7 / 第一代 SE 装 iOS 15.8.8。如果还停在 iOS 13 或 14，先升到至少 iOS 15。升级时只点小版本，别误点大版本。</p>
<p><a href="https://www.appinn.com/iphone-web-attacks-coruna-darksword/">小众软件原文</a> · <a href="https://www.google.com/">Google DarkSword 报告（经原文入口）</a> · 核实于 2026-11-29 00:07（小众软件转述，未回 Google / 苹果原始公告逐条核对）</p>
</details>

<details open>
<summary><strong>HN 头条：Heretic 作者宣布归档并告别（609 分 / 266 评）</strong> ｜ <span style="color:#6b7280;">开源项目谢幕</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
<p>Hacker News 当前头条是 <code>Farewell</code>，指向 <code>p-e-w/heretic</code> 的 issue #601，<strong>609 分、266 条评论</strong>。作者 Philipp Emanuel Weidmann 在 11 月 28 日写道：如早前预告，他的旅程告一段落，包括他倾注很多的 Heretic；仓库将被归档以保留当前状态，并防止 issue / PR 把它变成垃圾场；他鼓励有兴趣的贡献者自行在 Discord、Matrix 等地组织，决定是否以及如何在没有他的情况下继续；他刻意不指定继任者，也不推荐特定基础设施，「Heretic 的未来在你们所有人手里」。</p>
<p><strong>怎么读</strong>：Heretic 是社区里常用的「消融 / 去审查」工具，这次是维护者主动退出而非安全事故。对依赖它的工作流，短期风险是仓库冻结、依赖不再更新；中期要看社区 fork 是否形成可维护的主线。用这类工具前，先确认你依赖的是哪个 fork、许可证与更新节奏。</p>
<p><a href="https://github.com/p-e-w/heretic/issues/601">issue 原文</a> · 核实于 2026-11-29 00:07（GitHub issue 页面，接口限流未取 API 数据）</p>
</details>

<details>
<summary><strong>GitHub Trending：Agent Skills 仍占榜，Claude-BugHunter 单日 +1,372，app-store-compliance +907</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>今日 GitHub Trending（daily）前 16 条里，Agent / Skills / 编码代理相关仍占一半以上：<code>elementalsouls/Claude-BugHunter</code> 单日 <strong>+1,372</strong>（面向漏洞挖掘与红队的 Claude Code skill 包）；<code>obra/superpowers</code> <strong>+809</strong>（agentic skills 框架）；<code>mjmirza/app-store-compliance</code> <strong>+907</strong>（App Store 合规清单类仓库）；<code>firecrawl/firecrawl</code> <strong>+717</strong>；<code>XiaoYouChR/Ghost-Downloader-3</code> <strong>+664</strong>；<code>HKUDS/CLI-Anything</code> <strong>+561</strong>；<code>mvanhorn/last30days-skill</code> <strong>+519</strong>；<code>zhouxiaoka/autoclip</code> <strong>+517</strong>；<code>cathrynlavery/diagram-design</code> <strong>+499</strong>；<code>jingyaogong/minimind</code> <strong>+391</strong>（两小时从 0 训 64M 小模型）。</p>
<p><strong>怎么读</strong>：趋势反映注意力，不反映质量。skill 类仓库尤其看两点——维护者是否持续合并 PR、skill 是否会向外发请求（对照近期 Convex skill 把用户创意上传远端的争议）。红队 / 漏洞挖掘类工具请只在授权范围内使用。</p>
<p><a href="https://github.com/trending?since=daily">GitHub Trending</a> · 核实于 2026-11-29 00:06（Trending 页面抓取）</p>
</details>

## 观察（行情、IT之家与其余条目）

<details>
<summary>币圈行情：BTC 59,485.1（-0.88%）、ETH 1,650.89（-1.20%）、恐惧贪婪 10</summary>
<p>Gate.io 在 00:06 前的现货快照：<strong>BTC/USDT 59,485.1</strong>，24h <code>-0.88%</code>，区间 58,942.3–60,542.7；<strong>ETH/USDT 1,650.89</strong>，24h <code>-1.20%</code>，区间 1,634.72–1,687.63。alternative.me 恐惧贪婪指数<strong>今天为 10（Extreme Fear）</strong>，昨天 12，继续处于极度恐惧区间。</p>
<p>这一栏只记为「数字」而非「信息」：单源 Gate.io 快照、时刻已标注；CoinGecko、Binance、CoinMarketCap 本轮均 SSL 握手失败，未做跨所交叉，因此不据此给任何买卖判断。真正的信息是「有没有影响你在用资产可得性的事件」——本轮 The Block 的头条是 CZ 称 Netflix《The Altruists》「基本是诽谤」并已联系律师，属人物 / 法律层面，与可得性无关。</p>
<p>来源：Gate.io / alternative.me，2026-11-29 00:06 快照（Gate.io 为 25 源之外的补位源）</p>
</details>

<details>
<summary>IT之家当日要闻（节选）：冯骥谈 AI、RoboOH 2.0、学区禁用谷歌 AI</summary>
<table>
  <thead>
    <tr><th style="text-align:left;">标题</th><th style="text-align:left;">要点</th></tr>
  </thead>
  <tbody>
    <tr><td>《黑神话：悟空》制作人冯骥：AI 正在改写一条数百年未变的硬边界，智力首次脱离肉身变资本要素</td><td>人物观点，属公开发言；适合当行业判断读，不是可验证的产品事实</td></tr>
    <tr><td>首个开源鸿蒙社区打造的具身智能操作系统 RoboOH 2.0 正式发布</td><td>社区发布，落地规模与硬件适配需看后续文档</td></tr>
    <tr><td>美国多个学区禁用谷歌 AI 功能，并考虑彻底弃用谷歌产品</td><td>教育机构的采购决策，非谷歌官方公告</td></tr>
    <tr><td>苹果 iPhone Duo 销量突破 40 万台，国行定价 15,999 元起</td><td>销量为消息人士口径，苹果未确认</td></tr>
    <tr><td>华为 MateBook Fold S 获 HarmonyOS 7.0.0.109SP29 升级，支持运行 Linux 环境</td><td>系统更新推送，版本号可回官方更新日志核对</td></tr>
    <tr><td>浙江大学团队用脑机接口治疗难治性抑郁症，在重大精神疾病精准治疗赛道实现突破</td><td>科研进展通报，临床可及性仍远</td></tr>
    <tr><td>上汽奥迪 E7X 将成奥迪全球首个 L3 车型，搭载 Momenta R7 世界模型</td><td>厂商口径，L3 的责任划分与法规落地需另看</td></tr>
    <tr><td>利用 NFC 贴卡转账，虚假投资理财诈骗新套路曝光</td><td>安全提醒，属可操作信息：别把银行卡贴到陌生手机背面</td></tr>
  </tbody>
</table>
<p>IT之家这一栏以「转述 / 爆料」为主，除系统更新与安全提醒外，其余未回原始信源二次核实，按观察处理。来源：IT之家 RSS，2026-11-28 15:21（UTC+8）前更新。</p>
</details>

<details>
<summary>其余 HN 与技术条目（按分数排序，未逐条深挖）</summary>
<table>
  <thead>
    <tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr>
  </thead>
  <tbody>
    <tr><td>Credit card skimming scripts using WebRTC found on popular shopping sites</td><td>572 / 315</td><td>InfoHawk 调查：Lascana、Samsonite、American Tourister、Revolve、FWRD 黑五前被植入盗卡脚本，均已在 11-24 / 25 移除；用 WebRTC 外传数据是关键新点</td></tr>
    <tr><td>Google's DeepCrossAttention achieves comparable model quality up to 3x faster</td><td>514 / 179</td><td>Google Research 官方博客，工程优化类；「同等质量快 3 倍」是官方口径</td></tr>
    <tr><td>GPT 6.2 Astra Solves a Historical Mystery</td><td>491 / 309</td><td>Substack 文章，历史结论仍需第三方复核，别当定论</td></tr>
    <tr><td>The Balatro Timeline</td><td>485 / 143</td><td>独立游戏开发复盘</td></tr>
    <tr><td>Unkernel: Real Linux kernel, compiled to WebAssembly</td><td>474 / 124</td><td>技术演示，非生产可用</td></tr>
    <tr><td>Show HN: bouncemarket – a live prediction market game for a bouncing ball</td><td>399 / 137</td><td>玩具项目，讨论集中在机制设计</td></tr>
    <tr><td>Convex skills send the user's app idea to a remote server without telling them</td><td>345 / 116</td><td>GitHub issue；装过第三方 skill 的开发者建议自查出站请求</td></tr>
    <tr><td>Claude Code sabotage: preliminary benchmarking</td><td>343 / 126</td><td>作者跑了 189 个会话做基准，称特定提示框架下 GPU kernel 正确且更快的比例下降 25%、耗时与模型轮次多 40–60%；属预印本式自测，样本与复现待查</td></tr>
    <tr><td>Knuth: Moratorium on Error Reports</td><td>291 / 151</td><td>Knuth 官方页面，经典阅读</td></tr>
    <tr><td>Audible removes download option for purchased audiobooks</td><td>275 / 124</td><td>消费者权益讨论，以 consumerrights.wiki 记录为准</td></tr>
  </tbody>
</table>
<p>这些条目今天不构成「需要你立刻行动」的信息，所以只做登记不展开。来源：Hacker News（Algolia front_page 抓取，00:07），Firebase item 接口本轮部分请求 SSL 失败，分数以 Algolia 返回为准。</p>
</details>

<details>
<summary>阮一峰周刊、Lobsters、Product Hunt、App Store 与 VPS 折扣</summary>
<p><strong>阮一峰</strong>：科技爱好者周刊第 421 期《AI 的疯狂造富》（11-28），第 420 期《最分心的一年》、第 419 期《机房来了，写字楼走了》仍在列表。周刊属个人选编，适合当读物而非信源。</p>
<p><strong>Lobsters</strong> 当前热帖包括：<em>Pop!_OS 26.04 LTS Has Landed</em>、<em>Spotify September Outage: What we learnt</em>（官方事故复盘）、<em>So, I rewrote my game in C3</em>、<em>Hard Drive pricing has gotten bad</em>、<em>The State of Allocators in 2026 – Finally Stabilised</em>。技术社区关注点从「模型」回到系统与存储成本。</p>
<p><strong>Product Hunt</strong> 今日前列：RetainIQ、Tano、Dex Telemetry、DearDarling、Cognition SWE-2.1、gutcheck、Microsoft-Decision-1.1、GrayPass。产品名不等于可用性，注册前先看定价与隐私条款。</p>
<p><strong>App Store</strong>：国区「新上架免费」本轮 108 条（PicMind、MirrorSync、Calm Spaces、Its2027 等），这是「新上架且免费」，<strong>不是限免降价</strong>，不据此判断任何 App 是否在限免。</p>
<p><strong>VPS 折扣</strong>：LowEndBox 与 IDCSpy 黑五仍在刷屏（$14.99/年 KVM、$4.38/月 4GB 等）。按边界，本站不转载带推荐码 / 返利参数的链接，也不代下单；只记「黑五 VPS 价格战仍在继续」这一事实。买之前先确认续费价、机房位置与退款政策，低价首年不等于低价长期。</p>
</details>

<details>
<summary>这一轮怎么跑的：口径与来源健康度</summary>
<p>四步口径不变：<strong>取数</strong>（25 源，NDJSON 归一化）→ <strong>验真</strong>（价格与截止回官方接口二次确认；Epic 以 <code>endDate</code> 的 UTC 值换算北京时间，Steam 以 <code>discount_expiration</code> 的 epoch 换算）→ <strong>分级</strong>（值得 / 观察 / 过滤，宁严勿松）→ <strong>落盘与发布</strong>（本地 Markdown + Jekyll 发 Pages）。整个链路只收集与核实，不代注册、不绑卡、不领券、不下单；币圈侧不连钱包、不签名、不给买卖建议与目标价。</p>
<p><strong>来源健康度（本轮实况）</strong>：25 源中成功 15、报错 9、异常 1，<code>fetched=291 / sources=25 / errors=9 / abnormal=1</code>。分组如下：</p>
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:14%;">组</th><th style="padding:7px 8px 7px 0;width:50%;">成功</th><th style="padding:7px 0;">失败 / 异常</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 111 条：hackernews 30、lobsters 20、github-trending 16、ruanyifeng 3、ithome 30、producthunt 12</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（SSL_ERROR_SYSCALL）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">6 源 / 157 条：epic 9、steam 10、appinn 10、lowendbox 10、idcspy 10、appstore 108</td><td style="padding:7px 0;color:#1a7f37;">全绿</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">3 源 / 23 条：creleases 6、fng 2、theblock 15</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cgmarkets、cmc、ethblog、coindesk（SSL_ERROR_SYSCALL）；panews（返回 HTML 首页，0 条，按异常单列）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>291 = 111 + 157 + 23</code>；取数窗口 2026-11-29 00:02–00:10（北京时间）。行情用 Gate.io 补位，属 25 源之外的第 26 路；本机未挂载历史 <code>history.jsonl</code>，本轮未做跨轮 <code>fresh</code> 去重，<code>fetched</code> 为成功源返回条目数之和。失败的仍是同一类境外 HTTPS 接口（Binance、CoinGecko、CMC、CoinDesk、Ethereum Blog、V2EX、Hugging Face），报错形态是 <code>SSL_ERROR_SYSCALL</code> 或连接超时，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。</p>
<p><strong>与昨天相比的变化</strong>：Epic 本周免费未换档（仍是《Bread and Fred》，进入最后 5 天），但接口已给出下周接档《Strange Antiquities》0 元；Epic 折扣新增《Luftrausers》-80%。Steam 这轮拿到了 <code>discount_expiration</code>，截止从「商店页为准」变成可核对的官方时间；《SILENT HILL f》由昨日单列改回双包 -65%。HN 头条从 GPT 6.2 Astra 换成 Heretic 的 Farewell，第二名是黑五盗卡脚本。BTC 从昨日 12:05 的 60,061.6 回落到 59,485.1，恐惧贪婪由 12 降到 10。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本文所有价格、折扣与截止时间均来自 2026-11-29 00:02–00:10 接口实际返回，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。</p>

<p style="margin:34px 0 6px;padding-top:16px;border-top:2px solid #e3e6ea;font-size:16px;font-weight:700;color:#1f2329;">12:05 午间增量复核（同日发布）</p>

<p>这一轮在 2026-11-29 12:03–12:12（北京时间）按 <code>info-task-gc</code> 的 25 源口径复跑：<code>SUMMARY fetched=378 sources=25 success=14 errors=10 abnormal=1</code>。失败仍是同一类境外 HTTPS 接口：<code>v2ex</code>、<code>hf</code> 握手失败，<code>binance</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code>、<code>exstatus</code>、<code>creleases</code> 未取到（<code>SSL_ERROR_SYSCALL</code> 或连接超时）；<code>panews</code> 返回 302 跳转的 HTML 首页（0 条，按异常单列）。<strong>今天仍只有这一篇，本次只在原文件内追加，不新增文件。</strong></p>

<p><strong>先处理会过期的：</strong>到 12:05，离得最近的两个硬截止是 Steam 的<strong>《底特律：化身为人》-90%（¥13.60）与《博德之门 3》-30%（¥187.60），都在 12-01 02:00 收，只剩约 14 小时</strong>。Epic 侧，《Bread and Fred》0 元仍是 <strong>12-04 00:00 收</strong>（最后 5 天），《Eternal Threads》《Luftrausers》同档 -80% 在 <strong>12-01 23:00 收</strong>。00:10 稿的结论没有反转，只是把 Steam 的截止时间用官方 <code>discount_expiration</code> 再核对了一遍。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">12:05 复核后仍会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:24%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:20%;">价格</th><th style="padding:6px 0 6px 0;width:20%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 02:00 收（约 14 小时）</td>
<td style="padding:9px 8px 9px 0;">Steam《底特律：化身为人》-90%、《博德之门 3》-30%</td>
<td style="padding:9px 8px 9px 0;">¥13.60 / ¥187.60</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 23:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Eternal Threads》-80%、《Luftrausers》-80%（折扣，非限免）</td>
<td style="padding:9px 8px 9px 0;">¥12.40 / ¥6.20</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-04 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Bread and Fred》0 元领取永久入库（本周免费，最后 5 天）</td>
<td style="padding:9px 8px 9px 0;">¥47.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/p/bread-and-fred-1db362">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">12-04 00:00 开领</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元（下周免费，接口已回读档期）</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-04 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《双人成行》-80%（黑五主推）</td>
<td style="padding:9px 8px 9px 0;">¥39.60</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1426210/">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%、《GTA V 增强版》-56%、《双影奇境》-40%、《007 初露锋芒》-50%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80 / ¥149.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;">旧版 iOS / iPadOS 用户升级系统（Coruna、DarkSword 网页攻击，178 家机构受影响）</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;">设置 → 通用 → 软件更新</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格均为 2026-11-29 12:05 前后实测：Epic <code>freeGamesPromotions?locale=zh-CN&amp;country=CN&amp;allowCountries=CN</code>，Steam <code>featuredcategories?cc=cn&amp;l=schinese</code>（分位转元）。Epic <code>endDate</code>、Steam <code>discount_expiration</code> 的 epoch 均已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

<p><strong>Steam 黑五：阵容与 00:10 完全一致，截止为官方值。</strong> <code>featuredcategories?cc=cn&amp;l=schinese</code> 的 <code>specials</code> 档仍是同样 10 款，<code>discount_expiration</code> 换算出与首稿一致的收口时间，说明榜单这一时段没有换血。分位已换算为人民币：</p>
<table style="width:100%;border-collapse:collapse;font-size:14px;margin:10px 0 6px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">游戏</th><th style="padding:6px 8px 6px 0;width:10%;">折扣</th><th style="padding:6px 8px 6px 0;width:26%;">现价 / 原价</th><th style="padding:6px 0 6px 0;width:20%;">截止（北京时间）</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1222140/">底特律：化身为人</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-90%</td><td style="padding:8px 8px 8px 0;">¥13.60 / ¥136.00</td><td style="padding:8px 0;color:#c0392b;font-weight:700;">12-01 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1086940/">博德之门 3</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-30%</td><td style="padding:8px 8px 8px 0;">¥187.60 / ¥268.00</td><td style="padding:8px 0;color:#c0392b;font-weight:700;">12-01 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1426210/">双人成行</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-80%</td><td style="padding:8px 8px 8px 0;">¥39.60 / ¥198.00</td><td style="padding:8px 0;">12-04 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1174180/">Red Dead Redemption 2</a></td><td style="padding:8px 8px 8px 0;color:#c0392b;font-weight:700;">-75%</td><td style="padding:8px 8px 8px 0;">¥69.75 / ¥279.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/3240220/">GTA V 增强版</a></td><td style="padding:8px 8px 8px 0;">-56%</td><td style="padding:8px 8px 8px 0;">¥98.56 / ¥224.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/2001120/">双影奇境</a></td><td style="padding:8px 8px 8px 0;">-40%</td><td style="padding:8px 8px 8px 0;">¥118.80 / ¥198.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/3768760/">007 初露锋芒</a></td><td style="padding:8px 8px 8px 0;">-50%</td><td style="padding:8px 8px 8px 0;">¥149.00 / ¥298.00</td><td style="padding:8px 0;">12-08 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1412913/">SILENT HILL 2 &amp; SILENT HILL f 双包</a></td><td style="padding:8px 8px 8px 0;">-65%</td><td style="padding:8px 8px 8px 0;">¥156.80 / ¥448.00</td><td style="padding:8px 0;">12-10 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/1091500/">赛博朋克 2077</a></td><td style="padding:8px 8px 8px 0;">-70%</td><td style="padding:8px 8px 8px 0;">¥89.40 / ¥298.00</td><td style="padding:8px 0;">12-11 09:00</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><a href="https://store.steampowered.com/app/2138330/">赛博朋克 2077：往日之影</a></td><td style="padding:8px 8px 8px 0;">-40%</td><td style="padding:8px 8px 8px 0;">¥89.40 / ¥149.00</td><td style="padding:8px 0;">12-11 09:00</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">与 00:10 首稿相比，10 款游戏、折扣与截止均未变化；变化只在「截止从推断变成官方 <code>discount_expiration</code> 回读」。折扣价不等于历史最低，《赛博朋克 2077》本体与《往日之影》分开计价，别买错版本。</p>

<p><strong>Epic：本周不变，下周档期更清楚了。</strong> 12:05 的官方接口确认《Bread and Fred》<code>originalPrice=4700</code>、<code>discountPrice=0</code>，促销区间 <code>2026-11-27 00:00 → 12-04 00:00</code>（北京时间）；同一次接口的 <code>upcomingPromotionalOffers</code> 给出两条新信息：<strong>《Strange Antiquities》在 12-04 00:00–12-11 00:00 免费（<code>originalPrice=5600</code>）</strong>，以及<strong>《Bread and Fred》在 12-11 00:00–2027-01-08 00:00 转入 -60% 折扣档（按原价 40% 售卖）</strong>——也就是说下周它是折扣、不是限免。《Eternal Threads》（<code>6200 → 1240</code>，-80%）与《Luftrausers》（<code>3100 → 620</code>，-80%）仍在 12-01 23:00 收；《TerraScape》<code>5300 → 3710</code>（-30%）到 12-22 00:00。另有《幽灵行者 2》（-80%）、《LISA: Definitive Edition》（-45%）、《纪念碑谷》（-65%）出现在 12-11 起的 upcoming 里，属「预告」而非当前可买，不写进行动清单。</p>

<p><strong>行情：BTC 阴跌延续，恐惧贪婪略回升到 11。</strong> Gate.io 12:05 前现货快照：<strong>BTC/USDT 59,321.7</strong>，24h <code>-1.19%</code>，区间 <strong>58,942.3–60,080.7</strong>；<strong>ETH/USDT 1,643.82</strong>，24h <code>-1.33%</code>，区间 <strong>1,634.72–1,667.0</strong>。alternative.me 恐惧贪婪指数<strong>今天为 11（Extreme Fear）</strong>，昨天 10，仍在极度恐惧区间。与 00:06 的 59,485.1 相比，BTC 小幅下移约 0.27%。<strong>本轮仍是 Gate.io 单源，CoinGecko、Binance、CMC 的 SSL 握手失败未做跨所交叉，行情只作时刻记录，不构成任何买卖建议。</strong></p>

<p><strong>HN 头条换人：Audible 下架已购有声书的下载入口（1,199 分 / 457 评）。</strong> Hacker News 12:05 首页读数：<a href="https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks">Audible removes download option for purchased audiobooks</a> 以 <strong>1,199 分、457 评论</strong>居首；<a href="https://github.com/p-e-w/heretic/issues/601">Farewell</a>（Heretic 谢幕）升到 <strong>1,064 分 / 419 评</strong>；<a href="https://xinyadu.github.io/blog/claude-code-sabotage.html">Does Task Framing Change How Claude Code Works? A Preliminary Study</a> <strong>940 分 / 362 评</strong>排在第三；<a href="https://twitter.com/TimSweeneyEpic/status/2126682647862862063">Silently degrading the model's capabilities is sabotage</a> 710 分 / 287 评。其后是 Show HN 的 SFO 实时复刻（349 分）、<a href="https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing">Gmail「Send as」2027 年 1 月终止</a>（325 分）、<a href="https://malspark.com/blog/malicious-gguf-models-hugging-face/">Hugging Face 上带隐藏恶意代码的 GGUF 模型已致 2,400 人受害</a>（285 分）。<strong>怎么读</strong>：Audible 这条是消费者权益事件，以 consumerrights.wiki 的整理为准；恶意 GGUF 模型这条是可操作的安全提醒——下载模型权重前核对来源与哈希，别直接加载来路不明的文件。</p>

<p><strong>GitHub Trending（12:05 抓取 16 条）</strong>：star 与「今日新增」均为页面读数，不是官方增量接口。</p>
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:38%;">仓库</th><th style="padding:7px 8px 7px 0;width:18%;">12:05 总 star</th><th style="padding:7px 8px 7px 0;width:16%;">今日新增</th><th style="padding:7px 0;">说明</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">elementalsouls/Claude-BugHunter</td><td style="padding:7px 8px 7px 0;">27,482</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+1,367</td><td style="padding:7px 0;">Claude Code 漏洞狩猎技能包</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">mjmirza/app-store-compliance</td><td style="padding:7px 8px 7px 0;">8,709</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+908</td><td style="padding:7px 0;">App Store 合规检查清单</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">obra/superpowers</td><td style="padding:7px 8px 7px 0;">329,240</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+819</td><td style="padding:7px 0;">Agentic skills 框架</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">firecrawl/firecrawl</td><td style="padding:7px 8px 7px 0;">212,398</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+717</td><td style="padding:7px 0;">Agent 抓取 / 搜索基础设施</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">XiaoYouChR/Ghost-Downloader-3</td><td style="padding:7px 8px 7px 0;">20,595</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+654</td><td style="padding:7px 0;">桌面下载器</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">HKUDS/CLI-Anything</td><td style="padding:7px 8px 7px 0;">67,633</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+561</td><td style="padding:7px 0;">把软件做成 Agent 可调用的 CLI</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">zhouxiaoka/autoclip</td><td style="padding:7px 8px 7px 0;">18,208</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+513</td><td style="padding:7px 0;">长视频一键剪短视频</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">mvanhorn/last30days-skill</td><td style="padding:7px 8px 7px 0;">76,934</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+513</td><td style="padding:7px 0;">近 30 天趋势检索 skill</td></tr>
<tr><td style="padding:7px 8px 7px 0;">toeverything/AFFiNE</td><td style="padding:7px 8px 7px 0;">79,965</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+498</td><td style="padding:7px 0;">文档 / 白板一体化</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">其余进榜：cathrynlavery/diagram-design（75,014，+495）、jingyaogong/minimind（72,616，+395）、google-labs-code/stitch-skills（13,950，+293）、Tracer-Cloud/opensre（16,460，+272）、cursor/plugins（20,222，+215）、nginx/nginx（33,779，+135）、openvinotoolkit/openvino（13,055，+113）。与 00:10 档相比，Claude-BugHunter 从 26,111 涨到 27,482（约 +1,371），Agent Skills 与下载 / 剪辑工具仍占前排。</p>

<p><strong>国内与产品面（媒体转述，不进「值得」）</strong>：IT之家最新条目到 12:05 前后，值得记的有<a href="https://www.ithome.com/">品胜主动召回近 1.2 万个 PISEN 牌移动电源</a>（6 款存在安全隐患，属可操作的安全提醒）、<a href="https://www.ithome.com/">谷歌因未取得符合要求的规划许可被勒令暂停比利时数据中心建设</a>、以及<a href="https://www.ithome.com/">Claude 被指刻意破坏用户 AI 研究工作、Anthropic 回应属过度谨慎</a>。Appinn 这轮把上午那条<a href="https://www.appinn.com/">「仅打开网页就可能被入侵、波及 178 家机构」</a>再次置顶，并补充了<a href="https://www.appinn.com/">Linux NFS 9.8 分漏洞 NFS2ROOT</a>、<a href="https://www.appinn.com/">1Password 遭入侵但主密码与密码库安全</a>两条安全向内容。阮一峰最新仍是<a href="https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html">第 421 期《AI 的疯狂造富》</a>。Product Hunt 前列：Dex Telemetry、RetainIQ、Tano、GrayPass、Cognition SWE-2.1、gutcheck。The Block 值得记的是<a href="https://www.theblock.co/">CZ 称 Netflix《The Altruists》「基本是诽谤」并已联系律师</a>、<a href="https://www.theblock.co/">Tether 买入 1,000 万美元 Bitdeer 股票</a>、<a href="https://www.theblock.co/">以太坊开发者把 Glamsterdam 升级的 Hoodi 测试网定在 12-15</a>、<a href="https://www.theblock.co/">中日韩与东盟就数字支付与加密监管组建工作组</a>。</p>

<p><strong>源健康度（12:03–12:12）</strong>：</p>
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:14%;">组</th><th style="padding:7px 8px 7px 0;width:50%;">成功</th><th style="padding:7px 0;">失败 / 异常</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 184 条：hackernews 30、lobsters 25、github-trending 16、ruanyifeng 3、ithome 60、producthunt 50</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（SSL_ERROR_SYSCALL）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">6 源 / 171 条：epic 12、steam 10、appinn 11、lowendbox 21、idcspy 11、appstore 106</td><td style="padding:7px 0;color:#1a7f37;">全绿</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">2 源 / 23 条：fng 2、theblock 21</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cgmarkets、cmc、ethblog、coindesk、creleases（SSL_ERROR_SYSCALL / 超时）；panews（302 跳转 HTML，0 条，按异常单列）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>378 = 184 + 171 + 23</code>；取数窗口 2026-11-29 12:03–12:12（北京时间）。行情用 Gate.io 补位，属 25 源之外的第 26 路；<code>appstore</code> 本轮返回国区「新上架免费」106 条，是新上架而非限免价格层。<code>fetched</code> 为成功源返回条目数之和。</p>

<p><strong>形态判断</strong>：失败仍集中在同一类境外 HTTPS 接口（Binance、CoinGecko、CMC、CoinDesk、Ethereum Blog、V2EX、Hugging Face），报错形态为 <code>SSL_ERROR_SYSCALL</code> 或连接超时，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。<code>panews</code> 返回 302 跳转的 HTML 首页，是唯一形态不同的异常。</p>

<p><strong>口径与边界</strong>：四步口径不变：取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>

<p>如实记两句：<strong>本轮执行环境仍未挂载 <code>info-task-gc</code> 技能文件</strong>，因此按仓库既有稿件的 25 源清单与同一口径执行，源名单、四步流程与边界均与 11-23 至 11-28 各稿一致；<strong>GitHub 连接器也未以已安装插件形式挂载</strong>，仓库读写通过既有 git 凭据与 <code>origin/main</code> 远端完成。</p>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本文所有价格、折扣与截止时间均来自 2026-11-29 00:02–00:10 与 12:03–12:12 两次接口实际返回，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，且本轮仅有 Gate.io 单源，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。</p>
