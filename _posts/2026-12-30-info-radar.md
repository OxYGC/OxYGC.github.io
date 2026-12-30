---
title: "资讯雷达 2026-12-30 午间更新｜Linux 内核 ConfusedTCP 远程漏洞、Epic 限免剩 11 小时、Steam 冬促 9 款"
author: OxYGC
date: 2026-12-30 12:45:00 +0800
permalink: /posts/info-radar-2026-12-30/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 内核漏洞, Epic限免, Steam冬促, AI动态, 币圈]
description: "2026-12-30 午间版（12:12–12:30 取数与复核）：25 个来源里 13 个有回读、10 个超时、epic 脚本判空后回官方接口手工核，共取回 148 条。CVE-2026-157840「ConfusedTCP」让默认配置的 Linux 可被远程打崩、实验室条件下可执行代码，6.12/6.6/6.1 分支暂无补丁；Epic 本周限免 The Survivalists 剩约 11.6 小时；Steam 冬促 9 款在列到 2027-01-05 02:00。"
---

<p>这是 <strong>2026-12-30 的午间刷新</strong>（12:12–12:30 取数与复核）。按「一天只发一篇、当天已在就原地更新」的口径，本篇覆盖了凌晨 00:14 那版：<strong>25 个来源里 13 个有回读、10 个超时、<code>epic</code> 脚本照旧判 <code>empty</code>（原价与折后价都是 0）</strong>，回官方接口手工核；共取回 <strong>148 条</strong>（脚本 147 + 手工补核 1）。<code>v2ex</code>、<code>hf</code>、<code>appstore</code> 与币圈 7 个接口（交易所公告、行情、项目方一手、CoinDesk）仍然不通，超时后被 <code>timeout</code> 掐掉，没有产出。<code>theblock</code>、<code>panews</code>、<code>fng</code>、<code>idcspy</code>、<code>ithome</code>、<code>hn</code>、<code>lobsters</code>、<code>steam</code> 这些照旧全绿。</p>

<p>午间最该先看的是<strong>一条内核漏洞</strong>：CVE-2026-157840，代号 <strong>ConfusedTCP</strong>，披露在 <code>oss-security</code> 邮件列表（12-29）。它不是「又一个理论漏洞」——<strong>默认配置的 Linux 就可能被远程打崩</strong>，生产条件已复现远程内核 panic，实验室条件下拿到了执行代码。<strong>6.12 / 6.6 / 6.1 这三个稳定分支截至 12-29 还没有补丁</strong>，官方给了 iptables 缓解规则。限免这边没有变化但时间在走：<strong>Epic 的 The Survivalists 只剩约 11.6 小时</strong>，12-31 00:00 换成 Mystery Game 15。分级结果 <strong>🔥 1 / ⭐ 7 / 👀 10</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天就做<br><span style="font-weight:400;font-size:12px;">无官方截止</span></td>
<td style="padding:9px 8px 9px 0;"><strong>CVE-2026-157840 ConfusedTCP</strong></td>
<td style="padding:9px 8px 9px 0;">对外暴露的 Linux 主机先上 iptables 缓解规则；能升 7.3.11 / 6.18.71 的直接升级，6.12/6.6/6.1 只能先缓解</td>
<td style="padding:9px 8px 9px 0;"><code>oss-security</code> 原文</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-31 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11.6 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic 本周限免 The Survivalists</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 15</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">随时<br><span style="font-weight:400;font-size:12px;">系统升级</span></td>
<td style="padding:9px 8px 9px 0;"><strong>deepin 27 正式版</strong></td>
<td style="padding:9px 8px 9px 0;">桌面主力机想尝鲜再升；生产机不要跟</td>
<td style="padding:9px 8px 9px 0;">deepin 官网</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-30T16:00:00Z</code>（12-30 12:12 回读）；Steam 截止来自脚本读到的 <code>discount_expiration=2027-01-04T18:00:00Z</code>；ConfusedTCP 没有「截止」，它的时点是「补丁还没发，先缓解」。</p>
</div>

