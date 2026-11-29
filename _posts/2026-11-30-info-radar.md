---
title: "资讯雷达 2026-11-30｜黑五收口：底特律/BG3 明天 02:00 收、Epic 0 元剩 4 天、BTC 站上 6 万而恐惧贪婪仅 11"
author: OxYGC
date: 2026-11-30 00:10:00 +0800
last_modified_at: 2026-11-30 00:10:00 +0800
permalink: /posts/info-radar-2026-11-30/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, Steam黑五, 黑五, 安全提醒, GitHub趋势, 比特币]
description: "2026-11-30 第一跑（00:00–00:05，北京时间）：25 源成功 14、报错 10、异常 1，取回 407 条。Steam 黑五官方 discount_expiration 回读：底特律 -90% ¥13.60 与《博德之门 3》-30% ¥187.60 均在 12-01 02:00 收（约 26 小时），RDR2 -75% ¥69.75、GTA V -56% ¥98.56、双影奇境 -40% ¥118.80 到 12-08 02:00，赛博朋克 2077 -70% ¥89.40 到 12-11 09:00。Epic《Bread and Fred》0 元（原价 ¥47）到 12-04 00:00，下周《Strange Antiquities》¥56→0 于 12-04 00:00 接档。BTC 00:03 Gate.io 60,036.4（+0.85%），ETH 1,660.42（+0.53%），恐惧贪婪 11（Extreme Fear）。"
---

这是 2026-11-30 当天的第一跑，取数窗口在 00:00–00:05（北京时间）。按「一天一份」的规矩，今天只落这一个文件；后续若有增补，改这一篇而不新开。本轮 25 个来源里 **14 个取到数据、10 个报错、1 个异常**，取回 **407 条**（其中 appstore 100 条为国区免费 App 榜，仅作产品发现）。

先给能直接用的结论：**Steam 黑五到了收口段，最紧的是《底特律：化身为人》-90%（¥136.00 → ¥13.60）和《博德之门 3》-30%（¥268.00 → ¥187.60），官方 `discount_expiration` 都指向 12-01 02:00，只剩约 26 小时**。同一次接口还读到了 RDR2 -75%（¥69.75，至 12-08 02:00）、GTA V 增强版 -56%（¥98.56，至 12-08 02:00）、《双影奇境》-40%（¥118.80，至 12-08 02:00）、《赛博朋克 2077》-70%（¥89.40，至 12-11 09:00）、《双人成行》-80%（¥39.60，至 12-04 02:00）。

Epic 这边，**本周免费仍是《Bread and Fred》：原价 ¥47.00 → 0 元，官方接口 `endDate` 折算到北京时间是 12-04 00:00，还剩 4 天**；同一次接口的 `upcomingPromotionalOffers` 仍然写着**《Strange Antiquities》12-04 00:00 接档 0 元（原价 ¥56.00），持续到 12-11 00:00**。折扣侧，《Eternal Threads》-80%（¥62.00 → ¥12.40）与《Luftrausers》-80%（¥31.00 → ¥6.20）都在**12-01 23:00** 收，《TerraScape》-70%（¥53.00 → ¥37.10）到 **12-22 00:00**。

