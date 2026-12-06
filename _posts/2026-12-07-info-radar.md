---
title: "资讯雷达 2026-12-07｜Epic 限免最后 4 天；Steam 四款 12-08 02:00 收；BTC 70,421、恐慌 8；PQC 继续发酵"
author: OxYGC
date: 2026-12-07 00:19:00 +0800
last_modified_at: 2026-12-07 00:19:00 +0800
permalink: /posts/info-radar-2026-12-07/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, Steam特卖, 比特币, PQC, GitHub趋势, AI动态]
description: "2026-12-07 00:07–00:19（北京时间）首跑：25 源脚本成功 12、空 1、失败 12，保留 119 条；另用平台抓取补回 Steam、Gate.io 行情与 GitHub Releases。Epic《Strange Antiquities》0 元到 12-11 00:00；Steam RDR2 ¥69.75、GTA V 增强版 ¥98.56 等四款 12-08 02:00 收；BTC 70,421.2（24h -1.06%）、ETH 1,402.37（-11.44%）、BNB 543（-4.41%）、SOL 62.18（+15.06%），恐惧贪婪 8（Extreme Fear）。"
---

这一轮是 2026-12-07 当天的首跑，取数窗口 00:07–00:19（北京时间）。按「一天一份」的规矩，今天只落这一个文件；后续若有增补，改这一篇而不新开。先说结论：**最急的是 Steam 年末档**——RDR2、GTA V 增强版、双影奇境、007 初露锋芒四款都在 **12-08 02:00** 收；**Epic 周免《Strange Antiquities》仍是 0 元**，到 **12-11 00:00**，只剩 4 天。行情侧，Gate.io 00:19 快照：**BTC 70,421.2（24h -1.06%，区间 68,787.0–71,611.9）**，**ETH 1,402.37（-11.44%）**，**BNB 543（-4.41%）**，**SOL 62.18（+15.06%）**；alternative.me 恐惧贪婪指数 **8（Extreme Fear）**。开发侧的主线仍是 PQC 与本地模型：Anthropic/OpenAI 联合声明在 HN 拿到 1,191 分，OpenSSH 新增 composite ML-DSA 87 / ECDSA p384，GitHub Trending 上 Strata、openui、omlx 继续靠前。

需要如实说明本轮取数：**25 个来源里脚本成功 12 路、空结果 1 路、失败 12 路，`fetched=160 fresh=119`**。失败集中在境外 HTTPS 接口（V2EX、Hugging Face、Steam、Binance、Coinbase/Kraken Status、CoinGecko、CMC、Ethereum Blog、GitHub Releases、CoinDesk、Telegram 预览），报错形态为 SSL 握手失败、连接超时或空响应；**Steam 特卖、Gate.io 行情与 go-ethereum Releases 这三块另用平台抓取补回**，会在对应条目里标时点。没有取到的源就不写数，不拿昨天的值充今天。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-08 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%；《GTA V 增强版》-56%；《双影奇境》-40%；《007 初露锋芒》-50%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80 / ¥149.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收</td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），最后 4 天</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-11 09:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》-70%；《往日之影》-40%</td>
<td style="padding:9px 8px 9px 0;">¥89.40 / ¥89.40</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">需要自查</td>
<td style="padding:9px 8px 9px 0;">用过 RSA / ECC 的对外服务：盘点算法、确认 OpenSSH / TLS 版本；关注以太坊基金会 BN254 安全提示</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;">见下方「值得看」与「观察」</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-07 00:08–00:19 的接口回读：Steam 走 <code>featuredcategories</code>，Epic 走 <code>freeGamesPromotions</code>，<code>endDate</code> 为 UTC，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（4）

