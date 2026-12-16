---
title: "资讯雷达 2026-12-17｜Steam 冬促最后一天、UniFi 免授权远程、QNAP iPhone 备份"
author: OxYGC
date: 2026-12-17 00:28:00 +0800
permalink: /posts/info-radar-2026-12-17/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam, 限免, 开发者工具, NAS, 币圈]
description: "2026-12-17 当日唯一一份：00:03–00:30 取数，25 源里 12 正常、1 允许空、12 异常，窗口内 150 条。Steam 冬促 12-18 02:00 截止、UniFi Remote 与硬件 KVM 免授权、openai/plugins 开源、QNAP 可用 iPhone 备份；🔥 0 条、⭐ 5 条、👀 13 条。"
---

本篇是 2026-12-17 的**当日唯一一份**。取数窗口 **00:03–00:30（北京时间）**，25 个来源里 **12 源正常、1 源允许空结果、12 源异常**（11 源 `URLError`，其中 `creleases` 是 GitHub API 限流 403、`appstore` 是 `t.me` 预览页不通；`epic` 有响应但解析 0 条），`--days 2` 窗口内合并取回 **150 条**。境外源这一轮依旧半瘫：交易所公告、CoinGecko/CMC 热搜、Epic 周免、iOS 限免四块全缺，能落地的是 Steam 官方接口、UniFi 官方博客、GitHub 一手 README、小众软件与 IT之家。

今天没有 3 小时内到期的硬截止（Steam 冬促还剩约 25 小时），**🔥 0 条、⭐ 5 条、👀 13 条**。真正要动手的是三件：Steam 冬促在 **12-18 02:00** 收口；服务器上如果装着美光 5100/5200 企业级 SSD，去核对固件版本；装了 Microsoft 365 三款伴侣应用的今天起自行卸载。

## 值得看（5）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:20%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬促窗口</strong></td>
<td style="padding:9px 8px 9px 0;">Dying Light 2 ¥19.8（-90%）、ASTRONEER ¥10.8、Overcooked ¥6.8；Bannerlord 与 R.E.P.O. 早一小时截止</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>美光 5X00 系列 SSD 固件自检</strong></td>
<td style="padding:9px 8px 9px 0;">通电满 65,535 小时（约 7.48 年）后读写可能掉到约 1 MB/s；5100 升 L013、5200（U.2）升 F006，5300/5400 暂无修复版</td>
<td style="padding:9px 8px 9px 0;">戴尔支持页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Microsoft 365 三款伴侣应用停用</strong></td>
<td style="padding:9px 8px 9px 0;">Calendar / People / Files 12-16 起停止运行，数据不删但不再更新；卸载任一款即整组移除</td>
<td style="padding:9px 8px 9px 0;">Windows 设置</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">按需</td>
<td style="padding:9px 8px 9px 0;"><strong>QNAP 上做 iPhone 备份</strong></td>
<td style="padding:9px 8px 9px 0;">v1.0.0、33 MB、AGPL-3.0，x86_64 / QTS 5.2.0+；首次需数据线信任，之后同 Wi-Fi 增量备份</td>
<td style="padding:9px 8px 9px 0;">GitHub</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">Steam 截止来自商店 featured 接口的 <code>discount_expiration</code>（UTC，已折算北京时间）；美光与微软两条都只有 IT之家引官方公告的转述，厂商原文没打开，按规则同步放进「观察」，这里只作提醒。</p>
</div>