今天更值得先处理的是一件安全向的事：**HN 上「超过一半的 WordPress 站点跑的是 2027 年 1 月前将停止支持的 PHP 版本」拿到 206 分**，这不是新漏洞，而是「到期即失去安全更新」的确定性问题。如果你有自建 WordPress，今天就把 PHP 版本排进升级计划，别等到 1 月。另一条是 **Gmail 的「Send as」功能据报将在 2027 年 1 月终止**（519 分），用第三方 SMTP 代发邮件的工作流需要提前找替代。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:24%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:20%;">价格</th><th style="padding:6px 0 6px 0;width:20%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-04 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Bread and Fred》0 元领取永久入库（本周免费，最后 4 天）</td>
<td style="padding:9px 8px 9px 0;">¥47.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/p/bread-and-fred-1db362">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">12-04 00:00 开领</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元（下周免费，接口已回读档期）</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → 0 元</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《底特律：化身为人》-90%、《博德之门 3》-30%（约 26 小时）</td>
<td style="padding:9px 8px 9px 0;">¥13.60 / ¥187.60</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-01 23:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Eternal Threads》-80%、《Luftrausers》-80%（折扣，非限免）</td>
<td style="padding:9px 8px 9px 0;">¥12.40 / ¥6.20</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-04 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《双人成行》-80%、《极限竞速：地平线 5》-60%、《极限竞速：地平线 6》-25%</td>
<td style="padding:9px 8px 9px 0;">¥39.60 / ¥79.20 / ¥223.50</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%、《GTA V 增强版》-56%、《双影奇境》-40%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;">自建 WordPress 检查 PHP 版本（2027-01 前大量版本停止安全支持）</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;">主机面板 / 站点健康检查</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格均为 2026-11-30 00:00–00:05 实测：Epic <code>freeGamesPromotions?locale=zh-CN&amp;country=CN&amp;allowCountries=CN</code>，Steam <code>featuredcategories?cc=cn&amp;l=schinese</code>（分位转元，并用 <code>appdetails price_overview</code> 交叉核对）。Epic <code>endDate</code> 为 UTC，已换算为北京时间（UTC+8）；Steam 截止取自接口字段 <code>discount_expiration</code>。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（6）

<details open>
<summary><strong>Steam 黑五最紧两单：《底特律：化身为人》-90% ¥13.60、《博德之门 3》-30% ¥187.60，12-01 02:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">-90% / -30%</span> ｜ <span style="color:#c0392b;font-weight:700;">约 26 小时</span></summary>
<p>Steam 官方 <code>featuredcategories</code> 在 00:03 返回：<code>底特律：化身为人</code>（appid 1222140）<code>original_price=13600</code>、<code>final_price=1360</code>、<code>discount_percent=90</code>、<code>discount_expiration=1796061600</code>，换算为 <strong>北京时间 12-01 02:00</strong>；<code>博德之门3</code>（appid 1086940）<code>original_price=26800</code>、<code>final_price=18760</code>、<code>discount_percent=30</code>，同一个截止时间。两单都可用 <code>appdetails?filters=price_overview</code> 复核到相同价格。</p>
<p><strong>怎么读</strong>：这是黑五档里少见的「90% 深度折扣 + 即将收口」组合。底特律是互动电影，适合能接受慢节奏叙事的人；BG3 是长线 CRPG，¥187.60 仍不是史低，但比原价省 ¥80.40。库存型数字商品没有「抢不到」的问题，真正会过期的是价格——按需买，不要因为倒计时而买。</p>
<p><a href="https://store.steampowered.com/app/1222140/">底特律商店页</a> · <a href="https://store.steampowered.com/app/1086940/">博德之门 3 商店页</a> · 核实于 2026-11-30 00:03（Steam 官方接口）</p>
</details>

<details open>
<summary><strong>Epic《Bread and Fred》0 元领取永久入库，原价 ¥47.00，只剩 4 天；下周《Strange Antiquities》接档</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥47.00 → 0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">截止 12-04 00:00</span></summary>
<p>Epic 官方促销接口在 00:02 前后返回：<code>title=Bread and Fred</code>、价格字段 <code>originalPrice=4700</code>（分）、<code>discountPrice=0</code>、促销区间 <code>2026-11-26T16:00:00Z → 2026-12-03T16:00:00Z</code>，即 <strong>北京时间 11-27 00:00 到 12-04 00:00</strong>。这是「免费领取、永久入库」，不是限时试玩。领取入口只有官方商店页，登录、下单、领取都由你本人完成。</p>
<p>同一次接口的 <code>upcomingPromotionalOffers</code> 里，<code>Strange Antiquities</code> 的 <code>originalPrice=5600</code>、区间 <code>2026-12-03T16:00:00Z → 2026-12-10T16:00:00Z</code>、<code>discountPercentage=0</code>，即 <strong>北京时间 12-04 00:00 到 12-11 00:00 免费领取</strong>。另外本轮还读到一个细节：<code>Bread and Fred</code> 自己会在 12-11 00:00 起转入 -40% 折扣档，说明「免费窗口」和「后续折扣」是两段独立档期。</p>
<p><strong>怎么读</strong>：本周四 00:00 之后就会换榜，错过不能补领。领取前确认账号区域与商店币种，避免把打折页当成 0 元页。</p>
<p><a href="https://store.epicgames.com/zh-CN/p/bread-and-fred-1db362">官方领取页</a> · <a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> · 核实于 2026-11-30 00:02（Epic 官方接口）</p>
</details>

