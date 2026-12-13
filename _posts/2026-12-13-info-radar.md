---
title: "资讯雷达 2026-12-13｜午间更新：TeamViewer 无认证 RCE 预警，Solana Hylo 12 秒失窃 520 万美元，Epic《碧海黑帆》0 元剩 4 天"
author: OxYGC
date: 2026-12-13 00:10:00 +0800
last_modified_at: 2026-12-13 12:12:00 +0800
permalink: /posts/info-radar-2026-12-13/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, GitHub, AI, Solana, 币圈]
description: "2026-12-13 午间稿（12:04–12:08 取数）：国家网络安全通报中心预警 TeamViewer CVE-2026-125690，无需认证即可远程执行代码；Solana 协议 Hylo 12 秒被卷走约 520 万美元；Epic 美区《碧海黑帆》豪华版 0 元剩 4 天，国区接口仍只返回 Mystery Game 2；Steam 午间换档，新增《生化危机：安魂曲》-43%；HN 榜首换成《Stop the STOP CSAM Act》942 分，GPT-6.3 Astra 已掉出首页；恐惧贪婪指数 7。"
---

本篇是 2026-12-13 的**当日唯一一份**，本次为**午间更新**，在凌晨稿基础上就地改写。取数时间 **12:04–12:08（北京时间）**，覆盖 00:10 之后约 12 小时的变化。**11 路来源、9 路可用、2 路失败**：GitHub Trending 页面、GitHub Search API、Steam `featuredcategories`、Epic `freeGamesPromotions`（CN / US）、HN Algolia、IT之家 RSS、TheBlock RSS、alternative.me 恐惧贪婪均正常；**CoinGecko 与 Binance 行情接口仍不可用**（SSL 握手失败），因此本篇继续不报 BTC、ETH 现价。GitHub 未认证 REST core 额度本轮已耗尽（12:43 重置），逐仓库详情未做二次核验。

## 今天的六条状态

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">12:08 复核后的状态</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:26%;">条目</th><th style="padding:6px 8px 6px 0;">当前状态</th><th style="padding:6px 8px 6px 0;">窗口 / 动作</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>TeamViewer 高危漏洞</strong></td>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">CVE-2026-125690，无需认证即可 RCE</td>
<td style="padding:9px 8px 9px 0;">受影响终端全部升级；核对边界设备暴露面</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Epic《碧海黑帆》豪华版</strong></td>
<td style="padding:9px 8px 9px 0;">美区 0 元仍在；国区接口不返回</td>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 00:00 收，剩 4 天</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Steam 周末档</strong></td>
<td style="padding:9px 8px 9px 0;">午间换档：新增《生化危机：安魂曲》-43%、《Big Walk》《皇牌空战 8》</td>
<td style="padding:9px 8px 9px 0;">短档 12-15 02:00 / 长档 12-18 02:00</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Solana Hylo 被盗</strong></td>
<td style="padding:9px 8px 9px 0;">12 秒被卷走约 520 万美元，攻击者链上留言「gg no re」</td>
<td style="padding:9px 8px 9px 0;">处置与赔付以协议方公告为准</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>HN 榜首换人</strong></td>
<td style="padding:9px 8px 9px 0;">《Stop the STOP CSAM Act》942 分接棒；GPT-6.3 Astra 已不在首页</td>
<td style="padding:9px 8px 9px 0;">无截止，属舆论信号</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;"><strong>恐惧贪婪指数</strong></td>
<td style="padding:9px 8px 9px 0;">7（Extreme Fear）</td>
<td style="padding:9px 8px 9px 0;">与 00:04 持平，较 12-12 的 5 回升 2 点</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格来自 Steam 官方 <code>appdetails</code> / <code>featuredcategories</code> 12:05 回读；Epic 来自 <code>freeGamesPromotions</code> 的 CN / US 两次请求；指数来自 alternative.me 12:06 读数。所有价格均为人民币。</p>
</div>

