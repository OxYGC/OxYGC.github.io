---
title: "资讯雷达 2026-12-17｜Steam 冬促剩 13 小时、Linux 全版本提权漏洞、PHP 今晚发 CRITICAL 补丁"
author: OxYGC
date: 2026-12-17 12:20:00 +0800
permalink: /posts/info-radar-2026-12-17/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam, 安全漏洞, Linux, PHP, Redis, NAS, 币圈]
description: "2026-12-17 当日唯一一份，12:20–12:40 更新取数：25 源里 13 正常（含 1 允许空）、12 异常，取回 124 条。Steam 冬促 12-18 02:00 收口、今晚 22:00 PHP 发最高危补丁、Dirty Wrap 提权漏洞覆盖 4.20 起全部内核、Redis 26 个库备份被拿走；🔥 0 条、⭐ 5 条、👀 15 条。"
---

本篇仍是 2026-12-17 的**当日唯一一份**，早间 00:28 那版已被这次取数覆盖。本轮取数窗口 **12:20–12:40（北京时间）**，25 个来源里 **13 源正常（含 1 源允许空结果）、12 源异常**（境外 API 与需登录态站点整批超时，`epic` 解析 0 条，`appstore` 的 `t.me` 预览页不通），`--days 2` 窗口内合并取回 **124 条**。

中午这轮最值得动手的是四件事：Steam 冬促只剩 **约 13 小时**（12-18 02:00）；**今晚 22:00–22:30** PHP 官方发最高危安全版；**Dirty Wrap** 内核提权漏洞从 4.20 一直到 7.4-rc6 全中，6 个发行版默认配置可复现；Redis 确认 26 个入门级数据库的备份被攻击者取走。**🔥 0 条、⭐ 5 条、👀 15 条**。

## 值得看（5）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按时间排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:20%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今晚 22:00</td>
<td style="padding:9px 8px 9px 0;"><strong>PHP 最高危安全版</strong></td>
<td style="padding:9px 8px 9px 0;">14:00–14:30 UTC 发布，覆盖所有仍受支持的 PHP 版本，最高等级 CRITICAL；发布后第一时间升级</td>
<td style="padding:9px 8px 9px 0;">php.net</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬促收口</strong></td>
<td style="padding:9px 8px 9px 0;">Dying Light 2 ¥19.8、ASTRONEER ¥10.8、Palworld ¥75.6、Bannerlord ¥99.2（01:00 截止）；过期回原价</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Dirty Wrap 内核提权</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-145930，普通用户可提权到 root；补内核到 6.1.195 / 6.6.165 / 6.12.122 / 6.18.68 / 7.3.9，或先屏蔽 <code>tls</code> 模块</td>
<td style="padding:9px 8px 9px 0;">发行版安全源</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>自查 Redis 凭据</strong></td>
<td style="padding:9px 8px 9px 0;">攻击者用被盗 GitHub token 取走 26 个库的 8.4 MB 备份；官方已吊销 token 并换签名密钥，自建实例该轮换密码</td>
<td style="padding:9px 8px 9px 0;">Redis 公告</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">PHP 与 Steam 的时间都已折算成北京时间；Steam 截止取自商店 <code>featuredcategories</code> 接口的 UTC 字段（18:00Z＝次日 02:00）。Dirty Wrap 与 Redis 两条都打开了官方原文（oss-sec 邮件、Redis 博客），不是二手转述。</p>
</div>

