---
title: "资讯雷达 2026-12-09｜Steam 年末档与 Epic 周免进入倒计时，开发者安全事件密集"
author: OxYGC
date: 2026-12-09 00:20:00 +0800
last_modified_at: 2026-12-09 00:25:00 +0800
permalink: /posts/info-radar-2026-12-09/
categories: [Info, Deals]
tags: [资讯雷达, Steam特卖, Epic限免, 开发者安全, 后量子密码, 比特币]
description: "2026-12-09 凌晨跑：25 源成功 14、失败 11，保留 159 条；SILENT HILL 双作包约 1.1 天后收；Epic《Strange Antiquities》0 元到 12-11 00:00；安全侧 HashiCorp CI、Linux TCP 端口劫持与 Zoom RCE 同屏。"
---

本篇是 2026-12-09 的**凌晨跑**（00:08–00:26，北京时间）。25 个来源跑完 14 路、失败 11 路，合并去重后留下 **159 条**。最急的三件事：**Steam《SILENT HILL 2 & SILENT HILL f》双作包 ¥156.80，12-10 02:00 收，约剩 1.1 天**；**Epic《Strange Antiquities》仍为 0 元，12-11 00:00 截止**；**《赛博朋克 2077》本体与《往日之影》同步 -70% / -40%，12-11 09:00 收**。行情侧本轮只取到 alternative.me 恐惧贪婪指数 **7（Extreme Fear）**，交易所公告与现货快照多数源不可达，不拿旧数据填充。

取数要如实交代：失败的 11 路是 v2ex、HuggingFace、Binance、Coinbase/Kraken 状态页、CoinGecko 行情、CoinGecko 热搜、CoinMarketCap、Ethereum Blog、GitHub Releases、CoinDesk 与 `appstore`（Telegram 预览页 403）。**iOS 限免本轮不报**；币圈只保留 TheBlock、PANews 与恐惧贪婪指数三路，交易所上币/充提类公告本轮缺失。

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">这一轮会过期、或需要你自己动手的条目</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:22%;">时点（北京时间）</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;width:22%;">价格</th><th style="padding:6px 0 6px 0;width:18%;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-10 02:00 收<br><span style="font-weight:400;font-size:12px;">约剩 1.1 天</span></td>
<td style="padding:9px 8px 9px 0;">Steam《SILENT HILL 2 &amp; SILENT HILL f》双作包 -65%</td>
<td style="padding:9px 8px 9px 0;">¥448.00 → <strong>¥156.80</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 00:00 收<br><span style="font-weight:400;font-size:12px;">约剩 2 天</span></td>
<td style="padding:9px 8px 9px 0;">Epic《Strange Antiquities》0 元领取（原价 ¥56），领取后永久入库</td>
<td style="padding:9px 8px 9px 0;">¥56.00 → <strong>0 元</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a></td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-11 09:00 收<br><span style="font-weight:400;font-size:12px;">约剩 2.4 天</span></td>
<td style="padding:9px 8px 9px 0;">Steam《赛博朋克 2077》-70%；《往日之影》-40%</td>
<td style="padding:9px 8px 9px 0;">¥298.00 → <strong>¥89.40</strong>；DLC ¥149.00 → <strong>¥89.40</strong></td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/app/1091500/?l=schinese">Steam 商店页</a></td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-18 02:00 收</td>
<td style="padding:9px 8px 9px 0;">Steam《GTA V 增强版》-50%；《荒野大镖客：救赎》-60%；《生化危机：安魂曲》-43%</td>
<td style="padding:9px 8px 9px 0;">¥74.50 / ¥99.60 / ¥198.36</td>
<td style="padding:9px 0 9px 0;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a></td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">价格与截止为 2026-12-09 00:21–00:23 的官方接口回读：Steam 走 <code>featuredcategories</code>，Epic 走 <code>freeGamesPromotions</code>；接口时间字段按 UTC 处理，已换算为北京时间（UTC+8）。本站只报道与核实，注册、登录、领取、下单全部由你自己完成。</p>
</div>

## 值得看（5）