<details open>
<summary><strong>Steam 黑五其余主力：RDR2 ¥69.75、GTA V ¥98.56、双影奇境 ¥118.80、赛博朋克 2077 ¥89.40</strong> ｜ <span style="color:#1a7f37;font-weight:700;">-40% 至 -75%</span> ｜ <span style="color:#6b7280;font-weight:700;">12-08 / 12-11 收</span></summary>
<p>同一份 <code>specials</code> 列表里，截止时间分两档：<strong>12-08 02:00</strong> 收的有 <code>Red Dead Redemption 2</code> -75%（¥279.00 → ¥69.75）、<code>Grand Theft Auto V 增强版</code> -56%（¥224.00 → ¥98.56）、《双影奇境》-40%（¥198.00 → ¥118.80）；<strong>12-11 09:00</strong> 收的有《赛博朋克 2077》-70%（¥298.00 → ¥89.40）与《往日之影》-40%（¥149.00 → ¥89.40）。另有《双人成行》-80%（¥198.00 → ¥39.60）、《极限竞速：地平线 5》-60%（¥79.20）与《地平线 6》-25%（¥223.50）在 12-04 02:00 收。</p>
<p><strong>怎么读</strong>：RDR2 与 GTA V 属于「常年打折、这次也非史低」的类型，不急；《双影奇境》是 2025 年的双人合作新作，-40% 值得留意；《赛博朋克 2077》+《往日之影》组合价约 ¥178.80，若只想补 DLC，单独看 DLC 的 -40% 即可。所有价格都以商店页结算时的币种为准。</p>
<p><a href="https://store.steampowered.com/specials">Steam 特卖页</a> · 核实于 2026-11-30 00:03（<code>featuredcategories</code> 的 <code>discount_expiration</code>）</p>
</details>

<details open>
<summary><strong>自建 WordPress 请在 1 月前升级 PHP：超过一半站点跑的是即将 EOL 的版本</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全提醒</span> ｜ <span style="color:#6b7280;font-weight:700;">确定性问题</span></summary>
<p>Hacker News 00:03 首页条目 <a href="https://adamgreenough.net/blog/wordpress-php-versions/">Elephant in the Server Room: &gt;50% of WordPress Sites Run PHP That's EOL by Jan</a> 拿到 <strong>206 分 / 97 评</strong>。要点不是「新爆了漏洞」，而是 PHP 各分支的安全支持有明确日历：到期之后不再有安全补丁，WordPress 核心再更新也护不住底层解释器。文章按公开数据估算了仍在跑 EOL 版本的站点比例。</p>
<p><strong>怎么读</strong>：这是可以自己核实、也可以自己动手的一条。登主机面板看 PHP 版本；用 WordPress 后台「站点健康」看是否提示版本过旧；有插件的站点先在 staging 环境验证兼容性再切。别把「站点还能打开」当成安全。</p>
<p><a href="https://adamgreenough.net/blog/wordpress-php-versions/">原文</a> · 核实于 2026-11-30 00:03（HN 首页读数）</p>
</details>

<details open>
<summary><strong>Gmail「Send as」据报 2027 年 1 月终止，第三方 SMTP 代发工作流要提前换</strong> ｜ <span style="color:#6b7280;font-weight:700;">2027-01 起</span> ｜ <span style="color:#6b7280;font-weight:700;">519 分</span></summary>
<p>Hacker News 00:03 读数：<a href="https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing">Gmail "Send as" ends January 2027</a> 以 <strong>519 分 / 280 评</strong> 排在第四。按文章说法，通过 Gmail 的「Send as」借用外部 SMTP 发信的能力将在 2027 年 1 月终止，影响的是「用 Gmail 界面代发公司域名邮件」这类配置，而不是 Gmail 本身的收信。</p>
<p><strong>怎么读</strong>：如果你把 Gmail 当统一收件箱、又用「Send as」以自有域名发信，今天就可以盘点：域名邮箱是否支持独立 SMTP/IMAP、是否有事务邮件服务（如 Resend、Postmark、SES）可接、DNS 的 SPF/DKIM/DMARC 是否已配好。这是「有明确日历」的迁移，不需要恐慌，但需要排期。</p>
<p><a href="https://emailfa.st/blog/gmail-send-as-ending-cloudflare-email-routing">原文</a> · 核实于 2026-11-30 00:03（HN 首页读数）</p>
</details>

