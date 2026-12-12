---
title: "资讯雷达 2026-12-12｜《Call of Juarez》限免 02:00 已收、现价 -90% ¥5，GPT-6.3 Astra 登 HN 榜首，Ledger Taproot 窗口已过"
author: OxYGC
date: 2026-12-12 00:20:00 +0800
last_modified_at: 2026-12-12 12:15:00 +0800
permalink: /posts/info-radar-2026-12-12/
categories: [Info, Deals]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, Ledger, 币圈, AI, GitHub]
description: "2026-12-12 当日稿 12:00 更新版：凌晨 02:00 的《Call of Juarez: Gunslinger》限免已结束，现价 ¥5.00（-90%）；Steam 周末档价格未变，12-18 截止；Epic 美区《碧海黑帆》豪华版仍 0 元至 12-18 00:00，国区只返回 Mystery Game 2；GPT-6.3 Astra 以 1214 分登上 HN 第二、OpenAI 首次标注单任务成本；TRACE Act 讨论帖 1864 分居首；恐惧贪婪指数 7，仍为极度恐惧。"
---

本篇是 2026-12-12 的**当日稿**，同日只保留这一篇。这份是 **12:00 更新版**，替代 00:20 的凌晨版：取数时间 12:00–12:05，重点是把凌晨版里「还剩 2 小时」的限免状态结清，并补上上午新增的 AI 与安全条目。11 路来源 **9 路可用、2 路失败**：GitHub Trending 页面、GitHub Search API、Steam `appdetails` 价格接口、Epic `freeGamesPromotions`（CN / US）、HN Algolia、IT之家 RSS、TheBlock RSS、alternative.me 恐惧贪婪指数均正常；**CoinGecko 与 Binance 行情接口仍不可用**（超时 / 空响应），所以本篇继续不报 BTC、ETH 现价。

## 与凌晨版相比，四处变化

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">12:00 复核后的状态</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:24%;">条目</th><th style="padding:6px 8px 6px 0;">凌晨版（00:20）</th><th style="padding:6px 8px 6px 0;">现在（12:00）</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>《Call of Juarez: Gunslinger》</strong></td>
<td style="padding:9px 8px 9px 0;">-100%，免费保留，12-12 02:00 截止，约剩 1 小时 50 分</td>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">限免已结束，现价 ¥5.00（-90%）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">Steam 周末特惠</td>
<td style="padding:9px 8px 9px 0;">ASTRONEER -90% ¥10.80、GTA V -50% ¥74.50 等</td>
<td style="padding:9px 8px 9px 0;">价格未变，折扣仍在，12-18 截止</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">Epic 免费游戏</td>
<td style="padding:9px 8px 9px 0;">US 返回《碧海黑帆》豪华版 0 元，CN 不返回</td>
<td style="padding:9px 8px 9px 0;">US 仍 0 元、12-18 00:00 收；CN 只返回 Mystery Game 2</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">恐惧贪婪指数</td>
<td style="padding:9px 8px 9px 0;">5（Extreme Fear）</td>
<td style="padding:9px 8px 9px 0;">7（Extreme Fear），仍处极低位</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格来自 Steam 官方 <code>appdetails?filters=price_overview&amp;cc=cn&amp;l=schinese</code> 12:02 回读；Epic 来自 <code>freeGamesPromotions</code> 的 CN / US 两次请求；指数来自 alternative.me。所有价格均为人民币。</p>
</div>

## 值得看（5）

<details open>
<summary><strong>Steam：《Call of Juarez》限免已于 02:00 收档，现在只是 -90% 的 ¥5；周末档价格全部未变</strong> ｜ <span style="color:#c0392b;font-weight:700;">已过期</span> ｜ 周末档 12-18 收</summary>
<p>凌晨版提示的「免费保留」窗口按商店页写明是 12-12 02:00 截止。12:02 的价格接口回读结果：<strong>¥50.00 → ¥5.00，-90%</strong>，不再是 0 元。也就是说，凌晨没领到的话，这波已经不能按「免费入库」补了；¥5 是折扣价，不是限免。</p>
<p>其余周末档与凌晨回读一致，逐项价格如下（CNY，12:02）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/204450/">Call of Juarez: Gunslinger</a></td><td>¥50.00 → <strong>¥5.00</strong></td><td>-90%</td><td>限免已收，转折扣</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/534380/">消逝的光芒 2 重装上阵版</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/2208920/">刺客信条：英灵殿</a></td><td>¥248.00 → <strong>¥24.80</strong></td><td>-90%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/252490/">Rust</a></td><td>¥138.00 → <strong>¥69.00</strong></td><td>-50%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>未单独核</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：本轮只回读了价格，没有逐页重读截止文案；「12-18」沿用凌晨版从商店页正文读到的日期，「同档」表示没有单独确认。折扣价不等于历史最低，AC 英灵殿与消逝的光芒 2 的 -90% 属于该系列常见深度，买前确认版本内容。核实于 2026-12-12 12:02（Steam 官方价格接口）。</p>
</details>