## 值得看（6）

<details open>
<summary><strong>TeamViewer 被点名：CVE-2026-125690 无需认证、无需交互即可在受影响设备上执行任意代码</strong> ｜ <span style="color:#c0392b;font-weight:700;">紧急</span> ｜ 先排查暴露面</summary>
<p>国家网络安全通报中心发布预警，IT之家 12-13 11:54 转述。已披露的要点：</p>
<table>
<thead><tr><th style="text-align:left;">维度</th><th style="text-align:left;">已披露内容</th></tr></thead>
<tbody>
<tr><td>漏洞位置</td><td>客户端侧，影响 TeamViewer Remote、Tensor、ONE 三条产品线</td></tr>
<tr><td>覆盖平台</td><td>Windows / macOS / Linux 桌面端（含完整客户端、Host、QuickSupport、便携版与 Windows ARM 版）、Android、iOS；另含 Windows 7/8 上的 15.64 分支与 14.7、13.2 等历史分支</td></tr>
<tr><td>利用条件</td><td><strong>可由互联网远程发起，复杂度低，无需账户权限，无需受害者点击或确认</strong></td></tr>
<tr><td>后果</td><td>攻击者可在受影响设备上执行任意代码，进而完全控制受控设备</td></tr>
<tr><td>暴露面量级</td><td>官方口径全球客户超 60 万家、累计连接设备约 25 亿台、同时在线可达 4500 万台（厂商公开数字，非本次漏洞统计）</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：① 盘点还在运行的 TeamViewer 客户端与 Host / QuickSupport，按官方公告升级到修复版本；② 关闭不必要的公网可达入口，远程运维改走 VPN 或零信任网关；③ 检查日志里异常的会话建立与进程创建；④ 无法立即升级的老分支设备，先断公网、再排期替换。本条是对监管预警与媒体转述的整理，<strong>修复版本号以 TeamViewer 官方安全公告为准</strong>，本篇未拿到官方原文逐条比对。核实于 2026-12-13 12:07（IT之家正文回读，原预警发布于 12-13 上午）。</p>
</details>

<details open>
<summary><strong>Solana 协议 Hylo：12 秒被卷走约 520 万美元，攻击者钱包链上留言「gg no re」</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 资金已出</summary>
<p>TheBlock 12-13 00:12（北京时间）报道：攻击者从 Solana 上的 Hylo 协议取走约 <strong>520 万美元</strong>，整个过程约 <strong>12 秒</strong>。攻击开始约 40 分钟后，攻击者钱包在链上发布留言：「gg no re see you on x.com」。</p>
<p><strong>怎么读</strong>：这是一起已发生的链上事件，报道给出的是金额与时长，不等于协议方已确认根因或赔付方案；「12 秒」说明攻击路径被高度自动化，不意味着同类协议都有同样问题。没有参与该协议的用户不必据此操作；有仓位的人以协议方公告和链上数据为准，不要相信任何「帮忙追回」的第三方。核实于 2026-12-13 12:06（TheBlock RSS 标题与摘要）。</p>
</details>

<details open>
<summary><strong>Epic 圣诞档：美区《碧海黑帆》豪华版 0 元仍在，12-18 00:00 收，剩 4 天；国区接口依旧只回 Mystery Game 2</strong> ｜ <span style="color:#c0392b;font-weight:700;">剩 4 天</span> ｜ 区域差异</summary>
<p>分别请求 CN 与 US 两个区域参数，返回结构与凌晨一致：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">US 接口</th><th style="text-align:left;">CN 接口</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td>Skull and Bones Deluxe Edition（碧海黑帆 豪华版）</td><td>0 元，促销中</td><td><strong>不返回该条目</strong></td><td>至 2026-12-17 16:00 UTC（北京时间 12-18 00:00）</td></tr>
<tr><td>Mystery Game 2 - Holiday Sale 2026</td><td>0 元，预告条目</td><td>0 元，预告条目</td><td>12-17 16:00 UTC → 12-18 16:00 UTC（北京时间 12-19 00:00 收）</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：US 侧促销时间戳为 <code>2026-12-10T16:00:00Z</code> 到 <code>2026-12-17T16:00:00Z</code>，换算后是北京时间 12-18 00:00 截止，与凌晨稿一致；距离本篇发布约剩 4 天 12 小时。CN 侧只返回神秘游戏预告，<strong>接口差异不等于国区已下架</strong>；切区领取涉及账号风控，本站不给操作路径。核实于 2026-12-13 12:04（Epic 官方接口，CN / US 各一次）。</p>
</details>

