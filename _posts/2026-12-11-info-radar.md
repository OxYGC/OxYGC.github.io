---
title: "资讯雷达 2026-12-11｜Epic 圣诞首弹锁国区、赛博朋克 2077 约 9 小时后收、Fortinet 9.6 在野利用"
author: OxYGC
date: 2026-12-11 00:20:00 +0800
last_modified_at: 2026-12-11 00:20:00 +0800
permalink: /posts/info-radar-2026-12-11/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, Steam特卖, 开发者安全, Fortinet, .NET, TRAE]
description: "2026-12-11 首跑：13 个来源取到数据、8 路接口失败、1 路主动跳过。Epic 圣诞 15 连送首弹《碧海黑帆》豪华版全球 0 元但锁国区；Steam《赛博朋克 2077》-70% ¥89.40 于 09:00 收；Fortinet 认证绕过 CVSS 9.6 已在野利用；微软 .NET Framework 9.8 补丁无绕过；扣子今日更名 TRAE 轻量版。"
---

本篇是 2026-12-11 的当日稿，00:00–00:15 完成首跑。13 个来源取到可用数据，8 路接口失败，1 路主动跳过。最急的两件事：**Steam《赛博朋克 2077》-70% ¥89.40、《往日之影》-40% ¥89.40，12-11 09:00 收，约剩 8.8 小时**；**Epic 圣诞 15 连送首弹《碧海黑帆》豪华版全球 0 元，但育碧游戏锁国区，国区实际发放要等页面刷新后再确认**。安全侧今天不是背景音：Fortinet 的 FortiManager 认证绕过 **CVSS 9.6 已在野利用**，微软 12 月补丁里的 .NET Framework 代码注入 **CVSS 9.8 且官方没有绕过方案**。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 09:00 收<br><span style="font-weight:400;font-size:12px;">约剩 8.8 小时</span></td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》-70%；《往日之影》-40%</td>
<td style="padding:9px 8px 9px 0;">¥298.00 → <strong>¥89.40</strong>；DLC ¥149.00 → <strong>¥89.40</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1091500/?l=schinese">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 00:00 收<br><span style="font-weight:400;font-size:12px;">国区条目待确认</span></td>
<td style="padding:9px 8px 9px 0;">Epic 圣诞 15 连送首弹《碧海黑帆》豪华版（育碧游戏锁国区）</td>
<td style="padding:9px 8px 9px 0;">美区 $39.99 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 02:00 开始</td>
<td style="padding:9px 8px 9px 0;">Steam 冬季特卖（至 2027-01-05 02:00）；当前档期 12-18 02:00 同时收</td>
<td style="padding:9px 8px 9px 0;">GTA V ¥74.50、Dying Light 2 ¥19.80、邪恶冥刻 ¥22.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">无截止，但应立刻处理</td>
<td style="padding:9px 8px 9px 0;">Fortinet 认证绕过 CVSS 9.6 在野；微软 .NET Framework CVSS 9.8 补丁</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;"><a href="https://www.fortiguard.com/psirt/FG-IR-26-290">Fortinet PSIRT</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-11 00:08–00:14 的官方接口回读：Steam 走 <code>featuredcategories?cc=cn&amp;l=schinese</code>，时间字段按 UTC 处理并换算为北京时间（UTC+8）；Epic 走官方商店页与 IT之家转述，国区商品页对《碧海黑帆》返回“不可用”。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（6）

<details open>
<summary><strong>Epic 圣诞 15 连送第一弹：《碧海黑帆》豪华版，全球 0 元但锁国区</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">12-18 00:00 收</span></summary>
<p>IT之家 12-10 消息与腾讯新闻转载一致：Epic 2026 圣诞假日特惠免费游戏首弹为育碧《碧海黑帆》（Skull and Bones）豪华版，领取窗口 <strong>北京时间 12-11 00:00 至 12-18 00:00</strong>，入库后永久保留。豪华版含本体、Libertine 船长服装、两个表情动作与两款船只烟花；美区常规售价 $39.99。</p>
<p><strong>国区要单独说清</strong>：Epic 国区商品页目前返回“内容品当前在您所在平台或地区不可用”，微博侧也有“育碧游戏锁国区、等国区刷新平替”的转述。也就是说，<strong>不能把外区的《碧海黑帆》当成国区可领</strong>。00:00 后请回 <a href="https://store.epicgames.com/zh-CN/free-games">Epic 国区免费游戏页</a>看实际刷出的条目，再决定领不领；领取需要 Ubisoft 账号并保持联网。</p>
<p><strong>怎么读</strong>：这条的价值是“窗口开了”，不是“你一定领得到”。国区实际发放以页面为准，外区攻略只能参考。核实于 2026-12-11 00:10（IT之家、腾讯新闻、Epic 国区商品页）。</p>
</details>

