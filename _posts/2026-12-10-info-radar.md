---
title: "资讯雷达 2026-12-10｜Epic 周免约 11.5 小时后收，Steam 年末档换挡，开发者安全事件密集"
author: OxYGC
date: 2026-12-10 12:32:00 +0800
last_modified_at: 2026-12-10 12:32:00 +0800
permalink: /posts/info-radar-2026-12-10/
categories: [Info, Deals]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, 后量子密码, 币圈]
description: "2026-12-10 午间复跑：25 源中 13 路出数、11 路异常、1 路时间窗外，保留 149 条；Epic《Strange Antiquities》0 元约 11.5 小时后截止；赛博朋克 2077 -70% 到 12-11 09:00；HashiCorp HCP Terraform 未授权访问、Cisco/Fortinet 在野利用；恐惧贪婪指数 5。"
---

本篇是 2026-12-10 的**当日稿**：凌晨 00:30 首跑后，于 **12:12–12:22 复跑更新**，同日只保留这一篇。25 个来源跑完 13 路、失败 11 路、1 路时间窗外无新条目，合并去重后留下 **149 条**。最急的两件事：**Epic《Strange Antiquities》0 元，12-11 00:00 截止，约剩 11.5 小时**；**Steam《赛博朋克 2077》本体 -70% ¥89.40、《往日之影》-40% ¥89.40，12-11 09:00 收，约剩 20.5 小时**。凌晨稿里的《SILENT HILL 2 & SILENT HILL f》双作包已于今日 02:00 收档，本轮不再列入。

取数要如实交代：失败的 11 路是 `appstore`、`v2ex`、`hf`、`binance`、`coingecko`、`cgmarkets`、`cmc`、`exstatus`、`coindesk`、`ethblog` 与 `creleases`（SSL_ERROR_SYSCALL；`creleases` 为 GitHub API 403）。**iOS 限免本轮不报**；币圈只剩 PANews、TheBlock 与恐惧贪婪指数三路，交易所上币/充提/服务状态公告这一轴本轮缺失。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收<br><span style="font-weight:400;font-size:12px;">约剩 11.5 小时</span></td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），领取后永久入库</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 09:00 收<br><span style="font-weight:400;font-size:12px;">约剩 20.5 小时</span></td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》-70%；《往日之影》-40%</td>
<td style="padding:9px 8px 9px 0;">¥298.00 → <strong>¥89.40</strong>；DLC ¥149.00 → <strong>¥89.40</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1091500/?l=schinese">Steam 商店页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-15 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《Hollow Knight》-50%；《Silksong》-25%；《Project Zomboid》-40%</td>
<td style="padding:9px 8px 9px 0;">¥29.00 / ¥57.00 / ¥55.80</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《GTA V 增强版》-50%；《Dying Light 2》-90%；《Resident Evil Requiem》-43%</td>
<td style="padding:9px 8px 9px 0;">¥74.50 / ¥19.80 / ¥198.36</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-10 12:16–12:27 的官方接口回读：Steam 走 <code>featuredcategories</code> 与 <code>appdetails</code>，Epic 走 <code>freeGamesPromotions</code>；接口时间字段按 UTC 处理，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（5）

<details open>
<summary><strong>Epic 周免：Strange Antiquities 0 元，原价 ¥56，12-11 00:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">约剩 11.5 小时</span></summary>
<p>12:24 回读 Epic 官方 <code>freeGamesPromotions?locale=zh-CN&amp;country=CN&amp;allowCountries=CN</code>：<a href="https://store.epicgames.com/zh-CN/free-games">《Strange Antiquities》</a><code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，领取截止 <code>2026-12-10T16:00Z</code>，即北京时间 <strong>12-11 00:00</strong>，领取后永久入库。</p>
<p>同接口里的<a href="https://store.epicgames.com/zh-CN/free-games">《TerraScape》</a>不是限免：现价 ¥53.00 → <strong>¥37.10</strong>，截止 <strong>12-22 00:00</strong>，是折扣。别把两条混成「本周两款免费」。</p>
<p><strong>怎么读</strong>：这周免费只有《Strange Antiquities》一款；领取前确认账号区域与商店币种，Epic 免费游戏错过不能补领。核实于 2026-12-10 12:24（Epic 官方接口）。</p>
</details>

