---
title: "资讯雷达 2026-12-12｜《Call of Juarez》限免只剩 2 小时、Steam 周末档 12-18 收、Ledger 今日须转出 Taproot 资金"
author: OxYGC
date: 2026-12-12 00:20:00 +0800
last_modified_at: 2026-12-12 00:20:00 +0800
permalink: /posts/info-radar-2026-12-12/
categories: [Info, Deals]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, Ledger, 币圈, AI]
description: "2026-12-12 凌晨首跑：11 路来源 8 路可用，CoinGecko / Binance / Coinbase 三个行情接口全部 SSL_ERROR_SYSCALL；Steam《Call of Juarez: Gunslinger》-100% 免费保留，12-12 02:00 截止；Steam 周末特惠 ASTRONEER -90% ¥10.80、GTA V -50% ¥74.50、AC 英灵殿 -90% ¥24.80，12-18 截止；Epic《碧海黑帆》豪华版美区仍 0 元、国区接口不返回；Ledger 确认旧版 Bitcoin app 漏洞，Taproot 用户被要求今日转出资金；高途确认数据泄露、腾讯云就 HashiCorp 事件要求轮换凭据；恐惧贪婪指数 5。"
---

本篇是 2026-12-12 的**当日稿**，00:05–00:10 取数，同日只保留这一篇。11 路来源 8 路可用、3 路失败、2 路部分可用：**CoinGecko / Binance / Coinbase 三个行情接口全部 `SSL_ERROR_SYSCALL`**，所以本篇不报 BTC / ETH 现价；**Steam `featuredcategories` 聚合接口响应过大、只取到前 15.7 KB**，改用官方 `specials` 页加 `appdetails?filters=price_overview` 逐项回读价格；**Epic 国区接口仍未返回《碧海黑帆》**。

最急的两件事：**Steam《Call of Juarez: Gunslinger》-100%（¥50.00 → 免费），页面写明 12-12 02:00 前获取可永久保留，按当前 00:09 计约剩 1 小时 50 分**；**Ledger 已确认旧版 Bitcoin app 的 Taproot 私钥问题，TheBlock 原文要求受影响用户「today」把资金转出**。另外，Steam 周末特惠已换挡，ASTRONEER、GTA V、AC 英灵殿都在 12-18 收。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-12 02:00 收<br><span style="font-weight:400;font-size:12px;">约剩 1 小时 50 分</span></td>
<td style="padding:9px 8px 9px 0;">Steam《Call of Juarez: Gunslinger》-100%，获取后永久保留</td>
<td style="padding:9px 8px 9px 0;">¥50.00 → <strong>免费</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/204450/">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 00:00 收<br><span style="font-weight:400;font-size:12px;">国区接口不返回</span></td>
<td style="padding:9px 8px 9px 0;">Epic《碧海黑帆》豪华版（Skull and Bones Deluxe，美区 0 元）</td>
<td style="padding:9px 8px 9px 0;">美区 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 02:00 收<br><span style="font-weight:400;font-size:12px;">页面显示「12 月 18 日截止」</span></td>
<td style="padding:9px 8px 9px 0;">Steam 周末特惠：ASTRONEER -90%、GTA V -50%、Bannerlord -60%、Dying Light 2 -90%、AC 英灵殿 -90%、Rust -50%</td>
<td style="padding:9px 8px 9px 0;">¥10.80 / ¥74.50 / ¥99.20 / ¥19.80 / ¥24.80 / ¥69.00</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">无截止，但应立刻处理</td>
<td style="padding:9px 8px 9px 0;">Ledger Bitcoin app &lt; 2.6.0 的 Taproot 私钥风险；HashiCorp HCP Terraform 凭据轮换</td>
<td style="padding:9px 8px 9px 0;">—</td>
<td style="padding:9px 0 9px 0;"><a href="https://www.theblock.co/news/business/2026-12-11-ledger-confirms-flaw-in-older-bitcoin-app-versions-urges-affected-taproot-users-to-move-funds-today-454711">TheBlock</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-12 00:05–00:08 的官方回读：Steam 走 <code>specials</code> 页 + <code>appdetails?filters=price_overview&amp;cc=cn&amp;l=schinese</code>，Epic 走 <code>freeGamesPromotions</code> 并对比 CN / US 两个区域参数。Steam 页面只给出「12 月 18 日截止」这样的日期，02:00 是按该站一贯的换算惯例标注。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（6）