<details open>
<summary><strong>Steam 周末档午间换档：新增《生化危机：安魂曲》-43%，《Call of Juarez》限免已退出特卖榜</strong> ｜ <span style="color:#c0392b;font-weight:700;">两档截止</span> ｜ 短档 12-15</summary>
<p>12:05 用官方 <code>featuredcategories</code> 回读，CN 区特卖榜 10 条如下（原价 → 现价，人民币）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th>折扣</th><th style="text-align:left;">接口截止时间</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3764200/">Resident Evil Requiem（生化危机：安魂曲）</a></td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/129576/">Dying Light 2: Reloaded Edition</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>12-18 01:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1478500/">Big Walk</a></td><td>¥78.00 → <strong>¥58.50</strong></td><td>-25%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/2288340/">ACE COMBAT 8: WINGS OF THEVE（空战奇兵 8）</a></td><td>¥298.00 → <strong>¥208.60</strong></td><td>-30%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td>12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td>12-15 02:00</td></tr>
</tbody></table>
<p>热销榜同轮为《酒鬼女神的酒诡》¥15.00（无折扣）、《GTA V 增强版》¥74.50、《影之刃零》¥268.00（无折扣）、《Silksong》¥57.00、《Bannerlord》¥99.20，另有 <a href="https://store.steampowered.com/bundle/78134/">MONSTER HUNTER SERIES PACK</a> ¥149.55（-58%）。</p>
<p><strong>怎么读</strong>：与凌晨 00:05 的快照相比，本轮特卖榜<strong>换掉了 3 条</strong>——《Call of Juarez: Gunslinger》已退出特卖榜（凌晨仍是 -90% 的 ¥5），新增《生化危机：安魂曲》《Big Walk》《皇牌空战 8》；《刺客信条：英灵殿》《Rust》《艾尔登法环》本轮不在榜内。截止时间这次由接口的 <code>discount_expiration</code> 直接给出并逐档换算，比凌晨只能沿用商店页「12-18」口径更硬。折扣价不等于历史最低。核实于 2026-12-13 12:05（Steam 官方接口）。</p>
</details>

