---
title: "资讯雷达 2026-12-14｜午间更新：Dropbear SSH 私钥泄露漏洞、豆包手机智能体今晚下线、Steam 短档剩约 13 小时"
author: OxYGC
date: 2026-12-14 00:10:00 +0800
last_modified_at: 2026-12-14 12:30:00 +0800
permalink: /posts/info-radar-2026-12-14/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, GitHub, AI, 币圈]
description: "2026-12-14 午间更新（12:04–12:16 取数）：25 源 13 正常 12 异常，取回 154 条、去重后 123 条。新增 Dropbear SSH CVE-2026-146431（时序泄漏可提取 ECDSA 私钥）、HDMI HDCP 2.x 被 AI agent 破解、豆包手机系统级智能体今晚下线；Steam 短档三款 12-15 02:00 收，冬季特卖 12-18 开启；恐惧贪婪指数由 7 降至 6。"
---

本篇是 2026-12-14 的**当日唯一一份**，本次为**午间更新**，在凌晨稿基础上就地改写。取数时间 **12:04–12:16（北京时间）**，覆盖 00:28 之后约 12 小时的变化：**25 源里 13 源正常、12 源异常，取回 154 条、跨天去重后 123 条**。凌晨那批境外行情接口仍然整批连不上，所以本篇继续不报 BTC / ETH 实时价；Epic CN 接口本轮返回 0 条可解析条目，美区限免以凌晨核实结果为准。新增的硬信息集中在三处：Dropbear SSH 的私钥提取漏洞、HDMI HDCP 2.x 被 AI agent 攻破、豆包手机系统级智能体今晚下线。

## 值得看（5）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按截止排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-14 晚间</td>
<td style="padding:9px 8px 9px 0;"><strong>豆包手机智能体下线</strong></td>
<td style="padding:9px 8px 9px 0;">努比亚 M153 / NaviX Ultra 受影响，先备份依赖它的流程</td>
<td style="padding:9px 8px 9px 0;">豆包官方公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-15 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 短档三款</strong></td>
<td style="padding:9px 8px 9px 0;">Project Zomboid ¥55.80 / Silksong ¥57.00 / Hollow Knight ¥29.00</td>
<td style="padding:9px 8px 9px 0;">Steam 商店页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Dropbear SSH CVE-2026-146431</strong></td>
<td style="padding:9px 8px 9px 0;">时序泄漏可提取 ECDSA 私钥，查版本并升级</td>
<td style="padding:9px 8px 9px 0;">NVD 漏洞页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">12-31 23:59</td>
<td style="padding:9px 8px 9px 0;"><strong>腾讯云双 12</strong></td>
<td style="padding:9px 8px 9px 0;">.xyz 首年免费；轻量 58 元/年</td>
<td style="padding:9px 8px 9px 0;">腾讯云活动页</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">Steam 截止由官方 <code>featuredcategories</code> 的 <code>discount_expiration</code>（UTC）换算为北京时间；豆包下线时点取自 IT之家原文「今晚」，官方未给精确到分钟的时间。</p>
</div>

<details open>
<summary><strong>Dropbear SSH 被披露时序泄漏：CVE-2026-146431，可从签名过程提取 ECDSA 私钥</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 查版本</summary>
<p>HN 12-14 00:31（UTC）上榜，直接指向 NVD 的漏洞页，当前 164 分 / 48 评。要点只按 NVD 与标题能确认的范围写：</p>
<table>
<thead><tr><th style="text-align:left;">项目</th><th style="text-align:left;">已披露内容</th></tr></thead>
<tbody>
<tr><td>编号</td><td><code>CVE-2026-146431</code>（NVD 详情页为准）</td></tr>
<tr><td>问题类型</td><td>Dropbear SSH 的时序侧信道，可导致 ECDSA 私钥被提取</td></tr>
<tr><td>影响面</td><td>使用 Dropbear 作为 SSH 服务端、且启用 ECDSA 主机/用户密钥的场景；具体版本区间以 NVD 与项目公告为准</td></tr>
<tr><td>攻击条件</td><td>标题写的是「Timing Leak」，属可远程触发的侧信道形态，不需要先拿到私钥</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：① 先确认自己在用 Dropbear 还是 OpenSSH——路由、NAS、嵌入式设备与部分容器镜像里 Dropbear 很常见；② 查 <code>dropbear -V</code> 与发行版补丁级别，按 NVD 的修复版本升级；③ 短期缓解可把对外 SSH 收敛到跳板 / 内网，别无脑把 22 端口暴露公网；④ 如果这台机器上的 ECDSA 私钥曾在不可信环境使用过，升级后考虑轮换。核实于 2026-12-14 12:18（HN Algolia 与 NVD 标题页；未逐条比对版本区间，具体以 NVD 正文为准）。</p>
</details>