<details open>
<summary><strong>Steam 冬促最后一天：Dying Light 2 ¥19.8、ASTRONEER ¥10.8、Overcooked ¥6.8，均 -90%</strong> ｜ <span style="color:#c0392b;font-weight:700;">12-18 02:00 截止</span> ｜ Steam 官方接口</summary>
<p>Steam 商店 <code>featuredcategories</code> 接口这一轮取到 10 条国区特惠，价格是人民币口径。<strong>Dying Light 2: Reloaded Edition</strong> ¥198→<strong>¥19.8（-90%）</strong>，<strong>ASTRONEER</strong> ¥108→<strong>¥10.8（-90%）</strong>，<strong>Overcooked</strong> ¥68→<strong>¥6.8（-90%）</strong>；中段还有 <strong>GTA 5 增强版</strong> ¥149→¥74.5（-50%）、<strong>Resident Evil Requiem</strong> ¥348→¥198.36（-43%）、<strong>Mount &amp; Blade II: Bannerlord</strong> ¥248→¥99.2（-60%）、<strong>R.E.P.O.</strong> ¥35→¥22.75（-35%）、<strong>ACE COMBAT 8</strong> ¥298→¥208.6（-30%）。</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">现价</th><th style="text-align:left;">原价 / 折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Dying Light 2: Reloaded Edition</td><td><strong>¥19.80</strong></td><td>¥198 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>ASTRONEER</td><td><strong>¥10.80</strong></td><td>¥108 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>Overcooked</td><td><strong>¥6.80</strong></td><td>¥68 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>Mount &amp; Blade II: Bannerlord</td><td><strong>¥99.20</strong></td><td>¥248 / -60%</td><td>12-18 01:00</td></tr>
<tr><td>GTA 5 增强版</td><td><strong>¥74.50</strong></td><td>¥149 / -50%</td><td>12-18 02:00</td></tr>
<tr><td>R.E.P.O.</td><td><strong>¥22.75</strong></td><td>¥35 / -35%</td><td>12-18 01:00</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：想买就在今晚下单，<strong>截止 12-18 02:00</strong>（Bannerlord 与 R.E.P.O. 是 12-18 01:00）。价格以商店页为准，接口快照只保证 2026-12-17 00:20 这一刻的数；本轮 Epic 周免解析 0 条，<strong>本周 Epic 限免没取到，不猜</strong>。核实于 2026-12-17 00:20（<a href="https://store.steampowered.com/specials">Steam 特惠页</a>）。</p>
</details>

<details open>
<summary><strong>UniFi Remote 上线：屏幕共享、远程桌面、硬件 KVM 三合一，全部免授权费</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 授权费</span> ｜ Ubiquiti 官方博客</summary>
<p>Ubiquiti 12-15 发布 <strong>UniFi Remote</strong>，把三件事塞进 Site Manager：<strong>UniFi Endpoint</strong> 让被管理的电脑一键共享屏幕给管理员；<strong>UniFi Remote Agent</strong> 生成安装链接，把 Mac / Windows 机器接入远程桌面；<strong>硬件 KVM</strong> 走 PoE 供电，HDMI + USB-C 输出 4K，能在系统没起来时做 BIOS 级键鼠控制，还支持 USB 文件、串口、远程电源与八台机架式扩展。官方明确写「license-free / no licensing fees」，也就是不再按席位或设备收远程授权费。</p>
<p><strong>该做什么</strong>：已经在用 UniFi 网络的企业或家庭实验室，可以在 Site Manager 里先试 Unifi Endpoint 的屏幕共享；需要管无头服务器（NAS、软路由、渲染机）的，再评估硬件 KVM——<strong>硬件单独定价，本轮页面没有公布价格</strong>，别按软件免费理解成硬件也免费。<strong>没有截止时间</strong>，属产品发布。核实于 2026-12-17 00:22（<a href="https://blog.ui.com/article/introducing-unifi-remote">Ubiquiti 官方博客 2026-12-15</a>）。</p>
</details>

