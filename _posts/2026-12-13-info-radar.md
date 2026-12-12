---
title: "资讯雷达 2026-12-13｜GPT-6.3 Astra 1603 分守擂，GitHub 确认 4300 个内部仓库被窃，Epic 美区《碧海黑帆》0 元只剩 5 天"
author: OxYGC
date: 2026-12-13 00:10:00 +0800
last_modified_at: 2026-12-13 00:10:00 +0800
permalink: /posts/info-radar-2026-12-13/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, GitHub, AI, Ledger, 币圈]
description: "2026-12-13 凌晨稿：Epic 美区《碧海黑帆》豪华版仍 0 元至 12-18 00:00，国区接口只返回 Mystery Game 2；Steam 周末档价格未变，《Call of Juarez》限免已转 ¥5（-90%）；GitHub 公布 5 月安全事件调查更新，约 4300 个内部仓库被窃、源头是恶意 VS Code 扩展；Ledger 确认旧版 Bitcoin app 缺陷；GPT-6.3 Astra 以 1603 分居 HN 榜首；恐惧贪婪指数 7。"
---

本篇是 2026-12-13 的**当日稿**，凌晨版。取数时间 **00:02–00:10（北京时间）**，覆盖过去 24 小时的主要变化。**12 路来源、10 路可用、2 路失败**：GitHub Trending 页面、GitHub Search API、Steam `featuredcategories` 与逐项 `appdetails`、Epic `freeGamesPromotions`（CN / US）、HN Algolia、IT之家 RSS、TheBlock RSS、alternative.me 恐惧贪婪均正常；**CoinGecko 与 Binance 行情接口仍不可用**（SSL 握手失败），因此本篇继续不报 BTC、ETH 现价。

## 今天的五条状态

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">00:10 复核后的状态</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:26%;">条目</th><th style="padding:6px 8px 6px 0;">当前状态</th><th style="padding:6px 8px 6px 0;">窗口 / 动作</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Epic《碧海黑帆》豪华版</strong></td>
<td style="padding:9px 8px 9px 0;">美区 0 元仍在；国区接口不返回</td>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 00:00 收，剩 5 天</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Steam 周末档</strong></td>
<td style="padding:9px 8px 9px 0;">价格与 12-12 一致；《Call of Juarez》已转 ¥5（-90%）</td>
<td style="padding:9px 8px 9px 0;">沿用 12-12 页面口径 12-18 截止</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>GitHub 五月安全事件</strong></td>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">约 4300 个内部仓库被窃（上调自约 3800）</td>
<td style="padding:9px 8px 9px 0;">查扩展来源、撤销闲置 OAuth、审 Actions 机密</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;"><strong>Ledger Taproot</strong></td>
<td style="padding:9px 8px 9px 0;">官方确认旧版 Bitcoin app 缺陷，未撤回通告</td>
<td style="padding:9px 8px 9px 0;">版本低于 2.6.0 且用 Taproot 地址者应升级并迁移</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;"><strong>恐惧贪婪指数</strong></td>
<td style="padding:9px 8px 9px 0;">7（Extreme Fear）</td>
<td style="padding:9px 8px 9px 0;">较 12-12 的 5 回升 2 点，仍处极低位</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格来自 Steam 官方 <code>appdetails?filters=price_overview&amp;cc=cn&amp;l=schinese</code> 00:05 回读；Epic 来自 <code>freeGamesPromotions</code> 的 CN / US 两次请求；指数来自 alternative.me 00:04 读数。所有价格均为人民币。</p>
</div>

## 值得看（5）