<details open>
<summary><strong>Steam 周末档午间回读：短档仍是三款、12-15 02:00 收；长档 12-18 02:00 收，冬季特卖 12-18 开启</strong> ｜ <span style="color:#c0392b;font-weight:700;">短档约 13 小时</span> ｜ 榜内 10 条</summary>
<p>12:14 用官方 <code>featuredcategories</code> 回读 CN 区特卖榜，价格与截止均按接口字段换算（人民币）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th>折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/129576/">Dying Light 2: Reloaded Edition</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1372280/">MELTY BLOOD: TYPE LUMINA</a></td><td>¥138.00 → <strong>¥13.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1478500/">Big Walk</a></td><td>¥78.00 → <strong>¥58.50</strong></td><td>-25%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3764200/">Resident Evil Requiem</a></td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>12-18 01:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td style="color:#c0392b;font-weight:700;">12-15 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：与凌晨榜相比，<strong>换掉了 Stuck On Me、Overcooked 等 3 条</strong>，新增 <strong>MELTY BLOOD: TYPE LUMINA（-90%）</strong>，《Resident Evil Requiem》回到 -43% 档。短档仍是 Project Zomboid、Silksong、Hollow Knight 三款，距离 12-15 02:00 约 13 小时。IT之家 12-14 03:04 的另一条<a href="https://www.ithome.com/1/041/391.htm">消息</a>称 <strong>Steam 2026 冬季特卖 12-18 开启</strong>，也就是说这轮长档收在 12-18 02:00、冬季特卖当天接档，别把两档当成同一场。折扣价不等于历史最低。核实于 2026-12-14 12:14（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>豆包手机系统级智能体服务今晚下线：努比亚 M153 与 NaviX Ultra 两款机型受影响</strong> ｜ <span style="color:#c0392b;font-weight:700;">今晚</span> ｜ 先备份流程</summary>
<p>IT之家 12-14 02:47（北京时间）报道，豆包手机的系统级智能体服务官宣<strong>今晚下线</strong>，点名受影响机型为努比亚 M153 与 NaviX Ultra 两款。</p>
<table>
<thead><tr><th style="text-align:left;">项目</th><th style="text-align:left;">原文能确认的信息</th></tr></thead>
<tbody>
<tr><td>动作</td><td>系统级智能体服务下线，属于服务端能力调整，不是 App 版本更新</td></tr>
<tr><td>受影响机型</td><td>努比亚 M153、NaviX Ultra 两款</td></tr>
<tr><td>时点</td><td>「今晚」；原文未给精确到分钟的停服时间</td></tr>
<tr><td>影响</td><td>依赖系统级智能体入口的语音指令、跨应用任务等能力可能失效</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：① 如果你在这两款机型上把系统智能体接进了自动化流程（如定时任务、语音触发），今晚前先改成手动或第三方方案；② 不要把关键流程单点绑在一个厂商会随时下线的系统能力上；③ 具体补偿、迁移方案以豆包与努比亚官方公告为准，本篇只按 IT之家原文记录。核实于 2026-12-14 12:20（IT之家 RSS 标题与时间，未逐字回读正文细则）。</p>
</details>