<details open>
<summary><strong>Epic 周免：Strange Antiquities 0 元，原价 ¥56</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">12-11 00:00 收</span></summary>
<p>Epic 官方 <code>freeGamesPromotions</code> 00:08 回读：<a href="https://store.epicgames.com/zh-CN/p/strange-antiquities-e37660">《Strange Antiquities》</a>当前 <code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，促销区间 <code>2026-12-03T16:00Z → 2026-12-10T16:00Z</code>，即北京时间 <strong>12-04 00:00 至 12-11 00:00</strong>，领取后永久入库，只剩最后 4 天。折扣区<a href="https://store.epicgames.com/zh-CN/p/terrascape-2b12b1">《TerraScape》</a>现价 ¥53.00 → <strong>¥37.10</strong>，到 <strong>12-22 00:00</strong>（这是折扣，不是限免）。</p>
<p>接口本轮只返回这两条有效条目，没有可用的「下周预告」字段。领取前确认账号区域与商店币种；Epic 的免费游戏错过不能补领。</p>
<p><strong>怎么读</strong>：本周免费只有《Strange Antiquities》一款，领取窗口还剩 4 天；《TerraScape》是折扣不是限免。本站只报道与核实，领取由你自己完成。</p>
</details>

<details open>
<summary><strong>Steam 年末档：RDR2 ¥69.75、GTA V 增强版 ¥98.56，四款 12-08 02:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥49.50 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-08 02:00</span></summary>
<p>00:18 的官方 <code>featuredcategories?cc=cn&amp;l=zh</code> 回读，<code>specials</code> 共 9 条；截止时间取自各条目的 <code>discount_expiration</code>，已换算为北京时间：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Red Dead Redemption 2</td><td>¥279.00 → <strong>¥69.75</strong></td><td>-75%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>Grand Theft Auto V 增强版</td><td>¥224.00 → <strong>¥98.56</strong></td><td>-56%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>双影奇境</td><td>¥198.00 → <strong>¥118.80</strong></td><td>-40%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>007 初露锋芒</td><td>¥298.00 → <strong>¥149.00</strong></td><td>-50%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>赛博朋克 2077</td><td>¥298.00 → <strong>¥89.40</strong></td><td>-70%</td><td>12-11 09:00</td></tr>
<tr><td>赛博朋克 2077：往日之影</td><td>¥149.00 → <strong>¥89.40</strong></td><td>-40%</td><td>12-11 09:00</td></tr>
<tr><td>Resident Evil Requiem</td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td>HUNGER</td><td>¥168.00 → <strong>¥151.20</strong></td><td>-10%</td><td>12-18 02:00</td></tr>
<tr><td>Hela：鼠鼠奇旅</td><td>¥88.00 → <strong>¥74.80</strong></td><td>-15%</td><td>12-16 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：最急的是 12-08 02:00 这一档——《RDR2》《GTA V 增强版》《双影奇境》《007 初露锋芒》都在里面，想赶这班就别按「到周末」理解。绝对价格最低是《RDR2》¥69.75，但它是常年打折，不是新史低；《生化危机：安魂曲》与《HUNGER》到 12-18 才收，不必今天下单。折扣价不等于历史最低，买前回商店页确认版本与 DLC。</p>
</details>

<details open>
<summary><strong>GitHub Trending：本地模型与生成式 UI 领跑，Strata 53,138★、openui 18,926★</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>本轮抓取 GitHub Trending（daily），按总星标排序的代表仓库：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th style="text-align:left;">总星标</th><th style="text-align:left;">说明</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/Niko1221/Strata">Niko1221/Strata</a></td><td>53,138</td><td>消费级硬件上一键跑大模型</td></tr>
<tr><td><a href="https://github.com/thesysdev/openui">thesysdev/openui</a></td><td>18,926</td><td>生成式 UI 的开放标准</td></tr>
<tr><td><a href="https://github.com/jundot/omlx">jundot/omlx</a></td><td>24,659</td><td>Apple Silicon 上的 LLM 推理服务</td></tr>
<tr><td><a href="https://github.com/debpalash/VoiceStudio">debpalash/VoiceStudio</a></td><td>124,091</td><td>完全本地的 ElevenLabs 替代</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></td><td>81,525</td><td>本地训练 / 运行 LLM 与扩散模型</td></tr>
<tr><td><a href="https://github.com/Infisical/infisical">Infisical/infisical</a></td><td>32,387</td><td>密钥 / 证书 / 访问管理平台</td></tr>
<tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td>61,232</td><td>给编码 Agent 用的 Chrome DevTools</td></tr>
<tr><td><a href="https://github.com/bitcoin/bitcoin">bitcoin/bitcoin</a></td><td>91,532</td><td>Bitcoin Core</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：趋势这一栏反映的是「注意力」不是「质量」。本地模型、生成式 UI 与 Agent 工具仍是主线；装第三方 Skill / MCP 前先看发布者、提交历史与脚本行为，尤其注意有没有意料之外的出站请求。红队 / 漏洞挖掘类工具请只在授权范围内使用。</p>
</details>