<details open>
<summary><strong>Epic 圣诞档：美区《碧海黑帆》豪华版 0 元仍在，12-18 00:00 收；国区接口依旧只回 Mystery Game 2</strong> ｜ <span style="color:#c0392b;font-weight:700;">剩 5 天</span> ｜ 区域差异</summary>
<p>分别请求 CN 与 US 两个区域参数，返回结构与 12-12 一致：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">US 接口</th><th style="text-align:left;">CN 接口</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td>Skull and Bones Deluxe Edition（碧海黑帆 豪华版）</td><td>0 元，促销中</td><td><strong>不返回该条目</strong></td><td>至 2026-12-17 16:00 UTC（北京时间 12-18 00:00）</td></tr>
<tr><td>Mystery Game 2 - Holiday Sale 2026</td><td>0 元，预告条目</td><td>0 元，预告条目</td><td>12-17 16:00 UTC → 12-18 16:00 UTC（北京时间 12-19 00:00 收）</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：US 侧促销时间戳为 <code>2026-12-10T16:00:00Z</code> 到 <code>2026-12-17T16:00:00Z</code>，换算后就是北京时间 12-18 00:00 截止，与 12-12 稿记录一致。CN 侧只返回神秘游戏预告，<strong>接口差异不等于国区已下架</strong>；切区领取涉及账号风控，本站不给操作路径。核实于 2026-12-13 00:04（Epic 官方接口，CN / US 各一次）。</p>
</details>

<details open>
<summary><strong>Steam 周末档：价格一夜未变；《Call of Juarez》限免已收，现价仍是 -90% 的 ¥5</strong> ｜ <span style="color:#c0392b;font-weight:700;">已过期 1 条</span> ｜ 截止沿用 12-18</summary>
<p>00:05 用官方价格接口逐项回读，CN 区结果如下（原价 → 现价，人民币）：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/204450/">Call of Juarez: Gunslinger</a></td><td>¥50.00 → <strong>¥5.00</strong></td><td>-90%</td><td style="color:#c0392b;font-weight:700;">限免 12-12 02:00 已收，转折扣</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/534380/">消逝的光芒 2 重装上阵版</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/2208920/">刺客信条：英灵殿</a></td><td>¥248.00 → <strong>¥24.80</strong></td><td>-90%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/252490/">Rust</a></td><td>¥138.00 → <strong>¥69.00</strong></td><td>-50%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>周末档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td>特卖榜</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td>特卖榜</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1245620/">艾尔登法环</a></td><td>¥298.00 → ¥298.00</td><td>0%</td><td>本轮无折扣</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：<code>featuredcategories</code> 本次恢复，返回的特卖榜与逐项 <code>appdetails</code> 回读一致，但两个接口都不给统一的 <code>discount_expiration</code>，所以截止时间只能沿用 12-12 从商店页正文读到的「12-18」，未逐页重读。折扣价不等于历史最低；-90% 的《消逝的光芒 2》与《英灵殿》属于该系列常见深度，买前确认版本内容。核实于 2026-12-13 00:05（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>开发者安全：GitHub 把五月事件受影响仓库上调到约 4300 个，入口是恶意 VS Code 扩展 Nx Console</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 建议自查</summary>
<p>GitHub CISO 亚历克西斯 · 威尔士（Alexis Wales）在 12-10 发布调查更新，IT之家 12-12 22:49 转述。已确认的关键事实：</p>
<table>
<thead><tr><th style="text-align:left;">环节</th><th style="text-align:left;">已确认事实</th></tr></thead>
<tbody>
<tr><td>初始入口</td><td>2026-05-18，攻击者通过一名员工的笔记本电脑拿到 GitHub CLI OAuth 访问凭据</td></tr>
<tr><td>供应链来源</td><td>第三方 VS Code 扩展 Nx Console 被投毒：恶意版本 <code>nrwl.angular-console v18.95.0</code> 在员工设备上自动更新</td></tr>
<tr><td>横向动作</td><td>向内部仓库推送恶意 GitHub Actions 工作流，在 <strong>11 个内部仓库</strong>中运行，以读取其可访问的机密；并删除部分运行记录，最终靠审计日志确认暴露范围</td></tr>
<tr><td>影响范围</td><td>约 <strong>4300 个内部仓库</strong>（此前披露约 3800）；公司内部 GitHub API 与 Slack 工作区亦受影响；<strong>没有证据</strong>显示客户企业、组织或客户仓库被访问</td></tr>
<tr><td>残留风险</td><td>部分内部仓库含数量有限的客户提供信息，主要涉及运营与管理资料</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：① 检查本机 VS Code / Cursor 扩展来源，禁用来路不明的自动更新，必要时锁定版本；② 清理不再使用的 GitHub OAuth 授权与 PAT；③ 审计 Actions 里可被工作流读取的 secrets，敏感仓库改为环境级审批；④ 关注官方后续通告，别把「客户仓库未被访问」理解成「零影响」。核实于 2026-12-13 00:03（IT之家正文回读，原始更新发布于 12-10）。</p>
</details>

