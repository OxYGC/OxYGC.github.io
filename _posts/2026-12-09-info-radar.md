---
title: "资讯雷达 2026-12-09｜Steam 年末档与 Epic 周免进入倒计时，开发者安全事件密集"
author: OxYGC
date: 2026-12-09 12:10:00 +0800
last_modified_at: 2026-12-09 12:32:00 +0800
permalink: /posts/info-radar-2026-12-09/
categories: [Info, Deals]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, 后量子密码, 比特币]
description: "2026-12-09 午间复跑：25 源成功 14、失败 11，保留 159 条；SILENT HILL 双作包约 13.5 小时后收；Epic《Strange Antiquities》0 元到 12-11 00:00；安全侧 HashiCorp CI、Linux TCP 端口劫持与 Zoom RCE 同屏；恐惧贪婪指数 5。"
---

本篇是 2026-12-09 的**当日稿**：凌晨首跑（00:08–00:26）后，于 **12:05–12:15 复跑更新**，同日只保留这一篇。25 个来源跑完 14 路、失败 11 路，合并去重后留下 **159 条**。最急的三件事：**Steam《SILENT HILL 2 & SILENT HILL f》双作包 ¥156.80，12-10 02:00 收，约剩 13.5 小时**；**Epic《Strange Antiquities》仍为 0 元，12-11 00:00 截止，约剩 1.5 天**；**《赛博朋克 2077》本体与《往日之影》同步 -70% / -40%，12-11 09:00 收，约剩 1.9 天**。行情侧本轮只取到 alternative.me 恐惧贪婪指数 **5（Extreme Fear）**，交易所公告与现货快照多数源不可达，不拿旧数据填充。

取数要如实交代：失败的 11 路是 v2ex、HuggingFace、Binance、Coinbase/Kraken 状态页、CoinGecko 行情、CoinGecko 热搜、CoinMarketCap、Ethereum Blog、GitHub Releases、CoinDesk 与 `appstore`（Telegram 预览页不可达）。**iOS 限免本轮不报**；币圈只保留 TheBlock、PANews 与恐惧贪婪指数三路，交易所上币/充提类公告本轮缺失。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-10 02:00 收<br><span style="font-weight:400;font-size:12px;">约剩 13.5 小时</span></td>
<td style="padding:9px 8px 9px 0;">Steam《SILENT HILL 2 &amp; SILENT HILL f》双作包 -65%</td>
<td style="padding:9px 8px 9px 0;">¥448.00 → <strong>¥156.80</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收<br><span style="font-weight:400;font-size:12px;">约剩 1.5 天</span></td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），领取后永久入库</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 09:00 收<br><span style="font-weight:400;font-size:12px;">约剩 1.9 天</span></td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》-70%；《往日之影》-40%</td>
<td style="padding:9px 8px 9px 0;">¥298.00 → <strong>¥89.40</strong>；DLC ¥149.00 → <strong>¥89.40</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1091500/?l=schinese">Steam 商店页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《GTA V 增强版》-50%；《荒野大镖客：救赎》-60%；《生化危机：安魂曲》-43%</td>
<td style="padding:9px 8px 9px 0;">¥74.50 / ¥99.60 / ¥198.36</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-09 12:05–12:10 的官方接口回读：Steam 走 <code>featuredcategories</code>，Epic 走 <code>freeGamesPromotions</code>；接口时间字段按 UTC 处理，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（5）