<details open>
<summary><strong>Epic 圣诞档：美区《碧海黑帆》豪华版 0 元仍在，12-18 00:00 收；国区接口只回 Mystery Game 2</strong> ｜ <span style="color:#6b7280;font-weight:700;">区域差异</span> ｜ 12-18 00:00 收</summary>
<p>本轮分别请求 CN 与 US 两个区域参数，返回结构比凌晨版更干净：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">US 接口</th><th style="text-align:left;">CN 接口</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td>Skull and Bones Deluxe Edition（碧海黑帆 豪华版）</td><td>0 元，促销中</td><td><strong>不返回该条目</strong></td><td>至 2026-12-17 16:00 UTC（北京时间 12-18 00:00）</td></tr>
<tr><td>Mystery Game 2 - Holiday Sale 2026</td><td>0 元，预告条目</td><td>0 元，预告条目</td><td>12-18 00:00 开</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：US 侧的 <code>endDate</code> 是 <code>2026-12-17T16:00:00Z</code>，换算成北京时间正好是 12-18 00:00，与凌晨版按商店页文案标注的窗口一致。CN 侧现在只剩神秘游戏预告条目，《碧海黑帆》依旧不返回——这是接口的区域过滤结果，不等于国区已下架。切区领取涉及账号风控，本站不给操作路径。核实于 2026-12-12 12:03（Epic 官方接口，CN / US 各一次）。</p>
</details>

<details open>
<summary><strong>Ledger Taproot 窗口：TheBlock 原文要求的是 12-11「today」，到本篇更新时官方没有给出新时限</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 版本低于 2.6.0 仍应处理</summary>
<p>凌晨版把这则放在「今日须转出」，需要修正一个时间口径：TheBlock 的原文发布于 <strong>12-11 13:14 UTC</strong>，文中的「today」指的是 12-11 当天，而不是 12-12。截至本篇更新（12-12 12:00），官方没有发布新的截止表述，也没有撤回该通告。</p>
<p>结论不变：Bitcoin app 版本低于 <strong>2.6.0</strong> 且使用 Taproot 地址的用户，应按官方指引升级 app，并把资金转到新地址；非 Taproot 地址不在该通告的受影响范围内。报道没有说助记词泄露。</p>
<p><strong>怎么读</strong>：这是安全通告的转述，不是投资建议；不要相信任何自称「帮你迁移」的第三方。核实于 2026-12-12 12:04（TheBlock RSS，原文时间戳复核）。</p>
</details>

<details>
<summary><strong>AI：GPT-6.3 Astra 以 1214 分登上 HN 第二，OpenAI 首次在发布页标注单任务成本；TRACE Act 讨论帖 1864 分居首</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>上午 HN 前二被 AI 占满，但性质不同：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://openai.com/index/introducing-gpt-6-3-astra/">GPT-6.3 Astra</a></td><td>OpenAI 发布页；HN 1214 分，发布约 17 小时</td><td>OpenAI 官方 + HN</td></tr>
<tr><td><a href="https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence">GPT-6.3 Astra 跑分</a></td><td>Artificial Analysis：智能榜第二，落后 Claude Fable 5.2 约 1 分，单任务成本约为其 1/4</td><td>Artificial Analysis（HN 292 分）</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/832.htm">OpenAI 开始算「性价比」</a></td><td>IT之家：跑分表首次标注 AI 单任务成本</td><td>IT之家</td></tr>
<tr><td><a href="https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants">TRACE Act 讨论</a></td><td>HN 1864 分居首，属观点与政策解读，不是已生效法规</td><td>Substack（HN 榜首）</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/835.htm">奥尔特曼谈路线</a></td><td>称 OpenAI 不再做「专才」模型，押注「全能型」</td><td>IT之家</td></tr>
</tbody></table>
<p>同一时段还有两条与 Agent 相关的 HN 热帖：<a href="https://twitter.com/jcenters/status/2131159012800626885">「Claude 怀疑我在移除 Kindle DRM 并自行关闭」</a>（380 分）与 <a href="https://cryptography-letter.ai">密码学研究者联署声明</a>（377 分）。前者是单一用户的自述，未经双方核实；后者是研究者公开信，具体诉求以原文为准。</p>
<p><strong>怎么读</strong>：模型跑分与「单任务成本」都是厂商或第三方口径，换任务分布就会变；TRACE Act 那条只有观点文，等正式文本再判断。核实于 2026-12-12 12:01（HN Algolia front_page 快照）。</p>
</details>