<details>
<summary><strong>加密侧写：比特币 ETF 结束六周净流出、单周净流入 5.71 亿美元；Tim Ruffing 称签名算法迁移应是比特币首要任务</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无实时价</summary>
<p>TheBlock 过去 12 小时的条目以市场结构与安全口径为主，均不含实时报价：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-12-bitcoin-cryptographer-says-moving-to-new-signature-cryptography-has-to-be-bitcoins-top-priority-455046">Tim Ruffing 谈签名迁移</a></td><td>称 OpenAI 与 Anthropic 发现的新攻击可能只需一次性高成本，之后破解每个密钥都很便宜，迁移应是比特币首要任务</td><td>12-13 05:12</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-12-bitcoin-etfs-snap-six-week-outflow-streak-with-571-million-weekly-inflow-despite-friday-losses-455042">比特币 ETF 转为净流入</a></td><td>单周净流入约 5.71 亿美元，结束六周连续流出；15 个类别中仅比特币与 Hyperliquid 为正，美国现货加密 ETF 合计约 4.933 亿美元</td><td>12-13 03:01</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-12-gg-no-re-hacker-nets-5-2-million-from-solana-protocol-hylo-in-12-seconds-455033">Hylo 被盗 520 万美元</a></td><td>12 秒完成，攻击者约 40 分钟后链上留言</td><td>12-13 00:12</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-11-feds-waller-says-defi-crypto-bros-cant-escape-the-need-for-trust-454916">美联储 Waller 谈 DeFi</a></td><td>称代币化资产仍依赖信任、法律与治理，并称 CBDC 是「在找问题的解决方案」</td><td>12-12 04:16</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-11-goldman-sachs-drops-plans-bitcoin-premium-income-etf-after-neos-acquisition-454762">高盛撤回比特币 ETF 申请</a></td><td>在收购 NEOS 后向 SEC 撤回 Bitcoin Premium Income ETF 申请</td><td>12-12 01:51</td></tr>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-11-bitcoin-miners-face-revenue-squeeze-hashprice-falls-63-below-2022-bear-market-lows-454729">矿工收入挤压</a></td><td>hashprice 比 2022 年熊市低点还低 63%</td><td>12-12 01:00</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711">Ledger 确认旧版缺陷</a></td><td>Bitcoin app 低于 2.6.0 且用 Taproot 地址的用户应迁移资金，原文「today」指 12-11</td><td>12-11 21:14</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：单周 ETF 净流入是资金流向，不是价格方向；「六周流出后首次转正」也不代表趋势反转。Tim Ruffing 讲的是量子攻击的成本结构，属于长期密码学议题，不是短期行情信号。本篇没有 BTC / ETH 现价，原因是 CoinGecko 与 Binance 仍 SSL 失败，不是刻意省略。核实于 2026-12-13 12:06（TheBlock RSS 20 条）。</p>
</details>

<details>
<summary><strong>AI 与产业：DeepSeek / Kimi / MiniMax 与昇腾合作落地，OECD 称仅 6% 成年人每天在工作中用生成式 AI</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>过去 12 小时的两条硬信息，一条是国内算力生态，一条是全球采用率：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/041/108.htm">多家模型厂商与昇腾合作</a></td><td>2026 昇腾开源软件大会上，MiniMax M4 联合昇腾优化 MSA2 与 MFlashKV，称单 Token 所需 KV 容量下降 4 倍；Kimi K3.1 Pro（2.8 万亿参数、百万 token 上下文）已完成昇腾超节点 0Day 推理适配；中电信 Xing4.1-Preview 千亿参数 MoE 深度亲和昇腾超节点</td><td>IT之家 12-13 10:53 现场</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/115.htm">OECD 采用率调查</a></td><td>联合谷歌与 Ipsos 调查 62 国逾 7 万受访者，仅 <strong>6% 成年人每天在工作中使用生成式 AI</strong>；使用者中只有五分之一把它用于自认为最重要的任务；估算对年度生产率增长贡献 0.2–0.6 个百分点</td><td>IT之家 12-13 11:33</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：「KV 容量下降 4 倍」「0Day 适配」是厂商与现场口径，缺第三方复现；OECD 的 6% 是「每天在工作中使用」的严格口径，不能等同于「用过 AI 的人只有 6%」。两条放在一起看，算力侧在加速抱团，需求侧的真实渗透仍慢，这个落差比单个模型跑分更值得跟踪。核实于 2026-12-13 12:07（IT之家正文回读）。</p>
</details>