<details open>
<summary><strong>Steam 年末档：GTA V 增强版 ¥74.50、Silksong ¥57、赛博朋克 2077 ¥89.40</strong> ｜ <span style="color:#1a7f37;font-weight:700;">¥29.00 起</span> ｜ <span style="color:#c0392b;font-weight:700;">最早 12-10 02:00 收</span></summary>
<p>00:21 的官方 <code>featuredcategories?cc=cn&amp;l=schinese</code> 回读，<code>specials</code> 共 10 条；截止时间取自各条目的 <code>discount_expiration</code>，按 UTC 换算为北京时间：</p>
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
<tr><td>Red Dead Redemption</td><td>¥249.00 → <strong>¥99.60</strong></td><td>-60%</td><td>12-18 02:00</td></tr>
<tr><td>Resident Evil Requiem</td><td>¥348.00 → <strong>¥198.36</strong></td><td>-43%</td><td>12-18 02:00</td></tr>
<tr><td>浣熊模拟器 / Dumpster Gang</td><td>¥35.00 → <strong>¥29.75</strong></td><td>-15%</td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：最急的是《SILENT HILL》双作包，12-10 02:00 收；《赛博朋克 2077》本体与 DLC 同步打折，补全窗口到 12-11 09:00。折扣价不等于历史最低，买前回商店页确认版本与 DLC。核实于 2026-12-09 00:21（Steam 官方接口）。</p>
</details>

<details open>
<summary><strong>Epic 周免：Strange Antiquities 0 元，原价 ¥56，12-11 00:00 收</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ <span style="color:#c0392b;font-weight:700;">约剩 2 天</span></summary>
<p>00:22 回读 Epic 官方 <code>freeGamesPromotions?locale=zh-CN&amp;country=CN</code>：<a href="https://store.epicgames.com/zh-CN/free-games">《Strange Antiquities》</a><code>discountPrice=0</code>、<code>originalPrice=¥56.00</code>，领取截止 <code>2026-12-10T16:00Z</code>，即北京时间 <strong>12-11 00:00</strong>，领取后永久入库。</p>
<p>同接口里的<a href="https://store.epicgames.com/zh-CN/free-games">《TerraScape》</a>不是限免：现价 ¥53.00 → <strong>¥37.10</strong>，截止 <strong>12-22 00:00</strong>，是折扣。别把两条混成「本周两款免费」。</p>
<p><strong>怎么读</strong>：这周免费只有《Strange Antiquities》一款；领取前确认账号区域与商店币种，Epic 免费游戏错过不能补领。核实于 2026-12-09 00:22（Epic 官方接口）。</p>
</details>

<details>
<summary><strong>GitHub Trending：Agent 工具与本地推理仍是主线，ruflo 83,267★、unsloth 82,425★、chrome-devtools-mcp 62,091★</strong> ｜ <span style="color:#6b7280;">开发者动态</span> ｜ 无截止</summary>
<p>本轮抓取 GitHub Trending（daily），按榜单顺序的代表仓库：</p>
<table>
<thead><tr><th style="text-align:left;">仓库</th><th style="text-align:left;">总星标</th><th style="text-align:left;">说明</th></tr></thead>
<tbody>
<tr><td><a href="https://github.com/ruvnet/ruflo">ruvnet/ruflo</a></td><td>83,267</td><td>多 Agent 编排与自主工作流的 harness</td></tr>
<tr><td><a href="https://github.com/unslothai/unsloth">unslothai/unsloth</a></td><td>82,425</td><td>本地运行 / 训练 LLM 与扩散模型的 UI</td></tr>
<tr><td><a href="https://github.com/rohitg00/ai-engineering-from-scratch">rohitg00/ai-engineering-from-scratch</a></td><td>82,255</td><td>从零学习 AI 工程</td></tr>
<tr><td><a href="https://github.com/ChromeDevTools/chrome-devtools-mcp">ChromeDevTools/chrome-devtools-mcp</a></td><td>62,091</td><td>给编码 Agent 用的 Chrome DevTools MCP</td></tr>
<tr><td><a href="https://github.com/jackwener/OpenCLI">jackwener/OpenCLI</a></td><td>32,636</td><td>把任意网站变成 CLI，复用已登录 Chrome</td></tr>
<tr><td><a href="https://github.com/thesysdev/openui">thesysdev/openui</a></td><td>21,312</td><td>生成式 UI 的开放标准</td></tr>
<tr><td><a href="https://github.com/magnitudedev/magnitude">magnitudedev/magnitude</a></td><td>12,709</td><td>把模型分摊到 GPU / 内存 / SSD 的推理引擎</td></tr>
<tr><td><a href="https://github.com/RinDig/icm-architect">RinDig/icm-architect</a></td><td>9,765</td><td>把流程 / 问题设计成 ICM 工作区的 Agent skill</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：趋势反映注意力，不是质量。本地模型、生成式 UI 与 Agent 工具仍是主线；装第三方 Skill / MCP 前先看发布者、提交历史与脚本行为，尤其注意有没有意外的出站请求。核实于 2026-12-09 00:22（GitHub Trending 榜单快照）。</p>
</details>