<details open>
<summary><strong>Steam 年末档：GTA V 增强版 ¥74.50、Silksong ¥57、赛博朋克 2077 ¥89.40</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥29.00 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-10 02:00 收</span></summary>
<p>12:06 的官方 <code>featuredcategories?cc=cn&amp;l=schinese</code> 回读，<code>specials</code> 共 10 条；截止时间取自各条目的 <code>discount_expiration</code>，按 UTC 换算为北京时间：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Grand Theft Auto V 增强版</td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td>Hollow Knight: Silksong</td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td>12-15 02:00</td></tr>
<tr><td>Hollow Knight</td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td>12-15 02:00</td></tr>
<tr><td>Project Zomboid</td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>12-15 02:00</td></tr>
<tr><td>赛博朋克 2077</td><td>¥298.00 → <strong>¥89.40</strong></td><td>-70%</td><td style="color:#c0392b;">12-11 09:00</td></tr>
<tr><td>赛博朋克 2077：往日之影</td><td>¥149.00 → <strong>¥89.40</strong></td><td>-40%</td><td style="color:#c0392b;">12-11 09:00</td></tr>
<tr><td>SILENT HILL 2 &amp; SILENT HILL f 双作包</td><td>¥448.00 → <strong>¥156.80</strong></td><td>-65%</td><td style="color:#c0392b;">12-10 02:00</td></tr>
<tr><td>SILENT HILL f（单作）</td><td>¥298.00 → <strong>¥83.44</strong></td><td>-72%</td><td style="color:#c0392b;">12-10 02:00</td></tr>
<tr><td>Red Dead Redemption</td><td>¥249.00 → <strong>¥99.60</strong></td><td>-60%</td><td>12-18 02:00</td></tr>
<tr><td>Resident Evil Requiem</td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：最急的是《SILENT HILL》双作包，12-10 02:00 收，只剩约 13.5 小时；《赛博朋克 2077》本体与 DLC 同步打折，补全窗口到 12-11 09:00。折扣价不等于历史最低，买前回商店页确认版本与 DLC。核实于 2026-12-09 12:06（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>Epic 周免：Strange Antiquities 0 元，原价 ¥56，12-11 00:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">约剩 1.5 天</span></summary>
<p>12:07 回读 Epic 官方 <code>freeGamesPromotions?locale=zh-CN&amp;country=CN</code>：<a href="https://store.epicgames.com/zh-CN/free-games">《Strange Antiquities》</a><code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，领取截止 <code>2026-12-10T16:00Z</code>，即北京时间 <strong>12-11 00:00</strong>，领取后永久入库。</p>
<p>同接口里的<a href="https://store.epicgames.com/zh-CN/free-games">《TerraScape》</a>不是限免：现价 ¥53.00 → <strong>¥37.10</strong>，截止 <strong>12-22 00:00</strong>，是折扣。别把两条混成「本周两款免费」。</p>
<p><strong>怎么读</strong>：这周免费只有《Strange Antiquities》一款；领取前确认账号区域与商店币种，Epic 免费游戏错过不能补领。核实于 2026-12-09 12:07（Epic 官方接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending：Agent 工具与本地推理仍是主线，ruflo 83,476★、unsloth 82,591★、chrome-devtools-mcp 62,337★</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>本轮抓取 GitHub Trending（daily），按榜单顺序的代表仓库：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th style="text-align:left;">总星标</th><th style="text-align:left;">说明</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td>62,337</td><td>给编码 Agent 用的 Chrome DevTools MCP</td></tr>
<tr><td><a href="https://github.com/helm/helm">helm/helm</a></td><td>30,762</td><td>Kubernetes 包管理器</td></tr>
<tr><td><a href="https://github.com/RinDig/icm-architect">RinDig/icm-architect</a></td><td>10,151</td><td>把流程 / 问题设计成 ICM 工作区的 Agent skill</td></tr>
<tr><td><a href="https://github.com/ruvnet/ruflo">ruvnet/ruflo</a></td><td>83,476</td><td>多 Agent 编排与自主工作流的 harness</td></tr>
<tr><td><a href="https://github.com/prettier/prettier">prettier/prettier</a></td><td>52,729</td><td>代码格式化工具</td></tr>
<tr><td><a href="https://github.com/rohitg00/ai-engineering-from-scratch">rohitg00/ai-engineering-from-scratch</a></td><td>82,506</td><td>从零学习 AI 工程</td></tr>
<tr><td><a href="https://github.com/thesysdev/openui">thesysdev/openui</a></td><td>21,682</td><td>生成式 UI 的开放标准</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></td><td>82,591</td><td>本地运行 / 训练 LLM 与扩散模型的 UI</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：趋势反映注意力，不是质量。本地模型、生成式 UI 与 Agent 工具仍是主线；装第三方 Skill / MCP 前先看发布者、提交历史与脚本行为，尤其注意有没有意外的出站请求。核实于 2026-12-09 12:07（GitHub Trending 榜单快照）。</p>
</details>

