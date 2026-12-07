---
title: "资讯雷达 2026-12-07｜午间复跑：Epic 限免剩 3 天；Steam 四款 12-08 02:00 收；恐慌 6"
author: OxYGC
date: 2026-12-07 00:19:00 +0800
last_modified_at: 2026-12-07 12:18:00 +0800
permalink: /posts/info-radar-2026-12-07/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, Steam特卖, 比特币, PQC, GitHub趋势, AI动态]
description: "2026-12-07 12:04–12:15 午间复跑并更新本篇：25 源脚本成功 13、空 1、失败 11，保留 140 条；Epic《Strange Antiquities》0 元到 12-11 00:00；Steam RDR2 ¥69.75、GTA V 增强版 ¥98.56、双影奇境 ¥118.80 等 12-08 02:00 收；恐惧贪婪 6（Extreme Fear）；PQC 讨论继续。"
---

这是 2026-12-07 的午间复跑，取数窗口 12:04–12:15（北京时间）。按「一天一份」的规矩，今天仍然只有这一个文件，本轮是在早上 00:19 首跑的基础上更新，不新开一篇。结果先说清楚：**Epic《Strange Antiquities》仍是 0 元，12-11 00:00 截止，只剩约 3 天半**；**Steam 年末档最急的一批——RDR2、GTA V 增强版、双影奇境——都在 12-08 02:00 收，距现在约 14 小时**；**恐惧贪婪指数从早上的 8 降到 6，仍在 Extreme Fear**。

需要如实交代取数：**25 个来源脚本成功 13 路、空结果 1 路、失败 11 路，`fetched=170 fresh=140`**。失败集中在境外 HTTPS 接口（appstore、binance、exstatus、coingecko、cgmarkets、cmc、ethblog、creleases、coindesk、hf、v2ex），当前环境没有可用的本地代理，报错形态是连接超时或 `000`；**Epic、Steam、HN、Lobsters、GitHub Trending、IT之家、IDCSpy、PANews、TheBlock 等 13 路正常**。行情源本轮全部失败，所以币圈行情沿用早上 00:19 的 Gate.io 快照并标明时点，不拿旧数字冒充午间价。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-08 02:00 收<br><span style="font-weight:400;font-size:12px;">约剩 14 小时</span></td>
<td style="padding:9px 8px 9px 0;">Steam《RDR2》-75%；《GTA V 增强版》-56%；《双影奇境》-40%</td>
<td style="padding:9px 8px 9px 0;">¥69.75 / ¥98.56 / ¥118.80</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-10 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《SILENT HILL 2 &amp; SILENT HILL f 双作包》-65%；《SILENT HILL f》-72%</td>
<td style="padding:9px 8px 9px 0;">¥156.80 / ¥83.44</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收<br><span style="font-weight:400;font-size:12px;">约剩 3 天半</span></td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），领取后永久入库</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">需要自查</td>
<td style="padding:9px 8px 9px 0;">PQC / 椭圆曲线讨论继续升温；阿里云 AgentLoop 记忆库与优化任务今起按 AI Credits 收费（IT之家转述，建议回阿里云控制台核对账单口径）</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;"><a href="https://www.ithome.com/">IT之家</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-07 12:04–12:15 的接口回读：Steam 走 <code>featuredcategories</code>，Epic 走 <code>freeGamesPromotions</code>；接口时间字段按 UTC 处理，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（3）

<details open>
<summary><strong>Epic 周免：Strange Antiquities 0 元，原价 ¥56，12-11 00:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">剩约 3 天半</span></summary>
<p>12:12 回读 Epic 官方 <code>freeGamesPromotions?locale=zh-CN&amp;country=CN</code>：<a href="https://store.epicgames.com/zh-CN/p/strange-antiquities-e37660">《Strange Antiquities》</a><code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，领取截止 <code>2026-12-10T16:00Z</code>，即北京时间 <strong>12-11 00:00</strong>，领取后永久入库。</p>
<p>同接口里的<a href="https://store.epicgames.com/zh-CN/p/terrascape-2b12b1">《TerraScape》</a>不是限免：现价 ¥53.00 → <strong>¥37.10</strong>，截止 <strong>12-22 00:00</strong>，是折扣。别把两条混成「本周两款免费」。</p>
<p><strong>怎么读</strong>：这周免费只有《Strange Antiquities》一款；领取前确认账号区域与商店币种，Epic 免费游戏错过不能补领。核实于 12-07 12:12。</p>
</details>