## 观察（5 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 5 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>行情接口持续不可用</td><td>CoinGecko 与 Binance 在 12:04–12:06 均连接失败（curl 返回 000）</td><td>没有实时价就不写实时价；本篇只保留恐惧贪婪指数 7 与新闻里的历史数字</td></tr>
<tr><td>GitHub REST core 限流耗尽</td><td>未认证 <code>rate_limit</code> 显示 core 0/60，12:43 重置；Search API 仍剩 10 次</td><td>Trending 页面可用，但依赖 core API 的逐仓库详情本轮拿不到，未做二次核验</td></tr>
<tr><td>HN 首页换血</td><td>《Stop the STOP CSAM Act》942 分登顶；GPT-6.3 Astra 已不在前 12 条内</td><td>分数是时点快照，榜单 12 小时内可反复轮换，不能当趋势结论</td></tr>
<tr><td>Epic 国区与美区的条目差异</td><td>同一接口，US 返回《碧海黑帆》0 元，CN 只返回 Mystery Game 2</td><td>接口差异不等于商店下架；切区操作与风控不由本站给出路径</td></tr>
<tr><td>GitHub Trending 仍是 Agent 基建扎堆</td><td>security-audit-skill 1416、context-mode 1274、ponytail 1109、ARTEX 1090、LangBot 927</td><td>只有榜单、星数与一句话简介，没有逐个读 README 与许可证；星数高不等于适合你</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>HN 午间快照：《Stop the STOP CSAM Act》942 分登顶，OpenAI 两篇数学预印本同时上榜</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th>分数 / 评论</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://blog.cryptographyengineering.com/2026/12/11/stop-the-stop-csam-act/">Stop the STOP CSAM Act</a></td><td>942 / 291</td><td>密码学工程博客反对 STOP CSAM Act，论点以原文为准</td></tr>
<tr><td><a href="https://asteriskmag.com/issues/15/how-diplomats-see-the-world">How Diplomats See the World</a></td><td>690 / 175</td><td>外交官视角的世界观长文</td></tr>
<tr><td><a href="https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf">The abc conjecture [pdf]</a></td><td>507 / 483</td><td>OpenAI 数学仓库中的 abc 猜想预印本，评论区争议大</td></tr>
<tr><td><a href="https://science.caseyhandmer.com/alzheimers/">I found re-used images in Alzheimer's papers</a></td><td>370 / 164</td><td>作者称在阿尔茨海默病论文中发现重复使用图片</td></tr>
<tr><td><a href="https://github.com/McFredward/TableTop-Beamer">TableTop-Beamer</a></td><td>298 / 59</td><td>给桌游做桌面投影映射的开源项目</td></tr>
<tr><td><a href="https://www.openwall.com/lists/oss-security/2026/12/12/5">MediaTek AP driver 多个漏洞</a></td><td>292 / 89</td><td>WPA2/WPA3 认证绕过、SAE 密钥恢复、认证前 DoS</td></tr>
<tr><td><a href="https://math.mit.edu/~drew/erh/">OpenAI 的 ERH 证明通过 Lean 检查</a></td><td>230 / 133</td><td>扩展黎曼猜想证明通过 Lean 形式化校验</td></tr>
<tr><td><a href="https://www.home-assistant.io/blog/2026/12/11/critical-security-update-in-home-assistant-2026-12-2/">Home Assistant 2026.12.2 安全更新</a></td><td>190 / 137</td><td>官方标记为 critical，建议尽快升级</td></tr>
<tr><td><a href="https://www.bbc.co.uk/news/articles/cw62p1pevy79o">Acorn 联合创始人 Chris Curry 去世</a></td><td>173 / 38</td><td>享年 80 岁</td></tr>
<tr><td><a href="https://pet-the-cat.pages.dev/">Cat Petting Simulator</a></td><td>167 / 63</td><td>网页撸猫小玩具</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：本轮榜单里安全条目明显变多（MediaTek 驱动、Home Assistant），与 TeamViewer 预警同一天出现，但三者彼此无关，不要合并成「一起大规模攻击」。数学预印本两条都以「OpenAI」为署名主体，是否成立要看同行评议与形式化检查的具体范围。核实于 2026-12-13 12:04（HN Algolia 首页接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending 12-13 午间快照（11 个仓库，另过滤 1 个成人内容仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>今日新增星</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>JavaScript</td><td>1,416</td><td>86,378</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>JavaScript</td><td>1,274</td><td>38,020</td><td>把工具输出移出上下文窗口的本地插件</td></tr>
<tr><td><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></td><td>JavaScript</td><td>1,109</td><td>210,762</td><td>让 Agent 按「最懒的资深工程师」思路做事</td></tr>
<tr><td><a href="https://github.com/BaaRai/ARTEX">BaaRai/ARTEX</a></td><td>Go</td><td>1,090</td><td>39,390</td><td>自托管的 AI 自动化渗透测试系统</td></tr>
<tr><td><a href="https://github.com/langbot-app/LangBot">langbot-app/LangBot</a></td><td>Python</td><td>927</td><td>24,011</td><td>把 AI Agent 接进聊天工具，覆盖企微、飞书、QQ 等</td></tr>
<tr><td><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></td><td>Rust</td><td>649</td><td>6,085</td><td>GPU 加速的 Rust UI 框架</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>TypeScript</td><td>607</td><td>93,616</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></td><td>Python</td><td>342</td><td>271,185</td><td>「会长大的」Agent</td></tr>
<tr><td><a href="https://github.com/weave-os/router">weave-os/router</a></td><td>Go</td><td>293</td><td>6,340</td><td>面向 Agent 的模型路由，50ms 内选模型</td></tr>
<tr><td><a href="https://github.com/CopilotKit/OpenBot">CopilotKit/OpenBot</a></td><td>TypeScript</td><td>229</td><td>15,564</td><td>可自托管的开源 AI 机器人替代</td></tr>
<tr><td><a href="https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2">PathOfBuildingCommunity/PathOfBuilding-PoE2</a></td><td>Lua</td><td>108</td><td>2,208</td><td>《流放之路 2》构筑工具（无简介）</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。与凌晨快照相比，前五名未变但顺序互换（security-audit-skill 超过 context-mode 居首），ARTEX 从 1501 回落到 1090，LangBot 基本持平。另一个今日新增星最高的仓库属成人内容聚合客户端，本站不列名、不给链接。核实于 2026-12-13 12:05（GitHub Trending 页面）。</p>
</details>

