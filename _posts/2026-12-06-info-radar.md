---
title: "资讯雷达 2026-12-06｜BTC 深夜 4.23 万后回升 4.44 万；Anthropic/OpenAI 密码学声明原文；Epic 限免最后 5 天"
author: OxYGC
date: 2026-12-06 00:04:00 +0800
last_modified_at: 2026-12-06 12:36:00 +0800
permalink: /posts/info-radar-2026-12-06/
categories: [Info, Deals]
tags: [资讯雷达, 比特币, 后量子密码, Epic限免, Steam特卖, GitHub趋势, AI安全, VPS优惠]
description: "2026-12-06 12:20–12:26（北京时间）晨间复跑更新：25 源成功 13、空 1、失败 11，近两天窗口保留 149 条。BTC 回升至 44,364.6（24h -0.58%，区间 40,842.1–45,427.0），较 00:02 首跑 42,312 回升约 4.9%；ETH 1,398.94（-0.40%）、BNB 441.20（+2.34%）、SOL 59.13（+3.66%），恐惧贪婪 8（Extreme Fear）。Anthropic 12-05 联合声明原文确认：测试未发布模型时发现部分互联网密码学弱点，不影响 NIST PQC 标准、非即时公众威胁，两家把自身迁移提前到 2027 年上半年。Epic《Strange Antiquities》0 元到 12-11 00:00；Steam 12-08 02:00 档 RDR2 ¥69.75、GTA V ¥98.56、双影奇境 ¥118.80、007 ¥149.00。"
---

这一轮是 2026-12-06 当天的首跑，取数窗口 00:00–00:04（北京时间）。按「一天一份」的规矩，今天只落这一个文件；后续若有增补，改这一篇而不新开。先说结论：**BTC 在深夜继续下探**。Gate.io 00:02 的现货快照是 **42,312 USDT**（24h **-17.28%**，滚动区间 **40,842.10–51,455.00**），**ETH 1,290.08**（-17.11%，区间 1,242.82–1,567.46），**BNB 413.40**（-17.05%），**SOL 54.21**（-15.70%）。alternative.me 恐惧贪婪指数最新一期 **9（Extreme Fear）**，前两期为 6、13。这是连续第二天的大幅回撤，不是单点插针。

第二件需要单独拎出来的是密码学：**NSA 12-01 发布「立即迁移后量子密码」指南**，12-02 美国 ONCD、NSA、CISA 联合声明称「最新一代前沿 AI 模型已展现解决部分此前未解决的复杂数学问题的能力」，科技公司也向政府披露了「影响现有密码系统安全性的研究发现」，但**目前未发现即时、广泛的威胁**；随后 Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家发表联合声明，支持加快 PQC 迁移。HN 今日头条则是一篇推测「NSA 早在 2015 年就知道 ECC 弱点」的文章。**具体算法细节没有公开，不能据此断言 RSA / ECC 已被实际破解**；能立刻做的仍是盘点算法清单、升级 OpenSSH / TLS 库、排迁移窗口。

需要如实说明本轮取数：**25 个来源里成功 15 路、失败 9 路、异常 1 路，取回 290 条**。Binance 公共行情本轮无返回，行情改用 Gate.io 单源并标注时点；V2EX、Hugging Face、CoinGecko、CoinMarketCap、Ethereum Blog、CoinDesk、Coinbase Blog、Kraken Status 均为 SSL 握手失败或连接超时；PANews 返回 HTML 壳、0 条，按异常单列。没有取到的源就不写数，不拿昨天的值充今天。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%；《GTA V 增强版》-56%；《双影奇境》-40%；《007 First Light》-50%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80 / ¥149.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 09:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》《往日之影》-40% / -70%</td>
<td style="padding:9px 8px 9px 0;">¥89.40 / ¥89.40</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），最后 5 天</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 前后收</td>
<td style="padding:9px 8px 9px 0;">Steam《生化危机：安魂曲》-43%；《RE4》-75%；《幻兽帕鲁》-30%；《Dumpster Gang》-15%</td>
<td style="padding:9px 8px 9px 0;">¥198.36 / ¥49.50 / ¥75.60 / ¥29.75</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-22 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《TerraScape》约 -30%（折扣，不是限免）</td>
<td style="padding:9px 8px 9px 0;">¥53.00 → ¥37.10</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 商店页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">需要自查</td>
<td style="padding:9px 8px 9px 0;">用过 RSA / ECC 的对外服务：盘点算法、确认 OpenSSH / TLS 版本、评估 PQC 迁移</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;">见下方「值得看」，以 NSA / CISA 原文为准</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-06 00:00–00:04 的接口回读：Steam 走 <code>featuredcategories</code> 取价、商店页 <code>data-discount-end</code> 取截止；Epic 走 <code>freeGamesPromotions</code>，<code>endDate</code> 为 UTC，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（6）