## 值得看（7）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">CVE-2026-157840「ConfusedTCP」｜ <span style="color:#c0392b;">默认配置可远程打崩，实验室可执行代码</span> ｜ <span style="color:#6b7280;">6.12/6.6/6.1 暂无补丁</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>漏洞本体是 <strong>Linux IP/TCP 栈里的类型混淆</strong>：处理 IPv4 ICMP 错误的代码没有检查「这个 socket 其实跑在 IPv6 上」，攻击者伪造一条引用了 <code>127.0.0.6</code> 的「需要分片」ICMP 错误，就能让内核把越界读到的值当成指针做自增。<strong>同时开了 IPv4 与 IPv6 的服务器都受影响</strong>，三条远程触发路径里有一条在<strong>默认配置</strong>下可用，而且不需要竞态，只需要远程猜中一个值。</p>
    <p>原文给的时间线很硬：<strong>缺陷引入于 v2.6.12-rc2 或更早（2005-04-16），远程可触发起于 v3.6（2012-09-30）</strong>，修在 <strong>v7.4（2026-12-20）</strong>，同时回灌到 <strong>7.3.11、6.18.71</strong>；<strong>6.12、6.6、6.1 三个稳定分支截至 12-29 没有补丁</strong>。影响面：最低是远程内核 panic（4 vCPU + nginx + Ubuntu 24.04 的 VM 上，SYN cookie 路线 48 分钟猜中并打崩），最高是执行代码（实验室里关掉 KASLR，80 分钟把 <code>core_pattern</code> 写成 root 命令；现实门槛是要先拿到哈希碰撞，平均 16.1 小时/台）。</p>
    <p><strong>能做的事</strong>：能升级就升 7.3.11 / 6.18.71 / 7.4；升不了就先按官方缓解规则挡掉那条 ICMP，命令只作用于当前 netns、重启不保留：<code>sudo iptables -I INPUT ! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@...0x7f000006" -j DROP</code>。跑 L2TP over UDP/IPv6 且没绑对端端口的，还得加 <code>net.ipv4.ip_no_pmtu_disc=2</code>——它会关掉 IPv4 路径 MTU 发现，个别链路上会掉性能甚至挂连接，自己权衡。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security 披露原文</a> ｜ <a href="https://lore.kernel.org/linux-cve-announce/2026122913-CVE-2026-157840-a1f1@gregkh/">kernel.org CNA</a> ｜ 核实于 12-30 12:18（原文全文读过，版本与缓解命令为逐字核对）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 本周限免：The Survivalists ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-31 00:00 截止，剩约 11.6 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-30 12:12 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位仍是 <strong>The Survivalists</strong>，窗口 <code>2026-12-29T16:00:00Z</code> → <code>2026-12-30T16:00:00Z</code>，折成北京时间 <strong>12-30 00:00 → 12-31 00:00</strong>，<code>urlSlug</code> 为 <code>holidaysale-mysterygame14-2026</code>。同一份响应里已经挂着下一格：<strong>Mystery Game 15 - Holiday Sale 2026</strong>，<code>2026-12-30T16:00:00Z</code> 起，也就是 12-31 00:00 揭晓。</p>
    <p>和凌晨版比，这条<strong>内容没变、时间少了约 12 小时</strong>：从「剩 23.8 小时」变成「剩 11.6 小时」。0 元领取是永久入库，不是限时试玩；错过就没了，Epic 很少补。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-30 12:12（官方 JSON 接口，价格字段原价与折后价均为 0，故以 <code>endDate</code> 为准）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75、双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本轮脚本读到的 9 款折扣，截止统一是 <code>2027-01-04T18:00:00Z</code>（北京时间 <strong>2027-01-05 02:00</strong>）：</p>
    <table style="width:100%;border-collapse:collapse;font-size:13.5px;">
    <thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;"><th style="padding:6px 8px 6px 0;">游戏</th><th style="padding:6px 8px 6px 0;">现价</th><th style="padding:6px 8px 6px 0;">原价 / 折扣</th></tr></thead>
    <tbody>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Red Dead Redemption 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:600;">¥69.75</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥279.00 / -75%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">双人成行</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:600;">¥39.60</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥198.00 / -80%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">赛博朋克 2077</td><td style="padding:6px 8px 6px 0;">¥89.40</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥298.00 / -70%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Sons Of The Forest</td><td style="padding:6px 8px 6px 0;">¥29.16</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥108.00 / -73%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Stardew Valley</td><td style="padding:6px 8px 6px 0;">¥28.80</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥48.00 / -40%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">GTA V 增强版</td><td style="padding:6px 8px 6px 0;">¥74.50</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥149.00 / -50%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">博德之门 3</td><td style="padding:6px 8px 6px 0;">¥174.20</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥268.00 / -35%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">艾尔登法环</td><td style="padding:6px 8px 6px 0;">¥193.70</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥298.00 / -35%</td></tr>
    <tr><td style="padding:6px 8px 6px 0;">双影奇境</td><td style="padding:6px 8px 6px 0;">¥118.80</td><td style="padding:6px 8px 6px 0;color:#6b7280;">¥198.00 / -40%</td></tr>
    </tbody></table>
    <p style="font-size:12.5px;color:#6b7280;margin-top:10px;"><a href="https://store.steampowered.com/search/?specials=1">Steam 特卖页</a> ｜ 核实于 12-30 12:20（价格取自 Steam 商店接口返回的最终价，含折扣后金额；未逐款打开商品页复核）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">deepin 27 正式版发布 ｜ <span style="color:#6b7280;">时尚任务栏回归，桌面级 AI 助手升级</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 12-30 11:40 报道：<strong>deepin 27 正式版发布</strong>，「时尚任务栏」回归，「小 U 同学」升级为桌面级 AI 能力。对国内 Linux 桌面上手成本敏感的人值得看一眼——它一直是「装完就能用」的那一派。</p>
    <p>边界：本轮只有 IT之家一条转述，<strong>没有打开 deepin 官方发布说明，也没有升级实测</strong>；具体内核版本、AI 能力的本地/云端归属都没核到，所以不给「该不该升」的结论。生产机不要跟新，主力桌面机可以等一两周看社区反馈。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/049/594.htm">IT之家原文</a> ｜ 核实于 12-30 12:22（未回官方发布页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">月之暗面 Kimi 生命科学套件 ｜ <span style="color:#6b7280;">官方称实验室排错能力反超 Claude Opus 5.5</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 12-30 11:28：月之暗面发布 <strong>Kimi 生命科学套件</strong>，主打「用 AI 帮科学家破局研发」，报道里提到<strong>实验室排错能力反超 Claude Opus 5.5</strong>。对做 Agent / 垂直领域工具链的人，值得留意的是「把领域 know-how 包成套件」这个产品形态，而不是又一个通用模型。</p>
    <p>边界：<strong>「反超」是官方口径，本轮没看到第三方评测或基准明细</strong>，也没有套件的开放状态（是否公测、要不要申请）——按规则只报到「有这件事」，不写成结论。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/049/575.htm">IT之家原文</a> ｜ 核实于 12-30 12:24（未拿到官方发布页与评测细节）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">甲骨文拟向博通借款 157 亿美元 ｜ <span style="color:#6b7280;">采购 OpenAI 定制芯片 Jalapeño</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 12-30 11:37：甲骨文拟向博通借款 <strong>157 亿美元</strong>，用于采购 <strong>OpenAI 定制芯片 Jalapeño</strong>。这条的意义不在数字大小，而在<strong>算力采购的资金链条已经从「自有现金」走到「借钱买芯片」</strong>——它同时是 AI 资本开支的风向标和风险点。</p>
    <p>边界：单条媒体转述，<strong>没有博通/甲骨文官方公告可核</strong>；借款结构、期限、担保都没披露。看看就好，不要据此做任何投资判断。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/049/591.htm">IT之家原文</a> ｜ 核实于 12-30 12:25（未回公司公告）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">阮一峰周刊第 425 期：数学末日 ｜ <span style="color:#6b7280;">本周可读的一篇长文入口</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本轮 <code>ruanyifeng</code> 源回读到 <strong>第 425 期「数学末日」</strong>（以及 424 期「Awesome 仓库不再 awesome」）。周刊的价值不在时效，而在于每周把散落的技术写作收成一份可读清单；这两期的题目都跟「AI 时代的手艺与判断力」有关。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruanyifeng.com/blog/">阮一峰的网络日志</a> ｜ 核实于 12-30 12:21（RSS 回读标题，未逐篇打开）</p>
  </div>
