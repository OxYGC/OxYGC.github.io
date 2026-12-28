---
title: "资讯雷达 2026-12-29｜Epic《异形：隔离》、Steam 冬促尾声、Kimi K3.2 Flash 定价"
author: OxYGC
date: 2026-12-29 00:20:00 +0800
permalink: /posts/info-radar-2026-12-29/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, VPS优惠, AI动态, 币圈]
description: "2026-12-29 凌晨版（00:04–00:24 取数与复核）：25 个来源 14 个有回应、11 个 ERR（币圈 8 个接口与 iOS 限免整块没通），取回 127 条。Epic 换档《异形：隔离》0 元、只有 24 小时；Steam 冬促 9 款在列、01-05 02:00 收档；Kimi K3.2 Flash API 输入 ¥2/百万 token、5 档推理强度；Ansible Galaxy 宕机超 24 小时；HN 上「Anthropic 工程师确认在 Claude Desktop 装了木马」冲到 2152 分。"
---

<p>这是 <strong>2026-12-29 的凌晨版</strong>（00:04–00:24 取数与复核）。25 个来源里 <strong>14 个有回应、11 个 ERR</strong>：币圈的 <code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code>、<code>panews</code> 八个接口全是 <code>URLError</code>，iOS 限免的 <code>appstore</code>、论文的 <code>hf</code>、社区的 <code>v2ex</code> 也没通——跟 12-27、12-28 两轮完全同形，先怀疑出口节点，不是站点改版。取回 <strong>127 条</strong>（自动 126 + 手工救回 1）。</p>

<p>今天真正会到期的是<strong>免费游戏换档</strong>：Epic 的 Mystery Game 13 揭晓为 <strong>《异形：隔离 / Alien: Isolation》</strong>，0 元、只有 24 小时（12-30 00:00 换成 Mystery Game 14）；Steam 冬促还剩一周，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong> 这类价不必今天下单。开发侧信息量集中在两处：<strong>Kimi K3.2 Flash 的 API 定价落地</strong>（输入 ¥2 / 百万 token、缓存命中 ¥0.04），以及<strong>Ansible Galaxy 因安全事件宕机超 24 小时</strong>；HN 头条则是「Anthropic 工程师确认在 Claude Desktop 里放了木马」——这条只有标题与 X 原帖，本轮打不开 X，按观察段处理。分级结果 <strong>🔥 0 / ⭐ 9 / 👀 12</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-30 00:00<br><span style="font-weight:400;font-size:12px;">剩约 23.5 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《异形：隔离》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 14</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今晚下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-01-03 23:59<br><span style="font-weight:400;font-size:12px;">官网 403，未核</span></td>
<td style="padding:9px 8px 9px 0;"><strong>六六云七周年</strong></td>
<td style="padding:9px 8px 9px 0;">常规 VPS 循环 8 折（首购+续费），特价机不参与</td>
<td style="padding:9px 8px 9px 0;">六六云官网</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-03-01</td>
<td style="padding:9px 8px 9px 0;"><strong>HostDare 调价</strong></td>
<td style="padding:9px 8px 9px 0;">洛杉矶中国优化线路<strong>取消优惠码与多期折扣</strong>；已预付周期不受影响</td>
<td style="padding:9px 8px 9px 0;">HostDare 官网</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-29T16:00:00Z</code>；Steam 截止来自 <code>discount_expiration=2027-01-04T18:00:00Z</code>；六六云与 HostDare 两条只有主机侦探的转述，<strong>官网本轮都卡在 Cloudflare 403</strong>，价格与截止未经官方页核实，所以只在观察段写、不进「值得」。</p>
</div>