<details>
<summary><strong>国内与安全：华为今年营收有望首破万亿、昇腾发货超百万；捷克内务部遭严重网络攻击，HashiCorp 事件在 HN 继续发酵</strong> ｜ <span style="color:#c0392b;font-weight:700;">开发者相关</span> ｜ 无截止</summary>
<p>上午 IT之家与 HN 的几条硬信息，分开看：</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认的事实</th><th style="text-align:left;">该做什么</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/040/831.htm">华为营收与昇腾</a></td><td>徐直军称今年营收有望首破万亿元，昇腾发货已超百万</td><td>无可直接操作项，属产业信息</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/844.htm">捷克内务部遭网络攻击</a></td><td>被形容为「非常猛烈且严重」，多个政务系统预防性下线</td><td>无可直接操作项；在欧洲有业务往来时关注后续通告</td></tr>
<tr><td><a href="https://twitter.com/GergelyOrosz/status/2131474363119800642">IBM 禁止讨论 HashiCorp 事件</a></td><td>HN 帖 358 分，援引 Gergely Orosz 的转述；厂商侧仍无新公告</td><td>继续按「未修复、范围不明」处理，别把第三方转述当官方结论</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/849.htm">托瓦兹提议限制路径长度</a></td><td>主张给路径组件设大小限制，防止文件 / 目录名过长</td><td>属内核讨论，未成定论</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/848.htm">国铁积分澄清</a></td><td>铁路畅行积分并非年底统一清零，实行滚动有效期</td><td>有积分的人按滚动规则核对，不必赶在 12-31 前清空</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：华为营收是「有望」的表述，不是已披露年报；捷克事件目前只有「严重」与「预防性下线」两个已确认动作；IBM 这条仍是二手转述，事件本身的范围与修复状态没有官方更新。核实于 2026-12-12 12:02（IT之家 RSS、HN Algolia）。</p>
</details>