<details open>
<summary><strong>PQC 继续发酵：联合声明 1,191 分，OpenSSH 新增 composite ML-DSA 87 / ECDSA p384</strong> ｜ <span style="color:#c0392b;font-weight:700;">PQC</span> ｜ <span style="color:#6b7280;">工程 / 安全</span></summary>
<p>HN 今日前排仍是密码学：<a href="https://www.anthropic.com/news/joint-statement-cryptography">Anthropic / OpenAI 联合声明</a>（1,191 分 / 783 评）继续居首；<a href="https://www.int08h.com/post/how-cooked-are-your-keys/">《Yes, P-256 is probably cooked》</a>（377 分 / 205 评）；<a href="https://github.com/openssh/openssh-portable/commit/fc6f265302adcbf88c5b4273e9cc9f4e5f81ab94">OpenSSH 新增 composite ML-DSA 87 / ECDSA p384</a>（318 分 / 92 评）；Lobsters 侧 <a href="https://00f.net/2026/12/04/minisign2/">Minisign 2</a> 也已发布（58 赞 / 9 评）。</p>
<p><strong>怎么读 / 自查</strong>：能确认的只有「两家自己说发现了底层数学弱点、正在加速迁移」，不能推出「RSA / ECC 已被实际攻破」。可执行动作仍然具体：盘点对外服务与代码签名用的算法清单；确认 OpenSSH、OpenSSL、浏览器与 CDN 版本；能开混合密钥交换就先开（如 <code>X25519MLKEM768</code>）；把 P-256 证书与旧 TLS 配置排进迁移计划；不要把 HN 标题或社交媒体上的「P-256 已破」当成已发生事实。另需关注 PANews 转述的「以太坊基金会警告 BN254 曲线已不安全」，该条未见原文，已放观察。</p>
</details>

## 观察（6 组）、币圈与这一轮的方法

<details open>
<summary><strong>行情快照：BTC 70,421.2、ETH 1,402.37、BNB 543、SOL 62.18，恐慌 8</strong></summary>
<p>Gate.io 00:19（北京时间）现货快照：<strong>BTC/USDT 70,421.2</strong>（24h <strong>-1.06%</strong>，滚动区间 <strong>68,787.0–71,611.9</strong>），<strong>ETH/USDT 1,402.37</strong>（-11.44%，1,325.4–1,597.48），<strong>BNB/USDT 543</strong>（-4.41%，537.2–574.4），<strong>SOL/USDT 62.18</strong>（+15.06%，53.78–62.19）。alternative.me 恐惧贪婪指数最新一期 <strong>8（Extreme Fear）</strong>。</p>
<p><strong>怎么读</strong>：这是 00:19 的单源行情快照，不是交易建议。滚动 24h 高低点会随时间移动；本轮与昨日稿件不是同一时点与连续口径，不做趋势外推。若你在看杠杆或稳定币敞口，请以交易所标记价格、资金费率与爆仓数据为准，别用单一现货价做风控。</p>
</details>