<details open>
<summary><strong>BTC 报 42,312、24h -17.28%，恐慌指数 9；清算与 ETF 流出同向放大</strong> ｜ <span style="color:#c0392b;font-weight:700;">BTC -17.28%</span> ｜ <span style="color:#c0392b;font-weight:700;">恐慌 9</span></summary>
<p>Gate.io 00:02 的现货快照：<strong>BTC/USDT 42,312</strong>（24h <strong>-17.28%</strong>，滚动区间 <strong>40,842.10–51,455.00</strong>），<strong>ETH/USDT 1,290.08</strong>（-17.11%，区间 1,242.82–1,567.46），<strong>BNB 413.40</strong>（-17.05%），<strong>SOL 54.21</strong>（-15.70%）。BTC 现价距本轮 24h 低点只高出约 3.6%，仍贴着低位走。alternative.me 恐惧贪婪指数<strong>最新为 9（Extreme Fear）</strong>，前两期是 6、13，继续处在极度恐惧区间。</p>
<p>The Block 12-04 的 <a href="https://www.theblock.co/news/markets/2026-12-04-bitcoin-falls-under-49000-first-time-february-2024">「Bitcoin falls under $49,000 for the first time since February 2024 as liquidations top $1 billion」</a>称 BTC 一度跌到 48,900 美元、清算规模超过 10 亿美元；同日 <a href="https://www.theblock.co/news/markets/2026-12-04-bitcoin-etfs-shed-716-million-as-volume-spikes-amid-largest-capitulation-day-ever">「Bitcoin ETFs shed $716 million as volume spikes amid 'largest capitulation day ever'」</a>称美国现货比特币 ETF 单日净流出 7.16 亿美元。持有方一侧，<a href="https://www.theblock.co/news/business/2026-12-04-trump-media-25-million-margin-call-blockchain">Trump Media 向 Blockchain.com 补了 2,500 万美元保证金</a>；<a href="https://www.theblock.co/news/markets/2026-12-04-strategy-mstr-stock-lowest-since-2024-bitcoin-unrealized-losses">Strategy 的未实现比特币亏损接近 230 亿美元、MSTR 收于 64.40 美元</a>；<a href="https://www.theblock.co/news/business/2026-12-04-twenty-one-capital-leapfrogs-metaplanet-second-largest-bitcoin-treasury">Twenty One Capital 超过 Metaplanet 成为第二大比特币财库公司</a>；<a href="https://www.theblock.co/news/markets/2026-12-04-standard-chartered-bitcoin-price-targets-revised-ai-quantum-risks">渣打把 2027–2030 年的 BTC 目标价砍半</a>；<a href="https://www.theblock.co/news/markets/2026-12-04-metaplanet-to-sell-15-of-bitcoin-450130">Metaplanet 则松口可能卖出 15% 持仓</a>。</p>
<p><strong>怎么读</strong>：这是 00:02 的单源行情快照，不是交易建议。滚动 24h 高低点会随时间移动；清算、ETF 流出与财库公司的保证金动作只能说明当下的资金与杠杆状态，不能拿来判断底部。若你在看杠杆或稳定币敞口，请以交易所标记价格、资金费率与爆仓数据为准，别用单一现货价做风控。</p>
</details>

<details open>
<summary><strong>PQC 成跨市场主线：NSA 指南、美国政府联合声明、八家科技公司表态；具体发现仍未公开</strong> ｜ <span style="color:#c0392b;font-weight:700;">PQC</span> ｜ <span style="color:#6b7280;">工程 / 政策</span></summary>
<p>线索按时间排：11-30 Anthropic 公布四篇格密码学论文，称未公开的 Claude 研究模型找到新的量子算法，在特定条件下能更快求解 ML-KEM / ML-DSA 所依赖的数学难题；独立评估机构 CIRG 随后指出，对实际使用的参数集，新算法所需算力仍远超已知攻击，属于「理论有突破、实战暂时不可用」。12-01 NSA 发布<a href="https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF">「立即行动、转向 PQC」指南</a>；12-02 美国 ONCD、NSA、CISA 发布<a href="https://www.cisa.gov/news-events/news/joint-statement-recent-advances-cryptographic-and-cybersecurity-capabilities">联合声明</a>，确认前沿 AI 已解决部分此前未解决的复杂数学问题、科技公司披露了影响现有密码系统安全性的发现，但<strong>「目前未发现即时、广泛的威胁」</strong>；同日 <a href="https://www.anthropic.com/news/joint-statement-post-quantum-cryptography">Amazon、Anthropic、Apple、Cloudflare、Google、Microsoft、OpenAI、Oracle 八家发表联合声明</a>，支持加快迁移。Cloudflare CEO Matthew Prince 在 X 上的口径更直接：<strong>「Assume anything that uses RSA or Elliptic Curve cryptography.」</strong></p>
<p>HN 今日头条是 <a href="https://an.dywa.ng/ecc.html">「Did AI rediscover a cryptographic attack NSA had known since 2015?」</a>（960 分 / 644 评）。文章的核心是推测：NSA 2015 年的 CNSA 1.0 清单把 ECC 的最低强度提到 P-384，却让 RSA-3072 与 DH-3072 留在 128 位安全级；Suite B 里的 P-256「神秘消失」；Chrome 又开始淘汰 P-256 证书。作者据此认为，这次「近期发现」可能不是新东西，而是 NSA 早就知道、如今因 LLM 让保密失效才被迫公开。上述都是<strong>推测与时间线分析，不是 NSA 的官方结论</strong>。小众软件的<a href="https://www.appinn.com/ai-post-quantum-cryptography/">梳理</a>也强调：真正促使八家发联合声明的那项研究尚未公开，目前没有公开证据表明 RSA / ECC 已被实际破解。</p>
<p><strong>怎么读 / 自查</strong>：把它当成「迁移窗口在缩短」的信号，而不是「明天就会被攻破」的结论。可执行动作很具体——盘点对外服务与代码签名用的算法清单；确认 OpenSSH、OpenSSL、浏览器与 CDN 的版本；能开混合密钥交换就先开（例如 <code>X25519MLKEM768</code>）；把 P-256 证书与旧 TLS 配置排进迁移计划；别把社交媒体上的「P-256 已破」当成已发生事实，也别把项目方路线图当成上线承诺。</p>
</details>

<details open>
<summary><strong>Epic 免费仍是《Strange Antiquities》0 元，12-11 00:00 收；下周多款折扣预告</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">12-11 00:00 收</span></summary>
<p>Epic 官方 <code>freeGamesPromotions</code> 00:03 回读：<a href="https://store.epicgames.com/zh-CN/p/strange-antiquities-e37660">《Strange Antiquities》</a>当前 <code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，促销区间 <code>2026-12-03T16:00Z → 2026-12-10T16:00Z</code>，即北京时间 <strong>12-04 00:00 至 12-11 00:00</strong>，领取后永久入库，只剩最后 5 天。折扣区<a href="https://store.epicgames.com/zh-CN/p/terrascape-2b12b1">《TerraScape》</a>现价 ¥53.00 → <strong>¥37.10</strong>，到 <strong>12-22 00:00</strong>。</p>
<p>接口还返回了下一档预告，均从 <strong>12-11 00:00（北京时间）</strong>开始、到 2027-01-08 00:00：<a href="https://store.epicgames.com/zh-CN/p/eternal-threads-197169">《Eternal Threads》</a>-20%、<a href="https://store.epicgames.com/zh-CN/p/ghostrunner-2">《幽灵行者 2》</a>-20%、<a href="https://store.epicgames.com/zh-CN/p/lisa-the-definitive-edition">《LISA: Definitive Edition》</a>-55%、<a href="https://store.epicgames.com/zh-CN/p/monument-valley-1d99d3">《纪念碑谷》</a>-35%。预告只是接口字段，是否叠加优惠券以结算页为准。</p>
<p><strong>怎么读</strong>：本周免费只有《Strange Antiquities》一款，领取窗口整整七天；《TerraScape》是折扣不是限免。领取前确认账号区域与商店币种；Epic 的免费游戏错过不能补领。接口里还有《Them's Fightin' Herds》《Model Builder》《幽灵行者 2》等条目，但它们的 <code>originalPrice == discountPrice</code>，当前没有折扣，不写进行动清单。</p>
</details>