<details open>
<summary><strong>Steam 年末档换挡：赛博朋克 2077 ¥89.40 约 20.5 小时后收，GTA V ¥74.50、Dying Light 2 ¥19.80</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥19.80 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-11 09:00 收</span></summary>
<p>12:16 的官方 <code>featuredcategories?cc=cn&amp;l=schinese</code> 回读，<code>specials</code> 共 10 条；截止时间取自各条目的 <code>discount_expiration</code>，按 UTC 换算为北京时间。12:24–12:27 又用 <code>appdetails</code> 复核了赛博朋克 2077、往日之影、Hollow Knight 与 Project Zomboid 四条：</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">原价 → 现价</th><th style="text-align:left;">折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td><a href="https://store.steampowered.com/app/1091500/?l=schinese">赛博朋克 2077</a></td><td>¥298.00 → <strong>¥89.40</strong></td><td>-70%</td><td style="color:#c0392b;">12-11 09:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/2138330/?l=schinese">赛博朋克 2077：往日之影</a></td><td>¥149.00 → <strong>¥89.40</strong></td><td>-40%</td><td style="color:#c0392b;">12-11 09:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3240220/?l=schinese">Grand Theft Auto V 增强版</a></td><td>¥149.00 → <strong>¥74.50</strong></td><td>-50%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/129576/?l=schinese">Dying Light 2: Reloaded Edition</a></td><td>¥198.00 → <strong>¥19.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1150220/?l=schinese">Dying Light 2: Stay Human Digital Extras Edition</a></td><td>¥238.00 → <strong>¥23.80</strong></td><td>-90%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/3764200/?l=schinese">Resident Evil Requiem</a></td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/367520/?l=schinese">Hollow Knight</a></td><td>¥58.00 → <strong>¥29.00</strong></td><td>-50%</td><td>12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1030300/?l=schinese">Hollow Knight: Silksong</a></td><td>¥76.00 → <strong>¥57.00</strong></td><td>-25%</td><td>12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/108600/?l=schinese">Project Zomboid</a></td><td>¥93.00 → <strong>¥55.80</strong></td><td>-40%</td><td>12-15 02:00</td></tr>
<tr><td><a href="https://store.steampowered.com/app/1092790/?l=schinese">邪恶冥刻</a></td><td>¥88.00 → <strong>¥22.00</strong></td><td>-75%</td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：凌晨稿里的《SILENT HILL》双作包与单作已于 12-10 02:00 收档，本轮 <code>specials</code> 里已不再出现。现在最急的是《赛博朋克 2077》本体与 DLC，补全窗口到 12-11 09:00；《Dying Light 2》两个版本都是 -90%，但版本内容不同，买前回商店页确认。折扣价不等于历史最低。核实于 2026-12-10 12:16–12:27（Steam 官方接口）。</p>
</details>