<details>
<summary>币圈媒体面：币安冷钱包迁移、早期 BTC 移动、Kraken 获 OCC 有条件批准、BN254 警告</summary>
<p><strong>TheBlock（5 条）</strong>：<a href="https://www.theblock.co/news/ecosystems/2026-12-05-openai-anthropic-say-their-ai-models-found-weaknesses-in-internet-cryptography-as-binance-river-move-coins-450786">OpenAI / Anthropic 称其 AI 模型发现互联网密码学弱点，币安与 River 转移币</a>；<a href="https://www.theblock.co/news/ecosystems/2026-12-05-414-million-of-the-earliest-bitcoin-ever-mined-started-moving-for-the-first-time-this-week-450781">约 4.14 亿美元最早挖出的 BTC 本周首次移动</a>；<a href="https://www.theblock.co/news/business/2026-12-05-kraken-parent-payward-wins-conditional-occ-approval-for-national-trust-bank-450777">Kraken 母公司 Payward 获 OCC 有条件批准</a>；<a href="https://www.theblock.co/newsletters/the-daily/2026-12-04-stanchart-bitcoin-price-targets-metaplanet-btc-more-c">渣打下调 BTC 目标价、Metaplanet 可能卖出 3.2 亿美元 BTC</a>；<a href="https://www.theblock.co/news/business/2026-12-04-trump-media-25-million-margin-call-blockchain-com-bitcoin-loan">Trump Media 向 Blockchain.com 补 2,500 万美元保证金</a>。</p>
<p><strong>PANews（15 条，节选）</strong>：<a href="https://www.panewslab.com/zh/articles/01a24bc5-8b2c-7306-9aa1-693901a0264e">币安再向预公布的新冷钱包地址转入三笔合计 129,581.89 枚 BTC，约合 59.64 亿美元</a>；<a href="https://www.panewslab.com/zh/articles/01a24bb6-4e38-70e1-9811-7d7ebf41ef91">币安转入 37,926.98 枚 BTC，约合 17.45 亿美元</a>；<a href="https://www.panewslab.com/zh/articles/01a24c0c-2ed5-71b5-abdd-8bc8a6bf54a3">12 月 6 日午后至少 1,850 枚中本聪时代 BTC 发生转移</a>；<a href="https://www.panewslab.com/zh/articles/01a24bf9-edcc-743e-9bf3-a1e4259a891b">过去 24 小时全网合约爆仓 6.41 亿美元，主爆空单</a>；<a href="https://www.panewslab.com/zh/articles/01a24bb4-b8b2-70fc-999c-1406b64e7761">以太坊基金会警告 BN254 曲线已不安全，建议 Tornado Cash 用户提取资金</a>；<a href="https://www.panewslab.com/zh/articles/01a24b9a-6dba-7486-b8ba-21089abbaba1">River 完成 32,231 枚 BTC 冷钱包迁移，价值约 14 亿美元</a>；<a href="https://www.panewslab.com/zh/articles/01a24bd7-bb25-7499-b417-2d0a5cb05725">3.5 亿枚 USDC 从 Aave 转至 Poloniex</a>。</p>
<p><strong>怎么读</strong>：以上均为媒体转述，未逐条回到交易所公告或项目方原文核实。「BN254 曲线已不安全」这一条影响面最大，但本条只有 PANews 转述，**未见以太坊基金会原文**，先按观察处理；用过相关合约的用户请以官方公告为准。行情、爆仓与冷钱包迁移是状态描述，不构成买卖建议。</p>
</details>