## 值得看（9）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《异形：隔离 / Alien: Isolation》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-30 00:00 截止，剩约 23.5 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-29 00:21 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位已从昨天的《纪念碑谷 3》换成 <strong>《异形：隔离》</strong>，窗口 <code>2026-12-28T16:00:00Z</code> → <code>2026-12-29T16:00:00Z</code>，折成北京时间就是 <strong>12-29 00:00 → 12-30 00:00</strong>，只有 24 小时。<code>urlSlug</code> 是 <code>holidaysale-mysterygame13-2026</code>，也就是昨天预告的那款「Mystery Game 13」。</p>
    <p>口径照旧写清楚：<strong>①</strong> 接口里 <code>originalPrice</code> 与 <code>discountPrice</code> 都是 <strong>0</strong>，跟昨天同形——Epic 在限免期把两个价格字段一起置 0，所以<strong>原价这一栏本轮核不到</strong>，别把记忆里的价格当事实；<strong>②</strong> 下一款挂在 <code>upcomingPromotionalOffers</code> 里，标题只有 <strong>Mystery Game 14 - Holiday Sale 2026</strong>，窗口 <code>2026-12-29T16:00:00Z</code> → <code>2026-12-30T16:00:00Z</code>，即 <strong>12-30 00:00 揭晓、12-31 00:00 收档</strong>；<strong>③</strong> 领取永久入库，主机端与云端存档同步是 Epic 常规做法，本条只说「0 元可领」，不代领。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-29 00:21（官方接口，<code>startDate</code>/<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款在列 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75 / 双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 收档</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-29 00:0x 读官方促销接口，九款都带 <code>discount_expiration=2027-01-04T18:00:00Z</code>，即北京时间 <strong>2027-01-05 02:00</strong>。原价与折后价一并抄在这里，省得再去页面比：</p>
    <p><strong>Red Dead Redemption 2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>赛博朋克 2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门 3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）。</p>
    <p>这九款是库存里跟踪的固定清单，不是「冬促最值得」的排名——按榜单排名选游戏这件事本雷达不做。还有一周，<strong>不急</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-29 00:12（Steam 官方促销接口，价格与 <code>discount_expiration</code> 均来自接口字段，未逐款打开商品页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Kimi K3.2 Flash API 上线 ｜ <span style="color:#1a7f37;">输入 ¥2 / 输出 ¥8（百万 token）</span> ｜ <span style="color:#6b7280;">缓存命中输入 ¥0.04，省 98%</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>月之暗面 12-28 把 Kimi K3.2 Flash 的 API 放上 Kimi 开放平台，支持 <strong>5 档推理强度</strong>（low / medium / high / xhigh / max）。官方口径是 max 档为了最高性能可能<strong>过度思考</strong>，推荐默认 medium 或 high，只在最难的任务上用 xhigh / max。</p>
    <p>价格（每百万 token）：<strong>输入 ¥2、输出 ¥8</strong>；<strong>命中缓存的输入 ¥0.04</strong>，比未命中省 98%。这个价位对「喂长上下文 + 反复问同一份材料」的场景最划算——缓存命中价才是这类用法的真实成本，别只看输入 ¥2。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/778.htm">IT之家原文</a> ｜ 核实于 12-29 00:18（只核到 IT之家正文引用官方定价，未打开 Kimi 开放平台价目页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Ansible Galaxy 宕机超 24 小时，官方状态页无恢复时间 ｜ <span style="color:#6b7280;">影响所有依赖 galaxy 的 role / collection 拉取</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>HN 上 <strong>201 分 / 84 评</strong>那条指向 <code>status.ansible.community</code>：Galaxy 中断已超过 24 小时、<strong>没有 ETA</strong>；lobsters 上同一条的标题口径是「<strong>因安全事件</strong>宕机」。也就是说这不是普通的容量问题。</p>
    <p>对写 Ansible 的人只有一句实用建议：<strong>今天别做依赖 galaxy 的干净构建</strong>（<code>ansible-galaxy collection install</code>、CI 里现拉 role 的流水线都会卡），本地缓存里已有的 collection 照常用。安全事件的定性只有论坛帖，未见 Ansible 官方公告，所以这条只报「宕机 + 无 ETA」，不替官方下结论。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://status.ansible.community">Ansible 状态页</a> ｜ <a href="https://news.ycombinator.com/item?id=51083345">HN 讨论</a> ｜ 核实于 12-29 00:15（状态页与 HN 分数为接口直读；「安全事件」为 lobsters 标题转述，未核官方公告）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Cacti 9.8 分漏洞：未认证访客可直接建管理员账号 ｜ <span style="color:#c0392b;">CVSS 9.8</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>HN 上 15 分的这条挂着官方 security advisory（<code>GHSA-qpc4-4j9q-wc9g</code>）：Cacti 存在<strong>未认证访问者即可创建管理员账号</strong>的缺陷，CVSS <strong>9.8</strong>。分数低是因为发得晚，不是因为不严重——Cacti 常年挂在监控内网、还常带 SNMP 凭据。</p>
    <p>能做的：<strong>升级到 advisory 里给的修复版本</strong>；升不了就把 Web 界面收到内网 / 白名单后面，别让它直接对公网。这条只给「去打补丁」这一个动作，不展开利用细节。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">官方 advisory</a> ｜ 核实于 12-29 00:16（链接与 CVSS 分数取自 HN 条目指向的 advisory 地址）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">腾讯混元发布物理世界智能体 Hypa ｜ <span style="color:#6b7280;">让通用 Agent 操控机器人</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>混元这条的方向是「<strong>通用 AI 智能体也能操控机器人</strong>」——把机器人当作智能体的一类执行端，而不是单独训一套机器人策略。对做 Agent 编排的人是信号：<strong>工具调用层正在从「调 API」扩到「调物理设备」</strong>。</p>
    <p>没有发布时间线、没有开放接口、没有硬件清单，所以只当方向看，不写「已可用」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/787.htm">IT之家原文</a> ｜ 核实于 12-29 00:19（只到标题与导语，未核混元官方博客与可用性）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">英伟达在研 2 万亿参数 Nemotron 旗舰 ｜ <span style="color:#6b7280;">口述口径，预计 2027 年</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>英伟达研究员对外提到正在研发<strong> 2 万亿参数</strong>的 Nemotron 旗舰，预计 <strong>2027 年</strong>发布。Nemotron 一直是「开放权重 + 可商用」那条线，2T 这个量级如果真按开放权重发，对自建推理的人是变量——但现在是<strong>研究员口述</strong>，无官方 model card、无许可、无时间表。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/780.htm">IT之家原文</a> ｜ 核实于 12-29 00:19（未核英伟达官方发布，仅信息源转述）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">OpenSSH 10.7 发布 ｜ <span style="color:#6b7280;">运维侧常规升级窗口</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>HN 235 分、lobsters 也有一条：<strong>OpenSSH 10.7</strong> 出了。这类版本对自管机器的人只有一件事——排一次升级窗口，先在一台上验，再推其余；跳版本前把 <code>sshd_config</code> 里已废弃的指令清掉，别等它拒绝启动才发现。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.openssh.org/releasenotes.html">官方 release notes</a> ｜ 核实于 12-29 00:17（发布与分数取自 HN / lobsters 条目，未逐条读 release notes 的破坏性变更）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">FastAPI 原生支持 MCP（由 FastMCP 驱动） ｜ <span style="color:#6b7280;">78 分，后端接 Agent 的最短路径</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>FastAPI 文档新增了一节 <strong>MCP 支持</strong>，底层是 FastMCP。对已经在写 FastAPI 的人，这意味着<strong>把现有路由直接暴露成 MCP 工具</strong>不用再手搓协议层——Agent 接后端这件事的门槛又降了一档。OSS 项目自己把 MCP 收进官方文档，也说明这条协议正在从「框架之外」变成「框架之内」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://fastapi.tiangolo.com/tutorial/mcp/">FastAPI 文档</a> ｜ 核实于 12-29 00:17（取自 HN 条目链接，未实测接入）</p>
  </div>