<details open>
<summary><strong>Steam 限免与周末档：Call of Juarez 免费保留只剩 2 小时，ASTRONEER 补位 -90%</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元起</span> ｜ <span style="color:#c0392b;font-weight:700;">最近 12-12 02:00 收</span></summary>
<p>本轮的限免是《Call of Juarez: Gunslinger》（Techland，2013）。商店页正文写明：<strong>「在 12 月 12 日 上午 2:00 前获取该商品，即可免费保留。存在一些限制。」</strong>价格条同时显示 <code>¥ 50.00 → 免费</code>、<code>-100%</code>。这类「免费保留」与「免费周末」不同：一旦入库就是永久，错过不再补发。页面提示「存在一些限制」，通常指区域与账号限制，领取前自己确认。</p>
<p>周末特惠这一档同时换挡。下表 8 条全部来自 <code>price_overview</code> 逐项回读，币种 CNY：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/204450/">Call of Juarez: Gunslinger</a></td><td>¥50.00 → <strong>免费</strong></td><td>-100%</td><td>12-12 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/361420/">ASTRONEER</a></td><td>¥108.00 → <strong>¥10.80</strong></td><td>-90%</td><td>12-18</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3240220/">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18</td></tr>
<tr><td><a href="https://store.steampowered.com/app/261550/">Mount &amp; Blade II: Bannerlord</a></td><td>¥248.00 → <strong>¥99.20</strong></td><td>-60%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/534380/">消逝的光芒 2 重装上阵版</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/2208920/">刺客信条：英灵殿</a></td><td>¥248.00 → <strong>¥24.80</strong></td><td>-90%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/252490/">Rust</a></td><td>¥138.00 → <strong>¥69.00</strong></td><td>-50%</td><td>同档</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>未单独核</td></tr>
<tr><td><a href="https://store.steampowered.com/app/8850/">BioShock 2</a></td><td>¥64.00 → <strong>¥6.40</strong></td><td>-90%</td><td>未单独核</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：ASTRONEER 与 GTA V 的截止日期是从各自商店页正文读到的「12 月 18 日截止」，Bannerlord、Dying Light 2、AC 英灵殿、Rust 只确认了折扣与价格、没有逐页读截止，所以写「同档」而不是替它们背书。折扣价不等于历史最低：AC 英灵殿与 Dying Light 2 的 -90% 属于该系列常见深度，买前确认版本内容（重装上阵版≠含全部 DLC）。核实于 2026-12-12 00:05–00:08（Steam 官方接口与商店页）。</p>
</details>

<details open>
<summary><strong>Epic 圣诞档：美区《碧海黑帆》豪华版仍 0 元，国区接口继续不返回，下一款神秘游戏 12-18 开</strong> ｜ <span style="color:#6b7280;font-weight:700;">区域差异</span> ｜ 12-18 00:00 收</summary>
<p>本轮分别跑了 CN 与 US 两个区域参数。结果与昨天一致：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">US 接口</th><th style="text-align:left;">CN 接口</th><th style="text-align:left;">窗口</th></tr></thead>
<tbody>
<tr><td>Skull and Bones Deluxe Edition（碧海黑帆 豪华版）</td><td>0 元，促销中</td><td><strong>不返回该条目</strong></td><td>至 12-18 00:00</td></tr>
<tr><td>Mystery Game 2 - Holiday Sale 2026</td><td>预告条目</td><td>预告条目</td><td>12-18 00:00 开</td></tr>
<tr><td>Ghostrunner 2</td><td>-20%</td><td>-20%</td><td>至 2027-01-07</td></tr>
<tr><td>LISA: Definitive Edition</td><td>-55%</td><td>-55%</td><td>至 2027-01-07</td></tr>
<tr><td>Castlevania Anniversary Collection</td><td>-40%</td><td>-40%</td><td>至 2027-01-07</td></tr>
<tr><td>Monument Valley</td><td>-35%</td><td>-35%</td><td>至 2027-01-07</td></tr>
<tr><td>TerraScape</td><td>-70%</td><td>-70%</td><td>至 12-21 00:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：《碧海黑帆》豪华版在国区接口里依然没有条目，这不是「已下架」，而是区域参数下不返回；想领只能自行切区并承担账号风控风险，本站不提供操作路径。神秘游戏预告窗口只有 12-18 00:00 起的一段，具体是哪款要等官方解锁。核实于 2026-12-12 00:06（Epic 官方 <code>freeGamesPromotions</code>，CN / US 各一次）。</p>
</details>