<details open>
<summary><strong>开发 · AI：HDMI HDCP 2.x 被 AI agent 破解、微信支持方言语音转文字、阮一峰周刊第 423 期谈密码学</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>三条与开发者直接相关的信号，均只记事实：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/">AI agent cracks HDMI's HDCP 2.x encryption</a></td><td>HN 484 分 / 164 评；称用 303 个显示器型号的私钥完成破解，属研究披露，不代表消费级可复现</td><td>HN 12-12 21:18 UTC</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/438.htm">微信方言语音转文字</a></td><td>官宣支持方言语音转文字，识别覆盖全国 171 个城市或地区</td><td>IT之家 12-14 03:49</td></tr>
<tr><td><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html">科技爱好者周刊（第 423 期）</a></td><td>主题「密码学发生了什么事」，与今天的 Dropbear、HDCP 两条安全新闻正好同题</td><td>阮一峰 12-14 03:15 UTC</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/392.htm">谷歌 Antigravity 被曝「硬盘杀手」</a></td><td>称 10 分钟狂写 1TB，属用户反馈与媒体报道，官方未回应</td><td>IT之家 12-14 03:05</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：HDCP 那条的分数高，但「用 303 个显示器私钥破解」是研究条件下的结论，别当成「HDMI 加密已废」；微信方言转文字是产品能力更新，对做语音输入 / 转写的人有参考价值；Antigravity 的写盘问题只有媒体转述，真要用先在测试盘跑。核实于 2026-12-14 12:20（HN Algolia、IT之家 RSS、阮一峰 RSS）。</p>
</details>

<details>
<summary><strong>优惠与限免：DediRock 2GB VPS $12.88/年、腾讯云双 12 到 12-31、《仙剑奇侠传 98 柔情版》第三方高清重制免费下载</strong> ｜ <span style="color:#1a7f37;font-weight:700;">省钱</span> ｜ 二手转述需复核</summary>
<p>三条都来自资讯源转述，官方页未逐项回读，按「值得」但标注来源边界写：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">价格 / 规则</th><th style="text-align:left;">边界</th></tr></thead>
<tbody>
<tr><td><a href="https://lowendbox.com/blog/hey-guys-keep-this-quiet-dedirock-forgot-black-friday-is-over-get-a-2gb-vps-for-only-12-88-year/">DediRock 2GB VPS</a></td><td><strong>$12.88/年</strong>，2 GB RAM / 30 GB SSD / 2 TB 月流量，Buffalo 或纽约</td><td>LowEndBox 转述商家邮件价，未写截止，售完为止；续费政策未说明</td></tr>
<tr><td><a href="https://www.appinn.com/tencent-cloud-261212/">腾讯云双 12</a></td><td><strong>.xyz 域名首年免费</strong>；轻量应用服务器 <strong>58 元/年</strong>起；截止 12-31 23:59:59</td><td>首年价，非长期价；购买限制与库存以腾讯云官网为准</td></tr>
<tr><td><a href="https://www.appinn.com/pal98-hd/">《仙剑奇侠传 98 柔情版》高清重制</a></td><td>第三方<strong>免费下载</strong>，手机也能玩</td><td>非官方重制，版权与兼容性自担；下载前看清来源</td></tr>
<tr><td><a href="https://www.idcspy.com/171730.html">Evoxt 优惠码整理</a></td><td>2026 年 Evoxt VPS 优惠码 / 推荐码汇总</td><td>优惠码时效性强，下单前回官网验价</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：VPS 年付低价机的取舍在带宽与超售，适合练手、不适合关键业务；腾讯云 58 元是首年价，能同价续一年等于两年 116 元；仙剑重制是第三方作品，不是大宇官方发布，别按官方口径理解。核实于 2026-12-14 12:16（LowEndBox / 小众软件 / idcspy RSS 与正文回读，未在厂商官网逐项复核）。</p>
</details>