<details>
<summary>IT之家当日要闻（节选）</summary>
<table>
<thead><tr><th style="text-align:left;">标题</th><th style="text-align:left;">要点</th></tr></thead>
<tbody>
<tr><td>古尔曼：苹果正内部讨论为 AI 助手打造应用商店</td><td>媒体转述，未见苹果官方确认</td></tr>
<tr><td>古尔曼：苹果 2027 年初优先更新平价产品线</td><td>iPhone 18、MacBook Air、MacBook Neo 等在列</td></tr>
<tr><td>纳斯达克与 NYSE Arca 启动 23 小时交易模式</td><td>近乎全天候开放，属交易所官方动作</td></tr>
<tr><td>中国选手张云翼夺得 2026 微软 Excel 世界锦标赛冠军</td><td>2 万美元奖金</td></tr>
<tr><td>韩国将向大学生提供生成式 AI 付费服务免费使用权</td><td>教育部拟投入 199.6 亿韩元补贴，属政策转述</td></tr>
<tr><td>「微信支付有优惠」小程序关闭时间延期至 2027-02-28</td><td>官方口径，金币兑换窗口延长</td></tr>
<tr><td>安克在欧洲败诉飞利浦：涉及无线充电「握手」专利</td><td>涉案产品被勒令停售</td></tr>
<tr><td>《塔罗斯的法则 3》2027-03-11 发售</td><td>登陆 Steam、PS5、Xbox</td></tr>
<tr><td>消息称《生化危机：代号维罗妮卡》重制版推迟至 2027 年 8–11 月</td><td>爆料口径，未官宣</td></tr>
<tr><td>《GTA 6》发售后，Steam 11 月营收首次同比下降</td><td>Alinea Analytics 数据，第三方统计</td></tr>
</tbody></table>
<p>来源：IT之家 RSS，2026-12-06 12:56–16:02（GMT）更新，折合北京时间 12-06 20:56 至 12-07 00:02。除交易所、微信支付等官方口径外，其余按媒体转述处理。</p>
</details>

<details>
<summary>HN 与 Lobsters 其余条目（按分数排序，未逐条深挖）</summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>Joint statement from Anthropic and OpenAI on recent advances in cryptography</td><td>1,191 / 783</td><td>今日头条，PQC 主线</td></tr>
<tr><td>Mistral Vibe: The coding agent for chonky codebases</td><td>458 / 154</td><td>Mistral 新编码 Agent</td></tr>
<tr><td>The bitter lesson for agent memory</td><td>436 / 141</td><td>Agent 记忆的工程反思</td></tr>
<tr><td>OpenBridge, a modern standard for industrial UIs</td><td>404 / 97</td><td>工业 UI 标准</td></tr>
<tr><td>The need for at least a third mobile OS option</td><td>369 / 306</td><td>移动 OS 生态讨论</td></tr>
<tr><td>MAI Transcribe 2.5: The new frontier of speech recognition</td><td>330 / 108</td><td>微软语音识别更新</td></tr>
<tr><td>I gave Claude a $100 drone and some instructions</td><td>280 / 110</td><td>Agent 实操，注意授权边界</td></tr>
<tr><td>Gaia unveils two-billion-star map of our galaxy and beyond</td><td>263 / 98</td><td>ESA 天文数据发布</td></tr>
<tr><td>Local models are good enough now</td><td>223 / 151</td><td>本地模型可用性讨论</td></tr>
<tr><td>Intel confirms Hyper-Threading flaw in several CPUs</td><td>210 / 103</td><td>硬件安全，未回 Intel 原文核实</td></tr>
</tbody></table>
<p>Lobsters 靠前：<a href="https://blog.euhe.eu/posts/second-hand-router-backdoor/">My second-hand 5G router came with a Tailscale backdoor named after me</a>（97 / 33）、<a href="https://00f.net/2026/12/04/minisign2/">Minisign 2 is here</a>（58 / 9）、<a href="https://fzakaria.com/2026/12/04/software-purpose-built-for-nix">Software purpose built for Nix</a>（47 / 12）、<a href="https://youtu.be/0eosFpn0ywo">Snapshot tests in Gleam</a>（33 / 0）、<a href="https://rodrigodd.github.io/2026/12/05/rust-embedded-from-scratch.html">Embedded Rust from Scratch</a>（22 / 3）。这些今天不构成「立刻行动」的信息，只做登记。来源：HN Algolia <code>front_page</code> 与 Lobsters <code>hottest.json</code>。</p>
</details>

