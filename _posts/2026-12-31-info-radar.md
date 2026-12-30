---
title: "资讯雷达 2026-12-31 午夜版｜Epic《蟹蟹寻宝奇遇》限免 24 小时、glibc 26 年提权漏洞已有补丁、Steam 冬促 9 款"
author: OxYGC
date: 2026-12-31 00:35:00 +0800
permalink: /posts/info-radar-2026-12-31/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, glibc漏洞, Steam冬促, AI动态, 币圈]
description: "2026-12-31 午夜版（00:06–00:34 取数与复核）：25 个来源里 12 个有回读、1 个空窗、epic 脚本判空后回官方接口手工核、10 个 URLError（币圈 7 个接口整批 + v2ex/hf/appstore），共取回 176 条、去重后 145 条。Epic 送出《蟹蟹寻宝奇遇》限时 24 小时；glibc CVE-2026-136270 让本地用户免密拿 root，补丁 12-08 已随各发行版发布；Steam 冬促 9 款在列到 2027-01-05 02:00。"
---

<p>这是 <strong>2026-12-31 的午夜刷新</strong>（00:06–00:34 取数与复核），也是这一天的第一篇。按「一天只发一篇、当天已在就原地更新」的口径，后续白天再有刷新会直接更新本篇。<strong>25 个来源里 12 个有回读、1 个空窗（<code>appinn</code>）、<code>epic</code> 脚本判 <code>empty</code> 后回官方接口手工核、10 个 <code>URLError</code></strong>，共取回 <strong>176 条</strong>、去重后 <strong>145 条</strong>。挂掉的那 10 个里，币圈 7 个接口（<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code>）整批不通，加上 <code>v2ex</code>、<code>hf</code>、<code>appstore</code>。</p>

<p>跨年这一轮最该先做两件事。<strong>一是 Epic 的 24 小时限免</strong>：12-31 00:00 起送《蟹蟹寻宝奇遇》（Another Crab's Treasure），<strong>2027-01-01 00:00 收，剩约 23 小时</strong>，领取即永久入库，不是限时试玩。<strong>二是打 glibc 的补丁</strong>：CVE-2026-136270，一条 26 年前写进代码的字符串处理路径，让本地普通用户<strong>不用密码就能拿到 root</strong>，前提只是机器上装了至少一种语言的翻译；补丁 <strong>12-08 已随各发行版发布</strong>，没升级的机器现在仍然中招。分级结果 <strong>🔥 0 / ⭐ 7 / 👀 10</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">2027-01-01 00:00<br><span style="font-weight:400;font-size:12px;">剩约 23 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《蟹蟹寻宝奇遇》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；下一款 2027-01-01 00:00 换</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天就能做<br><span style="font-weight:400;font-size:12px;">补丁已发</span></td>
<td style="padding:9px 8px 9px 0;"><strong>glibc CVE-2026-136270</strong></td>
<td style="padding:9px 8px 9px 0;">用发行版包管理器升级 glibc，装过语言包的机器都要看；提权类，多用户/跳板机优先</td>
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
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止取自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-31T16:00:00Z</code>（12-31 00:06 回读）；Steam 截止来自脚本读到的 <code>discount_expiration=2027-01-04T18:00:00Z</code>；glibc 没有「截止」，它的时点是「补丁 12-08 就发了，你还没升」。</p>
</div>