## 观察（6 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 6 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>Epic CN 接口本轮 0 条</td><td><code>epic-store</code> CN 参数返回 0 条可解析限免；US 侧本轮未重跑</td><td>美区《碧海黑帆》豪华版 0 元以凌晨稿核实为准（12-18 00:00 截止），本轮不重复下结论</td></tr>
<tr><td>境外行情接口整批不可用</td><td>Binance、CoinGecko、CMC、CoinGecko markets、CoinDesk、Ethereum 博客等 8 个通道全部 URLError</td><td>没有实时价就不写实时价；本篇只保留 PANews / TheBlock 的二手快照</td></tr>
<tr><td>恐惧贪婪指数 6</td><td>alternative.me 12-14 读数，Extreme Fear，较凌晨的 7 再降 1</td><td>情绪指数是数字不是信息，只记读数与来源</td></tr>
<tr><td>微软全球服务中断</td><td>IT之家称印度靛蓝航空因此取消约 270 个航班</td><td>单一媒体转述，微软状态页本轮未回读；影响面以官方通告为准</td></tr>
<tr><td>思科 OpenDNS 停止比利时服务</td><td>IT之家称 12-17 起停止在比利时提供服务</td><td>地区性服务调整，与国内用户关系不大，只作日历提醒</td></tr>
<tr><td>GitHub Trending 仍集中在 Agent 基建</td><td>hermes-agent 271,761 星、ponytail 212,251 星、worldmonitor 94,315 星、security-audit-skill 87,169 星</td><td>只有榜单与星数，没有逐个读 README 与许可证；星数高不等于适合你</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>币圈午间整轮：BTC ETF 单周净流入 5.71 亿美元终结六周流出，ETH / SOL / XRP ETF 仍净流出</strong></summary>
<p>本轮 11 个币圈源里只有 <code>panews</code>、<code>theblock</code>、<code>fng</code> 正常，其余 8 个（<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code>）全部 URLError，因此没有交易所公告一手源，也没有实时行情。</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27016-5f46-764e-b49a-ed1cc5b50afc">比特币现货 ETF 单周净流入 5.71 亿美元</a></td><td>终结连续六周净流出；美国现货加密 ETF 合计约 4.933 亿美元</td><td>12-14 03:10</td></tr>
<tr><td>以太坊现货 ETF 净流出 2178 万美元</td><td>连续十一周净流出</td><td>12-14 03:11</td></tr>
<tr><td>SOL 现货 ETF 净流出 1481 万美元</td><td>连续三周净流出</td><td>12-14 03:12</td></tr>
<tr><td>XRP 现货 ETF 净流出 3169 万美元</td><td>创历史第三高单周净流出</td><td>12-14 03:13</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033">Hylo 被盗 520 万美元</a></td><td>Solana 协议约 12 秒被取走约 520 万美元，攻击者约 40 分钟后链上留言「gg no re」</td><td>12-13 00:12</td></tr>
<tr><td><a href="https://www.theblock.co/newsletters/the-daily/2026-12-12-ledger-confirms-bitcoin-app-flaw-bitgo-ceo-a-satoshi-coin-dump-more-crypto-news-455016">Ledger 确认旧版缺陷</a></td><td>Bitcoin app 旧版本存在缺陷，受影响 Taproot 用户应迁移资金；版本门槛以 Ledger 公告为准</td><td>12-12 13:40</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-13-saylor-hints-at-another-bitcoin-buy-as-strategys-strc-buybacks-top-2-billion-this-quarter-455073">Saylor 暗示继续买入</a></td><td>Strategy 本季 STRC 回购超 20 亿美元</td><td>12-14 03:49</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-13-sanctioned-russian-firm-a7-swapped-moscow-cash-for-tethers-usdt-in-10-billion-scheme-ft-455065">被制裁俄企 A7 的 100 亿美元 USDT 通道</a></td><td>FT 报道称以莫斯科现金换取 USDT</td><td>12-14 01:01</td></tr>
<tr><td>比特币区块 980,072 处理 11,423 笔交易</td><td>为史上第二多的交易数</td><td>12-14 03:49</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a27016-5f46-764e-b49a-ed1cc5b50afc">韩国《数字资产基本法》意见书</a></td><td>韩国区块链协会建议韩元稳定币更重视偿还能力而非银行持股</td><td>12-14 04:03</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：BTC ETF 单周转正与 ETH / SOL / XRP 继续流出是同时发生的，不能简化成「资金回来了」；Hylo 是已发生的链上事件，赔付与根因以协议方公告为准。Ledger 这条关键在版本门槛，本篇没有拿到官方公告原文，受影响用户请直接查官方公告。行情只有二手快照，本篇不据此给任何买卖建议。核实于 2026-12-14 12:16（PANews 与 TheBlock RSS）。</p>
</details>