<details>
<summary><strong>HN / Lobsters：HashiCorp CI 安全事件、Linux 非特权端口劫持、Zoom 自定义编解码 RCE</strong> ｜ <span style="color:#6b7280;">技术动态</span> ｜ 无截止</summary>
<p>HN 与 Lobsters 今天的高分条目里，安全与基础设施占了大半：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">分数 / 评论</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td><a href="https://www.openwall.com/lists/oss-security/2026/12/07/3">Unprivileged users can hijack TCP ports on Linux kernels since 4.11</a></td><td>712 分 / 164 评</td><td>oss-security 邮件列表原文</td></tr>
<tr><td><a href="https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems/78844">Security Update Regarding HashiCorp CI Systems</a></td><td>563 分 / 204 评</td><td>HashiCorp 官方安全公告</td></tr>
<tr><td><a href="https://orca.security/resources/blog/21-year-old-linux-kernel-flaw-enables-firewall-bypass-via-crafted-ipv6-packets/">21-year-old Linux kernel flaw enables firewall bypass via crafted IPv6 packets</a></td><td>336 分 / 110 评</td><td>研究团队披露，需等厂商补丁口径</td></tr>
<tr><td><a href="https://mrbruh.com/zoom/">Finding a zero-day RCE in Zoom's custom video codec</a></td><td>292 分 / 47 评</td><td>研究者复盘，细节以原文为准</td></tr>
<tr><td><a href="https://developers.cloudflare.com/changelog/post/2026-12-08-r2-pricing-update/">Updates to R2 Pricing in 2027</a></td><td>47 分 / 30 评</td><td>Cloudflare 官方 changelog，影响对象存储成本</td></tr>
<tr><td><a href="https://cohere.com/blog/transcribe-2">Cohere Transcribe 2: Open-Weight Speech Recognition</a></td><td>408 分 / 118 评</td><td>开放权重语音识别</td></tr>
<tr><td><a href="https://agus.red/writeups/tcp-port-hijack/">Unprivileged Linux TCP port hijack (CVE-2026-143532)</a></td><td>19 赞 / 3 评</td><td>与上条同源，附复现思路</td></tr>
<tr><td><a href="https://hex.pm/blog/security-incident-follow-up">Security incident follow-up</a></td><td>32 赞 / 3 评</td><td>hex.pm 安全事件后续</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：HashiCorp 这条有官方公告，优先级高于媒体转述；Linux 端口劫持与 IPv6 防火墙绕过都指向「内核老代码 + 非特权用户」这一组合，运维侧先看发行版补丁进度。安全事件以厂商公告为准，媒体标题只作线索。核实于 2026-12-09 00:22（HN / Lobsters 榜单快照）。</p>
</details>

<details>
<summary><strong>IT之家 / Product Hunt：鸿蒙蓝牙共享网络、Steam 周销榜、Suno 与 YouTube 的 AI 音乐分成争议</strong> ｜ <span style="color:#6b7280;">产品与行业</span> ｜ 无截止</summary>
<p>本轮 IT之家 25 条、Product Hunt 15 条，挑与开发 / AI / 终端相关的几条：</p>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">来源</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td><a href="https://www.ithome.com/1/038/946.htm">华为鸿蒙 HarmonyOS 7.0.0.130 新增「通过蓝牙共享网络」</a></td><td>IT之家</td><td>终端功能补齐，适合多设备用户</td></tr>
<tr><td><a href="https://www.ithome.com/1/038/924.htm">Steam 周销榜：《战锤 40K：战争黎明 4》登顶，《GTA 5》依然在榜</a></td><td>IT之家</td><td>与年末特卖互相印证</td></tr>
<tr><td><a href="https://www.ithome.com/1/038/945.htm">Suno 支持 YouTube 限制 AI 音乐参与 Premium 分成，引发用户不满</a></td><td>IT之家</td><td>平台规则变化，创作者关注</td></tr>
<tr><td><a href="https://www.ithome.com/1/038/940.htm">卡巴斯基：2026 年平均每天新发现 52.2 万个恶意文件，AI 仿冒攻击增长 3 倍</a></td><td>IT之家</td><td>安全年度数据</td></tr>
<tr><td><a href="https://www.ithome.com/1/038/923.htm">DXVK 3.2.1 发布，临时修复 RTX 50 系显卡可能卡死的问题</a></td><td>IT之家</td><td>Linux 游戏兼容层</td></tr>
<tr><td><a href="https://www.ithome.com/1/038/928.htm">《赛博朋克 2077》更新 2.51 版本，修复大量问题</a></td><td>IT之家</td><td>与 Steam 折扣同窗口</td></tr>
<tr><td><a href="https://www.producthunt.com/products/remix-9">Remix 2.0</a></td><td>Product Hunt</td><td>榜单条目，未逐个核实</td></tr>
<tr><td><a href="https://www.producthunt.com/products/envkit">EnvKit</a></td><td>Product Hunt</td><td>环境变量 / 配置工具候选</td></tr>
</tbody></table>
<p><strong>怎么读</strong>：IT之家条目是媒体转述，Product Hunt 只是榜单，均未逐条回官方页核实；当线索看，不当事实用。核实于 2026-12-09 00:22（RSS 抓取）。</p>
</details>