## 观察（5 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 5 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>行情接口持续不可用</td><td>CoinGecko 与 Binance 在 12:00–12:05 均超时或空响应；凌晨版的 Coinbase 也未恢复</td><td>没有实时价就不写实时价；本篇只保留恐惧贪婪指数 7 与新闻里的历史数字</td></tr>
<tr><td>Steam 聚合接口取不全</td><td><code>featuredcategories</code> 两次请求超时（12:01、12:04）</td><td>改用逐项 <code>appdetails</code> 回读价格，拿不到统一的 <code>discount_expiration</code>，截止时间只写已核过的页面原文</td></tr>
<tr><td>Epic 国区与美区的条目差异</td><td>同一接口，US 返回《碧海黑帆》0 元，CN 只返回 Mystery Game 2</td><td>接口差异不等于商店下架；涉及切区的操作与风控不由本站给出路径</td></tr>
<tr><td>GitHub Trending 仍是 Agent 基建扎堆</td><td>LangBot 1556、ai-money-maker 1312、hindsight 1279、gpui 1080、worldmonitor 675、ponytail 643</td><td>只有榜单、星数与一句话简介，没有逐个读 README 与许可证；星数高不等于适合你</td></tr>
<tr><td>恐惧贪婪指数从 5 回到 7</td><td>alternative.me 12:02 读数 7，分类仍为 Extreme Fear</td><td>单日 2 点的变化不构成趋势；指数是情绪指标，不是方向信号</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>GitHub Trending 12-12 午间快照（12 个仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>今日新增星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/langbot-app/LangBot">langbot-app/LangBot</a></td><td>Python</td><td>1,556</td><td>把 AI Agent 接进聊天工具，覆盖企微、飞书、钉钉、QQ 等</td></tr>
<tr><td><a href="https://github.com/XiaomingX/ai-money-maker-handbook">XiaomingX/ai-money-maker-handbook</a></td><td>CSS</td><td>1,312</td><td>AI 副业案例合集</td></tr>
<tr><td><a href="https://github.com/hindsightai/hindsight">hindsightai/hindsight</a></td><td>Python</td><td>1,279</td><td>会学习的 Agent 记忆层</td></tr>
<tr><td><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></td><td>Rust</td><td>1,080</td><td>GPU 加速的 Rust UI 框架</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>TypeScript</td><td>675</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></td><td>JavaScript</td><td>643</td><td>让 Agent 按「最懒的资深工程师」思路做事</td></tr>
<tr><td><a href="https://github.com/xtool-org/xtool">xtool-org/xtool</a></td><td>Swift</td><td>530</td><td>跨平台 Xcode 替代，可在 Linux / Windows 构建 iOS 应用</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>JavaScript</td><td>468</td><td>把工具输出移出上下文窗口，SQLite FTS5 检索</td></tr>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>JavaScript</td><td>462</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/MiniMax-AI/minimax-code">MiniMax-AI/minimax-code</a></td><td>TypeScript</td><td>413</td><td>MiniMax 的编码模型工程</td></tr>
<tr><td><a href="https://github.com/forcedotcom/sf-skills">forcedotcom/sf-skills</a></td><td>Python</td><td>213</td><td>Salesforce 官方 Agent Skills 合集</td></tr>
<tr><td><a href="https://github.com/KKKKhazix/khazix-skills">KKKKhazix/khazix-skills</a></td><td>Python</td><td>178</td><td>中文 AI Skills 合集</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。凌晨版里的 minimax-code 从 413 到 413、sf-skills 从 213 到 213，说明这份榜单上午变化不大，主要变量是 LangBot 与 hindsight 的持续上涨。</p>
</details>

<details>
<summary><strong>GitHub 新建仓库快照：iDroid、Game-Anything、all-uncensored-ai 三个高星新库</strong></summary>
<p>用 GitHub Search API 取「2026-12-05 之后创建、按星数排序」的前 10 个仓库。这里给的是<strong>总星数</strong>，不是今日新增，只用来观察最近一周新项目在哪些方向上聚拢：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/tiann/iDroid">tiann/iDroid</a></td><td>C++</td><td>8,361</td><td>在 Android 上打开 iOS 应用</td></tr>
<tr><td><a href="https://github.com/HKUDS/Game-Anything">HKUDS/Game-Anything</a></td><td>JavaScript</td><td>6,254</td><td>边玩边学的游戏 Agent</td></tr>
<tr><td><a href="https://github.com/51bodila/all-uncensored-ai">51bodila/all-uncensored-ai</a></td><td>Python</td><td>5,136</td><td>一条命令在本机或手机跑本地模型</td></tr>
<tr><td><a href="https://github.com/RitOnchain/awesome-claude-trading">RitOnchain/awesome-claude-trading</a></td><td>Python</td><td>4,360</td><td>Claude 交易资源合集</td></tr>
<tr><td><a href="https://github.com/skuza-oss/vodka">skuza-oss/vodka</a></td><td>HLSL</td><td>3,749</td><td>Windows D3D12 的 Xbox Series 兼容层</td></tr>
<tr><td><a href="https://github.com/51bodila/quant-trading-math">51bodila/quant-trading-math</a></td><td>Python</td><td>3,490</td><td>量化交易背后的数学与测试函数</td></tr>
<tr><td><a href="https://github.com/Misakago/langcore-live2d-studio">Misakago/langcore-live2d-studio</a></td><td>TypeScript</td><td>2,677</td><td>零 SDK 的 WebGL2 Live2D 工作室</td></tr>
<tr><td><a href="https://github.com/QwenLM/Qwen-SVG">QwenLM/Qwen-SVG</a></td><td>—</td><td>2,660</td><td>Qwen 的 SVG 相关项目（无简介）</td></tr>
<tr><td><a href="https://github.com/sai2fast/zword">sai2fast/zword</a></td><td>Rust</td><td>2,537</td><td>面向 AI Agent 的二进制反编译引擎</td></tr>
<tr><td><a href="https://github.com/anshpay/simbox">anshpay/simbox</a></td><td>Python</td><td>2,101</td><td>在 Linux 上跑苹果生态模拟器</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：新仓库总星数会被「发布即刷屏」放大，不能直接与 Trending 的「今日新增星」横向比较；这份列表只说明最近一周新项目集中在 Agent 基建、本地模型与跨平台兼容层三个方向。核实于 2026-12-12 12:01（GitHub Search API）。</p>
</details>