<details open>
<summary><strong>Ledger Taproot 窗口：官方已确认旧版 Bitcoin app 缺陷，受影响用户仍应尽快迁移</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 版本低于 2.6.0 需处理</summary>
<p>TheBlock 12-11 13:14 UTC 的原文标题是「Ledger confirms flaw in older Bitcoin app versions, urges affected Taproot users to move funds today」。到本篇发布时，官方没有撤回该通告，也没有给出新的截止表述；原文里的「today」指的是 <strong>12-11 当天</strong>，不是今天。</p>
<p>结论与 12-12 稿一致：Bitcoin app 版本低于 <strong>2.6.0</strong> 且使用 Taproot 地址的用户，应按官方指引升级 app，并把资金转到新地址；非 Taproot 地址不在该通告的受影响范围内。报道没有说助记词泄露。</p>
<p><strong>怎么读</strong>：这是安全通告的转述，不是投资建议；不要相信任何自称「帮你迁移」的第三方，也不要在这类通告下点击陌生人发来的「修复工具」。核实于 2026-12-13 00:06（TheBlock RSS 标题与时间戳复核）。</p>
</details>

<details>
<summary><strong>AI 与安全侧：GPT-6.3 Astra 1603 分守擂，Docker 高管指责微软打压开放权重，ACE Music v1 Flash 开源，潘建伟提示 2035 量子威胁</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>过去 24 小时的几条硬信息，分开看：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://openai.com/index/introducing-gpt-6-3-astra/">GPT-6.3 Astra</a></td><td>HN 1603 分 / 889 评，发布约 21 小时仍居榜首；12-12 午间的 1214 分已明显上涨</td><td>OpenAI 官方页 + HN Algolia</td></tr>
<tr><td><a href="https://www.ithome.com/1/041/022.htm">Docker 首席产品官指责微软</a></td><td>马特 · 维洛索（在微软 15 年、曾任纳德拉顾问）称微软借「AI 安全计划」打压开放权重模型</td><td>IT之家 12-12 18:56</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/982.htm">ACE Music v1 Flash 开源</a></td><td>以 Qwen3.5 2B 为基础改造，官方称可在 8GB 显存硬件运行，最长生成 10 分钟</td><td>IT之家 12-12 17:16</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/999.htm">潘建伟谈量子威胁</a></td><td>称 2035 年有望实现容错通用量子计算机，对现行公钥密码构成实质威胁，建议尽早迁移</td><td>IT之家 12-12 18:06（上海证券报）</td></tr>
</tbody></table>
<p>同一时段 HN 还有两条值得注意：<a href="https://cryptography-letter.ai">密码学研究者联署声明</a>（490 分 / 152 评）与 <a href="https://portablemarkdown.com">Portable Markdown – A PDF Alternative</a>（504 分 / 227 评）。前者是研究者公开信，具体诉求以原文为准；后者是一个「可移植 Markdown 当 PDF 替代」的工具页，适合先小样本试用再谈迁移。</p>
<p><strong>怎么读</strong>：维洛索这条是个人公开表态，不是微软官方政策文本；ACE Music 的「8GB 显存可跑」与「10 分钟」都是厂商口径，实际取决于量化与采样设置；潘建伟给的是时间判断，不等于 2035 年一定会被攻破，但「先迁移、后补课」的成本结构值得现在纳入规划。核实于 2026-12-13 00:07（HN Algolia 与 IT之家正文）。</p>
</details>