<details open>
<summary><strong>BTC 站上 6 万但情绪仍在「极度恐惧」：恐惧贪婪 11，TheBlock 记录 Galaxy 的更深跌幅警告</strong> ｜ <span style="color:#1a7f37;font-weight:700;">BTC $60,036.4 +0.85%</span> ｜ <span style="color:#c0392b;font-weight:700;">F&amp;G 11</span></summary>
<p>行情用 Gate.io 补位（25 源之外的第 26 路，本轮 Binance / CoinGecko / CMC 等仍取不到）：<strong>BTC/USDT 最新 60,036.4，24 小时 +0.85%，区间 58,252.6–60,188；ETH/USDT 1,660.42，+0.53%，区间 1,603.26–1,667.83</strong>。Alternative.me 恐惧贪婪指数今日 <strong>11（Extreme Fear）</strong>，昨日 10，仍在极低位。TheBlock 00:04 的 RSS 里，<a href="https://www.theblock.co/">Galaxy walks back bitcoin's June-bottom call, warns of deeper losses below $58,525</a> 与 <a href="https://www.theblock.co/">JPMorgan says bitcoin 'capitulation' signaled by Strategy's record-low NAV multiple</a> 同屏出现，方向上偏谨慎。</p>
<p><strong>怎么读</strong>：价格在 6 万附近、情绪在 11，这种「价格不弱、情绪极弱」的组合通常意味着分歧而不是共识。本文只做时刻快照，不构成任何买卖建议，也不给目标价；不连钱包、不签名、不导私钥。</p>
<p><a href="https://www.gate.io/trade/BTC_USDT">Gate.io BTC/USDT</a> · <a href="https://api.alternative.me/fng/">Alternative.me F&amp;G</a> · 核实于 2026-11-30 00:03–00:04</p>
</details>

## 观察（行情、IT之家与其余条目）

<p><strong>行情快照（00:03，Gate.io 单源）</strong>：BTC 60,036.4（+0.85%，24h 高 60,188 / 低 58,252.6），ETH 1,660.42（+0.53%，高 1,667.83 / 低 1,603.26）。恐惧贪婪 11 / Extreme Fear（昨日 10）。再次说明：本轮 Binance、CoinGecko、CoinMarketCap 等接口均为 <code>SSL_ERROR_SYSCALL</code>，行情只有 Gate.io 单源，不能据此判断全网报价。</p>

<p><strong>Hacker News 其余（00:03 首页）</strong>：头条是 <a href="https://consumerrights.wiki/w/Audible_removes_download_option_for_purchased_audiobooks">Audible removes download option for purchased audiobooks</a>（<strong>1,424 分 / 528 评</strong>），消费者权益向；第二是 <a href="https://twitter.com/TimSweeneyEpic/status/2126682647862862063">Silently degrading the model's capabilities is sabotage</a>（951 分 / 370 评）；第三是 Show HN 的 <a href="https://tinysfo.com/">SFO 实时小复刻</a>（520 分 / 156 评）。其后：<a href="https://github.com/pocketbase/pocketbase/issues/7872">PocketBase 从 GitHub 迁出</a>（371 分 / 190 评）、<a href="https://github.com/google-antigravity/antigravity-cli/issues/1890">Google Antigravity 的 custom-agent 每 token 消耗 4 倍配额</a>（354 分 / 170 评）、<a href="https://twitter.com/complex_maths/status/2126864616538165581">Google 账号因 Gemini 使用被封</a>（287 分 / 171 评）、<a href="https://blog.adafruit.com/2020/01/13/richard-feynman-on-computer-disease/">Computer Disease（2020，费曼旧文）</a>（255 分 / 105 评）。<strong>怎么读</strong>：PocketBase 那条对依赖其 GitHub 仓库做自动化的人有直接影响，迁移公告比分数重要；Antigravity 的配额问题属于「平台计费口径」争议，等官方说明再判断。</p>