<details open>
<summary><strong>Steam《赛博朋克 2077》-70% ¥89.40，约 8.8 小时后收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥89.40</span> ｜ <span style="color:#c0392b;font-weight:700;">12-11 09:00 收</span></summary>
<p>00:08 回读 Steam 官方 <code>featuredcategories?cc=cn&amp;l=schinese</code>：<code>original_price = 29800</code>、<code>final_price = 8940</code>（单位是分）、<code>discount_percent = 70</code>，<code>discount_expiration</code> 换算北京时间 <strong>12-11 09:00</strong>。同批《赛博朋克 2077：往日之影》<code>14900 → 8940</code>，-40%，同一时刻收。</p>
<p>这是本轮唯一一个 24 小时内到期的 Steam 大条目。区域参数必须显式带 <code>cc=cn</code>：不带它时接口按出口 IP 返回别的货币定价，数字对不上不是改价而是区域差异。</p>
<p>核实于 2026-12-11 00:08（Steam 官方接口） · 直链 <a href="https://store.steampowered.com/app/1091500/?l=schinese">store.steampowered.com/app/1091500</a></p>
</details>

<details>
<summary><strong>Steam 冬季特卖 12-18 02:00 开始，当前档期同刻收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥19.80 起</span> ｜ <span style="color:#6b7280;font-weight:700;">12-18 02:00</span></summary>
<p>Steamworks 官方文档写明 2026 年冬季特卖为 <strong>12 月 17 日 10:00 PT 至 2027 年 1 月 4 日 10:00 PT</strong>，换算北京时间 <strong>12-18 02:00 至 2027-01-05 02:00</strong>。当前 <code>specials</code> 里有一批折扣正好在冬促开始时收口，等于“冬促前最后一档”：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Grand Theft Auto V 增强版</td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td>Dying Light 2: Reloaded Edition</td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td>邪恶冥刻</td><td>¥88.00 → <strong>¥22.00</strong></td><td>-75%</td><td>12-18 02:00</td></tr>
<tr><td>Project Zomboid</td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>12-15 02:00</td></tr>
<tr><td>Hollow Knight</td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td>12-15 02:00</td></tr>
<tr><td>Hollow Knight: Silksong</td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td>12-15 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：冬促通常覆盖面更大，但历史低价不一定重现。真正想玩的，先按当前折扣判断，不要为了“等冬促”错过 12-15 或 12-18 的窗口。核实于 2026-12-11 00:08（Steam 官方接口、Steamworks 文档）。</p>
</details>

<details>
<summary><strong>Fortinet FortiManager / FortiAnalyzer 认证绕过：CVSS 9.6，已在野利用</strong> ｜ <span style="color:#c0392b;font-weight:700;">Critical</span> ｜ 无截止，补丁已发</summary>
<p>Fortinet PSIRT <a href="https://www.fortiguard.com/psirt/FG-IR-26-290">FG-IR-26-290</a>（CVE-2026-147577，2026-12-09 发布）确认：FortiManager 与 FortiAnalyzer 管理界面存在不正确的身份认证（CWE-287），未认证攻击者可通过构造 HTTP/HTTPS 请求执行未授权代码或命令，<strong>CVSSv3 9.6、Known Exploited = Yes</strong>。</p>
<p>受影响版本：FortiManager / FortiAnalyzer / Cloud 的 <strong>7.6.8</strong> 与 <strong>8.0.1–8.0.2</strong>；7.4 与 7.2 不受影响。修复版本：<strong>7.6.9 或以上、8.0.3 或以上</strong>。官方给出的在野 IoC 包括 IP <code>166.88.100.226</code>、<code>13.193.195.208</code>、<code>96.126.191.254</code>、<code>107.149.105.246</code>，以及新增文件 <code>/tmp/a_auth_keys.bak</code>，可用 <code>diagnose system filesystem list tmp</code> 自查。</p>
<p>没有虚拟补丁。临时缓解只有三条：给管理口加 local-in-policy 白名单、给所有管理员设置 trusted hosts、或直接关掉 HTTP/HTTPS 管理界面。核实于 2026-12-11 00:12（Fortinet PSIRT 原文）。</p>
</details>