<details>
<summary><strong>IT之家午间要闻：EVE Online 承认凭据外泄、小米 YU7 后排屏被 Root、GTA6 第三方移植通关</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th>时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/041/120.htm">TeamViewer 高危漏洞预警</a></td><td>国家网络安全通报中心通报 CVE-2026-125690，详见本篇首条</td><td>11:54</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/118.htm">EVE Online 凭据外泄</a></td><td>12-05 第三方从开发商某网站取得登录服务内部凭据并批量拉取账号信息，12-09 才发现并封堵；密码与付款信息未涉及，但多数账户的邮箱、用户名、角色名，以及 2019-06 前部分账户的全名与出生日期被抓取；已通知冰岛数据保护机构，影响同账号体系的 EVE Vanguard，未公布受影响总数</td><td>11:41</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/119.htm">小米 YU7 后排屏被解锁</a></td><td>开发者称解锁 BL 锁并获 Root；该屏为 1584×712 60Hz 面板、Helio G81-Ultra、4GB/64GB</td><td>11:44</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/115.htm">OECD：仅 6% 每天用 AI</a></td><td>62 国逾 7 万人调查，生产率贡献估算 0.2–0.6 个百分点</td><td>11:33</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/108.htm">模型厂商抱团昇腾</a></td><td>MiniMax M4、Kimi K3.1 Pro、中电信 Xing4.1-Preview 的适配细节</td><td>10:53</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/107.htm">GTA6 第三方 PC 移植通关</a></td><td>玩家在 Ryzen 5 8400F + RTX 5060 8GB 上以 25–40 FPS 通关；Take-Two 已尝试删除数千个相关仓库</td><td>10:53</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/116.htm">魅族与 Flyme 授权费争议</a></td><td>业内人士称魅族手机用 Flyme 一直需要交钱，属当事人说法，官方未回应</td><td>11:35</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/113.htm">华为 WATCH 5 升级</a></td><td>HarmonyOS 7.0.0.112SP20，表端支持接挂微信来电等</td><td>11:10</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：EVE 这条的价值在时间线——12-05 失守、12-09 才发现，四天窗口里数据已被批量拉走；官方说账号未被登录，但邮箱与真实姓名的关联足以做精准钓鱼。YU7 后排屏被 Root 属开发者玩机行为，不构成对车辆主系统的破解，别外推成「车能被开走」。核实于 2026-12-13 12:07（IT之家 RSS 60 条）。</p>
</details>