## 观察（8）、币圈那一轮与方法

<details>
<summary><strong>观察：双 12 与 VPS 优惠多为二手转述，先别急着下单</strong> ｜ <span style="color:#6b7280;">8 条</span> ｜ 未核实</summary>
<table>
<thead><tr><th style="text-align:left;">条目</th><th style="text-align:left;">来源</th><th style="text-align:left;">存疑原因</th></tr></thead>
<tbody>
<tr><td><a href="https://www.idcspy.com/171529.html">七牛云 12 月年终活动：全栈应用服务器月付 13.28 元起、对象存储新客 0.8 折、云服务器 2.7 折</a></td><td>IDCSpy</td><td>未回官方活动页核实价格与截止，注意「起」与续费价</td></tr>
<tr><td><a href="https://www.idcspy.com/171460.html">Dynadot 十二月域名特惠：.com 注册低至 68 元、转入 74 元</a></td><td>IDCSpy</td><td>首年价与续费价可能不同，未核实</td></tr>
<tr><td><a href="https://www.idcspy.com/171445.html">宝塔面板双 12：0.1 元抢 50 元优惠券、免费领取 AI 点数</a></td><td>IDCSpy</td><td>门槛、有效期与名额未核实</td></tr>
<tr><td><a href="https://www.idcspy.com/171456.html">2026 年双 12 优惠活动汇总：国内外 VPS / 域名 / 跨境工具 / 运维</a></td><td>IDCSpy</td><td>汇总页，单条未核</td></tr>
<tr><td><a href="https://lowendbox.com/blog/bonus-code-win-an-asus-rog-xbox-handheld-apple-airpods-pro-3-and-tons-more-from-racknerd-get-a-1gb-vps-for-only-21-99-year/">RackNerd 1GB VPS $21.99/年，附抽奖活动</a></td><td>LowEndBox</td><td>推广帖，配置与续费价未核实</td></tr>
<tr><td><a href="https://www.idcspy.com/171450.html">Kalodata 双十二：优惠码 idcspy 会员限时 75 折，年付 886 元起</a></td><td>IDCSpy</td><td>优惠码与适用范围未核实</td></tr>
<tr><td><a href="https://www.appinn.com/dew-browser/">Dew 浏览器：双引擎、免费、自带 MCP 的 Arc 替代品</a></td><td>小众软件</td><td>转述，未回官方站核实功能与隐私政策</td></tr>
<tr><td><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-422.html">阮一峰《科技爱好者周刊》第 422 期：Anthropic 员工如何看待 AI</a></td><td>阮一峰</td><td>阅读线索，无价格与截止</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">以上均只来自资讯源 RSS，未回官方页核价，按 👀观察 处理。核实于 2026-12-09 00:22（RSS 抓取）。</p>
</details>