<details>
<summary>产品、主机优惠与周刊</summary>
<p><strong>Product Hunt 榜（仅名称）</strong>：SixWings、HeyDock、TixSight、musicrank、Qwen4-35B-A3B、Where Did I Go? Travel Recap、Spelly、Taonest、the kluc、2026 Year in Code、HideTheRest、Spyfolio、Mira、Rex by Superlogical、Human Required。feed 只给名称与链接，未逐个打开产品页核实。</p>
<p><strong>LowEndBox</strong>：<a href="https://lowendbox.com/blog/notion-free-tier-crybabies-are-losing-their-minds/">《Notion Free-Tier Crybabies are Losing Their Minds》</a>（评论）、<a href="https://lowendbox.com/blog/the-resilience-ladder-backups-snapshots-dr-shared-storage-ha-and-when-eac">《The Resilience Ladder: Backups, Snapshots, DR, Shared Storage, HA》</a>（方法论，非促销）。本轮没有新的可核价 VPS 促销。</p>
<p><strong>IDCSpy</strong>：<a href="https://www.idcspy.com/171380.html">Hostinger VPS 搭建自建临时邮箱教程</a>、<a href="https://www.idcspy.com/171370.html">AdsPower 云浏览器使用指南</a>。均为教程，不是优惠价。</p>
<p><strong>阮一峰</strong>：最新一期是<a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">《科技爱好者周刊（第 422 期）：Anthropic 员工如何看待 AI》</a>，12-06 更新。</p>
<p><strong>怎么读</strong>：主机与产品栏目的价格通常对应最低配、限区域或首年价，续费价、带宽口径、IPv4 数量与退款政策才是决定成本的部分；需要实名、绑卡或预充的，先看清条款再动手。本站不代购、不代注册。</p>
</details>

<details>
<summary>这一轮怎么跑的：源健康度、口径与边界</summary>
<table>
<thead><tr><th style="text-align:left;">组</th><th style="text-align:left;">成功</th><th style="text-align:left;">失败 / 异常</th></tr></thead>
<tbody>
<tr><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 92 条：hackernews 21、lobsters 18、github-trending 12、ithome 25、producthunt 15、ruanyifeng 1</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（SSL / 连接失败）</td></tr>
<tr><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">3 源 / 6 条：epic 2、lowendbox 2、idcspy 2；appinn 空结果 1</td><td style="padding:7px 0;color:#c0392b;">steam、appstore（连接失败；Steam 已用平台抓取补回）</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">3 源 / 21 条：fng 1、theblock 5、panews 15</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cgmarkets、cmc、ethblog、creleases、coindesk（SSL / 连接失败或空响应；行情已用 Gate.io 补回）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>119 = 92 + 6 + 21</code>；脚本 SUMMARY <code>fetched=160 fresh=119 sources=25 errors=12</code>。取数窗口 2026-12-07 00:07–00:19（北京时间）。<code>hackernews</code> 经 Algolia <code>front_page</code> 取得；<code>github-trending</code> 计 12 个仓库；<code>steam</code> 与 <code>Gate.io</code>、<code>GitHub Releases</code> 为平台抓取补回，不计入 25 源统计。</p>
<p><strong>形态判断</strong>：失败集中在同一类境外 HTTPS 接口，报错形态为 SSL 握手失败、连接超时或空响应，不是站点改版或 4xx，按共享出口的通道限制处理，不据此判断这些站点本身不可用。</p>
<p><strong>口径与边界</strong>：四步口径不变——取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>
<p><strong>运行与计量</strong>：状态「成功」；模型 <code>DeepSeek-V4.1-Flash</code>；本次任务会话的 token 与积分没有读取到平台的精确回传值，文中不编造具体数字，最终以平台账单为准。技能来源：通过 GitHub 仓库读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成（当前环境未挂载名为 GitHub 的 MCP 连接器）。本篇是 2026-12-07 的首次运行，按「一天一份」规则落盘。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-07 00:08–00:19 的接口实际返回，价格随时可能变动，领取与下单前请以官方页面为准。行情只作时刻快照，本轮为 Gate.io 单源，不构成任何投资建议；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。密码学部分以 Anthropic / OpenAI 联合声明与 OpenSSH commit 为准，当前没有公开证据表明 RSA / ECC 已被实际破解；以太坊基金会 BN254 警告仅有媒体转述，未见原文。</p>