<details open>
<summary><strong>Steam 冬促最后 13 小时：Dying Light 2 ¥19.8、ASTRONEER ¥10.8、Palworld ¥75.6</strong> ｜ <span style="color:#c0392b;font-weight:700;">12-18 02:00 截止</span> ｜ Steam 官方接口</summary>
<p>官方 <code>featuredcategories</code> 接口这一轮取到 10 条国区特惠，价格是人民币口径。<strong>Dying Light 2: Reloaded Edition</strong> ¥198→<strong>¥19.8（-90%）</strong>，<strong>ASTRONEER</strong> ¥108→<strong>¥10.8（-90%）</strong>，<strong>Palworld / 幻兽帕鲁</strong> 现价 <strong>¥75.6</strong>，<strong>Mount &amp; Blade II: Bannerlord</strong> 现价 <strong>¥99.2</strong>，<strong>GTA 5 增强版</strong> 现价 ¥74.5，<strong>RESIDENT EVIL Requiem</strong> 现价 ¥198.36，<strong>ACE COMBAT 8</strong> 现价 ¥208.6。另有例外一条：<strong>樱之诗 −于樱之森上飞舞−</strong> ¥94.4 到 <strong>12-31 02:00</strong> 才结束。</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">现价</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Dying Light 2: Reloaded Edition</td><td><strong>¥19.80</strong></td><td>12-18 02:00</td></tr>
<tr><td>ASTRONEER</td><td><strong>¥10.80</strong></td><td>12-18 02:00</td></tr>
<tr><td>Palworld / 幻兽帕鲁</td><td><strong>¥75.60</strong></td><td>12-18 01:00</td></tr>
<tr><td>Mount &amp; Blade II: Bannerlord</td><td><strong>¥99.20</strong></td><td>12-18 01:00</td></tr>
<tr><td>GTA 5 增强版</td><td><strong>¥74.50</strong></td><td>12-18 02:00</td></tr>
<tr><td>RESIDENT EVIL Requiem</td><td><strong>¥198.36</strong></td><td>12-18 02:00</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：今晚下单，<strong>截止 12-18 02:00</strong>（Palworld 与 Bannerlord 是 01:00）。这只是 12:20 的接口快照，价格以商店页实时显示为准；本轮 Epic 周免解析 0 条，<strong>本周 Epic 限免没取到，不猜</strong>。核实于 2026-12-17 12:20（<a href="https://store.steampowered.com/specials">Steam 特惠页</a>）。</p>
</details>

<details open>
<summary><strong>Dirty Wrap：CVE-2026-145930，普通用户提到 root，4.20 之后的内核全中</strong> ｜ <span style="color:#c0392b;font-weight:700;">已修复版本已发布</span> ｜ oss-sec 原文</summary>
<p>漏洞在 Linux 的 <strong>kTLS</strong> 模块：它把 <code>send()</code> 的缓冲与 <code>splice()</code> 加进来的页混排成一个环，只靠上一次调用留下的游标做记账、没有任何检查；只要让 <code>send()</code> 的起始地址正好接上一条目的末尾，内核就会把「只读文件的页缓存」当成可写目标，从而<strong>覆盖任意文件页缓存并提权到 root</strong>。影响范围：<strong>v4.20（2018-12-23）到 v7.4-rc6</strong>，修复于 2026-12-14 进入稳定分支，版本是 <strong>6.1.195、6.6.165、6.12.122、6.18.68、7.3.9</strong>。作者在 6 个主流发行版的默认配置上实测成功，容器内也能打到宿主 root（Ubuntu 22.04 / 24.04、SLES 16.1 在 AWS 上会自行加载 tls 模块）。RHEL 8.10 的 4.18 内核回移了相关代码，同样受影响。</p>
<p><strong>该做什么</strong>：能升级就先把内核升到对应修复版本；一时升不了，先阻止模块加载——<code>echo "install tls /bin/false" | sudo tee /etc/modprobe.d/dirtywrap.conf</code>，再 <code>sudo modprobe -r bonding tls</code>，最后用 <code>lsmod | grep -w tls</code> 确认没有输出。<strong>只写 blacklist 不够</strong>，因为 Ubuntu / SLES 在 AWS 上会主动加载；这条没有截止时间，属长期补丁。核实于 2026-12-17 12:36（<a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec 2026-12-16 原文</a>）。</p>
</details>

<details open>
<summary><strong>PHP 今晚 22:00–22:30 发最高危安全版：所有受支持版本都要升</strong> ｜ <span style="color:#c0392b;font-weight:700;">今天 22:30 前关注</span> ｜ php.net 公告</summary>
<p>PHP 安全团队公告：安全版本定于 <strong>2026-12-17 14:00–14:30 UTC</strong>（北京时间 <strong>今晚 22:00–22:30</strong>）发布，覆盖<strong>所有仍受支持的 PHP 版本</strong>，属于每四周一次的固定安全窗口，但这次<strong>最高等级为 CRITICAL</strong>。公告同时写明：评为 CRITICAL 的问题需要<strong>非默认配置或不常见环境</strong>才可触发——也就是不必恐慌，但不能拖。</p>
<p><strong>该做什么</strong>：今晚 22:30 后看一眼官方下载页与 ChangeLog，按你跑的 8.3 / 8.4 / 8.5 对应版本升级；生产环境先走一遍测试再发。发布前后没有「提前打补丁」的路径，只能等版本落地。核实于 2026-12-17 12:37（<a href="https://www.php.net/archive/2026.php">php.net 2026 年 12 月 16 日公告</a>）。</p>
</details>

