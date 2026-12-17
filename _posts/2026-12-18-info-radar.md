---
title: "资讯雷达 2026-12-18｜Steam 冬促最后 1.5 小时、Epic 送沙石镇时光、PHP 高危补丁已发、Dirty Wrap 覆盖全部内核"
author: OxYGC
date: 2026-12-18 00:25:00 +0800
permalink: /posts/info-radar-2026-12-18/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Steam, Epic限免, PHP, 安全漏洞, Redis, PgBouncer, 币圈]
description: "2026-12-18 当日唯一一份，00:20–00:35 取数：25 个来源里 11 源正常、14 源异常，取回 112 条、去重后 96 条。Steam 冬促 02:00 收口、Epic 送《沙石镇时光》到 12-19 00:00、PHP 五分支高危补丁已发、Dirty Wrap 提权覆盖 4.20 起全部内核、Redis 确认 26 个库备份被取走；🔥 1 条、⭐ 6 条、👀 12 条。"
---

本篇是 2026-12-18 的**当日唯一一份**，取数窗口 **00:20–00:35（北京时间）**。25 个来源里 **11 源正常、14 源异常**：`v2ex`、`hf`、`appstore` 报 URLError，`epic` 抓到响应但解析 0 条，币圈组 11 个源里只有恐惧贪婪指数返回，其余逐个超时、整组在 400 秒硬超时被截断。三组合计取回 **112 条**，合并去重后 **96 条**，最后留下 **🔥 1 / ⭐ 6 / 👀 12**。

今晚最紧的是 **Steam 冬促 02:00 收口**，只剩一个多小时；Epic 圣诞 15 连送第二弹《沙石镇时光》还要到 **12-19 00:00**；PHP 五个分支的高危补丁已经在 12-17 发完，**Dirty Wrap** 内核提权从 4.20 一直到 7.4-rc6 全中，Redis 也确认了 26 个入门级库的备份被取走。