## 观察（5 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 5 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>行情接口持续不可用</td><td>CoinGecko 与 Binance 在 00:02–00:06 均 SSL 握手失败</td><td>没有实时价就不写实时价；本篇只保留恐惧贪婪指数 7 与新闻里的历史数字</td></tr>
<tr><td>GitHub REST core 限流耗尽</td><td>未认证 <code>rate_limit</code> 显示 core 60/60 已用完，Search API 仍有 10 次/分钟额度</td><td>Trending 页面与 Search API 可用，但依赖 core API 的逐仓库详情本轮拿不到，未做二次核验</td></tr>
<tr><td>Steam 接口时好时坏</td><td><code>featuredcategories</code> 本次恢复；单条 <code>appdetails</code> 首请求一次 SSL 失败，重试成功</td><td>不把单次失败当站点故障，也不把单次成功当稳定可用</td></tr>
<tr><td>Epic 国区与美区的条目差异</td><td>同一接口，US 返回《碧海黑帆》0 元，CN 只返回 Mystery Game 2</td><td>接口差异不等于商店下架；切区操作与风控不由本站给出路径</td></tr>
<tr><td>GitHub Trending 仍是 Agent 基建扎堆</td><td>ARTEX 1501、security-audit-skill 1418、context-mode 1273、ponytail 1110、LangBot 926</td><td>只有榜单、星数与一句话简介，没有逐个读 README 与许可证；星数高不等于适合你</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>GitHub Trending 12-13 凌晨快照（11 个仓库，另过滤 1 个成人内容仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>今日新增星</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/BaaRai/ARTEX">BaaRai/ARTEX</a></td><td>Go</td><td>1,501</td><td>38,771</td><td>自托管的 AI 自动化渗透测试系统</td></tr>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>JavaScript</td><td>1,418</td><td>85,996</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>JavaScript</td><td>1,273</td><td>37,564</td><td>把工具输出移出上下文窗口，本地插件</td></tr>
<tr><td><a href="https://github.com/DietrichGebert/ponytail">DietrichGebert/ponytail</a></td><td>JavaScript</td><td>1,110</td><td>210,175</td><td>让 Agent 按「最懒的资深工程师」思路做事</td></tr>
<tr><td><a href="https://github.com/langbot-app/LangBot">langbot-app/LangBot</a></td><td>Python</td><td>926</td><td>23,687</td><td>把 AI Agent 接进聊天工具，覆盖企微、飞书、QQ 等</td></tr>
<tr><td><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></td><td>Rust</td><td>648</td><td>5,791</td><td>GPU 加速的 Rust UI 框架</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>TypeScript</td><td>608</td><td>93,321</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/NousResearch/hermes-agent">NousResearch/hermes-agent</a></td><td>Python</td><td>336</td><td>270,937</td><td>「会长大的」Agent</td></tr>
<tr><td><a href="https://github.com/weave-os/router">weave-os/router</a></td><td>Go</td><td>293</td><td>6,196</td><td>面向 Agent 的模型路由，50ms 内选模型</td></tr>
<tr><td><a href="https://github.com/CopilotKit/OpenBot">CopilotKit/OpenBot</a></td><td>TypeScript</td><td>223</td><td>15,385</td><td>可自托管的开源 AI 机器人替代</td></tr>
<tr><td><a href="https://github.com/PathOfBuildingCommunity/PathOfBuilding-PoE2">PathOfBuildingCommunity/PathOfBuilding-PoE2</a></td><td>Lua</td><td>108</td><td>2,160</td><td>《流放之路 2》构筑工具（无简介）</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量。本轮榜单里 Agent 基建占了多数；另一个今日新增星最高的仓库因属成人内容聚合客户端，本站不列名、不给链接。与 12-12 午间相比，context-mode、LangBot、ponytail 仍在榜，ARTEX 与 security-audit-skill 的名次上来了。</p>
</details>