</details>

## 观察（10）、币圈快照、来源健康度与本次刷新口径

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">👀 观察（10 条，逐条写存疑原因）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;width:30%;">条目</th><th style="padding:6px 8px 6px 0;">存疑原因</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">glibc「26 年老漏洞、无密码拿 root」</td><td style="padding:6px 8px 6px 0;">来源是一篇研究者文章（HN 860 分），<strong>没有 CVE 编号、没有发行版 advisory 可核</strong>；本地提权而非远程，影响面小一档，等 glibc / 发行版官方确认再跟进</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Marlin-4B：2.6 GB 模型，称 115 T/s 超过 Mistral 24B / Gemma 12B</td><td style="padding:6px 8px 6px 0;">只有 HN 标题（474 分），<strong>没读项目页、没看评测口径</strong>；「小模型打大模型」这类结论要看评测集是否同源</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">英特尔被曝也会频繁写入 SSD：遥测软件单日可达 11.5 GB</td><td style="padding:6px 8px 6px 0;">IT之家转述，<strong>被点名的遥测软件是可选项</strong>；具体机型、默认开关状态未核，不能直接推成「英特尔伤盘」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">微软研究：147 个智能体 3 小时写赢世界冠军方案</td><td style="padding:6px 8px 6px 0;">IT之家转述论文，<strong>没读论文本身</strong>；多智能体协作的对比基线、成本没核到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">阿里云 2027 新年活动：60 元 AI 新购礼包、Token Plan 限时 5 折</td><td style="padding:6px 8px 6px 0;"><strong>仅 IDCSPY 转述，未回阿里云官方活动页核价与截止</strong>；「5 折」是限时还是限量不明，兑现门槛（是否需新购/实名）未核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">UCloud 精品原生 IP 云主机：月付 76 元 / 季付 221 元 / 年付 840 元</td><td style="padding:6px 8px 6px 0;"><strong>仅 IDCSPY 转述，未回 UCloud 官方活动页</strong>；机房与配置对应关系、是否首购价、续费是否同价都没核到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">欧盟 2027-01-12 起取消云服务切换费</td><td style="padding:6px 8px 6px 0;">IDCSPY 转述，<strong>适用范围（是否只对特定体量/特定合同）未核</strong>；生效日期在明年，先记着</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Initia 关停区块链，代币迁移到以太坊</td><td style="padding:6px 8px 6px 0;"><code>theblock</code> 报道（12-29）称因连环攻击亏损 680 万美元后关停；<strong>未回项目方公告核迁移路径与截止</strong>，持有相关资产的人自己去看官方公告，本文不给操作建议</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">GitHub trending 上的 Agent 类新库（agent-wechat、ragflow、hermes-agent 等）</td><td style="padding:6px 8px 6px 0;">脚本只拿到标题、描述截断与 star 数，<strong>未读 README</strong>；star 数不代表可用性，等实际跑过再推荐</td></tr>
<tr><td style="padding:6px 8px 6px 0;">Google 承认 Gemini 4 测试环境被入侵（凌晨版已详述）</td><td style="padding:6px 8px 6px 0;">官方公告已于凌晨读过并写入首版；<strong>午间没有新增事实</strong>，此处只留索引，不重复展开</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：只报快照与可得性，不给方向</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>行情快照</strong>：PANews 12-30 11:51（北京时间）<strong>BTC 跌破 48,000 美元</strong>，日内 -0.59%；恐惧贪婪指数本轮读到 <strong>10（Extreme Fear）</strong>，比前一天凌晨版的 12 又低两格。两个数字都只是某一时刻的快照，不带任何方向判断。</p>
    <p><strong>可得性类</strong>：<code>theblock</code> 12-29 报道 <strong>Initia 关停区块链、代币迁移到以太坊</strong>（连续攻击亏损 680 万美元）；另有 <strong>Artemis 被 Token Terminal 收购后关停加密业务</strong>、<strong>俄罗斯立法对非法挖矿最高判 5 年</strong>、<strong>韩国放宽金融机构的区块链限制</strong>。这类只影响「你能不能用、能不能提」，不构成买卖建议。</p>
    <p><strong>没跑通的</strong>：<code>binance</code>（公告 bapi）、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code> 七个源本轮<strong>全部超时被掐</strong>，所以「交易所上币/下架/充提开关」这一轴今天是缺的，别把「本文没提」当成「今天没有」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.panewslab.com/">PANews</a> ｜ <a href="https://www.theblock.co/">The Block</a> ｜ <a href="https://alternative.me/crypto/fear-and-greed-index/">恐惧贪婪指数</a> ｜ 核实于 12-30 12:19（媒体稿 + 指数接口，未回交易所公告原文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度（25 源：13 有回读 / 10 超时 / 1 手工补核 / 1 空窗）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>deepin 27、Kimi 生命科学、甲骨文借 157 亿、瑞穗关网银</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>ConfusedTCP、glibc 提权、Marlin-4B、Google 公告</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>man-pages 停维护、niri v26.12、ConfusedTCP</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>BTC 跌破 48000、代币化黄金、Metaplanet</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>Initia 关停、Artemis 关停、韩国 PQC 松绑</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>11</td><td>正常</td><td>ragflow、agent-wechat、hermes-agent</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>阿里云礼包、UCloud 特惠、欧盟取消迁移费</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，截止 2027-01-05 02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>Synology 安全清单、内存价格预测，均非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425「数学末日」、424</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>情绪指数 10（Extreme Fear），前一日为 12</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>《纪念碑谷 3》转述（12-28，已过期，未采用）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补核</td><td>脚本判 <code>empty</code>（两价字段都是 0），回官方接口核到 The Survivalists</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td>空窗</td><td>取到 4 条但都超出 2 天窗口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;"><code>timeout 30</code> 截断，连接未建立</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">同上；<code>hf-mirror</code> 本轮未改脚本</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">公告 bapi 不通，上币/下架一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">交易所服务状态未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">行情改读 PANews 转述快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">项目方一手这一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;">308 跟随后仍超时</td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">超时</td><td style="color:#c0392b;"><code>t.me/s/TossTF</code> 不通，iOS 限免整块缺失</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">10 个超时里 6 个是币圈接口、2 个是社区/镜像、1 个是 CoinDesk、1 个是 iOS 播报通道。<strong>连续第六天同形的 <code>binance</code> 公告与 <code>coindesk</code>，建议在脚本里合并成「币圈接口组」，单源超时压到 15 秒</strong>，别再让它们各占 30 秒。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 仓库里的 <code>info-task-gc/SKILL.md</code> 与 <code>references/</code>、<code>scripts/radar_fetch.py</code> 执行。<strong>② 编排偏离</strong>：脚本默认代理端口 <code>7897</code> 在本环境不可用，改用环境实际出口 <code>INFO_PROXY=127.0.0.1:18080</code>；全量串行一轮会在 <code>binance</code> 处卡死（无输出、无 ERR），本轮改成<strong>按源并发、单源 30 秒硬超时</strong>跑满 25 个源，再手核 <code>epic</code>、<code>fng</code> 与 ConfusedTCP 原文。这属于环境补救，不是 skill 的标准路径。<strong>③ 验真</strong>：优惠/限免以本轮实际回读的官方接口为准；安全类以官方披露列表为准；只有媒体转述的降观察；<strong>④ 分级</strong>：🔥1 / ⭐7 / 👀10，宁严勿松。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。<strong>本篇为 2026-12-30 当日唯一一篇，凌晨版内容已在 <code>permalink</code> 不变的前提下原地合并更新。</strong></p>
  </div>
</details>