<details open>
<summary><strong>openai/plugins：Codex 官方插件示例仓，一天 9,725 star，Figma / Notion / iOS / Web 全给了样板</strong> ｜ <span style="color:#1a7f37;font-weight:700;">免费开源</span> ｜ GitHub 一手 README</summary>
<p>仓库是 OpenAI 官方维护的 <strong>Codex 插件示例集</strong>：每个插件放在 <code>plugins/&lt;name&gt;/</code>，必须有 <code>.codex-plugin/plugin.json</code> 清单，可选带 <code>skills/</code>、<code>.app.json</code>、<code>.mcp.json</code>、插件级 <code>agents/</code>、<code>commands/</code>、<code>hooks.json</code>。默认市场清单在 <code>.agents/plugins/marketplace.json</code>，API key 登录用户另走 <code>api_marketplace.json</code>。README 点名的完整例子包括 <code>figma</code>（use_figma / Code to Canvas / Code Connect）、<code>notion</code>、<code>build-ios-apps</code>、<code>build-macos-apps</code>、<code>build-web-apps</code>、<code>expo</code>、<code>netlify</code>、<code>remotion</code>、<code>google-slides</code>。</p>
<p><strong>该做什么</strong>：把仓库当模板读，重点看 <code>figma</code> 和 <code>build-web-apps</code> 两个目录的清单组织方式——它是「技能 + MCP + 命令 + 钩子」怎么拼在一起的官方答案，自己写插件时照抄结构最省事。<strong>长期开源免费，没有促销截止</strong>。核实于 2026-12-17 00:24（<a href="https://github.com/openai/plugins">openai/plugins</a>）。</p>
</details>

<details>
<summary><strong>iPhone Backup for QNAP v1.0.0：不用 iCloud，iPhone 走局域网备份到 NAS</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 小众软件 + GitHub</summary>
<p>QNAP 上的开源套件（QPKG），通过 USB 或 Wi-Fi 把 iPhone / iPad 备份到 NAS：支持<strong>增量备份、最多 10 个历史版本、苹果原生加密备份、备份完整性校验</strong>，还能在浏览器里直接翻照片视频、短信、备忘录、通话记录、日历、Safari 数据与 App 文件，HEIC 可直接预览。可设每 6/12/24/48 小时自动备份、限定时间段、达到指定电量或仅在充电时执行，结果可推送到邮件、Bark、企业微信或 Webhook。受 iOS 限制，每次开始仍需在手机上输一次锁屏密码，做不到完全无人值守。</p>
<p><strong>该做什么</strong>：QNAP 用户下载 33 MB 的 <code>.qpkg</code>，在 App Center 手动安装后访问 <code>NAS地址:18787</code>，首次用数据线完成信任授权；群晖、Docker 或 ARM64 Linux 用户改用上游 <strong>iOS Backup</strong>。仅支持 x86_64 的 QNAP 与 QTS 5.2.0+，ARM 机型暂不支持；两个项目都是 AGPL-3.0。<strong>长期免费，没有促销截止</strong>。核实于 2026-12-17 00:26（<a href="https://www.appinn.com/iphone-backup-for-qnap/">小众软件 2026-12-16</a> + <a href="https://github.com/iranee/qnap-iphone-backup">GitHub 仓库</a>）。</p>
</details>

<details>
<summary><strong>阮一峰周刊第 423 期「密码学发生了什么事」：把这一轮密码学风波讲清楚</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 周刊原文</summary>
<p>这一期主线是密码学：从「AI 生成的论文宣称椭圆曲线离散对数有亚指数算法」到各家如何回应、哪些是预印本哪些只是标题党，顺着读一遍比刷十几条转述省力。周刊本身还带工具与文摘若干，属每周固定更新。</p>
<p><strong>该做什么</strong>：花十分钟读原文，重点看它对「预印本 ≠ 结论」的界定——本轮 HN 与 TheBlock 都在转的那篇 ECDLP 预印本，正好可以拿这篇的框架去判断。<strong>长期可读，没有截止时间</strong>。核实于 2026-12-17 00:27（<a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html">周刊第 423 期</a>）。</p>
</details>

## 观察（13）、币圈那一轮与方法