<details open>
<summary><strong>Steam 年末档：RDR2 ¥69.75、GTA V 增强版 ¥98.56，三款 12-08 02:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥29.75 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-08 02:00</span></summary>
<p>12:10 的官方 <code>featuredcategories?cc=cn&amp;l=schinese</code> 回读，<code>specials</code> 共 10 条；截止时间取自各条目的 <code>discount_expiration</code>，按 UTC 换算为北京时间：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Red Dead Redemption 2</td><td>¥279.00 → <strong>¥69.75</strong></td><td>-75%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>Grand Theft Auto V 增强版</td><td>¥224.00 → <strong>¥98.56</strong></td><td>-56%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>双影奇境</td><td>¥198.00 → <strong>¥118.80</strong></td><td>-40%</td><td style="color:#c0392b;">12-08 02:00</td></tr>
<tr><td>SILENT HILL 2 &amp; SILENT HILL f 双作包</td><td>¥448.00 → <strong>¥156.80</strong></td><td>-65%</td><td style="color:#c0392b;">12-10 02:00</td></tr>
<tr><td>SILENT HILL f</td><td>¥298.00 → <strong>¥83.44</strong></td><td>-72%</td><td style="color:#c0392b;">12-10 02:00</td></tr>
<tr><td>赛博朋克 2077</td><td>¥298.00 → <strong>¥89.40</strong></td><td>-70%</td><td>12-11 09:00</td></tr>
<tr><td>赛博朋克 2077：往日之影</td><td>¥149.00 → <strong>¥89.40</strong></td><td>-40%</td><td>12-11 09:00</td></tr>
<tr><td>Queen’s Domain 女王魔域</td><td>¥70.00 → <strong>¥56.00</strong></td><td>-20%</td><td>12-17 02:00</td></tr>
<tr><td>Resident Evil Requiem</td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td>浣熊模拟器 / Dumpster Gang</td><td>¥35.00 → <strong>¥29.75</strong></td><td>-15%</td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：最急的是 12-08 02:00 这一档，约 14 小时后收；《RDR2》¥69.75 是绝对低价，但常年打折，不是新史低；《SILENT HILL f》单作 -72% 比双作包更适合只要本体的。折扣价不等于历史最低，买前回商店页确认版本与 DLC。核实于 12-07 12:10。</p>
</details>

<details open>
<summary><strong>GitHub Trending：本地推理仍是主线，Strata 54,415★、unsloth 81,747★、openui 19,527★</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>12:08 抓取 GitHub Trending（daily），按当天榜单顺序的代表仓库：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th style="text-align:left;">总星标</th><th style="text-align:left;">说明</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/Niko1221/Strata">Niko1221/Strata</a></td><td>54,415</td><td>消费级硬件上一键跑大模型</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></td><td>81,747</td><td>本地运行 / 训练 LLM 与扩散模型的 UI</td></tr>
<tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td>61,415</td><td>给编码 Agent 用的 Chrome DevTools</td></tr>
<tr><td><a href="https://github.com/jundot/omlx">jundot/omlx</a></td><td>24,809</td><td>Apple Silicon 上的 LLM 推理服务</td></tr>
<tr><td><a href="https://github.com/thesysdev/openui">thesysdev/openui</a></td><td>19,527</td><td>生成式 UI 的开放标准</td></tr>
<tr><td><a href="https://github.com/jesdga95/basalt">jesdga95/basalt</a></td><td>3,527</td><td>面向 NVIDIA Blackwell 的本地推理引擎</td></tr>
<tr><td><a href="https://github.com/Infisical/infisical">Infisical/infisical</a></td><td>32,668</td><td>密钥 / 证书 / 访问管理平台</td></tr>
<tr><td><a href="https://github.com/bitcoin/bitcoin">bitcoin/bitcoin</a></td><td>91,787</td><td>Bitcoin Core</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：趋势反映注意力，不是质量。本地模型、生成式 UI 与 Agent 工具仍是主线；装第三方 Skill / MCP 前先看发布者、提交历史与脚本行为，尤其注意有没有意外的出站请求。红队工具（如 Decepticon）只在授权范围内使用。核实于 12-07 12:08。</p>
</details>

## 观察（5 组）、币圈与这一轮的方法

<details open>
<summary><strong>行情与情绪：BTC 70,421.2（00:19 快照），恐惧贪婪 6（12:04）</strong></summary>
<p>午间这轮 <code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>binance</code>、<code>exstatus</code> 全部失败（境外接口连接超时），所以行情只能沿用早上 00:19 的 Gate.io 现货快照：<strong>BTC/USDT 70,421.2</strong>（24h -1.06%，区间 68,787.0–71,611.9）、<strong>ETH/USDT 1,402.37</strong>（-11.44%）、<strong>BNB/USDT 543</strong>（-4.41%）、<strong>SOL/USDT 62.18</strong>（+15.06%）。这是 00:19 的数，不是午间价，写在这里只为保留当天上下文。</p>
<p>alternative.me 恐惧贪婪指数 12:04 读到 <strong>6（Extreme Fear）</strong>，比早上 00:19 的 8 又低了两点。情绪指数只作语境底数，不构成任何操作建议，也不据此判断方向。</p>
</details>