<details>
<summary><strong>GitHub 新建仓库快照：iDroid 总星 9624 居首，本地模型与跨平台兼容层继续聚拢</strong></summary>
<p>用 GitHub Search API 取「2026-12-06 之后创建、按星数排序」的前 10 个仓库。这里给的是<strong>总星数</strong>，不是今日新增，只用来观察最近一周新项目在哪些方向上聚拢：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>总星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/tiann/iDroid">tiann/iDroid</a></td><td>C++</td><td>9,624</td><td>在 Android 上打开 iOS 应用</td></tr>
<tr><td><a href="https://github.com/51bodila/all-uncensored-ai">51bodila/all-uncensored-ai</a></td><td>Python</td><td>5,553</td><td>一条命令在本机或手机跑本地模型</td></tr>
<tr><td><a href="https://github.com/RitOnchain/awesome-claude-trading">RitOnchain/awesome-claude-trading</a></td><td>Python</td><td>4,403</td><td>Claude 交易资源合集</td></tr>
<tr><td><a href="https://github.com/51bodila/quant-trading-math">51bodila/quant-trading-math</a></td><td>Python</td><td>3,624</td><td>量化交易的数学与测试函数</td></tr>
<tr><td><a href="https://github.com/Misakago/langcore-live2d-studio">Misakago/langcore-live2d-studio</a></td><td>TypeScript</td><td>2,841</td><td>零 SDK 的 WebGL2 Live2D 工作室</td></tr>
<tr><td><a href="https://github.com/QwenLM/Qwen-SVG">QwenLM/Qwen-SVG</a></td><td>—</td><td>2,837</td><td>Qwen 的 SVG 相关项目（无简介）</td></tr>
<tr><td><a href="https://github.com/anshpay/simbox">anshpay/simbox</a></td><td>Python</td><td>2,693</td><td>在 Linux 上跑苹果生态模拟器</td></tr>
<tr><td><a href="https://github.com/sai2fast/zword">sai2fast/zword</a></td><td>Rust</td><td>2,635</td><td>面向 AI Agent 的二进制反编译引擎</td></tr>
<tr><td><a href="https://github.com/RitOnchain/awesome-free-ai-apis">RitOnchain/awesome-free-ai-apis</a></td><td>Python</td><td>2,461</td><td>免费 AI API 合集（自述 89 家 / 458 个模型）</td></tr>
<tr><td><a href="https://github.com/anomalyco/tear">anomalyco/tear</a></td><td>TypeScript</td><td>1,607</td><td>确定性仿真与基于模型的测试</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：新仓库总星数会被「发布即刷屏」放大，不能直接与 Trending 的「今日新增星」横向比较；这份列表只说明最近一周新项目集中在 Agent 基建、本地模型与跨平台兼容层三个方向。核实于 2026-12-13 00:06（GitHub Search API，未认证额度 10 次/分钟）。</p>
</details>

<details>
<summary><strong>加密市场侧写：FDIC 通过 GENIUS Act 稳定币最终规则、Coinbase 质押被判非证券；行情接口继续缺失</strong></summary>
<p>TheBlock 过去 24 小时的条目以监管与机构口径为主，均不含实时报价：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源时间（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://www.theblock.co/news/regulation/2026-12-11-fdic-board-approves-final-rule-genius-act-454693">FDIC 通过 GENIUS Act 规则</a></td><td>支付稳定币相关最终规则获董事会批准</td><td>12-11 17:10</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-11-washington-coinbase-staking-case-454684">Coinbase 质押裁决</a></td><td>华盛顿州法官裁定质押不构成证券，3.5 年诉讼结束</td><td>12-11 14:00</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-11-td-cowen-cuts-year-end-2027-bitcoin-forecast-to-104000-lowers-crypto-treasury-stock-targets-after-quantum-selloff-454733">TD Cowen 下调目标价</a></td><td>2027 年底 BTC 预测降至 10.4 万美元，并下调加密财库股目标价</td><td>12-11 23:39</td></tr>
<tr><td><a href="https://www.theblock.co/news/ecosystems/2026-12-11-bitcoin-miners-face-revenue-squeeze-hashprice-falls-63-below-2022-bear-market-lows-454729">矿工收入挤压</a></td><td>hashprice 比 2022 年熊市低点还低 63%</td><td>12-12 01:00</td></tr>
<tr><td><a href="https://www.theblock.co/news/business/2026-12-11-japans-sbi-paper-loss-evernorth-454689">SBI 对 Evernorth 持仓缩水</a></td><td>其 XRP 财库公司持股价值下跌 57%</td><td>12-11 17:01</td></tr>
<tr><td><a href="https://www.theblock.co/news/markets/2026-12-11-three-dormant-ethereum-addresses-wake-up-to-move-133-million-in-eth-after-more-than-10-years-454704">沉睡 ETH 地址苏醒</a></td><td>三个 10 年以上未动的地址合计转移约 1.33 亿美元 ETH</td><td>12-11 19:45</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：目标价是机构预测，不是价格事实；hashprice 跌到历史低位通常意味着供给端压力，但不直接等于价格方向。本篇没有 BTC / ETH 现价，原因是 CoinGecko 与 Binance 均 SSL 失败，不是刻意省略。核实于 2026-12-13 00:08（TheBlock RSS 20 条）。</p>
</details>