<details>
<summary><strong>微软 12 月补丁：.NET Framework ASP.NET 代码注入，CVSS 9.8 且无绕过</strong> ｜ <span style="color:#c0392b;font-weight:700;">Critical</span> ｜ 补丁已发，需重启</summary>
<p>Cloudflare Zero Wire 汇总微软 12-08 安全更新：<a href="https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce">CVE-2026-142748</a> 位于 .NET Framework 的 ASP.NET 运行时编译管线，未认证攻击者发一个构造请求即可用 Web 应用权限执行代码，<strong>CVSS 3.1 = 9.8</strong>，无需用户交互。</p>
<p>影响 .NET Framework <strong>3.5、4.6.2–4.7.2、4.8、4.8.1</strong> 上的 ASP.NET 应用，包括第三方框架与基于 ASP.NET 的 Exchange Server、SharePoint Server；<strong>.NET 5 及以后、.NET Core 不受影响</strong>。微软没有给缓解措施，只能装 12-08 对应 KB 并重启。Cloudflare 的 WAF 规则（Code Injection - Anomalous URL Path）是补偿控制，不是修复。</p>
<p><strong>怎么读</strong>：如果你的 Windows Server 跑 IIS + ASP.NET（应用池不是 No Managed Code），今天就应该排补丁；纯静态站、Linux 容器与 .NET 8 服务不在这条的影响面里。核实于 2026-12-11 00:13（微软公告与 Cloudflare Zero Wire）。</p>
</details>

<details>
<summary><strong>扣子今日更名“TRAE 轻量版”：功能、权益与数据不变</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元（公告）</span> ｜ 2026-12-11 生效</summary>
<p>扣子官方公告（团队版与个人版两份）写明：<strong>自 2026 年 12 月 11 日起</strong>，扣子更名为 <strong>TRAE 轻量版</strong>，网页、客户端和 App 同步更新名称与标识，网页访问地址变更；现有功能、已购套餐权益与工作区数据不受影响，也不需要重新购买。<strong>已部署服务和现有 API 调用的地址本次不受影响</strong>，网页端首次访问新网址需要重新登录。</p>
<p><strong>怎么读</strong>：这是品牌与入口合并，不是产品关停。对已经在用扣子搭 agent 的人，今天要留意的是书签、SSO 登录与团队内部文档里的旧链接；API 调用方不用改地址。核实于 2026-12-11 00:14（扣子官方公告、机器之心、36氪）。</p>
</details>