<details>
<summary><strong>观察表：PQC / 安全、币圈资金流、云服务计费与羊毛线索</strong></summary>
<table>
<thead><tr><th style="text-align:left;">标题</th><th style="text-align:left;">要点与存疑原因</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-06-ethereum-foundation-says-widely-used-cryptography-is-weak-urges-tornado-cash-users-to-withdraw-funds-450811">TheBlock：以太坊基金会称广泛使用的密码学偏弱，敦促 Tornado Cash 用户取回资金</a></td><td>仅媒体转述，未见以太坊基金会一手公告原文；涉及资金动作，不采信标题，先等一手声明</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-06-vitalik-buterin-says-cryptography-behind-ethereums-validators-is-no-longer-comfortably-safe-450816">Vitalik：以太坊验证者背后的密码学「不再舒适地安全」</a></td><td>媒体转述，缺原始出处；与 HN 的椭圆曲线讨论同属 PQC 主线，但不足以推出「已被攻破」</td></tr>
<tr><td><a href="https://www.theblock.co/news/regulation/2026-12-06-nsa-weighs-restrictions-on-ai-powered-cryptography-research-as-google-openai-and-anthropic-pause-work-reuters-450823">NSA 考虑限制 AI 驱动的密码学研究（Reuters 转述）</a></td><td>监管传闻，三家实验室「暂停工作」未获各自官方确认</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a24e8d-a0ad-7550-b369-5042cc9b0908">Aztec 开源 Oxide 安全协议，应对以太坊基金会 BN254 不安全警告</a></td><td>中文媒体转述，BN254 警告原文未核；工程上可关注，不作资产动作依据</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a24e96-2b50-7026-b3c6-9e42ea210be2">比特币现货 ETF 上周净流出 17.99 亿美元，创历史第二高</a></td><td>PANews 转述 ETF 资金流，属背景数据，不构成买卖建议</td></tr>
<tr><td><a href="https://www.panewslab.com/zh/articles/01a24e98-1abd-75fb-b6bb-2a06167774b6">以太坊现货 ETF 上周净流出 3.65 亿美元，连续十周净流出</a></td><td>同上，二手统计口径</td></tr>
<tr><td><a href="https://www.ithome.com/1/037/873.htm">阿里云：AgentLoop 记忆库、经验库及优化任务今起收费，按 AI Credits 计费</a></td><td>IT之家转述；若你在用该功能，回阿里云控制台核对计费项与免费额度，别按旧账单预估</td></tr>
<tr><td><a href="https://www.idcspy.com/171445.html">宝塔面板双 12：0.1 元抢 50 元优惠券，免费领取 AI 点数</a></td><td>IDCSpy 转述，券后价与使用门槛未回官方活动页核实；先看清适用范围</td></tr>
<tr><td><a href="https://www.idcspy.com/171437.html">Sif 双十二：基础会员 66 折，单人版 586 元</a></td><td>同上，属订阅折扣，续费价与功能限制未核</td></tr>
<tr><td><a href="https://www.ithome.com/1/037/921.htm">海盗船承认部分 NAUTILUS II 液冷漏液，已暂停发货</a></td><td>IT之家转述厂商口径；在用同型号的，建议回官方公告核对批次与售后方案</td></tr>
</tbody></table>
<p>以上均未达到「已核实 + 可立即执行」的 ⭐ 门槛，统一留在观察；PQC 与安全事件尤其只认项目方 advisory / 官方博客 / 交易所公告三类一手源，媒体标题不作为事实。</p>
</details>