<details>
<summary><strong>Redis 安全事件：26 个入门级数据库的 8.4 MB 备份被取走，官方已吊销 GitHub token</strong> ｜ <span style="color:#1a7f37;font-weight:700;">已处置</span> ｜ Redis 官方博客</summary>
<p>Redis 在 12-16 的更新公告里确认：攻击者用<strong>被盗的 GitHub token</strong> 向公开与内部仓库注入恶意 workflow，借内部仓库执行拿到少量凭据，最终取走<strong>少量共 26 个「通过第三方渠道购买、托管在 Redis 管理存储上」的入门级实例的 8.4 MB 备份</strong>。官方已吊销相关 token、替换开源版签名密钥（APT 与 RPM 分开），并声明<strong>没有任何官方客户端库受影响</strong>，发行日志与 Docker Hub 活动中也<strong>没有确认到包或镜像被篡改</strong>。</p>
<p><strong>该做什么</strong>：如果你用的是 Redis Cloud 入门实例，直接看官方是否已通知并改数据库密码；自建 Redis 则顺手核对 <code>requirepass</code> / ACL、是否有公网暴露、备份存哪。别因为「没被篡改」就跳过轮换——备份里可能有业务数据。核实于 2026-12-17 12:38（<a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Redis 官方 12-16 公告</a>）。</p>
</details>

<details>
<summary><strong>Anna's Archive 关站：官方首页确认被执法行动锁死服务器，可能就此结束</strong> ｜ <span style="color:#c0392b;font-weight:700;">服务已停</span> ｜ 站点首页原文</summary>
<p>首页现在只剩一条声明：因「看起来是执法行动」，团队<a href="https://annas-archive.gl/">被锁在服务器之外</a>，志愿团队人身无碍，但没有服务器与数据访问就无法继续运营，「这很可能就是 Anna's Archive 的终点」。数据「大部分已被志愿者与少数公司备份」，会探索长期保存方案；捐款渠道同样被封，原文提到每月捐款本来也只是勉强够服务器开销。</p>
<p><strong>该做什么</strong>：别再把它当唯一来源，需要留的资料趁早存本地；<strong>不要向任何自称「恢复访问 / 代下 / 迁移镜像」的站点付款</strong>，这类站点在关站期最容易出来收钱。核实于 2026-12-17 12:34（<a href="https://annas-archive.gl/">annas-archive.gl 首页声明</a>）。</p>
</details>

## 观察（15）、币圈那一轮与方法