</details>

## 观察（12）、币圈那一轮与方法

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">👀 观察（12 条，逐条写存疑原因）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;width:30%;">条目</th><th style="padding:6px 8px 6px 0;">存疑原因</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HN 头条：<strong>Anthropic 工程师确认在 Claude Desktop 放了 trojan</strong>（2152 分 / 606 评）</td><td>只有标题 + X 原帖链接，<strong>本轮打不开 X</strong>，Anthropic 无正式声明；「工程师确认」是帖子标题口径，不是官方承认</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">六六云七周年：常规 VPS 循环 8 折（首购+续费），美西 NTT 1核1G ¥199/年 限量 166 台，截至 2027-01-03 23:59</td><td><code>666clouds.com</code> 官网 <strong>Cloudflare 403</strong>，只有主机侦探转述；优惠码与「特价机不参与」的边界未回官方页核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HawkHost 双旦：最高 80%、Starter $1.72/月，截至 2027-01-01 23:59 EST</td><td>官网 403 未核价；且明写是<strong>一次性折扣、非循环</strong>，续费会回原价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HostDare：2027-03-01 起洛杉矶中国优化线路取消优惠码与多期折扣</td><td>官网 403，只有转述；文中同时写着<strong>当下缺货</strong>，想赶在调价前锁价未必有货</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">VMRack「补货 $8.5/月起」</td><td><strong>与官网定价页不符</strong>：洛杉矶 DC1 当前展示 $13.99 / $19.99 / $49.99 且均标 Sold Out，未见 $8.50 档；优惠码 8 折也未在官网核到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Apple Watch Series 12：京东自营 42mm 国补后 <strong>2238 元</strong>、46mm 2578 元</td><td>价格是<strong>国补 + 350 元券叠加</strong>后的到手价，未打开京东页面核；补贴随地区与资格变，不是标价直降</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">BTC 48,332 USDT（24h -3.25%）、恐惧贪婪指数 <strong>13</strong>（Extreme Fear）</td><td>行情快照与情绪底数，只当语境；<strong>不给方向、不给目标价</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">The Block 五条：Mt.Gox 转出 16.6 亿美元 BTC、野村出售 Laser Digital、韩国金融业后量子密码计划、Strategy 暂停买币改回购、挖矿难度 -5.9%</td><td>全是媒体转述，未见交易所公告 / 项目方一手；金额与地址未核链上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">iOS 限免（本轮整块缺失）</td><td><code>appstore</code> 源 URLError，取不到播报就无法回 iTunes 核价，<strong>不拿旧数据冒充</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">GitHub trending 10 条：Horizon、Agent-Reach、Decepticon、agent-sprite-forge 等</td><td>未读 README 判断是否真解决自己关心的事，按名字不吹；star 数只作参考</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Product Hunt 15 条：AIWriteBook、Claude Cross-Project Messaging、T3 Code v0.1.18 等</td><td>只到标题与时间，未逐个核价、可用性与地区限制</td></tr>
<tr><td style="padding:7px 8px 7px 0;">OpenAI「被曝计划明年对外销售自研芯片」</td><td>「被曝」口径，无采购方与产能信息，只有媒体转述</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：11 个源只剩 1 个能出数</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>四轴里今天能落地的只有<strong>媒体转述</strong>（The Block 7 条）：<strong>Mt. Gox 在停手六个月后转出约 16.6 亿美元 BTC 到新钱包</strong>、<strong>野村因盈利能力低把加密子公司 Laser Digital 卖给英国公司</strong>、<strong>韩国公布金融与加密业后量子密码迁移计划</strong>、<strong>Strategy 暂停买币、用 2.43 亿美元回购 STRC</strong>、<strong>2026 年比特币挖矿难度首次出现年度下降（-5.9%）</strong>。</p>
    <p><strong>交易所公告</strong>（<code>binance</code>）、<strong>服务状态</strong>（<code>exstatus</code>）、<strong>行情榜单</strong>（<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>）、<strong>项目方一手</strong>（<code>ethblog</code>）、<code>coindesk</code>、<code>panews</code> 八个源全是 <code>URLError</code>，跟 12-27、12-28 两轮同形。唯一救回来的是行情：<code>data-api.binance.vision</code> 还能读，BTC/USDT 快照 <strong>48,332</strong>（24 小时 -3.25%），情绪指数 <strong>13 / Extreme Fear</strong>。</p>
    <p>所以这一段<strong>没有「今天涨了跌了」的解读</strong>：只有快照与转述，没有交易所公告原文，就不写「某某币要上/要下」这类判断。<code>creleases</code> 抓到 4 条（go-ethereum / agave 发版）但都超出两天窗口，按旧闻处理。</p>
    <p>边界照旧：只收集、验证、报告——不连钱包、不签名、不导私钥、不代充代提，不给买卖建议与目标价，产物里不出现钱包地址与带 <code>?ref=</code> 的返利链接。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度：25 个源，14 个有回应、11 个 ERR</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:12.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>Claude Desktop trojan、Ansible Galaxy、OpenSSH 10.7、Cacti 9.8</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>Kimi K3.2 Flash、混元 Hypa、Nemotron、渣打网银中断</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>OpenSSH 10.7、Asahi 7.4、Game of Trees 进 OpenBSD base</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>10</td><td>正常</td><td>Horizon、Agent-Reach、Decepticon（未读 README）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，截止 2027-01-05 02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>8</td><td>正常</td><td>六六云 8 折、HostDare 调价、HawkHost、VMRack</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>7</td><td>正常</td><td>Mt.Gox、野村、韩国 PQC、Strategy、挖矿难度</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>3</td><td>正常</td><td>周刊 425「数学末日」、424、423</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>Synology 安全清单、raindog308 访谈，均非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 13</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>《纪念碑谷 3》播报，已过期</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>4 / 0 新</td><td>正常</td><td>go-ethereum、agave 均超两天窗口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工救回</td><td>脚本判 <code>empty</code>（两价字段都是 0），回官方接口手核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（公告 bapi 不通；行情改读 vision 拿到 BTC 快照）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">panews</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（连续三轮同形）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>，iOS 限免整块缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>hf-mirror</code> 可通，本轮未改脚本）</td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">11 个 ERR 里 8 个是币圈与镜像类境外接口，<strong>境内源全绿</strong>——先怀疑出口节点，不是站点改版；连续三天同形，<code>binance</code> / <code>panews</code> 这两条建议下一轮改走官方镜像或换源。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 私有仓库里的 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code> 执行。<strong>② 编排偏离</strong>：脚本全量一轮在本环境超过 5 分钟未回，改为 25 源分源并发单跑（各源独立算 ERR），再汇总裁定；这属于环境补救，不是 skill 的标准路径。<strong>③ 代理</strong>：脚本默认的 <code>7897</code> 端口不可用，已用 <code>INFO_PROXY</code> 覆盖为本机实际可用的出口；<code>hf</code> 的镜像与 <code>epic</code> 的手工回接口都是本轮为拿到数据做的补充。<strong>④ 验真</strong>：优惠/限免类以本轮实际打开的官方接口为准并记核实时间；只有二手转述、官方页 403 的一律降为观察。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
  </div>
</details>