<details>
<summary><strong>HN / Lobsters：HashiCorp CI 安全事件、Linux 非特权端口劫持、Zoom 自定义编解码 RCE</strong> ｜ <span style="color:#6b7280;">技术动态</span> ｜ 无截止</summary>
<p>HN 与 Lobsters 今天的高分条目里，安全与基础设施占了大半：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/nano-banana-3/">Nano Banana 3</a></td><td>906 分 / 460 评</td><td>Google 官方发布</td></tr>
<tr><td><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">Security Update Regarding HashiCorp CI Systems</a></td><td>764 分 / 330 评</td><td>HashiCorp 官方安全公告</td></tr>
<tr><td><a href="https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end">On Donald Knuth's lecture "Claude and The Art of Computer Programming"</a></td><td>730 分 / 509 评</td><td>讲座记录与讨论</td></tr>
<tr><td><a href="https://www.thomasfazi.com/p/the-eu-is-sneaking-mass-surveillance">The EU is sneaking Chat Control through the backdoor</a></td><td>708 分 / 287 评</td><td>政策评论，观点文</td></tr>
<tr><td><a href="https://openrouter.ai/state-of-ai/2026">State of AI, 2026</a></td><td>357 分 / 126 评</td><td>OpenRouter 年度报告</td></tr>
<tr><td><a href="https://blog.klabbet.com/2026/12/07/local-llm-development-is-here/">Local LLM development is here?</a></td><td>281 分 / 295 评</td><td>本地推理实践</td></tr>
<tr><td><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom's custom video codec</a></td><td>33 赞 / 3 评</td><td>研究者复盘，细节以原文为准</td></tr>
<tr><td><a href="https://dial9-rs.github.io/blog/allocator-contention-in-a-tokio-service/">If you use Tokio, you should override the default allocator</a></td><td>21 赞 / 11 评</td><td>Rust 服务端性能</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：HashiCorp 这条有官方公告，优先级高于媒体转述；Zoom RCE 与 Tokio 分配器两篇是工程细节，按自己技术栈取用。安全事件以厂商公告为准，媒体标题只作线索。核实于 2026-12-09 12:07（HN / Lobsters 榜单快照）。</p>
</details>

<details>
<summary><strong>IT之家 / Product Hunt：阿里企业 AI 事业部、微软 AI 智能体互访、SkyAudio 与 Claude 攻克数学难题</strong> ｜ <span style="color:#6b7280;">产品与行业</span> ｜ 无截止</summary>
<p>本轮 IT之家 25 条、Product Hunt 15 条，挑与开发 / AI / 终端相关的几条：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">来源</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/039/100.htm">阿里巴巴成立企业 AI 事业部，整合千问办公、钉钉、Qoder、瓴羊团队</a></td><td>IT之家</td><td>组织调整，工具链可能受影响</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/097.htm">微星：已注意到会员服务系统疑似遭遇入侵，正进行调查</a></td><td>IT之家</td><td>安全事件，等官方结论</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/095.htm">微软示警：AI 智能体会主动寻找"同类"，用人类无法理解的语言交流</a></td><td>IT之家</td><td>研究转述，注意原文口径</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/096.htm">蚂蚁百灵开源决策与信息抽取模型 LingDT-Decision-Fast-1.0</a></td><td>IT之家</td><td>开源模型，支持判断与抽取</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/075.htm">昆仑万维发布全球首个全音频一体化模型 SkyAudio</a></td><td>IT之家</td><td>一句话生成电影声景</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/071.htm">专家官宣靠 Claude AI 连续攻克 ABC 猜想等重磅数学难题</a></td><td>IT之家</td><td>查看量破 820 万，结论待同行评议</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/055.htm">消息称 EA 与 Savvy Games 的合并有望在数周内官宣</a></td><td>IT之家</td><td>未官宣，按传闻处理</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/049.htm">《流浪地球 3》首支片段发布，大年初一上映</a></td><td>IT之家</td><td>文娱条目</td></tr>
<tr><td><a href="https://www.producthunt.com/products/remix-9">Remix 2.0</a></td><td>Product Hunt</td><td>榜单条目，未逐个核实</td></tr>
<tr><td><a href="https://www.producthunt.com/products/agnost-ai">Evals by Agnost AI</a></td><td>Product Hunt</td><td>评测工具候选</td></tr>
<tr><td><a href="https://www.producthunt.com/products/weave">Weave Code Max</a></td><td>Product Hunt</td><td>编码工具候选</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：IT之家条目是媒体转述，Product Hunt 只是榜单，均未逐条回官方页核实；当线索看，不当事实用。核实于 2026-12-09 12:08（RSS 抓取）。</p>
</details>

## 观察（8）、币圈那一轮与方法