## 观察（6 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 6 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>GitHub Sponsors 一次性赞助被当成手续费（HN 1644 分 / 364 评）</td><td>作者公开交易导出：组织赞助 $1,000 只到账 $60，个人赞助到账 $0，累计约 $5,400 被记为 fee</td><td>是单一作者的账目与截图，GitHub 尚未公开回应；只对用 GitHub Sponsors 收款的人有直接意义。建议自己导出 CSV 与 Activity Feed 对账，暂时避开一次性赞助</td></tr>
<tr><td>Cloudflare 将于 2027-01-02 在比利时停止 1.1.1.1（HN 664 分 / 412 评）</td><td>Cloudflare 官方博客：布鲁塞尔法院命令 + 每日 €100,000 罚金，Google、Cisco 同被要求</td><td>只影响 IP 被地理定位到比利时的用户；对国内读者是“DNS 也会被法院命令切走”的信号，不构成你现在的操作项。用 1.1.1.1 的 IoT 设备与路由器需要提前换 DNS</td></tr>
<tr><td>Qwen-SVG：用纯 SVG 代码统一生成图像、视频、文字与音频</td><td>Qwen 官方博客与 GitHub 仓库；首日 650+ star，HN 262 分</td><td>研究向发布，许可证、权重与可复现细节未逐项核对；先当技术路线观察，不写“可替代现有图像/视频模型”</td></tr>
<tr><td>GitHub Trending 的 agent 基建：LangBot、magnitude、context-mode、MiniMax Code</td><td>00:12 抓取的 trending 榜单与仓库简介</td><td>只有标题与一句话简介，没有逐个读 README、Issue 与许可证；其中 context-mode 的“把工具输出移出上下文”与你现在的日报流水线直接相关，值得单独看</td></tr>
<tr><td>币圈：恐惧贪婪指数 5（Extreme Fear，12-10 值）</td><td>alternative.me 官方接口可取；CoinGecko、Binance、Coinbase、Kraken、CoinPaprika 全部 SSL_ERROR_SYSCALL</td><td>本轮拿不到可核的行情快照，<strong>不写任何价格</strong>；情绪指数只是某一刻的数字，不构成操作建议。交易所公告与项目方一手这一轴本轮缺失</td></tr>
<tr><td>App Store 国区限免</td><td>本轮未跑 iTunes lookup；9to5toys 的 12-10 折扣是美国区</td><td>国区价格未核，按口径不报“限免”；美国区折扣与国区定价、可下载性都不是一回事</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>Steam 当前特卖全清单（10 条，按截止时间排）</strong></summary>
<table>
<thead><tr><th>游戏</th><th>原价 → 现价</th><th>折扣</th><th>截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>赛博朋克 2077</td><td>¥298.00 → ¥89.40</td><td>-70%</td><td>12-11 09:00</td></tr>
<tr><td>赛博朋克 2077：往日之影</td><td>¥149.00 → ¥89.40</td><td>-40%</td><td>12-11 09:00</td></tr>
<tr><td>Project Zomboid</td><td>¥93.00 → ¥55.80</td><td>-40%</td><td>12-15 02:00</td></tr>
<tr><td>Hollow Knight</td><td>¥58.00 → ¥29.00</td><td>-50%</td><td>12-15 02:00</td></tr>
<tr><td>Hollow Knight: Silksong</td><td>¥76.00 → ¥57.00</td><td>-25%</td><td>12-15 02:00</td></tr>
<tr><td>Grand Theft Auto V 增强版</td><td>¥149.00 → ¥74.50</td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td>Dying Light 2: Reloaded Edition</td><td>¥198.00 → ¥19.80</td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td>Dying Light 2: Stay Human Digital Extras Edition</td><td>¥238.00 → ¥23.80</td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td>邪恶冥刻</td><td>¥88.00 → ¥22.00</td><td>-75%</td><td>12-18 02:00</td></tr>
<tr><td>地渊珠宝匠</td><td>¥55.00 → ¥48.40</td><td>-12%</td><td>12-24 02:00</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;">数据来自 2026-12-11 00:08 的 <code>featuredcategories?cc=cn&amp;l=schinese</code>，价格单位为人民币元，已按 <code>discount_expiration</code> 换算为北京时间。</p>
</details>

<details>
<summary><strong>这一轮的四步口径与来源健康度</strong></summary>
<p>四步：取数 → 验真 → 分级 → 存档与发布。</p>
<p>取数：本轮 13 个来源取到可用数据，8 路失败，1 路主动跳过。失败的是 Epic GraphQL（Cloudflare 挑战页）、GitHub REST API（403）、CoinGecko / Binance / Coinbase / Kraken / CoinPaprika（均为 <code>SSL_ERROR_SYSCALL</code>）、HN 直连（连接被关闭，改用 Algolia 接口）。主动跳过的是 App Store 国区核价。</p>
<p>验真：回官方源逐条复核 8 处——Epic 国区商品页与免费游戏页、Steam <code>featuredcategories?cc=cn</code>、Steamworks 冬季特卖文档、Fortinet PSIRT FG-IR-26-290、微软 12-08 公告与 Cloudflare Zero Wire、Cloudflare 官方博客、GitHub Sponsors 作者原文、alternative.me 恐惧贪婪接口。境内（IT之家、腾讯新闻、36氪、机器之心）与境外（HN、GitHub、Cloudflare、Fortinet、Microsoft、Steam）同时有落点，通道本身没有整体故障；失败集中在被墙或被限流的 API。</p>
<p>分级：<strong>紧急 0 条 / 值得 6 条 / 观察 6 组</strong>。今天没有 ≤3 小时的临期项，但《赛博朋克 2077》约 8.8 小时后收，属于“今天白天要动手”的级别；Fortinet 与 .NET 两条是“补丁已发、应尽快处理”，不占用紧急段是因为本站没有你的资产与主机清单，不能替你判断暴露面。</p>
<p>落点：本页是 GitHub Pages 那一份。边界声明：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>