<details>
<summary><strong>Ledger 确认旧版 Bitcoin app 漏洞：Taproot 地址私钥可被「特定条件下」攻破，官方要求今日转出</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全</span> ｜ 立刻处理</summary>
<p>TheBlock 12-11 13:14 UTC 的报道确认了前一天的开发者警告：Bitcoin app 版本低于 2.6.0 时，Taproot 私钥在特定条件下可能被攻破，Ledger 官方已承认并要求受影响的 Taproot 用户<strong>当日</strong>把资金转到新地址。报道里没有说助记词泄露，也没有说非 Taproot 地址受影响。</p>
<p>同一条线上的两组背景数据：比特币 Q4 多头清算接近 <strong>100 亿美元</strong>，为历史第二高；三个休眠超过 10 年的以太坊地址在本轮转移了约 <strong>1.33 亿美元</strong> 的 ETH。前者说明杠杆已大幅出清，后者是长期持有者动账，两者都不能单独当作方向信号。</p>
<p><strong>怎么读</strong>：如果你用 Ledger 且用 Taproot 地址收发过 BTC，先查 Bitcoin app 版本（低于 2.6.0 就是受影响），按官方指引升级并把资金转到新地址；不涉及 Taproot 的话，风险等级低一档，但仍建议核对版本。以上是安全通告转述，不是投资建议，也不要相信任何自称「帮你迁移」的第三方。核实于 2026-12-12 00:04（TheBlock RSS 与正文）。</p>
</details>

<details>
<summary><strong>安全事件三连：高途确认数据泄露、腾讯云要求轮换 HCP Terraform 凭据、美国网络司令部内网被入侵</strong> ｜ <span style="color:#c0392b;font-weight:700;">开发者相关</span> ｜ 无截止</summary>
<p>三条都来自 IT之家 12-11 晚间的报道，性质不同，分开看：</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认的事实</th><th style="text-align:left;">该做什么</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/040/767.htm">高途教育数据泄露</a></td><td>12-09 发现业务系统异常，未经授权的第三方获取大量数据，可能含手机号、昵称、课程与订单信息</td><td>在高途留过手机号与订单的用户，警惕订单类诈骗电话与短信</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/766.htm">腾讯云通报 HashiCorp 事件</a></td><td>HCSEC-2026-64；官方维护的 Terraform Provider 不受直接影响；用 HCP Terraform 管腾讯云资源的客户需立即排查并轮换凭据</td><td>用 HCP Terraform 的团队今天就把 token / 变量凭据轮换一遍</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/755.htm">美国网络司令部内网被入侵</a></td><td>两处内网遭外部入侵，五角大楼已下令隔离软件开发系统；攻击者身份与途径未公开</td><td>无可直接操作项，属态势信息</td></tr>
</tbody></table>
<p>另一条与 Agent 直接相关的：HN 上「GitLab pushes a prompt injection to every instance」（721 分）仍在榜，讲的是 GitLab issue 页面源码里的隐藏文本会指示 AI Agent 去读仓库文件并调用 <code>glab</code>。前一天的雷达已经把它放进观察段，今天补一句：如果你的 Agent 会直接读取外部 issue 页面，这类注入是现实风险，不是理论风险。</p>
<p><strong>怎么读</strong>：数据泄露类事件只看「已确认」的部分，厂商公告之外的传闻不写。核实于 2026-12-12 00:03（IT之家 RSS、HN Algolia）。</p>
</details>

<details>
<summary><strong>AI 与政策：DeepSeek 传 2500 亿美元估值 IPO、Gemini Transcribe 1 发布、TRACE Act 争议占满 HN</strong> ｜ <span style="color:#6b7280;font-weight:700;">行业</span> ｜ 无截止</summary>
<p>HN 今日榜首是「Dario Amodei wants to destroy open LLMs through the TRACE Act?」（1215 分），属观点与政策解读，不是已生效法规；同榜还有 Anthropic 关于预训练数据与 misalignment 的研究帖（220 分）。事实层面的两条：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">关键信息</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://www.reuters.com/world/china/deepseek-weighs-250-billion-ipo-valuation-filing-by-early-february-people-say-2026-12-10/">DeepSeek IPO</a></td><td>据路透，DeepSeek 在权衡约 2500 亿美元估值，最快明年 2 月初递交文件</td><td>Reuters（HN 305 分）</td></tr>
<tr><td><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/">Gemini Transcribe 1</a></td><td>Google 发布转写模型，官方博客；HN 560 分</td><td>Google 官方博客</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/748.htm">可灵 4.5 preview</a></td><td>据《科创板日报》，已启动超前内测，支持 45 秒画面直出，或近期上线</td><td>IT之家转述</td></tr>
<tr><td><a href="https://www.ithome.com/1/040/761.htm">闲鱼规范 AI 商品</a></td><td>禁止发布或交易境外大模型账号、Token 与 API 中转服务等六类对象</td><td>IT之家（官方公告转述）</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：IPO 是「据知情人士」，没有官方文件；可灵是内测，不等于公开可用；闲鱼这条对做 API 中转的人是硬约束，不是建议。TRACE Act 那条只有观点文，等正式文本再判断。核实于 2026-12-12 00:04（HN Algolia、IT之家 RSS）。</p>
</details>