<details open>
<summary><strong>Steam 年末档：RDR2 ¥69.75、GTA V 增强版 ¥98.56，四款 12-08 02:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥49.50 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-08 02:00</span></summary>
<p>00:02 的官方 <code>featuredcategories?cc=cn&amp;l=zh</code> 回读，<code>specials</code> 前 10 条如下；截止时间取自各商店页的 <code>data-discount-end</code>，已换算为北京时间：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Red Dead Redemption 2</td><td>¥279.00 → <strong>¥69.75</strong></td><td>-75%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>Grand Theft Auto V Enhanced</td><td>¥224.00 → <strong>¥98.56</strong></td><td>-56%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>Split Fiction（双影奇境）</td><td>¥198.00 → <strong>¥118.80</strong></td><td>-40%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>007 First Light</td><td>¥298.00 → <strong>¥149.00</strong></td><td>-50%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>Cyberpunk 2077</td><td>¥298.00 → <strong>¥89.40</strong></td><td>-70%</td><td>12-11 09:00</td></tr>
<tr><td>Cyberpunk 2077: Phantom Liberty</td><td>¥149.00 → <strong>¥89.40</strong></td><td>-40%</td><td>12-11 09:00</td></tr>
<tr><td>Resident Evil Requiem（安魂曲）</td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td>Resident Evil 4</td><td>¥198.00 → <strong>¥49.50</strong></td><td>-75%</td><td>12-18 02:00</td></tr>
<tr><td>Palworld（幻兽帕鲁）</td><td>¥108.00 → <strong>¥75.60</strong></td><td>-30%</td><td>12-18 01:00</td></tr>
<tr><td>Dumpster Gang</td><td>¥35.00 → <strong>¥29.75</strong></td><td>-15%</td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：最急的是 12-08 02:00 这一档——《RDR2》《GTA V 增强版》《双影奇境》《007 First Light》都在里面，想赶这班就别按「到周末」理解。绝对价格最低是《RE4》¥49.50 与《RDR2》¥69.75，但两款都是常年打折，不是新史低；《生化危机：安魂曲》与《PRAGMATA》这一档到 12-18 才收，不必今天下单。折扣价不等于历史最低，买前回商店页确认版本与 DLC。</p>
</details>

<details open>
<summary><strong>GitHub Trending：mattpocock/skills 单日 +1,117，生成式 UI 与 Agent 工具仍是主线</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>00:02 抓取 GitHub Trending（daily），按「今日新增 star」排序前 10：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th style="text-align:left;">总星标</th><th style="text-align:left;">今日 +</th><th style="text-align:left;">说明</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/mattpocock/skills">mattpocock/skills</a></td><td>340,167</td><td style="color:#1a7f37;">+1,117</td><td>面向工程师的 Agent Skills 集合</td></tr>
<tr><td><a href="https://github.com/thesysdev/openui">thesysdev/openui</a></td><td>17,874</td><td style="color:#1a7f37;">+969</td><td>生成式 UI 的开放标准</td></tr>
<tr><td><a href="https://github.com/Niko1221/Strata">Niko1221/Strata</a></td><td>51,669</td><td style="color:#1a7f37;">+787</td><td>消费级硬件上一键跑大模型</td></tr>
<tr><td><a href="https://github.com/VoltAgent/awesome-design-md">VoltAgent/awesome-design-md</a></td><td>134,301</td><td style="color:#1a7f37;">+687</td><td>知名品牌设计系统的 DESIGN.md 集合</td></tr>
<tr><td><a href="https://github.com/Infisical/infisical">Infisical/infisical</a></td><td>31,740</td><td style="color:#1a7f37;">+513</td><td>密钥 / 证书 / 访问管理平台</td></tr>
<tr><td><a href="https://github.com/Alishahryar1/free-claude-code">Alishahryar1/free-claude-code</a></td><td>77,005</td><td style="color:#1a7f37;">+388</td><td>多终端复用 Claude Code / Codex 等</td></tr>
<tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td>60,864</td><td style="color:#1a7f37;">+346</td><td>给编码 Agent 用的 Chrome DevTools</td></tr>
<tr><td><a href="https://github.com/bitcoin/bitcoin">bitcoin/bitcoin</a></td><td>91,219</td><td style="color:#1a7f37;">+309</td><td>Bitcoin Core</td></tr>
<tr><td><a href="https://github.com/cursor/plugins">cursor/plugins</a></td><td>21,822</td><td style="color:#1a7f37;">+276</td><td>Cursor 插件规范与官方插件</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></td><td>81,045</td><td style="color:#1a7f37;">+175</td><td>本地训练 / 运行 LLM 与扩散模型</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：趋势这一栏反映的是「注意力」不是「质量」。Agent Skills / 插件 / MCP 仍是主线，和今天 PQC 的供应链话题可以对照着看——装第三方 Skill 前先看发布者、提交历史与脚本行为，尤其注意有没有意料之外的出站请求。红队 / 漏洞挖掘类工具请只在授权范围内使用。</p>
</details>

<details open>
<summary><strong>国产量子纠错新进展：107 比特「祖冲之 3.2 号」成套演示表面码逻辑运算</strong> ｜ <span style="color:#6b7280;">量子计算</span> ｜ <span style="color:#6b7280;">媒体转述</span></summary>
<p>IT之家 12-05 晚间头条：<a href="https://www.ithome.com/1/037/558.htm">我国科学家取得量子纠错突破，首次在超导体系成套演示表面码逻辑运算，107 比特「祖冲之 3.2 号」取得新进展</a>。按报道口径，这次的重点不是「比特数又多了」，而是把表面码的纠错逻辑在超导体系上成套跑通——从「物理比特」往「逻辑比特」走了一步。</p>
<p><strong>怎么读</strong>：这条与今天的 PQC 主线要分开看。量子纠错的工程进展，离「用 Shor 算法破解 RSA / ECC」仍有很长的距离；报道也没有给出「需要多少物理比特、多久能到密码学相关规模」的换算。把它当成量子计算工程化的进度条，而不是「加密明天就失效」的证据。该条为 IT之家转述，未见论文原文，按观察处理。</p>
</details>

