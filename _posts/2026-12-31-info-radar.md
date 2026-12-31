---
title: "资讯雷达 2026-12-31 午间更新｜Epic 限免剩约 11 小时、Steam 冬促 9 款、glibc 补丁已发"
author: OxYGC
date: 2026-12-31 12:25:00 +0800
permalink: /posts/info-radar-2026-12-31/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, glibc漏洞, AI动态, 币圈]
description: "2026-12-31 午间更新（11:55–12:22 取数与复核）：25 个来源里 11 个有回读、1 个空窗、2 个手工回官方接口补核、13 个异常，共取回 162 条、去重后 141 条。Epic 送出《蟹蟹寻宝奇遇》剩约 11 小时；Steam 冬促 9 款回到同一批价格、2027-01-05 02:00 收；glibc CVE-2026-136270 补丁 12-08 已随发行版发布。"
---

<p>这是 <strong>2026-12-31 的午间刷新</strong>（11:55–12:22 取数与复核），仍按「一天只发一篇、当天已在就原地更新」的口径更新本篇，不新开文章。这一轮 <strong>25 个来源里 11 个有回读、1 个空窗（<code>appinn</code>）、2 个脚本判空后回官方接口手工补核（<code>epic</code>、<code>steam</code>）、13 个异常</strong>，共取回 <strong>162 条</strong>、去重后 <strong>141 条</strong>。</p>

<p>和午夜那轮相比，今天的「必须现在做」没有变多，但<strong>时针走了一大截</strong>：Epic 的 24 小时限免从「剩 23 小时」变成<strong>剩约 11 小时</strong>；Steam 冬促我用商店官方接口重新核了一遍，<strong>9 款价格与 00:20 那轮逐项一致</strong>，截止仍是 2027-01-05 02:00；glibc 提权漏洞的补丁早在 12-08 就发了，<strong>还没升级的机器今天照样中招</strong>。分级结果 <strong>🔥 0 / ⭐ 3 / 👀 12</strong>——比午夜那轮更严，凡只有媒体转述的一律压到观察。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">2027-01-01 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11.5 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《蟹蟹寻宝奇遇》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；下一款 2027-01-01 00:00 换</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天就能做<br><span style="font-weight:400;font-size:12px;">补丁已发</span></td>
<td style="padding:9px 8px 9px 0;"><strong>glibc CVE-2026-136270</strong></td>
<td style="padding:9px 8px 9px 0;">用发行版包管理器升级 glibc；多用户/跳板机优先</td>
<td style="padding:9px 8px 9px 0;">发行版 security advisory</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-03-02 11:00</td>
<td style="padding:9px 8px 9px 0;"><strong>《矩阵：零日危机》补偿</strong></td>
<td style="padding:9px 8px 9px 0;">已停充值；余额换礼包，<strong>逾期视为放弃</strong></td>
<td style="padding:9px 8px 9px 0;">官方补偿页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止取自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-31T16:00:00Z</code>（12-31 12:07 回读）；Steam 截止来自官方 <code>featuredcategories</code> 的 <code>discount_expiration=1799085600</code>（12-31 12:12 回读）；glibc 没有「截止」，它的时点是「补丁 12-08 就发了，你还没升」。</p>
</div>