<details open>
<summary><strong>观察清单（15 条）：一手未核、只有二手转述、或属于行情描述</strong></summary>
<table>
<thead><tr><th style="text-align:left;width:30%;">条目</th><th style="text-align:left;">为什么只到观察</th></tr></thead>
<tbody>
<tr><td><strong>Namecheap 假日特惠</strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-16 16:09</span></td><td>称 .com 低至 $11.38/年、域名最高 97% 折扣，主机 / 企业邮箱 / SSL 最高 66%。只有中文二手转述，<strong>没打开 Namecheap 官方活动页核价与截止</strong>，首年价与续费价也没分清。</td></tr>
<tr><td><strong>主机商圣诞促销合集</strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-16</span></td><td>HostArmada 84%（VPS $3.28/月起）、ScalaHosting 69%（$2.95/月起）、GreenGeeks 87%（$1.95/月起）、Jtti 香港首月 5 折（$199/月）、NovixLink 季付 5 折、Network Solutions 组合 8 折。全部二手，价格与续费同价未核。</td></tr>
<tr><td><strong>idcspy 三篇新品/促销稿</strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-17 09:55–11:36</span></td><td>飞跨浏览器月付 28 元、达人精灵会员 1399 元/年（优惠码 SPY 5.8 折）、极目数据 MCP 增至 29 个工具。都是带优惠码的导购稿，属营销内容，<strong>不进「值得」</strong>。</td></tr>
<tr><td><strong>腾讯混元 Hy Image3.5 / 阿里 HappyWan 4K HDR</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 / PANews 2026-12-17 11:06–11:39</span></td><td>混元新图像模型主打 Agentic 创作；HappyWan 上线 4K 与 4K HDR 模式。两条都只有媒体稿，<strong>没核官方定价、额度与开放地区</strong>，先记在这里。</td></tr>
<tr><td><strong>Xorg-Server 26.1.0 发布</strong><br><span style="color:#8a9099;font-size:12px;">xorg-announce / Phoronix 2026-12-16</span></td><td>五年来的首个大版本。对跑 X11 的机器有意义，但升级收益与 Wayland 迁移成本因人而异，不构成今天必须动的动作。</td></tr>
<tr><td><strong>HDMI 保护被 AI 撕开，可录 4K Netflix</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-17 11:56</span></td><td>研究员用 AI 攻破 HDCP，声称影响 31 个品牌、303 款显示器。属安全研究报道，<strong>原始论文与厂商回应都没核</strong>，也不建议任何人照做。</td></tr>
<tr><td><strong>美光 5X00 SSD 固件缺陷</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 22:16</span></td><td>通电满 65,535 小时后读写可能掉到约 1 MB/s；5100 升 L013、5200（U.2）升 F006，5300/5400 暂无修复版。<strong>戴尔公告原文未打开</strong>，装了就按 SN 去支持页查。</td></tr>
<tr><td><strong>Microsoft 365 三款伴侣应用停用</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 22:46</span></td><td>Calendar / People / Files 已于 12-16 停用，数据不删但不再更新，卸载任一款即整组移除。影响仅「少三个入口」，<strong>微软支持页原文未打开</strong>。</td></tr>
<tr><td><strong>华硕 XG259QDPG / LG 45GX950C</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-17 12:01 / 11:07</span></td><td>24.5" FHD 560Hz OLED（峰值 1800nits）与 45" 5K2K 165Hz（1700nits）两款显示器预告/上架。只有媒体口径，<strong>国行价格与开售时间未核</strong>。</td></tr>
<tr><td><strong>PHP / Redis 之外的两条法律与标准消息</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 / PANews 2026-12-17 11:34</span></td><td>《机器人产品标识码》国标发布、2027-02-01 实施；Epic 称法院抽样核查证实苹果隐匿案件文件。两者对个人今天都没有可执行动作。</td></tr>
<tr><td><strong>Bithumb 上线 GEN 韩元交易对</strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-17 11:15</span></td><td>交易所上新只有 PANews 转述，<strong>没回到 Bithumb 公告原文核生效时间与充值开放状态</strong>，也没有合约地址可核，按规则不升级。</td></tr>
<tr><td><strong>Zcash 主网激活 NU8</strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-17 12:04</span></td><td>新增 Bonsai 抗量子透明地址。属项目进展，未核 Zcash 官方发布与钱包兼容性，持币者自己去项目方渠道看升级说明。</td></tr>
<tr><td><strong>SEC 澄清部分借贷池不属证券注册范围</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock 2026-12-17 06:35</span></td><td>监管口径变化，但没核 SEC 原文与适用范围，对个人不构成任何操作依据。</td></tr>
<tr><td><strong>BTC 低于 $44,000、ETH 反弹 6.48%、恐惧贪婪 8</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock / PANews / alternative.me 2026-12-17</span></td><td>BTC 在 $44,000 下方停滞、ETF 资金流出；ETH 报「突破 1400 美元，日内 +6.48%」；情绪指数 <strong>8</strong>（Extreme Fear）。都是某一刻的快照，只作语境，不给方向。</td></tr>
<tr><td><strong>Initia 再被攻击 / Ark 抄底 COIN 与 Circle / USDT 销毁 25 亿</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock / PANews 2026-12-17</span></td><td>Initia 两个月内第三次被攻击、损失约 $350 万；Ark 在 Coinbase 与 Circle 创 52 周低点时买入；Tether 在 TRON 单笔销毁 25 亿 USDT。全是媒体转述，未核官方公告，只作背景。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：11 源里 3 源正常，取回 28 条；行情只作快照，攻击事件压到观察</strong></summary>
<p><strong>取数</strong>：<code>--source crypto</code> 的 11 个源里 <code>theblock</code>、<code>panews</code>、<code>fng</code> 正常，共 28 条（theblock 12 / panews 15 / fng 1）；<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 全部超时或不通。所以本篇没有交易所公告原文、没有合约地址，行情只引用 PANews 标题里的数字与 alternative.me 的指数 8。</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认内容</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td>BTC 行情</td><td>在 $44,000 下方停滞，ETF 净流出令需求存疑</td><td><a href="https://www.theblock.co/news/markets/2026-12-16-bitcoin-stalls-below-44000-etf-outflows-raise-doubts-over-sustained-demand-455803">TheBlock</a></td></tr>
<tr><td>ETH 行情</td><td>报「突破 1400 美元，日内 +6.48%」</td><td>PANews</td></tr>
<tr><td>恐惧贪婪指数</td><td><strong>8</strong>（Extreme Fear）</td><td><a href="https://alternative.me/crypto/fear-and-greed-index/">alternative.me</a></td></tr>
<tr><td>Initia 被攻击</td><td>损失约 $350 万，不到两个月第三次</td><td><a href="https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821">TheBlock</a></td></tr>
<tr><td>Zcash NU8</td><td>主网激活，新增 Bonsai 抗量子透明地址</td><td>PANews</td></tr>
<tr><td>SEC 借贷池口径</td><td>部分借贷池不属证券注册要求</td><td>TheBlock</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">边界：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情数字只在「HH:MM 快照」意义上成立，不追第二天价格。交易所公告原文与合约地址这一轮全缺，涉及上币/充提的条目一律没写。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：<code>radar_fetch.py --all --days 2</code>，25 源，窗口内取回 <strong>124 条</strong>，13 源正常（含 1 源允许空）、12 源异常。<strong>② 验真</strong>：打开 oss-sec 的 Dirty Wrap 原文、php.net 12-16 公告、Redis 官方事件公告、Anna's Archive 首页四条一手页；Steam 价格走官方 featured 接口并按 UTC 折算北京时间。二手转述的优惠、固件与安全事件全部压进观察。<strong>③ 分级</strong>：🔥 0 / ⭐ 5 / 👀 15。<strong>④ 存档与发布</strong>：同一天只保留一个文件，本日稿为 <code>_posts/2026-12-17-info-radar.md</code>（覆盖早间 00:28 版），线上地址 <a href="https://oxygc.github.io/posts/info-radar-2026-12-17/">/posts/info-radar-2026-12-17/</a>，上线以 Actions 结论 + 首页 last-modified + sitemap 三件套为准。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成）。模型 <code>DeepSeek-V4.1-Flash</code>；平台未回传精确 token 与积分，Token 为会话估算值（输入约 8.5 万 / 输出约 1.3 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成，境外源走本机代理出口。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th>条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>ithome</td><td>15</td><td>正常</td><td>12-17 上午稿为主</td></tr>
<tr><td>hackernews</td><td>15</td><td>正常</td><td>首页高分条目</td></tr>
<tr><td>lobsters</td><td>15</td><td>正常</td><td>—</td></tr>
<tr><td>producthunt</td><td>15</td><td>正常</td><td>—</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>中文转述</td></tr>
<tr><td>github-trending</td><td>12</td><td>正常</td><td>star 数与描述已按页面字段取</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>steam</td><td>10</td><td>正常</td><td>官方 featured 接口，截止为 UTC 折算</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>优惠类二手源，进观察</td></tr>
<tr><td>lowendbox</td><td>2</td><td>正常</td><td>RackNerd 抽奖、SLA 评论</td></tr>
<tr><td>ruanyifeng-weekly</td><td>1</td><td>正常</td><td>feed 最新为第 422 期（12-16）</td></tr>
<tr><td>fng-index</td><td>1</td><td>正常</td><td>恐惧贪婪指数 8</td></tr>
<tr><td>appinn</td><td>1</td><td>允许空</td><td>QNAP iPhone 备份</td></tr>
<tr><td>epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>拉到了页面但解析 0 条（改版嫌疑）</td></tr>
<tr><td>v2ex / hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，TLS 握手被断</td></tr>
<tr><td>binance / exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>交易所公告缺失</td></tr>
<tr><td>coingecko / cgmarkets / cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，无热搜与 24h 异动榜</td></tr>
<tr><td>ethblog / creleases / coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，项目方与媒体源缺失</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页不通，iOS 限免本轮为 0</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：CoinGecko / CMC / 交易所 / App Store 同一批同时超时，问题在出口与限流，不是站点改版；<code>epic</code> 仍是「有响应但解析 0 条」，明天若还是 0 就手工对照页面结构改正则。境内源（IT之家、PANews、idcspy、阮一峰）全绿，说明脚本本身没问题。昨日报过的 openpilot 1.0、Gemini Titanium、Lyria 4、hotd0g 零日、文心停运，本轮按旧闻过滤。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：本地存档 <code>~/aigc/info-radar/daily/2026-12-17.md</code>；Pages 稿 <code>_posts/2026-12-17-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-17/">/posts/info-radar-2026-12-17/</a>，以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。</p>
<p style="font-size:13px;color:#6b7280;">投递：本轮状态经飞书（Lark）发出；企业微信机器人「消息」与「通讯录」权限已过期，发送被 850003 拒绝，需在企微工作台重新授权后再补发。</p>
</details>