<details>
<summary><strong>开发者安全：HashiCorp HCP Terraform 遭未授权访问，Cisco / Fortinet / .NET Framework 漏洞在野利用</strong> ｜ <span style="color:#c0392b;font-weight:700;">安全事件</span> ｜ 需自查</summary>
<p><strong>HashiCorp</strong>：HCSEC-2026-64 安全更新，确认 HCP Terraform / HashiCorp CI 系统存在未授权访问，12-09 更新公告。HN 432 分、147 评，是今天开发者侧讨论度最高的安全事件。用 HCP Terraform 的团队建议按公告核对租户日志、轮换 token 与 CI 凭据。<a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-9-2026/78844">HashiCorp 公告</a>（核实于 12-10 12:18）。</p>
<p><strong>在野利用三连</strong>：Cisco Secure Email Gateway 未认证 root RCE 正在被利用；Fortinet FortiManager 认证绕过（CVSS 9.6）确认在野利用；Cloudflare 披露 .NET Framework / ASP.NET / IIS 未认证 RCE。三条都来自厂商或 Cloudflare 一手公告，建议按资产清单排查：<a href="https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW">Cisco 公告</a>、<a href="https://www.fortiguard.com/psirt/FG-IR-26-290">Fortinet 公告</a>、<a href="https://radar.cloudflare.com/zero-wire/dotnet-framework-aspnet-iis-rce">Cloudflare Radar</a>（核实于 12-10 12:18–12:20）。</p>
<p><strong>怎么读</strong>：这类条目不是「优惠」，价值在于是否命中你手上的资产。没有 HCP Terraform、Cisco ESA、FortiManager 或旧版 .NET/IIS 就直接跳过；有就先看公告的受影响版本与缓解措施，再决定补丁窗口。</p>
</details>

<details>
<summary><strong>AI 与开发：Kimi K3.1 Pro 网络靶场、Theta 权重模型、Midjourney V9、Neovim 0.13</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>本轮 HN、IT之家、Lobsters、GitHub Trending 与 Product Hunt 的开发者向条目，按讨论度与可用性挑出这些：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">一句话</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td><a href="https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges">Kimi K3.1 Pro</a></td><td>英国 AISI 新网络靶场上与 Claude Mythos 5 表现相当；HN 364 分</td><td>AISI 一手</td></tr>
<tr><td><a href="https://weightspacelabs.ai/theta/">Theta</a></td><td>直接在神经网络权重上训练的基础模型；HN 505 分</td><td>项目页</td></tr>
<tr><td><a href="https://www.ithome.com/1/039/679.htm">Midjourney V9</a></td><td>边输入边出图、能思考，带 4K 放大工具</td><td>IT之家</td></tr>
<tr><td><a href="https://neovim.io/news/release-0.13/">Neovim 0.13</a></td><td>多光标、Remote-SSH、vim.async</td><td>发布说明</td></tr>
<tr><td><a href="https://claude.com/resources/articles/explore-artifacts">Anthropic Explore</a></td><td>Claude artifacts 应用商店</td><td>官方介绍</td></tr>
<tr><td><a href="https://github.com/magnitudedev/magnitude">magnitude</a></td><td>把模型摊到 GPU / RAM / SSD 的本地推理引擎，15,093★</td><td>GitHub Trending</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unsloth</a></td><td>本地跑与训练 LLM / 扩散模型的 UI，82,943★</td><td>GitHub Trending</td></tr>
<tr><td><a href="https://github.com/mksglu/context-mode">context-mode</a></td><td>把工具输出挡在编码 Agent 上下文外的本地插件，35,472★</td><td>GitHub Trending</td></tr>
<tr><td><a href="https://github.com/hindsightai/hindsight">hindsight</a></td><td>会学习的 Agent 记忆，68,558★</td><td>GitHub Trending</td></tr>
<tr><td><a href="https://github.com/BitterSecurity/Decepticon">Decepticon</a></td><td>红队自主黑客 Agent，10,091★</td><td>GitHub Trending</td></tr>
</tbody></table>
<p>另外两条行业信号：彭博社称手机存储芯片合约价近两年首跌，AI 内存「超级周期」出现裂痕（<a href="https://www.ithome.com/1/039/668.htm">IT之家转述</a>）；Nvidia 连发多项业务风险提示（<a href="https://techcrunch.com/2026/12/09/nvidia-just-issued-a-slew-of-new-warnings-about-problems-with-its-business/">TechCrunch</a>）。</p>
<p><strong>怎么读</strong>：Kimi K3.1 Pro 的结论来自 AISI 自家靶场，不等于通用能力排名；Theta 与 magnitude 都值得读一眼 README 再判断是否与你的本地推理/Agent 方向相关。核实于 2026-12-10 12:12–12:22（各一手页与 HN / GitHub 榜单）。</p>
</details>