## 值得看（3）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic《蟹蟹寻宝奇遇》｜ <span style="color:#1a7f37;">0 元，限时 24 小时</span> ｜ <span style="color:#c0392b;">2027-01-01 00:00 截止，剩约 11.5 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-31 12:07 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位仍是 <strong>Another Crab's Treasure</strong>，<code>productSlug</code> 为 <code>another-crabs-treasure-643c46</code>，促销窗口 <code>2026-12-30T16:00:00Z</code> → <code>2026-12-31T16:00:00Z</code>，折成北京时间 <strong>12-31 00:00 → 2027-01-01 00:00</strong>。同一份响应里挂着下一格：<strong>Mystery Game 16 - Holiday Sale 2026</strong>，窗口 <code>2026-12-31T16:00:00Z</code> → <code>2027-01-07T16:00:00Z</code>，即 2027-01-01 00:00 揭晓、连送一周。</p>
    <p>游戏本身是类魂动作冒险，主角是寄居蟹，垃圾当外壳用，支持中文；外媒与国内媒体都把它做得比传统类魂温和，有辅助选项。<strong>「免费领取永久入库」不是限时试玩</strong>，错过就是错过——Epic 的周免很少补。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/p/another-crabs-treasure-643c46">Epic 免费游戏页</a> ｜ <a href="https://www.ithome.com/1/050/062.htm">IT之家 12-31 00:05 报道</a> ｜ 核实于 12-31 12:07（官方 JSON 两轮回读；网页版对本机 UA 返回 403，页面价未直读，以 JSON 的促销窗口与价格字段为准）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75、双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>脚本的 <code>steam</code> 源本轮 <code>URLError</code>（页面需浏览器桥），改为回读<strong>商店官方 <code>featuredcategories</code> 接口</strong>（<code>cc=cn&amp;l=zh</code>）核价：返回 10 个特价位（GTA V 增强版重复占两格），去重后 <strong>9 款</strong>，价格与 00:20 那轮逐项一致；截止统一是 <code>discount_expiration=1799085600</code>，即北京时间 <strong>2027-01-05 02:00</strong>：</p>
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
    <p style="font-size:12.5px;color:#6b7280;margin-top:10px;"><a href="https://store.steampowered.com/search/?specials=1">Steam 特卖页</a> ｜ 核实于 12-31 12:12（价格为接口返回的折扣后最终价，未逐款打开商品页复核）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">glibc CVE-2026-136270 ｜ <span style="color:#c0392b;">本地用户免密拿 root，成功率最高约 1/2</span> ｜ <span style="color:#6b7280;">补丁 2026-12-08 已发布</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>漏洞在 glibc 处理 <code>OUTPUT_CHARSET</code> 的路径上：setuid 程序（<code>su</code>、<code>chfn</code>、<code>sudo</code>）在<strong>弹出密码提示之前</strong>就会按用户给的环境变量转码错误信息，攻击者用 UTF-7 之类的转换把「没有空字符结尾」的旧代码路径喂成越界读，最终以 root 身份跑命令。研究者自己的演示是：<code>OUTPUT_CHARSET="$(python exploit.py)" LANGUAGE=de su -Z</code>，然后 <code>id</code> 直接是 <code>uid=0(root)</code>。</p>
    <p><strong>影响面</strong>：Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE、Arch 全在列，触发前提是<strong>装了至少一种语言的翻译</strong>（桌面装机和不少服务器都有）。他们实打实拿到 root 的机器包括 Debian 11/12/13、Ubuntu 20.04/22.04/24.04/26.04、Amazon Linux 2023；<strong>成功率从 1/2（Debian 12、Ubuntu 22.04 的 <code>sudo</code>）到 1/170~1/260（Ubuntu 24.04 桌面，几秒内）</strong>。</p>
    <p><strong>能做的事只有一件</strong>：用发行版包管理器把 glibc 升到修复版，<strong>修复于 2026-12-08 发布</strong>。补丁改了两处：把 <code>OUTPUT_CHARSET</code> 加进 setuid 程序启动前的清除名单（<code>unsecvars.h</code>），以及让 <code>gettext</code> 在 secure 模式下忽略这个变量。这是本地提权不是远程漏洞，优先顺序按「多用户机器、跳板机、能跑任意代码的容器宿主机」来排。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://wakefield.co/research/glibc-local-privilege-escalation">研究者原文（Wakefield Research）</a> ｜ 核实于 12-31 12:20（「Patching glibc」「Affected Linux distributions」「Mitigation」逐段重读，页面标注 Updated December 29, 2026；未逐台机器复现）</p>
  </div>
</details>