## 观察（行情、The Block、IT之家与其余来源）

<details>
<summary>币圈媒体面：ETF 流出、财库公司补保证金、Fidelity 申请 NEAR / Hyperliquid ETF</summary>
<p>The Block 12-04 除行情外，还有几条值得留档：<a href="https://www.theblock.co/news/regulation/2026-12-04-wall-street-giant-fidelity-files-for-near-an">Fidelity 向 SEC 申请 NEAR 与 Hyperliquid 两只 ETF</a>；<a href="https://www.theblock.co/news/regulation/2026-12-04-democrats-push-to-block-world-liberty-financ">民主党人推动阻止 World Liberty Financial 的银行牌照</a>；<a href="https://www.theblock.co/news/ecosystems/2026-12-04-ai-threat-equally-if-not-more-worrisome-than">Aptos CEO 称 AI 威胁「不亚于甚至更甚于」量子威胁</a>；<a href="https://www.theblock.co/news/ecosystems/2026-12-04-f2pool-cofounder-backs-post-quantum-bitcoin">F2Pool 联合创始人支持后量子比特币升级，开发者目标 1 月</a>；<a href="https://www.theblock.co/news/ecosystems/2026-12-04-ethlabs-opaque-quantum-warnings-comms-failur">Ethlabs 研究者批评「不透明的量子警告」</a>；<a href="https://www.theblock.co/news/ecosystems/2026-12-04-ripple-ceo-says-firm-moving-faster-to-make-x">Ripple CEO 称正「更快地」让 XRP 具备量子安全能力</a>。以上均为媒体转述，未回到项目方或监管一手公告核实，只作观察。</p>
<p>来源：The Block RSS，2026-12-05 04:31 至 12-04 06:00（UTC）间更新；行情为 Gate.io 2026-12-06 00:02（北京时间）快照。</p>
</details>

<details>
<summary>IT之家当日要闻（节选）</summary>
<table>
<thead><tr><th style="text-align:left;">标题</th><th style="text-align:left;">要点</th></tr></thead>
<tbody>
<tr><td>我国科学家取得量子纠错突破：107 比特「祖冲之 3.2 号」</td><td>首次在超导体系成套演示表面码逻辑运算；媒体转述，未见论文原文</td></tr>
<tr><td>华为何刚：鸿蒙终端设备数突破一亿是全新起点</td><td>官方口径，称将持续加码鸿蒙投入</td></tr>
<tr><td>美国新泽西州居民起诉微软等公司：AI 数据中心噪声扰民</td><td>62 台燃气发电机昼夜运行，属地方诉讼事件</td></tr>
<tr><td>Windows XP 经典壁纸《Bliss》摄影师查尔斯·奥里尔去世</td><td>享年 84 岁，作品摄于 1996 年</td></tr>
<tr><td>123 云盘回应会员改版：基础套餐包月 18 元降至 15 元</td><td>官方回应，称按需购买</td></tr>
<tr><td>小米 YU7 靛石绿开启首批交付，12 月限时免费</td><td>官方交付与限时权益信息</td></tr>
<tr><td>Take-Two 扩大《GTA 6》维权：九天封禁近 1.39 万个 GitHub 仓库</td><td>官方维权动作，涉及 GitHub 仓库与 Xbox 兼容层</td></tr>
<tr><td>漫威《复仇者联盟 5》预售票房破亿，12 月 16 日大陆首映</td><td>票房与档期信息</td></tr>
</tbody></table>
<p>IT之家这一栏以「转述 / 爆料」为主，除华为、小米、123 云盘、Take-Two 等官方口径外，其余未回原始信源二次核实，按观察处理。来源：IT之家 RSS，2026-12-05 15:53（GMT）前更新，折合北京时间 12-05 23:53。</p>
</details>

<details>
<summary>HN 与 Lobsters 其余条目（按分数排序，未逐条深挖）</summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>My OpenAI Dot made a discovery without me asking</td><td>741 / 368</td><td>AI 代理自主发现，讨论集中在可复现性与授权边界</td></tr>
<tr><td>Attention Costs $100k</td><td>657 / 302</td><td>注意力经济与成本测算</td></tr>
<tr><td>Intellectual Debt After Generative AI</td><td>635 / 430</td><td>生成式 AI 之后的「知识债务」</td></tr>
<tr><td>CleanYourTV: Remove Ads and Bloat from Android TV / Google TV</td><td>575 / 192</td><td>开源电视去广告工具</td></tr>
<tr><td>Google Play Integrity locks out alternative operating systems</td><td>525 / 234</td><td>Android 生态与自定义系统的兼容性争议</td></tr>
<tr><td>California to require businesses to provide customers with human support</td><td>368 / 216</td><td>加州拟立法要求人工客服</td></tr>
<tr><td>How to find and upgrade SSH and PGP keys using P-256, ED25519, Curve25519</td><td>329 / 115</td><td>与今日 PQC 主线直接相关，偏操作向</td></tr>
<tr><td>OpenAI's matrix multiplication paper solved a harder problem in computer science</td><td>235 / 49</td><td>数学与算法突破，非产品发布</td></tr>
<tr><td>Make Me a Million-Bench: a benchmark where AIs build companies</td><td>215 / 145</td><td>Agent 评测基准，样本仍小</td></tr>
<tr><td>BetterSPICE is a free, open-source SPICE circuit simulator</td><td>192 / 69</td><td>开源电路仿真工具</td></tr>
</tbody></table>
<p>Lobsters 当前靠前：<a href="https://lobste.rs/s/xibh7v">Post-Quantum GitHub SSH</a>（93 / 21）、<a href="https://lobste.rs/s/kr9sku">An OS with no threads - The Actor Model</a>（46 / 25）、<a href="https://lobste.rs/s/zr7ndo">My second-hand 5G router came with a Tailscale backdoor named after me</a>（19 / 5）、<a href="https://lobste.rs/s/9brqxl">Software purpose built for Nix</a>（19 / 3）、<a href="https://lobste.rs/s/1xfdnt">ASCII Validation from 2.5 to 114 GB/s with SIMD</a>（16 / 10）、<a href="https://lobste.rs/s/k9tob0">Rust, Post-Quantum Cryptography, and You</a>（12 / 3）。这些今天不构成「立刻行动」的信息，只做登记。来源：HN Algolia <code>front_page</code> 与 Lobsters <code>hottest.json</code>，2026-12-06 00:02 抓取。</p>
</details>