<details>
<summary><strong>来源健康度与失败明细</strong></summary>
<p><strong>正常</strong>：<code>hn.algolia.com</code>（首页 12 条）；<code>github.com/trending</code>（12 条，过滤 1 条成人内容）；<code>api.github.com/search</code>（10 次额度未用）；<code>store.steampowered.com/api</code>（<code>featuredcategories</code> 一次成功）；<code>store-site-backend-static.ak.epicgames.com</code>（CN / US 各一次）；IT之家 RSS（60 条）；TheBlock RSS（20 条）；<code>api.alternative.me</code>（3 条历史）。</p>
<p><strong>失败</strong>：<code>api.coingecko.com</code>、<code>api.binance.com</code> 均连接失败（curl 返回 000，与凌晨的 SSL 握手失败一致）；<code>api.github.com/rate_limit</code> 可访问但 core 额度 0/60。核实于 2026-12-13 12:04–12:08。</p>
</details>

## 这一轮的四步口径与运行信息

<p>四步：取数 → 验真 → 分级 → 存档与发布。</p>
<p>取数：<strong>11 路来源，9 路可用，2 路失败</strong>。失败集中在 CoinGecko 与 Binance 两个行情接口，所以本篇不报实时价；TeamViewer 一条来自监管预警的媒体转述，未取得官方公告原文逐条比对。需如实记一句：<strong>本轮执行环境未挂载 <code>info-task-gc</code> 技能文件</strong>，因此按仓库既有稿件的来源清单与同一口径执行；<strong>GitHub 连接器也未以 MCP 形式挂载</strong>，仓库读写通过既有 git 凭据与 <code>origin/main</code> 远端完成。</p>
<p>验真：本轮重点复核 4 处——TeamViewer 的 CVE 编号、影响产品线与「无需认证 / 无需交互」表述（IT之家正文两处独立段落）；Epic 美区 <code>endDate</code> 换算（12-18 00:00）；Steam 三档 <code>discount_expiration</code> 时间戳（12-15 02:00 / 12-18 01:00 / 12-18 02:00）；TheBlock 的 ETF 金额口径（单周 5.71 亿、现货合计 4.933 亿）。</p>
<p>分级：<strong>紧急 1 条（TeamViewer）/ 值得看 6 组 / 观察 5 组</strong>。与凌晨稿相比，新增 TeamViewer 与 Hylo 两条安全事件，Steam 与 HN 两处榜单整体换血，Epic 与 Ledger 状态不变。</p>
<p>落点：GitHub Pages <code>_posts/2026-12-13-info-radar.md</code>｜permalink <a href="https://oxygc.github.io/posts/info-radar-2026-12-13/">https://oxygc.github.io/posts/info-radar-2026-12-13/</a>。同日只保留这一份文件，本次为就地改写并刷新 <code>last_modified_at</code>，未新建文件。</p>
<p><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。恐惧贪婪指数本轮读数为 <strong>7（Extreme Fear）</strong>。</p>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行：模型 <code>DeepSeek-V4.1-Flash</code>；Token 用量为会话估算值（输入约 15.2 万 / 输出约 2.4 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：成功。发布与通知明细见同日 IM 通知。</p>