## 观察（12）、币圈快照、来源健康度与本次刷新口径

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">👀 观察（12 条，逐条写存疑原因）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;width:31%;">条目</th><th style="padding:6px 8px 6px 0;">存疑原因</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">腾讯 WorkBuddy：DeepSeek-V4.1-Flash、GLM-5.3-Flash 限免至 <strong>2027-01-14</strong>，Hy4.1 flash 免费至 2027-01-31</td><td style="padding:6px 8px 6px 0;"><strong>仅 IT之家转述腾讯公告</strong>，未打开 WorkBuddy 官方活动页；「每日赠送额度」的具体数量与订阅档位差异没核到，故不进「免费额度」段</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">阿里云 2027 新年活动：60 元 AI 新购礼包、Token Plan 个人版限时低至 5 折</td><td style="padding:6px 8px 6px 0;"><strong>仅 IDCSPY 转述，未回阿里云官方活动页</strong>；活动期 2026-12-28 → 2027-03-31，「5 折」是否限量、是否需新购都没核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">UCloud 精品原生 IP 云主机：月付 76 元 / 季付 221 元 / 年付 840 元</td><td style="padding:6px 8px 6px 0;">仅 IDCSPY 转述，<strong>未回 UCloud 官方活动页</strong>；机房与配置对应关系、是否首购价、续费是否同价都没核到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Hostinger：WordPress 主机最高 86% 折扣、低至 $1.79/月；GPU 服务器 $0.42/小时起</td><td style="padding:6px 8px 6px 0;">仅 IDCSPY 转述；GPU 型号与显存档位、活动截止都没核，<strong>「低至」通常对应最长预付周期</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">欧盟 2027-01-12 起取消云服务切换费</td><td style="padding:6px 8px 6px 0;">IDCSPY 转述，<strong>适用范围（是否只对特定体量或特定合同）未核</strong>；生效在明年，先记着</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">《矩阵：零日危机》2027-03-02 11:00 停运，余额换礼包、<strong>逾期视为放弃</strong></td><td style="padding:6px 8px 6px 0;">IT之家转述运营团队公告全文，<strong>未打开官方补偿页</strong>；这是礼包不是退款，参与即视为认可替换方案</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">老 iOS 打开网页就可能中招，称全球 2000+ 网站暗藏攻击代码</td><td style="padding:6px 8px 6px 0;">IT之家转述第三方报告，<strong>未读原报告</strong>；受影响系统版本区间与是否已有在野利用都不清楚</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">摩尔线程 MTT S180：96GB 显存、首款国产硬件光追、支持千亿模型本地推理</td><td style="padding:6px 8px 6px 0;">IT之家转述，<strong>未看官方规格页与售价</strong>；「支持千亿模型」的量化口径与实测吞吐未核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">TRAE Agent Team 支持本地运行，不用把项目推 GitHub、可连多台设备</td><td style="padding:6px 8px 6px 0;">IT之家稿，<strong>未装最新版实测</strong>；本地设备权限模型以原文描述为准</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Anthropic 切断 SpaceX / 特斯拉相关账号的模型访问，称 SpaceX 暗中用 Claude 训 Grok</td><td style="padding:6px 8px 6px 0;"><strong>双方均无官方公告</strong>，只有中英文媒体转述；切断范围是员工账号还是组织级 API 也不清楚</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Ladybird 浏览器发布 Windows Alpha；NIST 后量子算法过渡页、美国政府 PQC 联合声明</td><td style="padding:6px 8px 6px 0;">只有 HN 标题与官方页摘要，<strong>未细读公告全文</strong>；PQC 相关的「量子威胁时间表」传言不展开</td></tr>
<tr><td style="padding:6px 8px 6px 0;">阮一峰周刊第 425 期「数学末日」</td><td style="padding:6px 8px 6px 0;">RSS 回读标题，<strong>未逐篇打开</strong>；周刊价值在长文清单，时效性不强</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：只有媒体快照，四轴缺两轴</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>情绪快照</strong>：恐惧贪婪指数本轮读到 <strong>19（Extreme Fear）</strong>，比午夜的 10 回升一档，仍在极端恐惧区间。<strong>风险事件</strong>：PANews 报 2026 年加密货币黑客攻击总损失<strong>超 100 亿美元、创历史新高</strong>；The Block 引 DefiLlama 的口径是<strong>黑客损失 90 亿美元、较 2025 年翻三倍以上</strong>——两家统计口径不同，两个数字都只当媒体快照。</p>
    <p><strong>可得性类</strong>：<strong>Lido 提出关停 stVaults 的提案</strong>，为以太坊后量子升级 Izar 做准备（提案状态，是否通过未核）；<strong>币安将通过 bStocks 发放 JPM、MRVL、ORCL 分红</strong>；<strong>纽约州稳定币规则对齐 GENIUS Act</strong>，2027-01 起铺开。鲸鱼侧：近 21 小时有人累计买入约 858 万美元 ZEC、也有人从 Kraken 提走 1174 万美元 ETH 与 1104 万美元 SOL，这些只是链上快照，不含任何方向判断。</p>
    <p><strong>没跑通的</strong>：<code>binance</code>（公告 bapi）、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 八个源本轮<strong>全部 <code>URLError</code></strong>，所以「上币/下架/充提开关」与「行情与热搜」这两轴今天仍然缺失，别把「本文没提」当成「今天没有」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.panewslab.com/">PANews</a> ｜ <a href="https://www.theblock.co/">The Block</a> ｜ <a href="https://alternative.me/crypto/fear-and-greed-index/">恐惧贪婪指数</a> ｜ 核实于 12-31 12:18（媒体稿 + 指数接口，未回交易所与项目方原文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度（25 源：11 有回读 / 1 空窗 / 2 手工补核 / 11 异常）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>WorkBuddy 限免、摩尔线程 S180、老 iOS 攻击</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>24</td><td>正常</td><td>Ladybird Windows Alpha、NIST PQC 过渡页</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>glibc 提权、Gleam v1.20、SSH key 升级</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>16</td><td>正常</td><td>cursor/plugins、ragflow、MinerU</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>黑客损失、Lido stVaults、鲸鱼提币</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>2026 被盗 90 亿、Vitalik 后量子、Kalshi</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>阿里云礼包、UCloud、Hostinger GPU、欧盟切换费</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>2026 预测复盘、内存价格，均非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng-weekly</td><td>1</td><td>正常</td><td>周刊 425「数学末日」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>情绪指数 19（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td>手工补核</td><td>脚本判 <code>empty</code>，回官方 JSON 核到 Another Crab's Treasure</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>空窗</td><td><code>allow_empty</code>，业务性无货，非故障</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>0</td><td>手工补核</td><td>脚本 <code>URLError</code>，回官方 <code>featuredcategories</code> 核到 9 款</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">403 类需浏览器桥</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">公告 bapi 不通，上币/下架一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">交易所服务状态未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">行情轴缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">项目方一手这一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">creleases</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">308 跟随后仍失败</td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">iOS 限免整块缺失</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">币圈 8 个接口整批挂、境内源全绿——<strong>先怀疑出口/代理，不是站点改版</strong>。本轮用环境实际出口 <code>INFO_PROXY=127.0.0.1:18080</code> 跑通境内 11 源，但币圈那批仍被 <code>URLError</code> 挡回，整轮跑了约 15 分钟；建议在脚本里把币圈接口合成一组、单源超时压到 15 秒，别再让它们各占 20 秒 × 2 次重试。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 仓库里的 <code>info-task-gc/SKILL.md</code>、<code>references/</code> 与 <code>scripts/radar_fetch.py</code> 取用后执行，一轮 25 源、<code>SUMMARY fetched=162 fresh=141 sources=25 errors=13</code>。<strong>② 编排偏离</strong>：脚本默认代理 <code>127.0.0.1:7897</code> 在本环境不可用，改用环境实际出口 <code>INFO_PROXY=127.0.0.1:18080</code>；<code>epic</code> 判 <code>empty</code>、<code>steam</code> 报 <code>URLError</code>，均按 <code>references/publish.md</code> 的口径回官方接口手工补核。<strong>③ 验真</strong>：限免与优惠以本轮实际回读的官方接口为准，安全类以研究者原文为准，只有媒体转述的一律降 👀。<strong>④ 分级</strong>：🔥0 / ⭐3 / 👀12，宁严勿松。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。<strong>本篇为 2026-12-31 当天唯一一篇，白天若有刷新会在 permalink 不变的前提下原地更新。</strong></p>
  </div>
</details>