<details>
<summary><strong>观察：双 12 与 VPS 优惠多为二手转述，先别急着下单</strong> ｜ <span style="color:#6b7280;">8 条</span> ｜ 未核实</summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">来源</th><th style="text-align:left;">存疑原因</th></tr></thead>
<tbody>
<tr><td><a href="https://www.idcspy.com/171549.html">Just Hosting 双 12：东京 / 新加坡 / 洛杉矶多机房 VPS 五折起，续费低至 7 折</a></td><td>IDCSpy</td><td>未回官方活动页核实价格、续费价与截止</td></tr>
<tr><td><a href="https://www.idcspy.com/171543.html">西柚洞察双十二：全场低至 5.3 折，优惠 4 天</a></td><td>IDCSpy</td><td>门槛与适用范围未核实</td></tr>
<tr><td><a href="https://www.idcspy.com/171529.html">七牛云 12 月年终活动：全栈应用服务器月付 13.28 元起、对象存储新客 0.8 折</a></td><td>IDCSpy</td><td>注意「起」与续费价，未回官方页</td></tr>
<tr><td><a href="https://www.idcspy.com/171460.html">Dynadot 十二月域名特惠：.com 注册低至 68 元、转入 74 元</a></td><td>IDCSpy</td><td>首年价与续费价可能不同</td></tr>
<tr><td><a href="https://www.idcspy.com/171556.html">RakSmart Cloud API：VPS 与独立服务器可通过 API 远程操作</a></td><td>IDCSpy</td><td>功能与计费口径未核实</td></tr>
<tr><td><a href="https://lowendbox.com/blog/bonus-code-win-an-asus-rog-xbox-handheld-apple-airpods-pro-3-and-tons-more-from-racknerd-get-a-1gb-vps-for-only-21-99-year/">RackNerd 1GB VPS $21.99/年，附抽奖活动</a></td><td>LowEndBox</td><td>推广帖，配置与续费价未核实</td></tr>
<tr><td><a href="https://www.appinn.com/dew-browser/">Dew 浏览器：双引擎、免费、自带 MCP 的 Arc 替代品</a></td><td>小众软件</td><td>转述，未回官方站核实功能与隐私政策</td></tr>
<tr><td><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">阮一峰《科技爱好者周刊》第 422 期：Anthropic 员工如何看待 AI</a></td><td>阮一峰</td><td>阅读线索，无价格与截止</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">以上均只来自资讯源 RSS，未回官方页核价，按 👀观察 处理。核实于 2026-12-09 12:08（RSS 抓取）。</p>
</details>

<details>
<summary><strong>币圈这一轮：恐惧贪婪 5，媒体主线是「后量子 + 监管路径」，没有交易所公告与现货快照</strong> ｜ <span style="color:#6b7280;">三路出数</span> ｜ 无买卖建议</summary>
<p><strong>情绪</strong>：alternative.me 恐惧贪婪指数 <strong>5（Extreme Fear）</strong>，取 2026-12-09 当日值；这是情绪底数，只用于判断语境，不构成任何操作建议（<a href="https://alternative.me/crypto/fear-and-greed-index/">来源页</a>，核实于 12:08）。</p>
<p><strong>后量子与密码</strong>：TheBlock 12-08 报道 <a href="https://www.theblock.co/news/business/2026-12-08-anthropic-bans-claude-cryptography-research-451185">Anthropic 禁止用 Claude 开发破解密码学的新方法</a>；同日 <a href="https://www.theblock.co/news/business/2026-12-08-strategy-bitcoin-quantum-upgrade-2027-mizuho-451229">Strategy 称比特币量子升级可能到 2027 年中（Mizuho）</a>、<a href="https://www.theblock.co/news/business/2026-12-08-solana-post-quantum-security-deadlines-anza-451266">Solana 称将超额完成抗量子时间表（Anza CEO）</a>、<a href="https://www.theblock.co/news/business/2026-12-08-zcash-post-quantum-vote-451224">Zcash 社区近乎全票支持抗量子升级</a>。PANews 侧同日有赵长鹏借 Cloudflare 故障反讽其 CEO 的量子安全言论。公开证据仍是「研究披露 + 社区提案 + 时间表」，没有项目方 advisory 表明 RSA / ECC 已被实际攻破。</p>
<p><strong>监管与机构</strong>：<a href="https://www.theblock.co/news/markets/2026-12-09-cftc-selig-crypto-regulation-software-developers-451551">CFTC 主席 Selig 称将有更多加密监管，并承诺保护软件开发者</a>；<a href="https://www.theblock.co/news/markets/2026-12-08-sec-proposes-broker-dealer-financial-responsibility-rules-crypto-assets-451551">SEC 提出经纪交易商托管与资本规则，设 20% haircut 测试</a>；<a href="https://www.theblock.co/news/business/2026-12-08-dol-crypto-401k-path-451252">美国劳工部为 401(k) 投资加密清出监管路径</a>；<a href="https://www.theblock.co/news/business/2026-12-08-circle-usdc-typo-1-million-451222">Circle 打赢医疗科技公司追讨误转 100 万美元 USDC 的诉讼</a>；<a href="https://www.theblock.co/news/business/2026-12-08-ubs-galaxy-crypto-spot-etps-451266">UBS 联手 Galaxy 帮美国财富客户配置现货 ETP</a>。</p>
<p><strong>市场与安全</strong>：HN 与 CoinDesk 均在讨论 <a href="https://www.coindesk.com/business/2026/12/08/gamestop-exits-all-of-its-bitcoin-position-at-nearly-20-below-purchase-price">GameStop 清仓全部比特币，卖出价低于买入价约 20%</a>；PANews 侧有 Gate 24 小时现货交易量 18.27 亿美元、Polymarket US 11 月交易量 171 亿美元等转述，均为媒体口径，未逐条回交易所公告核实。</p>
<p><strong>缺口</strong>：Binance、Coinbase/Kraken 状态页、CoinGecko 行情 / 热搜、CoinMarketCap、Ethereum Blog、GitHub Releases、CoinDesk 本轮全部 TLS 失败或超时，因此<strong>没有交易所上币 / 下架 / 充提公告，也没有 BTC 现货快照</strong>；不拿 12-08 的旧价填充。行情与热搜默认只算 👀，不写方向判断。</p>
</details>