<details>
<summary><strong>币圈这一轮：恐惧贪婪 7，媒体主线是「后量子 + 机构托管」，没有交易所公告与现货快照</strong> ｜ <span style="color:#6b7280;">三路出数</span> ｜ 无买卖建议</summary>
<p><strong>情绪</strong>：alternative.me 恐惧贪婪指数 <strong>7（Extreme Fear）</strong>，取 2026-12-09 当日值；这是情绪底数，只用于判断语境，不构成任何操作建议（<a href="https://alternative.me/crypto/fear-and-greed-index/">来源页</a>，核实于 00:22）。</p>
<p><strong>后量子与 ECC 争论</strong>：TheBlock 12-08 报道 <a href="https://www.theblock.co/news/web3/2026-12-08-anthropic-openai-weakness-elliptic-curve-cryptography-nyt-451185">Anthropic、OpenAI 发现椭圆曲线密码的「严重」弱点（NYT）</a>；同日 <a href="https://www.theblock.co/news/business/2026-12-08-tempo-post-quantum-group-451229">Tempo 联合 Coinbase、Stripe 等成立后量子安全小组</a>。PANews 侧：<a href="https://www.panewslab.com/zh/articles/01a2562b-dbb5-7551-9fc0-0d7ebdcfc395">Zcash 三项抗量子签名及隐私池调整提案超 99.8% 支持</a>、<a href="https://www.panewslab.com/zh/articles/01a25615-6aa1-70fb-ad26-b71c9843855c">Ethlabs：以太坊新增 3 个 PQAI 开发网</a>。目前公开证据仍是「研究披露 + 社区提案」，没有项目方 advisory 表明 RSA / ECC 已被实际攻破。</p>
<p><strong>监管与机构</strong>：<a href="https://www.theblock.co/news/markets/2026-12-08-sec-proposes-broker-dealer-financial-responsibility-rules-crypto-assets-451551">SEC 拟修订经纪交易商财务责任规则，明确加密资产托管路径</a>；<a href="https://www.theblock.co/news/business/2026-12-08-ubs-taps-galaxy-to-help-us-wealth-clients-move-crypto-into-spot-etps-451266">UBS 联手 Galaxy 帮美国财富客户配置现货 ETP</a>；<a href="https://www.theblock.co/news/business/2026-12-08-dbs-tokenized-physical-gold-451224">DBS 推出 1 克起投的代币化实物黄金</a>；PANews：<a href="https://www.panewslab.com/zh/articles/01a25642-6cfb-738f-bc37-8e03c739225c">美国政府放宽 401(k) 退休金投资限制</a>、<a href="https://www.panewslab.com/zh/articles/01a25612-660b-7049-bf65-7266ead6b6c5">Kraken 已在阿联酋上线</a>、<a href="https://www.panewslab.com/zh/articles/01a25625-c0d6-70db-a6fb-9dc13549fef8">比特币现货 ETF 昨日净流入 2.14 亿美元</a>。</p>
<p><strong>安全</strong>：<a href="https://www.theblock.co/news/defi/2026-12-08-blocks-bitkey-says-attacker-accessed-8708-customer-email-addresses-through-aftership-apis-451252">Block 的 Bitkey 称攻击者通过 AfterShip API 访问 8,708 个客户邮箱</a>；这是邮箱泄露，不是资金损失，但收到相关邮件要警惕钓鱼。</p>
<p><strong>缺口</strong>：Binance、Coinbase/Kraken 状态页、CoinGecko 行情 / 热搜、CoinMarketCap、Ethereum Blog、GitHub Releases、CoinDesk 本轮全部 403 或超时，因此<strong>没有交易所上币 / 下架 / 充提公告，也没有 BTC 现货快照</strong>；不拿 12-08 的旧价填充。行情与热搜默认只算 👀，不写方向判断。</p>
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
<tr><td>binance / exstatus / cgmarkets / coingecko / cmc</td><td>0</td><td style="color:#c0392b;">失败</td><td>000 / 超时</td></tr>
<tr><td>ethblog / creleases / coindesk</td><td>0</td><td style="color:#c0392b;">失败</td><td>403</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">失败</td><td>t.me 预览页 403，iOS 限免本轮不报</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 0;">合计 <code>159 条</code>（news 106 = tech-news 70 + dev-tools 21 + ai-updates 15；deal 22；crypto 28；freebie 3）。25 个来源里 14 路出数、11 路异常；取数窗口 2026-12-09 00:08–00:26（北京时间）。<code>github-trending</code> 计 21 个仓库；<code>fng</code> 取 2026-12-09 当日值 7。</p>
<p><strong>运行与计量</strong>：状态「部分成功」（取数 14/25 正常，Pages 已同步）；模型 <code>DeepSeek-V4.1-Flash</code>；本次任务的 token 与积分没有读取到平台的精确回传值，不编造具体数字，最终以平台账单为准；本轮取数产物 159 条、约 55 KB NDJSON。技能来源：通过 GitHub 仓库读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references</code>、<code>scripts</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。本篇是 2026-12-09 的凌晨稿，同日仅此一篇。</p>
</details>

<p style="margin:28px 0 0;font-size:14px;color:#4b5158;">本节所有价格、折扣与截止时间均来自 2026-12-09 00:21–00:23 的官方接口实际返回；行情情绪为同日 00:22 的 alternative.me 单源，已在对应段落标明时点。价格随时可能变动，领取与下单前请以官方页面为准；新闻部分请注意「媒体转述」与「公司公告 / 官方接口」的区别。PQC 部分以 TheBlock / PANews 转述与社区提案为线索，当前没有公开一手证据表明 RSA / ECC 已被实际攻破。</p>