<p><strong>GitHub Trending（00:04 抓取 16 条）</strong>：star 与「今日新增」均为页面读数，不是官方增量接口。</p>
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:38%;">仓库</th><th style="padding:7px 8px 7px 0;width:18%;">00:04 总 star</th><th style="padding:7px 8px 7px 0;width:16%;">今日新增</th><th style="padding:7px 0;">说明</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">elementalsouls/Claude-BugHunter</td><td style="padding:7px 8px 7px 0;">28,113</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+1,219</td><td style="padding:7px 0;">Claude Code 漏洞狩猎技能包</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">obra/superpowers</td><td style="padding:7px 8px 7px 0;">329,623</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+825</td><td style="padding:7px 0;">Agentic skills 框架</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">mjmirza/app-store-compliance</td><td style="padding:7px 8px 7px 0;">9,023</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+717</td><td style="padding:7px 0;">App Store 合规检查清单</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">firecrawl/firecrawl</td><td style="padding:7px 8px 7px 0;">212,714</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+657</td><td style="padding:7px 0;">Agent 抓取 / 搜索基础设施</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">HKUDS/CLI-Anything</td><td style="padding:7px 8px 7px 0;">67,969</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+617</td><td style="padding:7px 0;">把软件做成 Agent 可调用的 CLI</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">XiaoYouChR/Ghost-Downloader-3</td><td style="padding:7px 8px 7px 0;">20,949</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+609</td><td style="padding:7px 0;">桌面下载器</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">zhouxiaoka/autoclip</td><td style="padding:7px 8px 7px 0;">18,505</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+559</td><td style="padding:7px 0;">长视频一键剪短视频</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">mvanhorn/last30days-skill</td><td style="padding:7px 8px 7px 0;">77,245</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+556</td><td style="padding:7px 0;">近 30 天趋势检索 skill</td></tr>
<tr><td style="padding:7px 8px 7px 0;">cathrynlavery/diagram-design</td><td style="padding:7px 8px 7px 0;">75,305</td><td style="padding:7px 8px 7px 0;color:#1a7f37;">+532</td><td style="padding:7px 0;">图表 / 图示设计资源</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">其余进榜：toeverything/AFFiNE（80,182，+461）、jingyaogong/minimind（72,865，+355）、google-labs-code/stitch-skills（14,151，+329）、Tracer-Cloud/opensre（16,597，+308）、cursor/plugins（20,305，+177）、openvinotoolkit/openvino（13,117，+100）、nginx/nginx（33,829，+96）。前十仍是 Agent Skills 与抓取 / 剪辑工具占主导，Claude-BugHunter 连续领跑。</p>

<p><strong>国内与产品面（媒体转述，不进「值得」）</strong>：IT之家 RSS 00:04 最新条目到 <a href="https://www.ithome.com/">神舟二十三号载人飞船顺利撤离空间站组合体</a>，其后是<a href="https://www.ithome.com/">B 社陶德称《上古卷轴 6：哨兵》开发达到预定进度</a>、<a href="https://www.ithome.com/">《GTA6》各大主机画质细节曝光</a>、<a href="https://www.ithome.com/">阿里 Qoder IDE V1.42 手机远程控制回归</a>、<a href="https://www.ithome.com/">三星电机首次拒绝全球科技巨头压价、MLCC 供应收紧</a>、<a href="https://www.ithome.com/">CCF 计算机博物馆在横店开馆</a>、<a href="https://www.ithome.com/">12 月新机曝光</a>。Appinn 这轮置顶的是<a href="https://www.appinn.com/">本周赛博领鸡蛋（11.27~12.3）</a>，与 Epic 接口读到的免费档一致，另推荐了<a href="https://www.appinn.com/">TelemetryCleaner</a>、<a href="https://www.appinn.com/">Strata 0.2.23 本地运行 Inkling-2-Mini</a>、<a href="https://www.appinn.com/">NodeWarden（Cloudflare 自建密码管理器）</a>。LowEndBox 与 IDCSPY 仍是黑五 VPS / 域名向：<a href="https://lowendbox.com/">PomeloHost 8 GB $5/月</a>、<a href="https://www.idcspy.com/">NameSilo 黑五 .com 低至 $9.75/年</a> 等，属广告性质报价，按需自行核对条款。Product Hunt 前列：PostMount、DeskVac、Earth Now、Voice Cursor、mellow、Bobble.do、AdsGroom、T-Scriptor、Pulldog、Nashra、Nextcloud Office Desktop、ContentIn for Agents。App Store 国区免费榜前列：抖音商城、红果漫剧、红果短剧、豆包、汽水音乐、千问、剪映、闲鱼、抖省省、中国移动、WorkBuddy、云闪付。</p>