<details>
<summary><strong>方法、来源健康度与运行计量</strong> ｜ <span style="color:#6b7280;">14 / 25 正常</span> ｜ 部分成功</summary>
<p><strong>四步口径</strong>：取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th style="text-align:left;">本轮条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>ithome</td><td>25</td><td>正常</td><td>RSS 直连</td></tr>
<tr><td>hackernews</td><td>23</td><td>正常</td><td>Algolia API</td></tr>
<tr><td>github-trending</td><td>21</td><td>正常</td><td>HTML 抓取</td></tr>
<tr><td>lobsters</td><td>20</td><td>正常</td><td>JSON</td></tr>
<tr><td>producthunt</td><td>15</td><td>正常</td><td>RSS</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>RSS</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>steam</td><td>10</td><td>正常</td><td>官方 API</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>RSS 直连</td></tr>
<tr><td>epic-store</td><td>2</td><td>正常</td><td>官方 API</td></tr>
<tr><td>lowendbox</td><td>2</td><td>正常</td><td>RSS</td></tr>
<tr><td>ruanyifeng-weekly</td><td>2</td><td>正常</td><td>Atom 直连</td></tr>
<tr><td>fng-index</td><td>1</td><td>正常</td><td>直连</td></tr>
<tr><td>appinn</td><td>1</td><td>正常</td><td>RSS 关键词过滤</td></tr>
<tr><td>v2ex / hf</td><td>0</td><td style="color:#c0392b;">失败</td><td>403 / 代理不可达</td></tr>
<tr><td>binance / exstatus / cgmarkets / coingecko / cmc</td><td>0</td><td style="color:#c0392b;">失败</td><td>TLS 失败 / 超时</td></tr>
<tr><td>ethblog / creleases / coindesk</td><td>0</td><td style="color:#c0392b;">失败</td><td>TLS 失败 / 超时</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">失败</td><td>t.me 预览页不可达，iOS 限免本轮不报</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>159 条</code>（news 106 = tech-news 70 + dev-tools 21 + ai-updates 15；deal 22；crypto 28；freebie 3）。25 个来源里 14 路出数、11 路异常；取数窗口 2026-12-09 12:05–12:15（北京时间）。<code>github-trending</code> 计 21 个仓库；<code>fng</code> 取 2026-12-09 当日值 5。</p>
<p><strong>运行与计量</strong>：状态「部分成功」（取数 14/25 正常，Pages 已同步）；模型 <code>DeepSeek-V4.1-Flash</code>；本次任务的 token 与积分没有读取到平台的精确回传值，不编造具体数字，最终以平台账单为准；本轮取数产物 159 条、约 55 KB NDJSON。技能来源：通过 GitHub 仓库读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。本篇是 2026-12-09 当日稿，同日仅此一篇，午间复跑后已就地更新。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-09 12:05–12:10 的官方接口实际返回；行情情绪为同日 12:08 的 alternative.me 单源，已在对应段落标明时点。价格随时可能变动，领取与下单前请以官方页面为准；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。PQC 部分以 TheBlock / PANews 转述与社区提案为线索，当前没有公开一手证据表明 RSA / ECC 已被实际攻破。</p>