## 值得看（6）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按时间排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:20%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今晚 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬促收官</strong></td>
<td style="padding:9px 8px 9px 0;">Dying Light 2 ¥19.8、ASTRONEER ¥10.8、Overcooked ¥6.8、GTA V 增强版 ¥74.5（Bannerlord / Palworld 01:00 截止）</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-19 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic：沙石镇时光</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取永久入库，原价 Steam 国区 98 元</td>
<td style="padding:9px 8px 9px 0;">Epic 领取页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">已发布</td>
<td style="padding:9px 8px 9px 0;"><strong>PHP 五个分支安全更新</strong></td>
<td style="padding:9px 8px 9px 0;">8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1，修多个高危漏洞；按你的分支直接升</td>
<td style="padding:9px 8px 9px 0;">php.net</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Dirty Wrap 内核提权</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-145930，普通用户可提权到 root；跟发行版内核更新，或先禁用 <code>tls</code> 模块</td>
<td style="padding:9px 8px 9px 0;">发行版安全源</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;margin:14px 0 8px;"><strong>Steam 冬促价格（官方接口，12-18 00:23 取）</strong></p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:5px 8px 5px 0;">游戏</th><th style="padding:5px 8px 5px 0;">现价</th><th style="padding:5px 8px 5px 0;">折扣</th><th style="padding:5px 8px 5px 0;">原价</th><th style="padding:5px 8px 5px 0;">截止</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Dying Light 2 重装上阵</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥19.80</td><td style="padding:6px 8px 6px 0;">-90%</td><td style="padding:6px 8px 6px 0;">¥198.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ASTRONEER</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥10.80</td><td style="padding:6px 8px 6px 0;">-90%</td><td style="padding:6px 8px 6px 0;">¥108.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Overcooked</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥6.80</td><td style="padding:6px 8px 6px 0;">-90%</td><td style="padding:6px 8px 6px 0;">¥68.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">GTA V 增强版</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥74.50</td><td style="padding:6px 8px 6px 0;">-50%</td><td style="padding:6px 8px 6px 0;">¥149.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Palworld 幻兽帕鲁</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥75.60</td><td style="padding:6px 8px 6px 0;">-30%</td><td style="padding:6px 8px 6px 0;">¥108.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01:00</td></tr>
<tr><td style="padding:6px 8px 6px 0;">Mount &amp; Blade II: Bannerlord</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥99.20</td><td style="padding:6px 8px 6px 0;">-60%</td><td style="padding:6px 8px 6px 0;">¥248.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01:00</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 2px;">另有 Big Walk ¥58.50（-25%）、Resident Evil Requiem ¥198.36（-43%）、空战奇兵8 ¥208.60（-30%），同为 02:00 截止；Stuck On Me ¥15.20 到 12-25 02:00。<a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 中国区特惠页</a> ｜ 核实于 12-18 00:23（官方 <code>featuredcategories</code> 接口，截止已由 UTC 折算北京时间）</p>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 圣诞 15 连送第二弹：沙石镇时光 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-19 00:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>《沙石镇时光》（My Time at Sandrock）本期免费，领取后永久入库。这是圣诞 15 连送的第二弹，24 小时一换，错过就等下一款。</p>
    <p>官方接口读到 <code>discountPrice = 0</code>，活动窗口 <code>2026-12-17T16:00Z → 2026-12-18T16:00Z</code>，即北京时间 12-18 00:00 到 12-19 00:00。Steam 国区原价 98 元（IT之家口径）。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 官方领取页</a> ｜ 核实于 12-18 00:26（官方 <code>freeGamesPromotions</code> 接口）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">PHP 8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1 同日发布 ｜ <span style="color:#c0392b;">修多个高危漏洞</span> ｜ <span style="color:#6b7280;">无截止，今天升完</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>五个仍在维护的分支同一天发补丁，这种「全线一起动」的节奏通常对应同一批高危修复。php.net 存档页已列出这五个版本的发布条目，发布日期均为 2026-12-17。</p>
    <p>按你实际跑的分支选版本：8.2 → 8.2.37、8.3 → 8.3.38、8.4 → 8.4.29、8.5 → 8.5.14、8.6 → 8.6.1。升之前先看自己有没有扩展被这些补丁影响，别只改 tag。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.php.net/archive/2026.php">php.net 2026 发布存档</a> ｜ 核实于 12-18 00:26</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">CVE-2026-145930「Dirty Wrap」：4.20 起全部内核可提权 ｜ <span style="color:#c0392b;">普通用户 → root</span> ｜ <span style="color:#6b7280;">尽快补内核</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>问题出在 kTLS（Linux 的 TLS 模块）：任何非特权用户都能通过覆盖「只读文件」的 page cache 来提权到 root，影响范围从 v4.20（2018）一直覆盖到 v7.4-rc6。报告人在 6 个主流发行版的默认配置下都复现成功。</p>
    <p>能做的两件事：跟发行版内核安全更新（发行版会回移补丁，不必等主线版本号），或者在补丁到位前禁用 <code>tls</code> 模块。自建机器、容器宿主、NAS 都算受影响面。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://seclists.org/oss-sec/2026/q4/1214">oss-sec 原文</a> ｜ 核实于 12-18 00:27（报告人原文，未复现利用代码）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">PgBouncer 1.26.2 一次修 10 个 CVE ｜ <span style="color:#1a7f37;">升级到 1.26.2</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>最要紧的是 CVE-2026-145678：<code>auth_query</code> 返回 NULL 口令时，PgBouncer 1.6.0–1.26.1 会把用户密码存成字符串 <code>md5</code>，然后接受 <code>md5</code> 作为合法密码。默认 <code>auth_query</code> 下，口令已过期（<code>VALID UNTIL</code> 在过去）的角色就会命中；换成自定义 <code>auth_query</code> 时，没有口令的角色同样命中。</p>
    <p>也就是说：只要你前面挂着 PgBouncer，且库里有「口令过期 / 无口令」的角色，未认证的人知道角色名就能登进来。1.26.2 是 2026-12-15 发布的安全版。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.pgbouncer.org/changelog.html#pgbouncer-126x">官方 changelog</a> ｜ 核实于 12-18 00:28</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Redis 确认安全事故：26 个入门级库的 8.4 MB 备份被取走 ｜ <span style="color:#c0392b;">影响面：入门级第三方托管库</span> ｜ <span style="color:#6b7280;">自查备份与凭据</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Redis 官方 12-16 更新说明：开发系统的内部仓库暴露了少量凭据，攻击者取走了 <strong>26 个</strong>通过第三方服务购买的入门级 Redis 数据库的 <strong>8.4 MB</strong> 备份数据，其余层级未受影响，官方已直接联系受影响的库主。</p>
    <p>同一份公告里还提到包签名与 APT key 的更新安排。如果你用 Redis Cloud 入门档，去控制台确认备份与账号凭据；自建 Redis 不受这条影响，但仍要确认没有把 6379 裸奔在公网。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://redis.io/blog/security-incident-redis-development-systems-122026/">Redis 官方说明</a> ｜ 核实于 12-18 00:27（原文措辞：8.4 MB / 26 entry level databases）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">DeepSeek 语音聊天功能上线 ｜ <span style="color:#6b7280;">产品更新</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 12-17 晚间报道，DeepSeek 客户端上线语音聊天入口。对做 Agent 和语音链路的同学来说，这是一个可以直接对比中文语音交互体验的新样本。</p>
    <p>注意：本条只核到源站报道，没有打开 App 实测，功能可用性与灰度范围以你客户端看到的为准。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/043/783.htm">IT之家报道</a> ｜ 核实于 12-18 00:20（源站 RSS）</p>
  </div>