<details>
<summary>VPS 与主机：HostCry 4GB $7.99/月，国内双 12 仍在继续</summary>
<p>海外侧，LowEndBox 12-05 的<a href="https://lowendbox.com/blog/the-resilience-ladder-backups-snapshots-dr-shared-storage-ha-and-when-eac">《The Resilience Ladder: Backups, Snapshots, DR, Shared Storage, HA》</a>是方法论文章，不是促销；仍在挂着的还有 <a href="https://lowendbox.com/blog/hostcry-4gb-vps-for-only-7-99-month-in-buffalo-ny-big-bandwidth-too/">HostCry 布法罗 4GB VPS，$7.99/月，大带宽</a>、<a href="https://lowendbox.com/blog/giveaway-racknerds-massive-christmas-2026-giveaway-has-started-win-an">RackNerd 圣诞抽奖与 1GB $15.98/年</a>、<a href="https://lowendbox.com/blog/cyber-monday-cloudservers-dollar-a-month-vps-deals-in-la-and-ny-are-">CloudServer 洛杉矶 / 纽约 $1/月</a>、<a href="https://lowendbox.com/blog/cyber-monday-get-a-1gb-for-less-than-18-year-from-hostsailor-tons-of">HostSailor 1GB 低于 $18/年</a>、<a href="https://lowendbox.com/blog/cyber-monday-hostnamaste-cyber-monday-2026-kvm-vps-from-14-99-year-p">HostNamaste KVM $14.99/年起</a>。</p>
<p>国内侧，IDCSpy 12-05 的<a href="https://www.idcspy.com/171370.html">AdsPower 云浏览器使用指南</a>；12-04 的<a href="https://www.idcspy.com/171429.html">丽萨主机 LisaHost 美国 9929 双 ISP 住宅 IP VPS，月付 61.2 元起</a>、<a href="https://www.idcspy.com/171405.html">云众科技香港云服务器测评（20M 带宽、原生 IP）</a>、<a href="https://www.idcspy.com/171385.html">V5 Server 洛杉矶三网直连补货，1 核 1G 49.5 元/月</a>、<a href="https://www.idcspy.com/171361.html">HostDare 12 月优惠，洛杉矶 $29.99/年起</a>、<a href="https://www.idcspy.com/171347.html">恒创科技双 12，海外云 2.2 折、33 元/月起</a>、<a href="https://www.idcspy.com/171316.html">衡天云双十二，海外云 12 元/月起</a>。</p>
<p><strong>怎么读</strong>：这些价格通常对应最低配、限区域、首年价或抽奖资格，续费价、带宽口径、IPv4 数量与退款政策才是决定成本的部分。需要实名、绑卡或预充的，先看清条款再动手；本站不代购、不代注册。</p>
</details>

<details>
<summary>Product Hunt、App Store 与阮一峰周刊</summary>
<p><strong>Product Hunt 榜（00:02 抓取，仅名称）</strong>：CybeDefend Open Source、Naksa、Molmo 3、Little Guard、Toat、DockDoor Pro、Notion Notetaker、ccdeck、Excalideo、Wispr Flow Canto-2、Clipjack、Automono、Catchy 2.0、SHOTCOUNT。feed 只给名称与链接，未逐个打开产品页核实。</p>
<p><strong>App Store 中国区免费榜（00:02 抓取，前 10）</strong>：抖音商城、红果漫剧、红果短剧、抖省省、豆包、国家网络身份认证、汽水音乐、中国电信、中国移动、千问。榜单是接口原样，未展开分类与版本信息。</p>
<p><strong>阮一峰</strong>：最新一期是<a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">《科技爱好者周刊（第 422 期）：Anthropic 员工如何看待 AI》</a>，12-05 更新；前两期是第 421 期「AI 的疯狂造富」与第 420 期「最分心的一年」。</p>
</details>

<details>
<summary>这一轮怎么跑的：源健康度、口径与边界</summary>
<table>
<thead><tr><th style="text-align:left;">组</th><th style="text-align:left;">成功</th><th style="text-align:left;">失败 / 异常</th></tr></thead>
<tbody>
<tr><td>news（8）</td><td>6 源 / 172 条：hackernews 20（Algolia front_page）、lobsters 25、github-trending 14、ithome 60、producthunt 50、ruanyifeng 3</td><td style="color:#c0392b;">v2ex、hf（SSL 连接失败）</td></tr>
<tr><td>deal（6）</td><td>6 源 / 85 条：steam 10、epic 10、appinn 10、lowendbox 20、idcspy 10、appstore 25</td><td style="color:#1a7f37;">全部成功</td></tr>
<tr><td>crypto（11）</td><td>3 源 / 33 条：fng 3、theblock 20、creleases 10</td><td style="color:#c0392b;">binance（空响应）、coingecko、cmc、ethblog、coindesk、coinbase、exstatus（SSL 连接失败 / 超时）；panews（返回 HTML 壳，0 条，按异常单列）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>290 = 172 + 85 + 33</code>；取数窗口 2026-12-06 00:00–00:04（北京时间）。<code>hackernews</code> 本轮经 Algolia <code>front_page</code> 接口取得；<code>github-trending</code> 计前 14 个仓库；<code>steam</code> 只计 <code>specials</code> 的 10 条；<code>epic</code> 计 <code>freeGamesPromotions</code> 10 条；<code>appstore</code> 为接口返回的 25 条榜单项；<code>creleases</code> 为 go-ethereum 的 Releases feed（最新仍为 v1.17.11）。行情补充源 Gate.io 不在原 25 源清单内，作为 Binance 的替代单列，不重复计入。</p>
<p><strong>形态判断</strong>：失败集中在同一类境外 HTTPS 接口（V2EX、Hugging Face、CoinGecko、CoinMarketCap、Ethereum Blog、CoinDesk、Coinbase Blog、Kraken Status），报错形态为 SSL 握手失败或连接超时，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。Binance 公共行情接口本轮返回空响应，因此行情改用 Gate.io 单源并明确标注时点。</p>
<p><strong>口径与边界</strong>：四步口径不变——取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>
<p><strong>运行与计量</strong>：模型 <code>DeepSeek-V4.1-Flash</code>；本次任务会话的 token 与积分没有读取到平台的精确回传值，文中不编造具体数字，最终以平台账单为准。如实记两句：<strong>本轮执行环境仍未挂载 <code>info-task-gc</code> 技能文件</strong>，因此按仓库既有稿件的 25 源清单与同一口径执行，源名单、四步流程与边界均与 11-23 至 12-05 各稿一致；<strong>GitHub 连接器未以已安装插件形式挂载</strong>，仓库读写通过既有 git 凭据与 <code>origin/main</code> 远端完成。本篇是 2026-12-06 的首跑稿，按「一天一份」规则落盘，全天才这一份文件。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-06 00:00–00:04 的接口实际返回，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，且本轮为 Gate.io 单源，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。密码学部分以 NSA、CISA 与八家公司联合声明原文为准，当前没有公开证据表明 RSA / ECC 已被实际破解。</p>