<details>
<summary><strong>币圈：后量子叙事升温、美联储加息，BTC/ETH 回吐涨幅；香港税优与 SEC 自托管钱包框架</strong> ｜ <span style="color:#6b7280;">行情与监管</span> ｜ 无操作建议</summary>
<p>本轮币圈 27 条，来自 PANews、TheBlock 与恐惧贪婪指数三路。交易所公告轴（Binance / Coinbase / Kraken 状态页）整批失败，所以「上币 / 下架 / 充提开关」这一类本轮没有可报条目。</p>
<p><strong>后量子是今天的主线</strong>：Coinbase、Ripple 等 82 家加密公司联名承诺后量子安全（<a href="https://www.theblock.co/news/regulation/2026-12-09-coinbase-ripple-81-crypto-firms-commit-post-quantum-security-joint-letter-452800">TheBlock</a>）；Starknet 开源后量子 L1 代码，计划 2027 年初上线；Lummis 以量子威胁为由推动加密 ETF 防护（<a href="https://www.theblock.co/news/regulation/2026-12-09-se-lummis-pushes-crypto-etf-protections-warnings-future-quantum-threats-453120">TheBlock</a>）。TheBlock 另有一篇《Crypto’s Quantum Selloff》，把量子叙事与这轮抛售放在一起讨论。</p>
<p><strong>宏观与监管</strong>：美联储加息，BTC、ETH 回吐此前涨幅（<a href="https://www.theblock.co/news/markets/2026-12-09-bitcoin-ether-walk-back-gains-fed-raises-rates-despite-trump-demands-cuts-452807">TheBlock</a>）；香港立法会通过税务优惠法案，符合条件的加密资产纳入基金及家办免税范围（<a href="https://www.panewslab.com/zh/articles/01a25e06-49f7-75b5-b8bc-f56828afe1ec">PANews</a>）；美 SEC 交易与市场部将优先制定自托管钱包监管框架（<a href="https://www.panewslab.com/zh/articles/01a25df9-fa43-7513-8b6f-1689966ae96b">PANews</a>）。</p>
<p><strong>安全与项目动态</strong>：Binance 修复了一个可让外部看到用户交易与仓位的安全漏洞（<a href="https://www.theblock.co/news/regulation/2026-12-09-binance-patches-security-flaw-453156">TheBlock</a>）；币安钱包 PREDICT 代币 TGE 与 Alpha 交易定于 12-11 17:00 启动（<a href="https://www.panewslab.com/zh/articles/01a25e17-a9ca-7378-a2a7-7f3b3216d113">PANews</a>）；Poolin 债权申报截止 2027-01-20 05:00。恐惧贪婪指数 **5（Extreme Fear）**，为 12-10 当日值（alternative.me）。</p>
<p><strong>怎么读</strong>：以上只作信息与行情快照，不构成买卖建议，也不给目标价。后量子与监管两条线都还在早期，别把「联名承诺」读成「已落地」。核实于 2026-12-10 12:20–12:22（PANews / TheBlock RSS 与 alternative.me）。</p>
</details>

## 观察（10）、币圈那一轮与方法