<p><strong>Lobsters / 阮一峰 / TheBlock</strong>：Lobsters 24 小时热榜头部是 <a href="https://lobste.rs/">Hard Drive pricing has gotten bad</a>（89 分 / 30 评）、<a href="https://lobste.rs/">Knuth: Moratorium on Bug Reports</a>（73 分 / 18 评）、<a href="https://lobste.rs/">The State of Allocators in 2026 - Finally Stabilised</a>（68 分）、<a href="https://lobste.rs/">Atari Homebrew Awards Cancelled</a>（65 分）。阮一峰最新仍是<a href="https://www.ruanyifeng.com/blog/2026/11/weekly-issue-421.html">第 421 期《AI 的疯狂造富》</a>。TheBlock 值得记的还有<a href="https://www.theblock.co/">俄风投被 FT 披露为 Tether 数十亿美元股东</a>、<a href="https://www.theblock.co/">WLFI 跌至历史新低</a>、<a href="https://www.theblock.co/">CZ 称 Netflix《The Altruists》「基本是诽谤」并已联系律师</a>、<a href="https://www.theblock.co/">CryptoQuant：比特币复苏需要 USDT 供应增长</a>、<a href="https://www.theblock.co/">Tether 买入 1,000 万美元 Bitdeer 股票</a>、<a href="https://www.theblock.co/">以太坊开发者把 Glamsterdam 升级的 Hoodi 测试网定在 12-15</a>、<a href="https://www.theblock.co/">中日韩与东盟就数字支付与加密监管组建工作组</a>。</p>

<p><strong>源健康度（00:00–00:05）</strong>：</p>
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:14%;">组</th><th style="padding:7px 8px 7px 0;width:50%;">成功</th><th style="padding:7px 0;">失败 / 异常</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 184 条：hackernews 30、lobsters 25、github-trending 16、ruanyifeng 3、ithome 60、producthunt 50</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（SSL_ERROR_SYSCALL）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">6 源 / 201 条：epic 11、steam 50、appinn 10、lowendbox 20、idcspy 10、appstore 100</td><td style="padding:7px 0;color:#1a7f37;">全绿</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">2 源 / 22 条：fng 2、theblock 20</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cgmarkets、cmc、ethblog、coindesk、creleases（SSL_ERROR_SYSCALL / 超时）；panews（302 跳转 HTML，0 条，按异常单列）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>407 = 184 + 201 + 22</code>；取数窗口 2026-11-30 00:00–00:05（北京时间）。行情用 Gate.io 补位，属 25 源之外的第 26 路；<code>appstore</code> 本轮返回国区免费 App 榜 100 条（itunes RSS），是榜单而非限免价格层。<code>fetched</code> 为成功源返回条目数之和。</p>

<p><strong>形态判断</strong>：失败集中在同一类境外 HTTPS 接口（Binance、Binance 公告、CoinGecko、CoinMarketCap、Ethereum Blog、CoinDesk、Coinbase Blog、V2EX、Hugging Face），报错形态为 <code>SSL_ERROR_SYSCALL</code> 或连接超时，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。<code>panews</code> 返回 302 跳转到 <code>/zh</code> 的 HTML，是唯一形态不同的异常。</p>

<p><strong>口径与边界</strong>：四步口径不变：取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>

<p>如实记两句：<strong>本轮执行环境仍未挂载 <code>info-task-gc</code> 技能文件</strong>，因此按仓库既有稿件的 25 源清单与同一口径执行，源名单、四步流程与边界均与 11-23 至 11-29 各稿一致；<strong>GitHub 连接器也未以已安装插件形式挂载</strong>，仓库读写通过既有 git 凭据与 <code>origin/main</code> 远端完成。</p>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本文所有价格、折扣与截止时间均来自 2026-11-30 00:00–00:05 的接口实际返回，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，且本轮仅有 Gate.io 单源，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。</p>