## 12:26 晨间增量复核（同日更新）

本篇仍是 2026-12-06 的唯一文件。12:20–12:26（北京时间）做了当天第二次取数与复核，按「一天一份」的规矩只改这一篇，不新开文件。这一轮的结论与 00:04 首跑有两处实质变化：**BTC 从深夜低点回升到 4.44 万**，以及**Anthropic / OpenAI 12-05 联合声明的原文可读到了**——此前只能引用媒体转述，现在能确认哪些是两家自己说的、哪些仍没有公开。取数侧，**25 个来源成功 13 路、空 1 路、失败 11 路，近两天窗口保留 149 条**；PANews 本轮恢复，appstore 与多数境外行情接口仍未取到。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">12:26 复核后仍会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》《GTA V 增强版》《双影奇境》《007 初露锋芒》</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80 / ¥149.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-10 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《SILENT HILL 2 &amp; SILENT HILL f Standard Dual Pack》-65%</td>
<td style="padding:9px 8px 9px 0;">¥448.00 → <strong>¥156.80</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1412913/?l=schinese">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），最后 5 天</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">需要自查</td>
<td style="padding:9px 8px 9px 0;">用过 RSA / ECC 的对外服务：盘点算法、确认 OpenSSH / TLS 版本、优先上混合密钥交换</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;"><a href="https://www.anthropic.com/news/joint-statement-cryptography">联合声明原文</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-06 12:20–12:26 的官方接口回读：Steam 走 <code>featuredcategories</code>，Epic 走 <code>freeGamesPromotions</code>，<code>endDate</code> 为 UTC，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">行情：BTC 回升到 44,364.6，24h -0.58%，恐慌 8</h3>

<p>Gate.io 12:26 现货快照：<strong>BTC/USDT 44,364.6</strong>（24h <strong>-0.58%</strong>，滚动区间 <strong>40,842.1–45,427.0</strong>），<strong>ETH 1,398.94</strong>（-0.40%，1,242.82–1,423.48），<strong>BNB 441.20</strong>（+2.34%，404.2–447.7），<strong>SOL 59.13</strong>（+3.66%，53.03–59.8）。相较 00:02 首跑快照（BTC 42,312 / ETH 1,290.08 / BNB 413.40 / SOL 54.21），四者分别回升约 <strong>4.9% / 8.4% / 6.7% / 9.1%</strong>。alternative.me 恐惧贪婪指数最新为 <strong>8（Extreme Fear）</strong>，前两期为 9、6。</p>
<p>PANews 11:09 的快讯称 <a href="https://www.panewslab.com/zh/articles/01a24953-c7e1-743c-b9d2-c813c15d2416">BTC 突破 44,000 美元、日内涨幅 4.12%</a>；11:25 称 <a href="https://www.panewslab.com/zh/articles/01a24962-956e-742e-99cc-40c253a6fbe7">ETH 突破 1,400 美元、日内涨幅 8.78%</a>。The Block 12-05 另有 <a href="https://www.theblock.co/news/ecosystems/2026-12-05-414-million-of-the-earliest-bitcoin-ever-mined-started-moving-for-the-first-time-this-week-450781">「约 4.14 亿美元早期挖出的 BTC 本周首次移动」</a>与 <a href="https://www.theblock.co/news/business/2026-12-05-kraken-parent-payward-wins-conditional-occ-approval-for-national-trust-bank-450777">Kraken 母公司 Payward 获 OCC 有条件批准</a>。</p>
<p><strong>怎么读</strong>：这是从深夜低点起来的反弹，不是趋势反转。BTC 的 24h 涨跌幅仍为负，恐惧贪婪仍在极低区间；两次快照相隔约 12 小时，只能说明这一段的价格变化。不要用单一现货价做杠杆或稳定币敞口的风控。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">密码学：Anthropic / OpenAI 联合声明原文可读，结论仍是「迁移窗口在缩短」</h3>

<p>12:26 打开了 <a href="https://www.anthropic.com/news/joint-statement-cryptography">Anthropic 12-05 的《Joint statement from Anthropic and OpenAI on recent advances in cryptography》原文</a>。可核对的事实是：两家在测试<strong>未发布模型</strong>时各自发现了部分保护互联网的密码学弱点；这些弱点在<strong>底层数学</strong>里、<strong>一直存在</strong>；<strong>不影响 NIST 的后量子标准</strong>，也<strong>不是对公众的即时威胁</strong>；两家已向美国政府报告并配合披露节奏；两家正把自身系统的迁移从「数年后」提前到 <strong>2027 年上半年</strong>，关键系统更早。声明明确说<strong>没有公开具体方法或精确的发现时间线</strong>，并收紧了相关模型的访问与安全措施。</p>
<p>工程侧同一条线还有两条可核的：OpenSSH upstream 在 <strong>12-03</strong> 的 <a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a">commit 5b63da2</a> 把默认生成的密钥类型改为 <strong>ECDSA NISTP384</strong>（HN 581 分 / 291 评）；HN 另一篇 <a href="https://www.int08h.com/post/how-cooked-are-your-keys/">《Yes, P-256 is probably cooked》</a>（255 分 / 139 评）明确写「No idea」——<strong>没有公开论文说明 P-256 到底被削弱到什么程度</strong>，文中给出的是时间线与推断，不是破解结论。</p>
<p><strong>怎么读 / 自查</strong>：能确认的只有「两家自己说发现了底层数学弱点、正在加速迁移」，不能推出「RSA / ECC 已被实际攻破」。可执行动作仍然是：盘点对外服务与代码签名用的算法清单；确认 OpenSSH、OpenSSL、浏览器与 CDN 的版本；能开混合密钥交换就先开（如 <code>X25519MLKEM768</code>）；把 P-256 证书与旧 TLS 配置排进迁移计划；不要把 HN 标题或社交媒体上的「P-256 已破」当成已发生事实。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">游戏与限免：Epic / Steam 价格未变，Silent Hill 双作包新进榜</h3>