<details>
<summary><strong>HN 午间快照：HDCP 破解 484 分居前，Dropbear 私钥漏洞 164 分上榜</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th>分数 / 评论</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/">AI agent cracks HDMI's HDCP 2.x encryption</a></td><td>484 / 164</td><td>用 303 个显示器型号的私钥完成破解的研究披露</td></tr>
<tr><td><a href="https://david.alvarezrosa.com/posts/first-steps-on-a-new-server/">First steps on a new server</a></td><td>442 / 210</td><td>新服务器上手记录</td></tr>
<tr><td><a href="https://gravitylinux.org/blog/m4-release/">Linux for M4 Macs with Vulkan 1.4</a></td><td>412 / 188</td><td>M4 Mac 上的 Linux 与 Vulkan 进展</td></tr>
<tr><td><a href="https://www.adriankrebs.ch/blog/white-christmas/">Disappearing White Christmas</a></td><td>410 / 228</td><td>气候与降雪记录的长文</td></tr>
<tr><td><a href="https://www.sid.ai/research/llm-output-vs-human-text">AI is writing the equivalent of the public internet every 15 days</a></td><td>374 / 247</td><td>对 AI 生成内容规模的估算</td></tr>
<tr><td><a href="https://quesma.com/blog/i-talked-my-hometown-into-a-3d-game-with-an-old-echo-dot/">I turned my hometown into a 144 km² open world</a></td><td>324 / 150</td><td>用旧 Echo Dot 把家乡做成 3D 开放世界</td></tr>
<tr><td><a href="https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md">Deterministic BitTorrent Infohashes for Open-Weight Models</a></td><td>271 / 41</td><td>给开放权重模型做确定性 BT infohash</td></tr>
<tr><td><a href="https://news.ycombinator.com/item?id=50876124">Ask HN: Best podcasts of 2026?</a></td><td>251 / 319</td><td>年度播客清单</td></tr>
<tr><td><a href="https://vurt.org/articles/leaving-canonical/">I'm leaving Canonical</a></td><td>214 / 43</td><td>计划去纳米比亚支持开源软件</td></tr>
<tr><td><a href="https://jyn.dev/rust-needs-to-decentralize/">Rust Needs to Decentralize</a></td><td>199 / 116</td><td>Rust 治理结构的讨论</td></tr>
<tr><td><a href="https://news.ycombinator.com/item?id=50880426">Ask HN: What are you working on? (December 2026)</a></td><td>197 / 647</td><td>月度项目自述帖</td></tr>
<tr><td><a href="https://nvd.nist.gov/vuln/detail/cve-2026-146431">CVE-2026-146431: Dropbear SSH Timing Leak</a></td><td>164 / 48</td><td>时序泄漏可提取 ECDSA 私钥，已单列在「值得看」</td></tr>
<tr><td><a href="https://kidscreen.com/2026/05/04/report-young-viewers-are-rapidly-losing-interest-in-ai-made-content/">Young viewers are losing interest in AI-made content</a></td><td>161 / 163</td><td>年轻观众对 AI 内容的兴趣变化</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：凌晨到午间，榜首从《How Diplomats See the World》换成 HDCP 破解；两篇数学预印本已掉出前二。分数是时点快照，12 小时内会继续轮换。核实于 2026-12-14 12:16（HN Algolia 首页接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending 12-14 午间快照（11 个仓库，另过滤 1 个成人内容仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></td><td>271,761</td><td>「会长大的」Agent</td></tr>
<tr><td><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></td><td>212,251</td><td>让 Agent 按「最懒的资深工程师」思路做事</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>94,315</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>87,169</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/KeygraphHQ/shannon">KeygraphHQ/shannon</a></td><td>53,538</td><td>面向 Web 与 API 的 AI 渗透测试</td></tr>
<tr><td><a href="https://github.com/shiyu-coder/Kronos">shiyu-coder/Kronos</a></td><td>49,138</td><td>金融市场语言的基座模型</td></tr>
<tr><td><a href="https://github.com/AlexsJones/llmfit">AlexsJones/llmfit</a></td><td>40,307</td><td>一条命令找出本机能跑哪些模型</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>39,322</td><td>把工具输出移出上下文窗口的本地插件</td></tr>
<tr><td><a href="https://github.com/antoniaci/blackbird">antoniaci/blackbird</a></td><td>10,975</td><td>按用户名与邮箱搜社交账号的 OSINT 工具</td></tr>
<tr><td><a href="https://github.com/MervinPraison/PraisonAI">MervinPraison/PraisonAI</a></td><td>10,358</td><td>可自托管的 Python Agent 框架</td></tr>
<tr><td><a href="https://github.com/abhinavxd/libredesk">abhinavxd/libredesk</a></td><td>4,326</td><td>单二进制自托管客服台</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。与凌晨快照相比，前四名顺序不变、星数继续上涨；今日新增星较高的仓库里仍有一个成人内容聚合客户端，本站不列名、不给链接。核实于 2026-12-14 12:16（GitHub Trending 页面）。</p>
</details>