<details>
<summary><strong>科学与标准：洪荒 70 实现 19835 秒等离子体运行，法定数字货币硬件钱包 ISO 标准发布</strong> ｜ <span style="color:#6b7280;font-weight:700;">长线</span> ｜ 无截止</summary>
<p>两条都不紧急，但都是「此前没有过」的节点。能量奇点的全高温超导托卡马克「洪荒 70」实现连续 <strong>19835 秒</strong>（约 5 小时 30 分）稳态长脉冲等离子体运行，打破日本 TRIAM-1M 保持了 23 年的纪录，为该装置第 10699 次实验。另一条：由我国牵头制定的 <strong>ISO 13133:2026《数字货币硬件钱包安全参考模型》</strong> 获 ISO 批准发布，明确法定数字货币硬件钱包的分类、系统架构与安全要求。</p>
<p><strong>怎么读</strong>：等离子体时长是工程指标，不等于发电；ISO 标准是参考模型，不等于产品强制认证。两条都按官方表述记录，不外推。核实于 2026-12-12 00:02（IT之家 RSS）。</p>
</details>

## 观察（6 组）

<details>
<summary><strong>观察清单：只给线索、不给结论的 6 组</strong></summary>
<table>
<thead><tr><th>条目</th><th>本轮证据</th><th>为什么只给观察</th></tr></thead>
<tbody>
<tr><td>HashiCorp 事件的信息真空</td><td>HN 帖「HashiCorp hasn't updated about the breach since 44 hours」（104 分）；腾讯云已发通告要求轮换凭据</td><td>厂商侧没有新公告，只有第三方计时与云厂商转述；事件范围仍不明确，不写「已修复」也不写「影响全部用户」</td></tr>
<tr><td>Steam 聚合接口取不全</td><td><code>featuredcategories</code> 响应超过 15.7 KB 被截断，<code>specials</code> 键读不到；改用 specials 页 + 逐项 price_overview</td><td>逐项回读能保证价格，但拿不到统一的 <code>discount_expiration</code> 字段，所以截止时间只写页面原文日期，不逐条换算到分钟</td></tr>
<tr><td>Epic 国区与美区的条目差异</td><td>同一接口，US 返回《碧海黑帆》0 元，CN 不返回该条目</td><td>接口差异不等于商店下架；涉及切区的操作与风控不由本站给出路径</td></tr>
<tr><td>行情数据三接口全挂</td><td>CoinGecko、Binance、Coinbase 均 <code>SSL_ERROR_SYSCALL</code></td><td>没有实时价就不写实时价；本篇只保留恐惧贪婪指数与新闻里的历史数字</td></tr>
<tr><td>GitHub Trending 的 Agent 基建扎堆</td><td>LangBot 1555、hindsight 1288、gpui 1078、worldmonitor 673、minimax-code 413、sf-skills 213</td><td>只有榜单、星数与一句话简介，没有逐个读 README 与许可证；其中 context-mode 的「把工具输出移出上下文」与本条流水线直接相关，值得单独看</td></tr>
<tr><td>《Call of Juarez》「存在一些限制」</td><td>商店页正文写明 02:00 前获取可免费保留，同时标注「存在一些限制」</td><td>限制条款的具体内容页面没有展开，可能是区域或账号层面，领取失败不要当成页面错误</td></tr>
</tbody>
</table>
</details>