<p>Epic 官方接口 12:26 回读：<a href="https://store.epicgames.com/zh-CN/p/strange-antiquities-e37660">《Strange Antiquities》</a>仍是 <code>discountPrice=0</code>、原价 ¥56.00，到 <strong>12-11 00:00</strong>；<a href="https://store.epicgames.com/zh-CN/p/terrascape-2b12b1">《TerraScape》</a>¥53.00 → <strong>¥37.10</strong>，到 <strong>12-22 00:00</strong>。Steam <code>specials</code> 前 10 中，12-08 02:00 收的仍是 RDR2 ¥69.75、GTA V 增强版 ¥98.56、双影奇境 ¥118.80、007 初露锋芒 ¥149.00；赛博朋克 2077 与《往日之影》各 ¥89.40，12-11 09:00 收；生化危机：安魂曲 ¥198.36、喵喵的结合 ¥75.60、Dumpster Gang ¥29.75，12-18 02:00 收。</p>
<p>本轮新进榜的是 <a href="https://store.steampowered.com/app/1412913/?l=schinese">《SILENT HILL 2 &amp; SILENT HILL f Standard Dual Pack》</a>：¥448.00 → <strong>¥156.80</strong>（-65%），<strong>12-10 02:00</strong> 收。另需如实说明：<code>appstore</code> 本轮连接失败，<strong>iOS 限免这一层没有取到</strong>；<code>appinn</code> 本轮无符合条件的新条目，属正常空结果。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">GitHub 趋势与开发动态：设计系统、生成式 UI、Agent 工具继续领跑</h3>

<p>12:25 抓取 GitHub Trending（daily）。与 00:02 首跑快照相比，star 增量靠前的有：<a href="https://github.com/VoltAgent/awesome-design-md">VoltAgent/awesome-design-md</a> 134,992（<strong>+691</strong>）、<a href="https://github.com/thesysdev/openui">thesysdev/openui</a> 18,376（+502）、<a href="https://github.com/Niko1221/Strata">Niko1221/Strata</a> 52,155（+486）、<a href="https://github.com/mattpocock/skills">mattpocock/skills</a> 340,608（+441）、<a href="https://github.com/Alishahryar1/free-claude-code">free-claude-code</a> 77,402（+397）、<a href="https://github.com/Infisical/infisical">Infisical</a> 32,056（+316）、<a href="https://github.com/unslothai/unsloth">unsloth</a> 81,288（+243）、<a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">chrome-devtools-mcp</a> 61,047（+183）、<a href="https://github.com/bitcoin/bitcoin">bitcoin/bitcoin</a> 91,339（+120）、<a href="https://github.com/cursor/plugins">cursor/plugins</a> 21,941（+119）。新进榜的有 <a href="https://github.com/jundot/omlx">jundot/omlx</a>（24,522）、<a href="https://github.com/ggml-org/llama.cpp">llama.cpp</a>（137,693）、<a href="https://github.com/figma/mcp-server-guide">figma/mcp-server-guide</a>（2,424）、<a href="https://github.com/ArnasDon/wacrm">ArnasDon/wacrm</a>（3,303）。</p>
<p>HN 12:25 前排：<a href="https://tornikeo.com/your-attention-costs-100k/">Your Attention Costs $100k</a>（1,089 / 456）、<a href="https://www.anthropic.com/news/joint-statement-cryptography">Anthropic / OpenAI joint statement</a>（976 / 694）、<a href="https://github.com/openssh/openssh-portable/commit/5b63da24d393ec5f08ec4371e09b692fc86587a">OpenSSH default ECDSA NISTP384</a>（581 / 291）、<a href="https://mistral.ai/products/vibe/">Mistral Vibe</a>（350 / 123）、<a href="https://toolbox.rss.here.now/">RSS Still Works</a>（276 / 94）、<a href="https://www.int08h.com/post/how-cooked-are-your-keys/">Yes, P-256 is probably cooked</a>（255 / 139）、<a href="https://github.com/eslint/eslint/discussions/21626">Why not rewrite ESLint in Rust?</a>（246 / 221）。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">VPS 与主机：HostCry 4GB $7.99/月，国内双 12 档继续</h3>

<p>LowEndBox 的 <a href="https://lowendbox.com/blog/hostcry-4gb-vps-for-only-7-99-month-in-buffalo-ny-big-bandwidth-too/">HostCry 布法罗 4GB VPS</a>：2 核 / 4GB 内存 / 5TB 流量，<strong>$7.99/月 recurring</strong>，用优惠码 <code>LOWENDBOX</code> 再 8 折。国内侧，IDCSpy 12-05 的条目包括 <a href="https://www.idcspy.com/171380.html">Hostinger + Inbucket 自建临时邮箱教程</a>、<a href="https://www.idcspy.com/171370.html">AdsPower 云浏览器使用指南</a>；仍在挂着的还有 <a href="https://www.idcspy.com/171429.html">丽萨主机 LisaHost 美国 9929 双 ISP 住宅 IP VPS，61.2 元/月起</a>、<a href="https://www.idcspy.com/171405.html">云众科技香港云服务器测评（20M 带宽、原生 IP）</a>、<a href="https://www.idcspy.com/171385.html">V5 Server 洛杉矶三网直连，1 核 1G 49.5 元/月</a>、<a href="https://www.idcspy.com/171361.html">HostDare 洛杉矶 $29.99/年起</a>、<a href="https://www.idcspy.com/171347.html">恒创科技双 12，海外云 2.2 折、33 元/月起</a>。</p>
<p><strong>怎么读</strong>：$7.99/月是 recurring 价，但配置、带宽口径、IPv4 数量与退款政策仍需回商家页确认；国内条目多为最低配或首年价，续费价通常不同。需要实名、绑卡或预充的，先看清条款再动手；本站不代购、不代注册。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">观察（12:26 新增，不进「值得」但可留档）</h3>