<details>
<summary><strong>观察：服务器与域名优惠多为转述，未回官网核价</strong> ｜ <span style="color:#6b7280;">10 条</span></summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">来源</th><th style="text-align:left;">存疑原因</th></tr></thead>
<tbody>
<tr><td><a href="https://www.idcspy.com/171591.html">Namecheap 12 月活动：.com 低至 $11.88、企业邮箱最高 40% OFF、SSL 最高 34% OFF，12-01–12-31</a></td><td>IDCSPY</td><td>未回官网核最终价与续费同价</td></tr>
<tr><td><a href="https://www.idcspy.com/171582.html">VMISS 12 月活动：香港国际线路 VPS 低至 24 加元/年、8 折</a></td><td>IDCSPY</td><td>活动截止未写明，未核配置</td></tr>
<tr><td><a href="https://www.idcspy.com/171549.html">Just Hosting 双 12：VPS 5 折起、续费低至 7 折，至 12-17</a></td><td>IDCSPY</td><td>未回官网核最终价</td></tr>
<tr><td><a href="https://www.idcspy.com/171529.html">七牛云 12 月年终活动：服务器月付 13.28 元起、对象存储新客 0.8 折</a></td><td>IDCSPY</td><td>未回官网核配置与期限</td></tr>
<tr><td><a href="https://www.idcspy.com/171543.html">西柚洞察双十二：全场低至 5.3 折、仅 4 天</a></td><td>IDCSPY</td><td>起止日期与适用范围未核实</td></tr>
<tr><td><a href="https://www.idcspy.com/171579.html">Gname 新版企业邮箱三档套餐</a></td><td>IDCSPY</td><td>价格与容量未核实</td></tr>
<tr><td><a href="https://lowendbox.com/blog/youch-over-half-of-wordpress-sites-run-on-a-php-version-thats-eol-in-three-weeks/">超半数 WordPress 站点运行三周后 EOL 的 PHP 版本</a></td><td>LowEndBox</td><td>行业提醒，无具体价格</td></tr>
<tr><td><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">阮一峰《科技爱好者周刊》第 422 期：Anthropic 员工如何看待 AI</a></td><td>阮一峰</td><td>阅读线索，无价格与截止</td></tr>
<tr><td><a href="https://www.producthunt.com/products/canva">Product Hunt 今日榜单（Cora by Canva、Nano Banana 3、Viktor Jobs 等）</a></td><td>Product Hunt</td><td>仅发布线索，未核实定价与隐私政策</td></tr>
<tr><td>iOS 限免本轮不报</td><td>appstore</td><td>t.me 预览页整源失败，未做 iTunes 核价</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">另有 Epic《TerraScape》现价 ¥37.10（约 -30%，截止 12-22 00:00），是折扣不是限免。核实于 2026-12-10 12:12–12:24。</p>
</details>

<details>
<summary><strong>币圈那一轮：27 条，三路出数，交易所公告轴缺失</strong> ｜ <span style="color:#6b7280;">PANews / TheBlock / F&amp;G</span></summary>
<p>本轮币圈只保留 PANews 15 条、TheBlock 12 条与恐惧贪婪指数 1 条。PANews 侧还有：某中本聪时代矿工近期转移 BTC、估计曾挖出约 7.5 万枚；某巨鲸通过 Morpho 循环借贷做多 VVV、抵押 1060 万美元；Solana 主网将要求程序部署升级至 sBPFv3（旧版本仍可运行）；两枚各含 100 枚 BTC 的 Casascius 实体金条本月被拆封，释放约 940 万美元资产。TheBlock 侧还有：SEC 给 Fiat Chain Foundation 的「use it or lose it」代币无异议函；OCC 的 Gould 谈恢复可信度；Cboe 与 Ondo Finance 签署 MOU 探索代币化股票与 ETF。</p>
<p><strong>缺失轴</strong>：Binance 公告、Coinbase/Kraken 状态页、CoinGecko/CMC 行情与热搜、Ethereum Blog、GitHub Releases、CoinDesk 全部 SSL_ERROR_SYSCALL；`creleases` 另遇 GitHub API 403。也就是说，今天「上币 / 下架 / 充提开关 / 服务降级」这一类可能影响资产可得性的公告，本轮没有取到，不能当作「没有发生」。</p>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">口径：只报快照与来源，不写买卖建议与目标价；不出现钱包地址、私钥、助记词与带邀请返利参数的链接。核实于 2026-12-10 12:20–12:22。</p>
</details>