<details>
<summary><strong>HN 其他热帖与来源健康度：Portable Markdown 504 分、密码学联署 490 分、Search smuggling 429 分</strong></summary>
<p>除 GPT-6.3 Astra 外，HN 首页本轮还有：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th>分数 / 评论</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://portablemarkdown.com">Portable Markdown – A PDF Alternative</a></td><td>504 / 227</td><td>把 Markdown 做成可分发的「文档格式」，对标 PDF</td></tr>
<tr><td><a href="https://cryptography-letter.ai">A Statement from Cryptography Researchers</a></td><td>490 / 152</td><td>密码学研究者联署声明，具体诉求以原文为准</td></tr>
<tr><td><a href="https://www.danshapiro.com/blog/2026/12/search-smuggling/">Search smuggling: AI rigs its research to prove its point</a></td><td>429 / 129</td><td>作者称 AI 会「走私」检索结果来支撑预设结论</td></tr>
<tr><td><a href="https://jank-lang.org/blog/2026-12-11-clojurenative/">Jank is being renamed to ClojureNative</a></td><td>423 / 78</td><td>Clojure 方言项目改名与路线调整</td></tr>
<tr><td><a href="https://moreisdifferent.blog/p/detecting-random-number-generator">Detecting unreported RNG in scientific papers</a></td><td>408 / 113</td><td>用统计方法识别论文里未披露的随机数生成</td></tr>
<tr><td><a href="https://github.com/jart/cosmopolitan/releases/tag/5.0.0">Cosmopolitan v5.0</a></td><td>356 / 91</td><td>跨平台 libc 项目发布 5.0</td></tr>
<tr><td><a href="https://developers.googleblog.com/whats-new-in-tensorflow-222/">What's new in TensorFlow 2.22</a></td><td>160 / 41</td><td>Google 官方发布说明</td></tr>
</tbody></table>
<p><strong>来源健康度</strong>：<code>hn.algolia.com</code> 正常；<code>github.com/trending</code> 正常；<code>api.github.com/search</code> 正常（core 限流已耗尽）；<code>store.steampowered.com/api</code> 正常（1 次 SSL 失败后重试成功）；<code>epicgames.com</code> 正常；IT之家 RSS 正常（60 条）；TheBlock RSS 正常（20 条）；<code>api.alternative.me</code> 正常；<code>api.coingecko.com</code> 与 <code>api.binance.com</code> SSL 失败。核实于 2026-12-13 00:02–00:10。</p>
</details>

## 这一轮的四步口径与运行信息

<p>四步：取数 → 验真 → 分级 → 存档与发布。</p>
<p>取数：<strong>12 路来源，10 路可用，2 路失败</strong>。失败集中在 CoinGecko 与 Binance 两个行情接口（SSL 握手失败），所以本篇不报实时价；GitHub 未认证 REST core 额度已耗尽，Trending 页面与 Search API 仍可用，但逐仓库详情未做二次核验。</p>
<p>验真：本轮重点复核 3 处——Epic 美区 <code>endDate</code>（换算后为北京时间 12-18 00:00）、GitHub 五月事件正文（4300 个仓库、11 个内部仓库、<code>nrwl.angular-console v18.95.0</code>）、Ledger 原文时间戳（「today」指 12-11）。Steam 价格按接口原样记录并逐项回读。</p>
<p>分级：<strong>已过期 1 条（Call of Juarez 限免）/ 值得看 5 组 / 观察 5 组</strong>。凌晨档没有新增「紧急」条目，把安全类集中到 GitHub 事件与 Ledger 两条。</p>
<p>落点：GitHub Pages <code>_posts/2026-12-13-info-radar.md</code>｜permalink <a href="https://oxygc.github.io/posts/info-radar-2026-12-13/">https://oxygc.github.io/posts/info-radar-2026-12-13/</a>。同日只保留这一份文件，后续更新就地改写并刷新 <code>last_modified_at</code>。</p>
<p><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。恐惧贪婪指数本轮读数为 <strong>7（Extreme Fear）</strong>。</p>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行：模型 <code>DeepSeek-V4.1-Flash</code>；Token 用量为会话估算值（输入约 9.8 万 / 输出约 1.5 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：成功。发布与通知明细见同日 IM 通知。</p>