<p><strong>IT之家 12-06 早间（媒体转述）</strong>：<a href="https://www.ithome.com/1/037/648.htm">彭博社称「目前尚未听说 TGA 2026 有令人震惊的重磅惊喜」</a>、<a href="https://www.ithome.com/1/037/605.htm">特朗普称台积电将在美国生产全球首颗 1.4 纳米芯片</a>、<a href="https://www.ithome.com/1/037/596.htm">因收到合规通知，「B 站空降助手」开源浏览器扩展宣布下架</a>、<a href="https://www.ithome.com/1/037/614.htm">字节跳动朱文佳：未来国产卡可能为大规模 AI 训练提供关键支撑</a>、<a href="https://www.ithome.com/1/037/607.htm">咪咕音乐公布「咕得国风音乐模型」</a>、<a href="https://www.ithome.com/1/037/611.htm">字节 PICO Space Pro 头显按零售价开启预售，15,999 元起</a>。另有 <a href="https://www.ithome.com/1/037/599.htm">「Anthropic 数学家借助 Claude 攻克黎曼猜想」</a>一条，标题极强、正文未见论文与同行评议，<strong>按媒体转述处理，不当成事实</strong>。</p>
<p><strong>币圈媒体面</strong>：PANews 11:46 称 <a href="https://www.panewslab.com/zh/articles/01a24975-b2af-71a6-8ff0-dc2d3b1f1b17">币安计划在未来几天内分批将 BTC 转移至新的冷钱包地址</a>；另有 <a href="https://www.panewslab.com/zh/articles/01a24938-a93c-7358-b3df-554f28c812a1">过去 3 天 216 个矿工钱包在沉寂近 17 年后被激活</a>、<a href="https://www.panewslab.com/zh/articles/01a248f9-fa92-73fa-a6de-5bd2a0793007">a16z Frontier 称无需恐慌密码学风险、普通人及时更新系统即可</a>。The Block 12-05 还有 <a href="https://www.theblock.co/news/ecosystems/2026-12-05-openai-anthropic-say-their-ai-models-found-weaknesses-in-internet-cryptography-as-binance-river-move-coins-450786">OpenAI / Anthropic 密码学发现的媒体转述</a>。以上均为媒体口径，未逐条回到交易所公告或项目方原文核实，只作观察。</p>
<p><strong>Product Hunt 12:25 榜（仅名称）</strong>：Automono、Backup Atlas、Deskora、Wispr Flow Canto-2、Naksa、DockDoor Pro、CybeDefend Open Source、ROOTKey MCP、Notion Notetaker、Toat、SHOTCOUNT。feed 只给名称与链接，未逐个打开产品页核实。<strong>App Store 中国区免费榜本轮未取到</strong>（appstore 源连接失败），不拿旧榜单充数。</p>

<h3 style="margin:26px 0 8px;font-size:17px;color:#1f2329;">源健康度（12:20–12:26）</h3>

<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:7px 8px 7px 0;width:14%;">组</th><th style="padding:7px 8px 7px 0;width:50%;">成功</th><th style="padding:7px 0;">失败 / 异常</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 99 条：hackernews 25、lobsters 18、github-trending 14、ithome 25、producthunt 15、ruanyifeng 2</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（SSL / 连接失败）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;"><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">4 源 / 22 条：steam 10、idcspy 8、epic 2、lowendbox 2；appinn 空结果 1</td><td style="padding:7px 0;color:#c0392b;">appstore（SSL / 连接失败，iOS 限免未取）</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">3 源 / 28 条：theblock 12、panews 15、fng 1；另 Gate.io 行情快照 1 组（不在原 25 源清单，单列）</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cmc、ethblog、creleases、coindesk（SSL / 连接失败或空响应）；cgmarkets（请求超时）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>149 = 99 + 22 + 28</code>；取数窗口 2026-12-06 12:20–12:26（北京时间）。25 源中成功 13 路、空 1 路（appinn）、失败 11 路。<code>hackernews</code> 经 Algolia <code>front_page</code> 取得；<code>github-trending</code> 计前 14 个仓库；<code>steam</code> 只计 <code>specials</code> 的 10 条；<code>epic</code> 计 <code>freeGamesPromotions</code> 的 2 条有效条目。失败源与条目数不计入 <code>fetched</code>。</p>
<p><strong>形态判断</strong>：失败仍集中在同一类境外 HTTPS 接口，报错形态为 SSL 握手失败、连接超时或空响应，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。<code>panews</code> 本轮恢复，返回 15 条并已计入；<code>cgmarkets</code> 请求超时，未取到行情榜单，行情改用 Gate.io 单源并标注时点。</p>
<p><strong>发布落点</strong>：本地存档 <code>$INFO_HOME/daily/2026-12-06.md</code>；GitHub Pages <code>_posts/2026-12-06-info-radar.md</code>｜permalink <a href="https://oxygc.github.io/posts/info-radar-2026-12-06/">https://oxygc.github.io/posts/info-radar-2026-12-06/</a>（今日已上线；本次更新提交后由 <code>pages-deploy.yml</code> 重建，上线三判据与回读结果见本次任务通知）。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、存档、Pages 三段按当前进度推进；Pages 构建结果以 Actions 为准）；模型 <code>DeepSeek-V4.1-Flash</code>；本次会话的 token 与积分没有读取到平台的精确回传值，文中不编造具体数字，最终以平台账单为准。技能来源：本轮通过 GitHub 连接器读取 <code>OxYGC/skills-manager-backup</code> 仓库的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。本篇是 2026-12-06 的第二次运行，按「一天一份」规则只更新这一篇，不新开文件。</p>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-06 12:20–12:26 的接口实际返回与原文核对，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，本轮为 Gate.io 单源，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。密码学部分的结论只依据 Anthropic / OpenAI 12-05 联合声明与可核的 OpenSSH commit，当前没有公开证据表明 RSA / ECC 已被实际破解。</p>