<details>
<summary><strong>方法、来源健康度与运行计量</strong> ｜ <span style="color:#6b7280;">13 / 25 出数</span> ｜ 部分成功</summary>
<p><strong>四步口径</strong>：取数（25 源，NDJSON 归一化）→ 验真（价格与截止回官方接口或原文，核不到就降观察并写「未核实」）→ 分级（值得 / 观察 / 过滤，宁严勿松）→ 落点（本地存档 + 本篇 Pages 稿）。边界：只收集与报告，不注册、不绑卡、不代领券、不下单；币圈不连钱包、不签名、不导私钥、不代充代提，不写买卖建议与目标价；产物内不出现钱包地址与带邀请返利参数的链接。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th style="text-align:left;">本轮条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>ithome</td><td>25</td><td>正常</td><td>RSS 直连</td></tr>
<tr><td>hackernews</td><td>25</td><td>正常</td><td>Algolia API</td></tr>
<tr><td>lobsters</td><td>19</td><td>正常</td><td>JSON</td></tr>
<tr><td>producthunt</td><td>15</td><td>正常</td><td>RSS</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>RSS</td></tr>
<tr><td>github-trending</td><td>12</td><td>正常</td><td>HTML 抓取</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>steam</td><td>10</td><td>正常</td><td>官方 API</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>RSS 直连</td></tr>
<tr><td>epic-store</td><td>2</td><td>正常</td><td>官方 API</td></tr>
<tr><td>lowendbox</td><td>2</td><td>正常</td><td>RSS</td></tr>
<tr><td>ruanyifeng-weekly</td><td>1</td><td>正常</td><td>Atom 直连</td></tr>
<tr><td>fng-index</td><td>1</td><td>正常</td><td>直连</td></tr>
<tr><td>appinn</td><td>0（时间窗外）</td><td>正常</td><td>1 条超过 <code>--days 2</code>，按时间窗剔除</td></tr>
<tr><td>appstore / v2ex / hf</td><td>0</td><td style="color:#c0392b;">失败</td><td>SSL_ERROR_SYSCALL，t.me 预览页不可达，iOS 限免不报</td></tr>
<tr><td>binance / coingecko / cgmarkets / cmc / exstatus</td><td>0</td><td style="color:#c0392b;">失败</td><td>SSL_ERROR_SYSCALL，交易所公告与行情轴缺失</td></tr>
<tr><td>coindesk / ethblog</td><td>0</td><td style="color:#c0392b;">失败</td><td>SSL_ERROR_SYSCALL</td></tr>
<tr><td>creleases</td><td>0</td><td style="color:#c0392b;">失败</td><td>GitHub API 403（未认证限流）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>149 条</code>（tech-news 70、crypto-news 27、deal 22、ai-updates 15、dev-tools 12、freebie 2、crypto-market 1）。25 个来源里 13 路出数、11 路异常、1 路时间窗外；取数窗口 2026-12-10 12:12–12:22（北京时间）。<code>github-trending</code> 计 12 个仓库；<code>fng</code> 取 2026-12-10 当日值 5。</p>
<p><strong>运行与计量</strong>：状态「部分成功」（取数 13/25 正常，Pages 已更新：本篇 <a href="https://oxygc.github.io/posts/info-radar-2026-12-10/">线上地址</a> 推送后回读）；模型 <code>DeepSeek-V4.1-Flash</code>；本次任务的 token 与积分没有读取到平台的精确回传值，不编造具体数字，最终以平台账单为准；本轮取数产物 149 条、约 52 KB NDJSON。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行。本篇是 2026-12-10 当日稿，同日仅此一篇，12:32 更新。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-10 12:16–12:27 的官方接口实际返回；行情情绪为同日 12:20 的 alternative.me 单源，已在对应段落标明时点。价格随时可能变动，领取与下单前请以官方页面为准；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。</p>