</details>

## 观察（12）、币圈那一轮与方法

<details>
<summary><strong>观察清单：12 条，全部标了存疑原因</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>RackNerd 1GB VPS $21.99/年</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 活动文</span></td><td style="padding:8px 8px 8px 0;">只核到活动原文，没回 racknerd.com 核对库存与续费价；标题里的「抽奖码」也不构成报价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Zenlayer 圣诞 7 折、最高 $200 代金券</strong></td><td style="padding:8px 8px 8px 0;">仅 idcspy 转述，未打开官方活动页；返现类要满足消费门槛。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Namecheap .com $11.38/年、主机最高 66% 折扣</strong></td><td style="padding:8px 8px 8px 0;">仅二手转述，未核官方页；域名首年价与续费价通常不是一回事。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>HostArmada VPS 低至 $3.28/月</strong></td><td style="padding:8px 8px 8px 0;">仅二手转述；低价档多为首购限时价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>ScalaHosting 共享主机 $2.95/月</strong></td><td style="padding:8px 8px 8px 0;">仅二手转述，同上。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>飞跨浏览器 28 元/月、达人精灵 5.8 折</strong></td><td style="padding:8px 8px 8px 0;">idcspy 广告位转述，属营销稿，不构成可核实报价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Anna's Archive「The end」居 HN 榜首</strong><br><span style="color:#8a9099;font-size:12px;">3651 分 / 950 评</span></td><td style="padding:8px 8px 8px 0;">只核到 HN 讨论与站点页，发布方一手声明没打开，性质（关站／改名／法律动作）无法确认。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>加拿大 C-22 通过、Windscribe 宣布离开</strong></td><td style="padding:8px 8px 8px 0;">HN 与 OpenMedia 表态文，法案原文与生效条款未读。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>iOS「不允许」仍被调用相机（CVE-2026-86990）</strong></td><td style="padding:8px 8px 8px 0;">仅个人博客复现帖，无 Apple 公告或 CVE 数据库条目可核。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>鸿海子公司近百颗 B200 芯片失窃</strong></td><td style="padding:8px 8px 8px 0;">仅 IT之家转述，没有警方或公司公告原文。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美光 250 亿美元在美建 HBM 封装基地</strong></td><td style="padding:8px 8px 8px 0;">IT之家转述，官方新闻稿未打开；对个人今天没有可执行动作。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 8（Extreme Fear）</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 官方接口</span></td><td style="padding:8px 8px 8px 0;">数字本身不是信息，只作语境；不给方向、不给目标价。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：11 源只回 1 个，交易所公告与合约地址全缺</strong></summary>
<p><strong>取数</strong>：<code>--source crypto</code> 按顺序跑 <code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code> 时逐个超时，只有第 6 个 <code>fng</code> 返回 1 条（指数 8）；整组在 400 秒硬超时被截断，后面的 <code>ethblog</code>、<code>creleases</code>、<code>coindesk</code>、<code>theblock</code>、<code>panews</code> 本轮没轮到。</p>
<p>所以这一篇<strong>没有任何上币、下架、充提开关或服务降级的条目</strong>——不是没有消息，是公告原文没取到，按规则不写。行情只有一个情绪快照：恐惧贪婪指数 <strong>8</strong>（Extreme Fear），来源 alternative.me。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。指数 8 只说明「某一刻的情绪」，不追第二天价格。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：<code>radar_fetch.py</code> 按 <code>news</code> / <code>deal</code> / <code>crypto</code> 三组分跑，<code>--days 2</code>。news fetched=75（8 源，2 错）、deal fetched=36（6 源，2 错）、crypto 仅 1 条并超时截断，合计 112 条、去重后 96 条。<strong>② 验真</strong>：打开 php.net 发布存档、oss-sec 的 Dirty Wrap 原文、PgBouncer 官方 changelog、Redis 官方事故说明；Steam 价格与截止、Epic 活动窗口全部走官方接口。<strong>③ 分级</strong>：🔥 1 / ⭐ 6 / 👀 12。<strong>④ 存档与发布</strong>：本地 <code>/root/aigc/info-radar/daily/2026-12-18.md</code>；Pages 稿 <code>_posts/2026-12-18-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-18/">/posts/info-radar-2026-12-18/</a>。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>15</td><td>正常</td><td>12-17 晚间稿</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>15</td><td>正常</td><td>首页高分条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>15</td><td>正常</td><td>—</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>12-17 当日榜</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>11</td><td>正常</td><td>star 数未独立复核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>优惠二手源，整批进观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>10</td><td>正常</td><td>官方接口，UTC 折算</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>RackNerd 活动、MXroute 评论</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng-weekly / appinn / fng</td><td>1 / 1 / 1</td><td>正常</td><td>第 422 期、QNAP 备份、指数 8</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex / hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，403 类需浏览器桥</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>有响应但解析 0 条，改版嫌疑</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页不通，iOS 限免本轮为 0</td></tr>
<tr><td style="padding:6px 8px 6px 0;">binance / exstatus / coingecko / cgmarkets / cmc / ethblog / creleases / coindesk / theblock / panews</td><td>0</td><td style="color:#c0392b;">ERR</td><td>逐个超时，组在 400 秒被截断，后 5 源未轮到</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：境外币圈 API 整批超时，境内源（IT之家、idcspy、阮一峰）与 GitHub/HN 全绿，问题在出口与限流，不是脚本解析坏了；<code>epic</code> 属于「有响应、解析 0 条」，明天还是 0 就手工对照页面结构改正则。昨日报过的 Steam 冬促、PHP 补丁预告、Dirty Wrap、Redis 泄露，本轮按同一事件续报（不是重复条目）。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：本地存档 <code>/root/aigc/info-radar/daily/2026-12-18.md</code>；Pages 稿 <code>_posts/2026-12-18-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-18/">/posts/info-radar-2026-12-18/</a>，以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。</p>
</details>