<details>
<summary><strong>GitHub Trending 12-12 凌晨快照（12 个仓库）</strong></summary>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th>语言</th><th>今日新增星</th><th style="text-align:left;">一句话</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/langbot-app/LangBot">langbot-app/LangBot</a></td><td>Python</td><td>1,555</td><td>把 AI Agent 接进聊天工具，覆盖企微、飞书、钉钉、QQ 等</td></tr>
<tr><td><a href="https://github.com/XiaomingX/ai-money-maker-handbook">XiaomingX/ai-money-maker-handbook</a></td><td>CSS</td><td>1,312</td><td>AI 副业案例合集</td></tr>
<tr><td><a href="https://github.com/hindsightai/hindsight">hindsightai/hindsight</a></td><td>Python</td><td>1,288</td><td>会学习的 Agent 记忆层</td></tr>
<tr><td><a href="https://github.com/zed-industries/gpui">zed-industries/gpui</a></td><td>Rust</td><td>1,078</td><td>GPU 加速的 Rust UI 框架</td></tr>
<tr><td><a href="https://github.com/koala73/worldmonitor">koala73/worldmonitor</a></td><td>TypeScript</td><td>673</td><td>开源实时全球情报看板 + MCP server</td></tr>
<tr><td><a href="https://github.com/xtool-org/xtool">xtool-org/xtool</a></td><td>Swift</td><td>531</td><td>跨平台 Xcode 替代，可在 Linux / Windows 构建 iOS 应用</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">mksglu/context-mode</a></td><td>JavaScript</td><td>469</td><td>把工具输出移出上下文窗口，SQLite FTS5 检索</td></tr>
<tr><td><a href="https://github.com/cloudflare/security-audit-skill">cloudflare/security-audit-skill</a></td><td>JavaScript</td><td>453</td><td>多阶段安全审计的 Agent Skill</td></tr>
<tr><td><a href="https://github.com/MiniMax-AI/minimax-code">MiniMax-AI/minimax-code</a></td><td>TypeScript</td><td>413</td><td>MiniMax 的编码模型工程</td></tr>
<tr><td><a href="https://github.com/forcedotcom/sf-skills">forcedotcom/sf-skills</a></td><td>Python</td><td>213</td><td>Salesforce 官方 Agent Skills 合集</td></tr>
<tr><td><a href="https://github.com/KKKKhazix/khazix-skills">KKKKhazix/khazix-skills</a></td><td>Python</td><td>175</td><td>中文 AI Skills 合集</td></tr>
<tr><td><a href="https://github.com/weave-os/router">weave-os/router</a></td><td>Go</td><td>93</td><td>Agent 模型路由，按提示词选模型</td></tr>
</tbody></table>
<p>只取榜单与星数，不逐个判断质量；星数高不等于适合你，尤其是「合集」类仓库。</p>
</details>

<details>
<summary><strong>这一轮的四步口径与来源健康度</strong></summary>
<p>四步：取数 → 验真 → 分级 → 存档与发布。</p>
<p>取数：<strong>11 路来源，8 路可用，3 路失败，2 路部分可用</strong>。可用的是 Steam <code>specials</code> 页、Steam <code>appdetails</code> 价格接口、Epic <code>freeGamesPromotions</code>（CN / US）、IT之家 RSS、TheBlock RSS、HN Algolia 首页、alternative.me 恐惧贪婪、GitHub Trending。失败的是 CoinGecko、Binance、Coinbase 行情接口（均为 <code>SSL_ERROR_SYSCALL</code>）。部分可用的是 Steam <code>featuredcategories</code>（响应截断）与 Epic 国区（缺《碧海黑帆》条目）。CheapShark 只用来交叉核对在售清单，价格未采用为来源。</p>
<p>验真：回官方源复核 9 处——Call of Juarez 的「免费保留」文案与截止时间、ASTRONEER 与 GTA V 的截止日期、Bannerlord / Dying Light 2 / AC 英灵殿 / Rust / Zomboid 的 CNY 价格、Epic 两侧的区域参数、Ledger 正文里的版本号与地址类型。HN 与 GitHub 的数据是页面快照，不做二次核对。</p>
<p>分级：<strong>紧急 2 条 / 值得看 6 组 / 观察 6 组</strong>。紧急是《Call of Juarez》还剩不到 2 小时、Ledger 要求今日转出 Taproot 资金。Steam 周末档虽然重要但有 6 天窗口，放「值得看」。</p>
<p>落点：本页是 GitHub Pages 那一份。边界声明：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。恐惧贪婪指数本轮读数为 <strong>5（Extreme Fear）</strong>，与前一日的 5 持平。</p>
</details>