<details>
<summary><strong>IT之家午间要闻：微软全球服务中断、荣耀新硬件、恒大汽车退市、RISC-V 长风 1 号</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th>时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/041/386.htm">微软全球服务中断</a></td><td>印度靛蓝航空因此取消约 270 个航班</td><td>12-14 02:35</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/438.htm">微信方言语音转文字</a></td><td>识别覆盖全国 171 个城市或地区</td><td>12-14 03:49</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/469.htm">荣耀 HONOR Life Watch H3</a></td><td>腕式电子血压计，气泵式检测，国补价 1274.15 元</td><td>12-14 04:09</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/395.htm">恒大汽车正式从港股退市</a></td><td>超 99% 市值蒸发，负债约为资产 180 倍</td><td>12-14 03:12</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/394.htm">RISC-V 长风 1 号</a></td><td>恒一纪元称 SPECint 2006 超 25/GHz</td><td>12-14 03:06</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/440.htm">蔚来 ET5T 官图</a></td><td>12 月 19 日 NIO Day 发布</td><td>12-14 03:52</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/397.htm">辛顿：大型银行很可能被 AI 攻陷</a></td><td>属个人公开判断，不是研究报告</td><td>12-14 03:31</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/382.htm">思科 OpenDNS 停止比利时服务</a></td><td>12-17 起停止在比利时提供服务</td><td>12-14 02:31</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/361.htm">贾跃亭谈车企生存</a></td><td>称未来三年 95% 车企可能消失</td><td>12-14 02:25</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：微软中断这条只有 IT之家转述，受影响面与恢复时间以微软状态页为准；恒大退市是已发生事实，但「负债约为资产 180 倍」是媒体换算，别当审计数字。核实于 2026-12-14 12:16（IT之家 RSS 标题与时间）。</p>
</details>

<details>
<summary><strong>来源健康度与失败明细</strong></summary>
<p><strong>正常（13）</strong>：<code>hn.algolia.com</code>（20 条）；<code>lobsters</code>（20 条）；<code>github.com/trending</code>（12 条，过滤 1 条成人内容）；<code>ithome.com/rss</code>（20 条）；<code>producthunt.com</code>（15 条）；<code>ruanyifeng.com</code>（2 条）；<code>store.steampowered.com/api</code>（10 条）；<code>lowendbox.com</code>（2 条）；<code>idcspy.com</code>（3 条）；<code>appinn.com</code>（2 条）；<code>alternative.me</code>（1 条）；<code>theblock.co</code>（6 条）；<code>panewslab.com</code>（12 条）。</p>
<p><strong>失败（11）</strong>：<code>v2ex</code>、<code>hf</code>、<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code>、<code>appstore</code> 均报 URLError。<strong>异常（1）</strong>：<code>epic-store</code> CN 接口返回 0 条可解析限免。核实于 2026-12-14 12:04–12:16。</p>
</details>

<p><strong>四步口径</strong>：取数 → 验真 → 分级 → 存档与发布。本轮取数 <code>SUMMARY fetched=154 fresh=123 sources=25 errors=12</code>；验真重点复核 3 处——Steam 10 条价格与 3 档截止用 <code>featuredcategories</code> 回读并换算、Dropbear 编号回 NVD 标题页、F&amp;G 读数回 alternative.me。分级结果：<strong>🔥 0 / ⭐ 5 组 / 👀 6 组</strong>。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成；Pages 推送后以 Actions 与 sitemap 回读为准）。模型 <code>DeepSeek-V4.1-Flash</code>；本次任务未读取到平台精确回传的 token 与积分，Token 为会话估算值（输入约 12 万 / 输出约 1.2 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。</p>
<p><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。本篇是 2026-12-14 的当日唯一一份，同日再复跑只在本文件内更新，不新开文件。</p>