## 值得看（7）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic《蟹蟹寻宝奇遇》｜ <span style="color:#1a7f37;">0 元，限时 24 小时</span> ｜ <span style="color:#c0392b;">2027-01-01 00:00 截止，剩约 23 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-31 00:06 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位已换成 <strong>Another Crab's Treasure</strong>，<code>productSlug</code> 为 <code>another-crabs-treasure-643c46</code>，促销窗口 <code>2026-12-30T16:00:00Z</code> → <code>2026-12-31T16:00:00Z</code>，折成北京时间 <strong>12-31 00:00 → 2027-01-01 00:00</strong>。同一份响应里已经挂着下一格：<strong>Mystery Game 16 - Holiday Sale 2026</strong>，也就是 2027-01-01 00:00 揭晓。</p>
    <p>游戏本身是类魂动作冒险，主角是寄居蟹，垃圾当外壳用，支持中文；外媒与国内媒体都把它的难度做得比传统类魂温和，有辅助选项。<strong>「免费领取永久入库」不是限时试玩</strong>，错过就是错过——Epic 的周免很少补。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/p/another-crabs-treasure-643c46">Epic 免费游戏页</a> ｜ <a href="https://www.ithome.com/1/050/062.htm">IT之家 12-31 00:05 报道</a> ｜ 核实于 12-31 00:06（官方 JSON 回读；网页版对本机 UA 返回 403，故价格字段以外，页面价未直读，改由 JSON 的促销窗口与 IT之家「限时 24 小时」双证）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">glibc CVE-2026-136270 ｜ <span style="color:#c0392b;">本地用户免密拿 root，成功率最高约 1/2</span> ｜ <span style="color:#6b7280;">补丁 2026-12-08 已发布</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>漏洞在 glibc 处理 <code>OUTPUT_CHARSET</code> 的路径上：setuid 程序（<code>su</code>、<code>chfn</code>、<code>sudo</code>）在<strong>弹出密码提示之前</strong>就会按用户给的环境变量转码错误信息，攻击者用 UTF-7 之类的转换把「没有空字符结尾」的旧代码路径喂成越界读，最终以 root 身份跑命令。研究者自己的演示是：<code>OUTPUT_CHARSET="$(python exploit.py)" LANGUAGE=de su -Z</code>，然后 <code>id</code> 直接是 <code>uid=0(root)</code>。</p>
    <p><strong>影响面</strong>：Debian、Ubuntu、RHEL、Fedora、Amazon Linux、SUSE、Arch 全在列，触发前提是<strong>装了至少一种语言的翻译</strong>（桌面装机和不少服务器都有）。他们实打实拿到 root 的机器包括 Debian 11/12/13、Ubuntu 20.04/22.04/24.04/26.04、Amazon Linux 2023；<strong>成功率从 1/2（Debian 12、Ubuntu 22.04 的 <code>sudo</code>）到 1/170~1/260（Ubuntu 24.04 桌面，几秒内）</strong>。</p>
    <p><strong>能做的事只有一件</strong>：用发行版包管理器把 glibc 升到修复版，<strong>修复于 2026-12-08 发布</strong>，advisory 编号 <code>GLIBC-SA-2026-0033</code>。这是本地提权不是远程漏洞，优先顺序按「多用户机器、跳板机、能跑任意代码的容器宿主机」来排；单用户笔记本风险低一档但也没理由不升。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://wakefield.co/research/glibc-local-privilege-escalation">研究者原文（Wakefield Research）</a> ｜ <a href="https://www.openwall.com/lists/oss-security/">oss-security 公告列表</a> ｜ 核实于 12-31 00:28（「Patching glibc」「Affected Linux distributions」「Mitigation」三节逐段读过；未逐台机器复现）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75、双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本轮脚本读到的 9 款折扣与昨日一致（冬促没换档），截止统一是 <code>2027-01-04T18:00:00Z</code>，即北京时间 <strong>2027-01-05 02:00</strong>：</p>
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
    <p style="font-size:12.5px;color:#6b7280;margin-top:10px;"><a href="https://store.steampowered.com/search/?specials=1">Steam 特卖页</a> ｜ 核实于 12-31 00:20（价格取自 Steam 商店接口返回的最终价，含折扣后金额；未逐款打开商品页复核）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">《矩阵：零日危机》停运 ｜ <span style="color:#6b7280;">已停充值，余额换礼包</span> ｜ <span style="color:#c0392b;">2027-03-02 11:00 前领补偿</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>运营团队 12-30 公告：因业务调整，<strong>2027-03-02 11:00 停止中国大陆运营</strong>，同日关服、关官网、关论坛与专属客服。时间线要记两条：<strong>2026-12-30 11:00 起已停止充值与新用户注册</strong>；补偿活动窗口是 <strong>2026-12-30 11:00 → 2027-03-02 11:00</strong>，<strong>逾期视为自动放弃</strong>。</p>
    <p>补偿是按账号余额换《穿越火线：枪战王者》（手游）、《无畏契约》（端游）、《和平精英》的礼包，规则里余额 0~1000 档对应价值 10 元礼包起。<strong>冲着「钱还能回来」去的人注意</strong>：这是礼包不是退款，且参与即视为认可替换方案——先去官方补偿页读一遍细则再点。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/050/056.htm">IT之家原文</a> ｜ 核实于 12-31 00:31（IT之家转述运营团队公告全文；未打开官方补偿页，礼包档位以原文表格为准）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">字节 TRAE Agent Team 支持本地运行 ｜ <span style="color:#6b7280;">不用把项目推 GitHub，可连多台设备</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-30 消息：TRAE 的 <strong>Agent Team 支持本地运行</strong>——Agent 可直接读写<strong>本地代码与文档</strong>、调用本机已有的开发环境与工具，<strong>不需要把项目上传到 GitHub</strong>；同一账号可同时连接多台电脑，沿用此前已授权的设备，不必重复配置。入口是把 TRAE 升到最新版、切到 Agent Team，点右侧「电脑」Tab 看已连接设备。</p>
    <p>对做 Agent 工具链的人，值得留意的不是「又多了个功能」，而是<strong>权限模型写得很明确</strong>：每台本地设备的访问权由用户自己开关，随时可「允许访问 / 撤销访问」，多人团队空间里本地设备只对本人开放。这正好是本地 Agent 落地最容易出事的那一格。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/050/050.htm">IT之家原文</a> ｜ 核实于 12-31 00:29（原文全文读过；未装最新版实测）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Anthropic 切断 SpaceX / 特斯拉的模型访问 ｜ <span style="color:#6b7280;">称 SpaceX 暗中用 Claude 训练 Grok</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>两家中英文媒体同日报道同一件事：Anthropic 指 SpaceX <strong>暗中使用 Claude 训练 Grok</strong>，已<strong>永久切断 SpaceX 相关员工对 Anthropic 模型的访问</strong>，特斯拉一侧同样受影响。这类「模型被当训练数据用」的纠纷，是 2026 年 AI 供应链里第一次被摆到台面上的一类冲突。</p>
    <p>边界：<strong>双向都是媒体转述，Anthropic 与 xAI 的官方公告本轮都没核到</strong>，切断范围（是员工账号还是组织级 API）也不清楚。当作「有这件事」看，别当成定论。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/050/061.htm">IT之家原文</a> ｜ <a href="https://www.panewslab.com/zh/articles/01a2c798-90c2-7473-ad2a-7ed4f977853f">PANews 原文</a> ｜ 核实于 12-31 00:30（两家二手转述，未回官方）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">阮一峰周刊第 425 期：数学末日 ｜ <span style="color:#6b7280;">本周可读的一篇长文入口</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本轮 <code>ruanyifeng</code> 源回读到 <strong>第 425 期「数学末日」</strong>（前一期 424 是「Awesome 仓库不再 awesome」）。周刊的价值不在时效，而在于每周把散落的技术写作收成一份可读清单；这两期的题目都跟「AI 时代的手艺与判断力」有关，值得当跨年夜的读物。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-425.html">阮一峰的网络日志</a> ｜ 核实于 12-31 00:21（RSS 回读标题，未逐篇打开）</p>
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
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">阿里云 2027 新年活动：60 元 AI 新购礼包、Token Plan 限时 5 折</td><td style="padding:6px 8px 6px 0;"><strong>仅 IDCSPY 转述，未回阿里云官方活动页</strong>；「5 折」是限时还是限量不明，是否需新购/实名未核，故不进「免费额度」段</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">UCloud 精品原生 IP 云主机：月付 76 元 / 季付 221 元 / 年付 840 元</td><td style="padding:6px 8px 6px 0;">仅 IDCSPY 转述，<strong>未回 UCloud 官方活动页</strong>；机房与配置对应关系、是否首购价、续费是否同价都没核到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Hostinger：GPU 服务器按小时 $0.42 起；WordPress 主机最高 86% 折扣、低至 $1.79/月</td><td style="padding:6px 8px 6px 0;">仅 IDCSPY 转述；GPU 型号与显存档位、活动截止都没核，<strong>「低至」通常对应最长预付周期</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">InMotion Hosting 荷兰服务器 $35/月起，1Gbps 不限流量</td><td style="padding:6px 8px 6px 0;">仅 IDCSPY 转述；<strong>续费同价与带宽公平使用条款未核</strong>，欧洲机房回国线路未测</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">欧盟 2027-01-12 起取消云服务切换费</td><td style="padding:6px 8px 6px 0;">IDCSPY 转述，<strong>适用范围（是否只对特定体量或特定合同）未核</strong>；生效在明年，先记着</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Marlin-4B：2.6 GB 模型，称 115 T/s 超过 Mistral 24B / Gemma 12B</td><td style="padding:6px 8px 6px 0;">只有 HN 标题，<strong>没读项目页、没看评测口径</strong>；「小模型打大模型」先确认评测集是否同源</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">智谱等国产大模型推进国产芯片适配，「近期会有好消息」</td><td style="padding:6px 8px 6px 0;">玉渊潭天转述，<strong>只到「即将发布」，没有具体产品名与时间</strong>；文中的市场份额 80% 也是受访教授口径</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Google「测试环境数据被未授权外流」</td><td style="padding:6px 8px 6px 0;">HN 头条（blog.google 域名），与 12-30 已详述的同一事件；<strong>本轮未读新公告，不重复展开</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">三星电子 Q4 股价累计 -34%，26 年来最大单季跌幅</td><td style="padding:6px 8px 6px 0;">媒体转述的市场数字，<strong>不做任何投资判断</strong>；单季跌幅的统计口径未核</td></tr>
<tr><td style="padding:6px 8px 6px 0;">卡巴斯基：伪装 VPN 的安卓木马可提权并窃取钱包私钥；Lido 社区质押模块暂停新节点运营商注册</td><td style="padding:6px 8px 6px 0;">PANews 转述，<strong>未回卡巴斯基报告与 Lido 官方公告</strong>；前者的影响机型、后者的恢复时间都不知道</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：只有快照，四轴缺两轴</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>情绪快照</strong>：恐惧贪婪指数本轮读到 <strong>10（Extreme Fear）</strong>，与 12-30 午间版持平，仍在极端恐惧区间。<strong>合约</strong>：PANews 报过去 24 小时全网爆仓 <strong>2.50 亿美元</strong>，多空双爆。这两个都只是某一时刻的数字，不含方向判断。</p>
    <p><strong>可得性类</strong>：<strong>Lido 社区质押模块暂停新节点运营商注册及密钥上传</strong>（影响想新加入做节点的人，已质押的不受影响）；<strong>纽约州通过稳定币监管最终规则，2027-01-18 生效</strong>；<strong>美国财政部新规生效，100 亿美元内的稳定币发行商可选州级监管</strong>。这类只影响「能不能用、能不能提、要不要合规」，不构成买卖建议。</p>
    <p><strong>没跑通的</strong>：<code>binance</code>（公告 bapi）、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code> 七个源本轮<strong>全部 <code>URLError</code></strong>，所以「上币/下架/充提开关」与「行情与热搜」这两轴今天是缺的，别把「本文没提」当成「今天没有」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.panewslab.com/">PANews</a> ｜ <a href="https://www.theblock.co/">The Block</a> ｜ <a href="https://alternative.me/crypto/fear-and-greed-index/">恐惧贪婪指数</a> ｜ 核实于 12-31 00:25（媒体稿 + 指数接口，未回交易所与项目方原文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度（25 源：12 有回读 / 1 空窗 / 1 手工补核 / 10 URLError / 1 解析空）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>Epic 喜加一、TRAE 本地运行、矩阵停运、三星 Q4</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>23</td><td>正常</td><td>glibc 提权、Google 外流、Marlin-4B</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>19</td><td>正常</td><td>glibc、Gleam v1.20、niri v26.12</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>16</td><td>正常</td><td>cursor/plugins、ragflow、MinerU</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>爆仓 2.5 亿、Lido、纽约州规则、Anthropic/SpaceX</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>阿里云礼包、UCloud、Hostinger GPU、欧盟切换费</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，截止 2027-01-05 02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>9</td><td>正常</td><td>2026 被盗 90 亿美元、Kalshi、CFTC 单股永续被叫停</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>2026 预测复盘、内存价格，均非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>1</td><td>正常</td><td>周刊 425「数学末日」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>情绪指数 10（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补核</td><td>脚本判 <code>empty</code>（两价字段都是 0），回官方接口核到 Another Crab's Treasure</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>空窗</td><td><code>allow_empty</code>，业务性无货，非故障</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">403 类需浏览器桥</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">公告 bapi 不通，上币/下架一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">交易所服务状态未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">行情改读 PANews 转述快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">同上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">项目方一手这一轴今天缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">308 跟随后仍失败</td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">URLError</td><td style="color:#c0392b;">iOS 限免整块缺失</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">币圈 7 个接口整批挂、境内源全绿——<strong>先怀疑出口/代理，不是站点改版</strong>。本轮用环境实际出口 <code>INFO_PROXY=127.0.0.1:18080</code> 跑通境内 12 源，但币圈那批仍被 <code>URLError</code> 挡回；连续第七天同形，建议在脚本里把币圈接口合成一组、单源超时压到 15 秒，别再让它们各占 20 秒 × 2 次重试。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 仓库里的 <code>info-task-gc/SKILL.md</code>、<code>references/</code> 与 <code>scripts/radar_fetch.py</code> 取用后执行。<strong>② 编排偏离</strong>：脚本默认代理 <code>127.0.0.1:7897</code> 在本环境不可用，改用环境实际出口 <code>INFO_PROXY=127.0.0.1:18080</code>，一轮串行跑满 25 源；<code>epic</code> 判 <code>empty</code> 后按 <code>references/publish.md</code> 的口径回官方 JSON 手工补核。<strong>③ 验真</strong>：限免与优惠以本轮实际回读的官方接口为准，安全类以研究者原文与 advisory 为准，只有媒体转述的降 👀；<strong>④ 分级</strong>：🔥0 / ⭐7 / 👀10，宁严勿松。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。<strong>本篇为 2026-12-31 当天唯一一篇，白天若有刷新会在 permalink 不变的前提下原地更新。</strong></p>
  </div>
</details>