<details open>
<summary><strong>观察清单（13 条）：一手未核、只有二手转述、或属于行情描述</strong></summary>
<table>
<thead><tr><th style="text-align:left;width:30%;">条目</th><th style="text-align:left;">为什么只到观察</th></tr></thead>
<tbody>
<tr><td><strong><a href="https://www.idcspy.com/namecheap-holiday-deals">Namecheap 假日特惠</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-16 16:09</span></td><td>称 .com 低至 $11.38/年、域名最高 97% 折扣，主机 / 企业邮箱 / SSL 最高 66%。只有中文二手转述，<strong>没打开 Namecheap 官方活动页核价与截止</strong>，首年价与续费价也没分清。</td></tr>
<tr><td><strong>主机商圣诞促销合集</strong><br><span style="color:#8a9099;font-size:12px;">idcspy / LowEndBox 2026-12-15~16</span></td><td>HostArmada 最高 84%（VPS $3.28/月起）、ScalaHosting 69%（$2.95/月起）、GreenGeeks 87%（$1.95/月起）、Jtti 香港首月 5 折（$199/月）、NovixLink 季付 5 折、Hostinger 81%（$2.69/月起）、DMIT 洛杉矶补货、Network Solutions 组合 8 折。全部二手，价格与库存未核，续费是否同价未写。</td></tr>
<tr><td><strong><a href="https://www.ithome.com/1/043/154.htm">美光 5X00 SSD 固件缺陷</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 22:16</span></td><td>戴尔公告称 5100/5200/5300/5400 的 16 位通电计数器到 65,535 后疯狂写调试日志，速度可掉到约 1 MB/s；5100 修 L013、5200 U.2 修 F006，5300/5400 无修复版。<strong>未打开戴尔公告原文</strong>，具体型号清单与固件链接要自己按 SN 查。</td></tr>
<tr><td><strong><a href="https://www.ithome.com/1/043/160.htm">Adobe 一键关闭生成式 AI</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 / TechCrunch / PetaPixel 2026-12-16</span></td><td>三家转述一致：设置里取消勾选「启用生成式 AI 功能」即可，需 Photoshop 28.1、Lightroom Classic 16.1、Lightroom 10.1；明年 1 月扩到 Illustrator / InDesign，春季到 Premiere / After Effects。<strong>Adobe 官方帮助页本轮没打开</strong>，按规则不进「值得」。</td></tr>
<tr><td><strong><a href="https://www.ithome.com/1/043/161.htm">Microsoft 365 伴侣应用停用</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 22:46</span></td><td>Calendar / People / Files 于 12-16 正式停用，不再更新与打补丁，数据不删；卸载其中一款即移除整组。停用本身已发生，但影响仅限「少三个入口」，<strong>微软支持页原文未打开</strong>。</td></tr>
<tr><td><strong><a href="https://www.panewslab.com/zh/articles/01a27f9b-ba77-76c3-aebd-99e01b5aeb52">Gemini Titanium 网络安全模型</a></strong><br><span style="color:#8a9099;font-size:12px;">PANews 引谷歌博客 / 9to5Google</span></td><td>定位端到端攻防模型，$6/百万输入 token、$30/百万输出；5 名研究员 48 小时在开源软件、Linux、浏览器里发现 100+ 未知严重漏洞。<strong>暂不向公众开放</strong>，只经 Fairwind Beacon 计划给受审查的关键基础设施与授权机构，普通人拿不到。</td></tr>
<tr><td><strong><a href="https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-">Initia 再被攻击，损失 $350 万</a></strong><br><span style="color:#8a9099;font-size:12px;">TheBlock 2026-12-17 00:07</span></td><td>不到两个月内第三次被攻击，本轮损失约 $350 万。<strong>只有媒体转述，没核 Initia 官方公告与受影响合约</strong>，所以既不进 🔥 也不写「应该怎么办」；持有相关资产的人自己去项目方渠道查。</td></tr>
<tr><td><strong>BTC 跌破 $43,000、ETF 净流出</strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-16 23:25 / TheBlock</span></td><td>BTC 日内 -4.62%，TheBlock 称在 $44,000 下方停滞、ETF 资金流出令需求存疑，恐惧贪婪指数 <strong>6</strong>（Extreme Fear）。都是某一刻的快照，只作语境，不追第二天价格、不给方向。</td></tr>
<tr><td><strong><a href="https://github.com/kzoacn/math/tree/main/preprints">AI 生成论文宣称 ECDLP 亚指数突破</a></strong><br><span style="color:#8a9099;font-size:12px;">GitHub 预印本 / HN 204 分</span></td><td>针对比特币所用椭圆曲线签名所依赖的离散对数问题，属<strong>未同行评审的预印本</strong>，没有实现验证、也没有时间表；TheBlock 的报道同样只当理论进展。不构成任何「比特币要完了」的结论。</td></tr>
<tr><td><strong>Coinbase 上 ETF 代币、Robinhood 申请信托牌照</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock / PANews 2026-12-16</span></td><td>Coinbase 在 Base 发行跟踪 BlackRock IBIT 等 11 只 iShares ETF 的代币；Robinhood 向 OCC 申请国家信托银行执照做加密托管。都属业务进展，未核官方公告与条款，对个人没有可执行动作。</td></tr>
<tr><td><strong>服务器 DDR5 现货跌近四成 / 苹果 85 亿美元买美光</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 / Apple Newsroom 2026-12-16</span></td><td>服务器 DDR5 现货价较峰值跌近 40%，但消费级仍在高位；苹果与美光扩大合作，约 85 亿美元采购美国产 LPDDR5X 用于自研 5G 基带。前者是行情，后者是采购协议，都不构成现在下单的理由。</td></tr>
<tr><td><strong>RackNerd 抽奖 / Godlike $1.83 VPS</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 2026-12-14~16</span></td><td>RackNerd 是「填优惠码抽 ROG 掌机与 AirPods」的营销活动，不是直接福利；Godlike 2GB KVM 首年 $1.83/月是第三方评论站口径，官方库存与续费价未核。两者都要注册，收益不确定。</td></tr>
<tr><td><strong><a href="https://www.ithome.com/1/043/144.htm">三星暂缓 Galaxy AI Premium 订阅</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 21:24</span></td><td>原计划 $4.99/月，现推迟。对用户是「暂时不用付」，但没有官方时间表与国区口径，不算可兑现福利。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：11 源里 3 源正常，取回 28 条；行情只作快照，攻击事件压到观察</strong></summary>
<p><strong>取数</strong>：<code>--source crypto</code> 的 11 个源里 <code>theblock</code>、<code>panews</code>、<code>fng</code> 正常，共 28 条（theblock 12 / panews 15 / fng 1）；<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 全部不通。所以本篇没有交易所公告原文、没有合约地址、没有 CoinGecko/CMC 热搜，行情只引用 PANews 标题里的「BTC 跌破 $43,000」与 alternative.me 的恐惧贪婪指数 6。</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认内容</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td>Initia 被攻击</td><td>损失约 $350 万，不到两个月第三次</td><td><a href="https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-">TheBlock</a></td></tr>
<tr><td>BTC 行情</td><td>跌破 $43,000，日内 -4.62%，ETF 净流出</td><td>PANews／<a href="https://www.theblock.co/news/markets/2026-12-16-bitcoin-stalls-below-44000-etf-outflows-raise-doubts">TheBlock</a></td></tr>
<tr><td>恐惧贪婪指数</td><td><strong>6</strong>（Extreme Fear），只作语境底数</td><td><a href="https://alternative.me/crypto/fear-and-greed-index/">alternative.me</a></td></tr>
<tr><td>Coinbase 代币化 ETF</td><td>在 Base 发行跟踪 IBIT 等 11 只 iShares ETF 的代币</td><td>TheBlock</td></tr>
<tr><td>Robinhood 信托牌照</td><td>向 OCC 申请国家信托银行执照，做加密托管</td><td>PANews</td></tr>
<tr><td>Curve 接入 Chainlink</td><td>Block Oracle 与 LayerZero 并行</td><td>TheBlock</td></tr>
<tr><td>USDT 市值</td><td>超 1,716 亿美元，再超以太坊升至第二</td><td>PANews</td></tr>
<tr><td>24h 爆仓</td><td>全网 4.32 亿美元，主爆多单</td><td>PANews</td></tr>
<tr><td>Tornado Cash 案</td><td>法院定 2027-01-08 口头裁决 Roman Storm 无罪动议</td><td>TheBlock</td></tr>
<tr><td>AI 论文与比特币密码学</td><td>ECDLP 亚指数预印本，未评审、无实现</td><td>GitHub／HN</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">边界：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情数字只在「HH:MM 快照」意义上成立，不追第二天价格。交易所公告原文与合约地址这一轮全缺，涉及上币/充提的条目一律没写。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：<code>radar_fetch.py --all --days 2</code>，25 源，窗口内 <strong>150 条 / 去重后 150 条</strong>，12 源正常、1 源允许空、12 源异常（11 源网络不通，其中 <code>creleases</code> 是 GitHub API 限流、<code>appstore</code> 是 <code>t.me</code> 预览页不通；<code>epic</code> 解析 0 条）。<strong>② 验真</strong>：打开 Ubiquiti UniFi Remote 官方博客、<code>openai/plugins</code> README、小众软件 iPhone Backup 与周刊原文、IT之家 Adobe / 微软 / 美光 / 三星四篇；Steam 价格走官方 featured 接口，截止按 UTC 折算北京时间；Adobe 另有 TechCrunch、PetaPixel 双边对照。二手转述的优惠、固件与安全事件全部压进观察，不写进「值得」。<strong>③ 分级</strong>：🔥 0 / ⭐ 5 / 👀 13。<strong>④ 存档与发布</strong>：同一天只保留一个文件，本日落盘 <code>_posts/2026-12-17-info-radar.md</code>，线上地址 <a href="https://oxygc.github.io/posts/info-radar-2026-12-17/">/posts/info-radar-2026-12-17/</a>，上线以 Actions 结论 + 首页 last-modified + sitemap 三件套为准。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成，Pages 推送后以 Actions 与 sitemap 回读为准）。模型 <code>DeepSeek-V4.1-Flash</code>；平台未回传精确 token 与积分，Token 为会话估算值（输入约 9 万 / 输出约 2 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th>条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>ithome</td><td>25</td><td>正常</td><td>直连，12-16 当日稿为主</td></tr>
<tr><td>hackernews</td><td>22</td><td>正常</td><td>HN 首页 30 条里取 22 条</td></tr>
<tr><td>producthunt</td><td>21</td><td>正常</td><td>—</td></tr>
<tr><td>lobsters</td><td>18</td><td>正常</td><td>—</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>中文转述</td></tr>
<tr><td>github-trending</td><td>12</td><td>正常</td><td>star 数与描述已按页面字段取</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>steam</td><td>10</td><td>正常</td><td>官方 featured 接口，截止为 UTC 折算</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>优惠类二手源，进观察</td></tr>
<tr><td>lowendbox</td><td>2</td><td>正常</td><td>RackNerd 活动、SLA 评论</td></tr>
<tr><td>ruanyifeng</td><td>1</td><td>正常</td><td>周刊第 423 期</td></tr>
<tr><td>fng</td><td>1</td><td>正常</td><td>恐惧贪婪指数 6</td></tr>
<tr><td>appinn</td><td>1</td><td>允许空</td><td>本轮 1 条 QNAP 备份</td></tr>
<tr><td>epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>拉到了页面但解析 0 条（改版嫌疑）</td></tr>
<tr><td>v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，TLS 握手被断</td></tr>
<tr><td>hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，TLS 握手被断</td></tr>
<tr><td>binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，交易所公告缺失</td></tr>
<tr><td>exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，无 24h 异动榜</td></tr>
<tr><td>cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>GitHub API 403 限流</td></tr>
<tr><td>coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页不通，iOS 限免本轮为 0</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：Binance / CoinGecko / CMC / App Store / CoinDesk 同一批同时不通，问题在出口与限流，不是站点改版；<code>epic</code> 仍是「有响应但解析 0 条」，明天若还是 0 就手工对照页面结构改正则。境内源（IT之家、PANews、idcspy、阮一峰）全绿，说明脚本本身没问题。昨日报过的 openpilot 1.0、Gemini Decision 2、Lyria 4、hotd0g 零日、文心停运，本轮按旧闻过滤，不重复占版面。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：本地存档 <code>~/aigc/info-radar/daily/2026-12-17.md</code>；Pages 稿 <code>_posts/2026-12-17-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-17/">/posts/info-radar-2026-12-17/</a>，以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。</p>
</details>