<details>
<summary><strong>加密市场侧写：TD Cowen 下调 2027 年 BTC 目标价至 10.4 万美元，矿工 hashprice 跌至 2022 熊市低点下方 63%</strong></summary>
<p>TheBlock 上午的几条都不含实时报价，但给出了可核对的机构口径与链上事实：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源时间</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-11-td-cowen-cuts-year-end-2027-bitcoin-forecast-to-104000-lowers-crypto-treasury-stock-targets-after-quantum-selloff-454733">TD Cowen 下调目标价</a></td><td>2027 年底 BTC 预测降至 10.4 万美元，并下调加密财库股目标价</td><td>12-11 23:39 北京时间</td></tr>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-11-bitcoin-miners-face-revenue-squeeze-hashprice-falls-63-below-2022-bear-market-lows-454729">矿工收入挤压</a></td><td>hashprice 比 2022 年熊市低点还低 63%</td><td>12-12 01:00 北京时间</td></tr>
<tr><td><a href="https://www.theblock.co/news/defi/2026-12-11-feds-waller-says-defi-crypto-bros-cant-escape-the-need-for-trust-454916">Waller 谈 DeFi</a></td><td>美联储理事称 DeFi 参与者无法回避信任需求</td><td>12-12 04:16 北京时间</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-11-goldman-sachs-drops-plans-bitcoin-premium-income-etf-after-neos-acquisition-454762">高盛放弃比特币 ETF 计划</a></td><td>在收购 NEOS 后放弃 Bitcoin Premium Income ETF</td><td>12-12 01:51 北京时间</td></tr>
<tr><td><a href="https://www.theblock.co/news/regulation/2026-12-11-fdic-board-approves-final-rule-genius-act-454693">FDIC 通过 GENIUS Act 规则</a></td><td>支付稳定币相关最终规则获董事会批准</td><td>12-11 17:10 北京时间</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：目标价是机构预测，不是价格事实；hashprice 是矿工收入指标，跌到历史低位通常意味着供给端压力，但不直接等于价格方向。本篇没有 BTC / ETH 现价，原因是行情接口不可用，不是刻意省略。</p>
</details>

<details>
<summary><strong>这一轮的四步口径与来源健康度</strong></summary>
<p>四步：取数 → 验真 → 分级 → 存档与发布。</p>
<p>取数：<strong>11 路来源，9 路可用，2 路失败</strong>。可用的是 GitHub Trending 页面、GitHub Search API、Steam <code>appdetails</code> 价格接口、Epic <code>freeGamesPromotions</code>（CN / US）、IT之家 RSS、TheBlock RSS、HN Algolia front_page、alternative.me 恐惧贪婪。失败的是 CoinGecko 与 Binance 行情接口（超时 / 空响应）。Steam <code>featuredcategories</code> 两次超时，未计入可用来源，价格改用逐项回读完成。</p>
<p>验真：本轮重点复核 3 处——Call of Juarez 的现价（确认已从 0 元回到 ¥5.00）、Epic 美区 <code>endDate</code>（换算后与 12-18 00:00 一致）、Ledger 原文时间戳（「today」指 12-11）。其余价格按接口原样记录，HN 与 GitHub 数据为页面快照，不做二次核对。</p>
<p>分级：<strong>已过期 1 条（Call of Juarez 限免）/ 值得看 5 组 / 观察 5 组</strong>。凌晨版的两条「紧急」现在一条已过期、一条时间口径需要修正，所以午间版不再保留「紧急」档。</p>
<p>落点：本页是 GitHub Pages 那一份，同日只有这一个文件，凌晨版已被本版替换。边界声明：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。恐惧贪婪指数本轮读数为 <strong>7（Extreme Fear）</strong>，较凌晨的 5 回升 2 点。</p>
</details>