<details>
<summary><strong>HN、Lobsters 与 IT之家其余条目（登记用）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>LLM UI smells and how to avoid them</td><td>828 / 292</td><td>LLM 产品交互反模式清单</td></tr>
<tr><td>Making open-source models reliable research assistants for mathematicians</td><td>822 / 298</td><td>腾讯 hy 数学研究助手</td></tr>
<tr><td>The bitter lesson for agent memory</td><td>585 / 180</td><td>Agent 记忆的工程反思</td></tr>
<tr><td>How fast can you break an elliptic curve?</td><td>239 / 70</td><td>椭圆曲线破解成本演示，PQC 主线</td></tr>
<tr><td>NSA weighing restrictions on AI-powered cryptography work</td><td>210 / 194</td><td>Reuters 报道，监管未落地</td></tr>
<tr><td>FreeCAD 26.3 released, moving to three releases a year</td><td>—</td><td>开源 CAD 改为每年三版</td></tr>
<tr><td>The Last Human Release of SQLite</td><td>53 赞 / 12 评</td><td>Lobsters 今日较高赞</td></tr>
<tr><td>My second-hand 5G router came with a Tailscale backdoor named after me</td><td>117 赞 / 39 评</td><td>二手路由安全，值得一读</td></tr>
<tr><td>Minisign 2 is here</td><td>69 赞 / 9 评</td><td>签名工具大版本更新</td></tr>
<tr><td>Intel Hyper-Threading bug in multiple Core CPU generations</td><td>13 赞 / 5 评</td><td>未回 Intel 原文核实</td></tr>
</tbody></table>
<p><strong>IT之家 12:04–12:13 更新里值得扫一眼的</strong>：谷歌 DeepMind 开源 Formal Papers（让 AI 给近 500 年数万篇数学论文挑错）；高德地图上线折叠屏 iPhone 分屏导航；华为星跃折叠键盘 1299 元；小米米家冰箱巨能装 Pro 508L 国补后 2799 元；机械革命无界 14X 3994.15 元起。产品价格均为媒体口径，下单前回官方页核对。</p>
<p><strong>Product Hunt 当日榜（仅名称）</strong>：2026 Year in Code、Mira、Nibbu、SixWings、musicrank、TixSight、Spelly、Where Did I Go? Travel Recap、HideTheRest、Human Required、DirectConnect、HeyDock、Qwen4-35B-A3B、Ultramock、Rex by Superlogical。feed 只给名称与链接，未逐个打开产品页核实。</p>
<p><strong>阮一峰</strong>：最新一期是<a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">《科技爱好者周刊（第 422 期）：Anthropic 员工如何看待 AI》</a>，12-06 更新。<strong>LowEndBox</strong> 本轮两篇均为评论/方法论，没有可核价的新 VPS 促销。</p>
</details>

<details>
<summary>这一轮怎么跑的：源健康度、口径与边界</summary>
<table>
<thead><tr><th style="text-align:left;">组</th><th style="text-align:left;">成功</th><th style="text-align:left;">失败 / 异常</th></tr></thead>
<tbody>
<tr><td style="padding:7px 8px 7px 0;">news（8）</td><td style="padding:7px 8px 7px 0;">6 源 / 97 条：hackernews 24、lobsters 20、github-trending 12、ithome 25、producthunt 15、ruanyifeng 1</td><td style="padding:7px 0;color:#c0392b;">v2ex、hf（连接失败）</td></tr>
<tr><td style="padding:7px 8px 7px 0;">deal（6）</td><td style="padding:7px 8px 7px 0;">4 源 / 18 条：epic 2、steam 10、lowendbox 2、idcspy 4；appinn 空结果 1</td><td style="padding:7px 0;color:#c0392b;">appstore（连接失败）</td></tr>
<tr><td style="padding:7px 8px 7px 0;">crypto（11）</td><td style="padding:7px 8px 7px 0;">3 源 / 25 条：fng 1、panews 15、theblock 9</td><td style="padding:7px 0;color:#c0392b;">binance、exstatus、coingecko、cgmarkets、cmc、ethblog、creleases、coindesk（连接失败或空响应）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>140 = 97 + 18 + 25</code>（按 fresh 计：news 97、deal 18、crypto 25）。脚本按单源分别运行后的汇总为 <code>fetched=170 fresh=140 sources=25 errors=11 appinn_empty=1</code>，取数窗口 2026-12-07 12:04–12:15（北京时间）。<code>hackernews</code> 经 Algolia <code>front_page</code>；<code>github-trending</code> 计 12 个仓库。</p>
<p><strong>形态判断</strong>：11 路失败全部集中在境外 HTTPS 接口，报错为连接超时 / `000` / 空响应；同一轮境内源（IT之家、IDCSpy、iTunes 之外的 alternative.me）正常。当前运行环境未配置可用代理，因此不据此判断这些站点本身不可用，也不把失败源的数据用旧值填充。</p>
<p><strong>口径与边界</strong>：四步口径不变——取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>
<p><strong>运行与计量</strong>：状态「部分成功」（取数 13/25 正常，Pages 已更新）；模型 <code>DeepSeek-V4.1-Flash</code>；本次任务的 token 与积分没有读取到平台的精确回传值，不编造具体数字，最终以平台账单为准；本轮取数产物 140 条、约 47.9 KB NDJSON。技能来源：通过 GitHub 仓库读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成（当前环境未挂载名为 GitHub 的 MCP 连接器）。本篇是 2026-12-07 的第二次运行，按「一天一份」规则更新原文件，不新开。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-07 12:04–12:15 的接口实际返回；行情快照为同日 00:19 的 Gate.io 单源，已在对应段落标明时点。价格随时可能变动，领取与下单前请以官方页面为准；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。PQC 部分以 HN 讨论与 TheBlock / PANews 转述为线索，当前没有公开一手证据表明 RSA / ECC 或 BN254 已被实际攻破。</p>
