---
title: "资讯雷达 2026-12-30｜Gemini 4 测试环境被入侵、Epic 圣诞第 14 弹、字节 SeedWorld"
author: OxYGC
date: 2026-12-30 00:14:00 +0800
permalink: /posts/info-radar-2026-12-30/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, 供应链安全, AI动态, 世界模型, 币圈]
description: "2026-12-30 凌晨版（00:05–00:13 取数与复核）：25 个来源 14 个有回应、11 个 ERR，取回 144 条。谷歌官方承认 12-24/25 独立测试环境被入侵、Gemini 4 Hydrogen 与 Carbon 代码被复制；Epic 圣诞第 14 弹换成 The Survivalists，只剩 23 小时多；开发者自办的《Two Skateboards Driving Simulator》限免到 2027-01-11；Steam 冬促 9 款到 2027-01-05 02:00；字节发布 SeedWorld 世界模型；比特币跌破 48,000。"
---

<p>这是 <strong>2026-12-30 的凌晨版</strong>（00:05–00:13 取数与复核）。25 个来源里 <strong>14 个有回应、11 个 ERR</strong>，取回 <strong>144 条</strong>（脚本 143 + 手工补核 1）。跟前一天的午间版比，境内源、HN / lobsters 与两个币圈媒体源照旧全绿；<code>v2ex</code>、<code>hf</code>、<code>appstore</code> 与币圈的交易所公告、行情、项目方一手共 8 个源仍然不通，<code>epic</code> 脚本照旧判 <code>empty</code>（原价与折后价都是 0），本轮仍是回官方接口手工核的。</p>

<p>今天最该先看的是<strong>谷歌的一纸安全公告</strong>：12-24 与 12-25，攻击者利用一个涉及员工凭证的漏洞，进了谷歌托管 Gemini 模型的<strong>独立云端测试环境</strong>，复制走 <strong>Gemini 4 Hydrogen 与 Gemini 4 Carbon</strong> 两个已公开模型的部分代码；谷歌说已阻断、无模型篡改、无内部人员参与、客户与训练数据未被未授权访问，正与执法部门合作。这件事对我们没有「今天要做什么」，但它把「模型代码本身也是攻击面」从猜测变成了官方口径。限免这边是两张牌：<strong>Epic 圣诞第 14 弹换成 The Survivalists，只剩约 23 小时多</strong>；另一张是开发者自办的 <strong>《Two Skateboards Driving Simulator》限免到 2027-01-11 07:00</strong>，不是 Epic 官方活动，别混为一谈。开发侧还有字节的 <strong>SeedWorld 世界模型</strong>（4D 场景、子弹时间、可拿来优化 VLA 策略）。分级结果 <strong>🔥 0 / ⭐ 6 / 👀 12</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-31 00:00<br><span style="font-weight:400;font-size:12px;">剩约 23.8 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic 本周限免 The Survivalists</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 15</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">2027-01-11 07:00<br><span style="font-weight:400;font-size:12px;">开发者自办</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Two Skateboards Driving Simulator</strong></td>
<td style="padding:9px 8px 9px 0;">开发者自办的限免，不是 Epic 官方活动；想收就趁早，别等</td>
<td style="padding:9px 8px 9px 0;">Epic 商品页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">随时<br><span style="font-weight:400;font-size:12px;">版本更新</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Claude Desktop</strong></td>
<td style="padding:9px 8px 9px 0;">测试代码已移除，更新到最新版即可；Linux 用 apt 的自行升级，企业托管找 IT</td>
<td style="padding:9px 8px 9px 0;">Anthropic 支持页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-30T16:00:00Z</code>（12-30 00:12 回读）；Two Skateboards 的截止是 IT之家原文写的「北京时间 2027 年 1 月 11 日上午 7 点」；Steam 截止来自 <code>discount_expiration=2027-01-04T18:00:00Z</code>。Claude 那条没有截止，只有「更新一下」。</p>
</div>

## 值得看（6）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">谷歌承认 Gemini 4 测试环境被入侵 ｜ <span style="color:#c0392b;">Hydrogen 与 Carbon 代码被复制</span> ｜ <span style="color:#6b7280;">官方说无篡改、无客户数据外泄</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>谷歌安全团队 12-29 发公告：<strong>12-24 与 12-25</strong>，一名攻击者利用一个<strong>涉及员工凭证</strong>的漏洞，未经授权进入托管 Gemini 模型的<strong>独立云端测试环境</strong>，获得了 <strong>Gemini 4 Hydrogen 与 Gemini 4 Carbon</strong> 两个「已广泛提供」模型部分版本的<strong>代码副本</strong>。公告明确说：已阻断访问；<strong>没有模型被篡改、没有内部人员参与、客户 / 用户 / 训练数据未被未授权访问</strong>；未见攻击者碰到其他模型，包括尚未发布的下一代模型；产品与业务正常，正与执法部门合作调查并确认攻击者身份。</p>
    <p>公告后半段更值得记：谷歌说这类「访问、蒸馏、窃取模型代码」的尝试在多家 AI 公司身上都出现过，应对手段是自动化检测、<strong>反蒸馏采样</strong>、快速账号处置，加上 SAIF 的分层控制。翻译成白话：<strong>模型权重和训练数据没事，但模型代码本身已经是明确的攻击目标</strong>，员工凭证是这次被利用的入口。</p>
    <p>边界：<strong>只有谷歌官方公告与 IT之家转述</strong>，攻击者身份、漏洞细节、代码规模都没公开，本条不猜；也不构成「你的 Gemini 用量受影响」的结论——公告说客户数据未被未授权访问。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">谷歌官方公告</a> ｜ <a href="https://www.ithome.com/1/049/424.htm">IT之家</a> ｜ 核实于 12-30 00:12（官方公告全文读过；IT之家为同日转述）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 圣诞第 14 弹：The Survivalists ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-31 00:00 截止，剩约 23.8 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-30 00:12 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位已换成 <strong>The Survivalists</strong>，窗口 <code>2026-12-29T16:00:00Z</code> → <code>2026-12-30T16:00:00Z</code>，折成北京时间即 <strong>12-30 00:00 → 12-31 00:00</strong>，全天只有 24 小时。<code>urlSlug</code> 为 <code>holidaysale-mysterygame14-2026</code>，也就是「Mystery Game 14」那一格揭晓后的结果。</p>
    <p>口径照旧：<strong>①</strong> 接口里 <code>originalPrice</code> 与 <code>discountPrice</code> 都是 <strong>0</strong>，Epic 在限免期把两个价格字段一起置 0，<strong>原价这一栏核不到</strong>；<strong>②</strong> 下一款在 <code>upcomingPromotionalOffers</code> 里，标题 <strong>Mystery Game 15</strong>，窗口 <code>2026-12-30T16:00:00Z</code> → <code>2026-12-31T16:00:00Z</code>，即 <strong>12-31 00:00 揭晓、2027-01-01 00:00 收档</strong>；<strong>③</strong> 0 元可领、永久入库，本条不代领。</p>
    <p>说明一下：商品页 <code>store.epicgames.com/zh-CN/p/holidaysale-mysterygame14-2026</code> 本轮直连回 <strong>403</strong>，所以中文名与商店页文案没回读到，标题用的是接口里的英文名；价格与时间窗全部来自接口字段。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-30 00:12（官方接口，<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">《Two Skateboards Driving Simulator》开发者自办限免 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#6b7280;">2027-01-11 07:00 结束</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 12-29 22:24 的消息：Atomic Fabrik 开发并发行的休闲动作游戏 <strong>《Two Skateboards Driving Simulator》</strong> 已在 Epic 商城开放免费领取。<strong>关键是它不是 Epic 官方活动，是开发团队自己发起的特别促销</strong>，所以它和上面那个 24 小时的圣诞位<strong>不是同一件事</strong>，别因为「Epic 喜加一」同一顶帽子就以为明天就没了。</p>
    <p>时间：<strong>北京时间 2027-01-11 上午 7 点结束</strong>。内容：2022 年 12 月推出，操控两名滑板手协同闯关，有过关与滑板商店；<strong>虽然文案强调双人配合，实际只支持单人游玩</strong>，没有本地或在线合作，对手是人机。想收就自己打开商品页点领取，本条不代领。</p>
    <p>边界：价格与结束时间抄自 IT之家原文，<strong>未逐字回读 Epic 商品页</strong>（该域名本轮 403）；原价未核实，所以不写「原价多少、省了多少」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/p/two-skateboards-driving-simulator-c0ea1f">Epic 商品页</a> ｜ <a href="https://www.ithome.com/1/049/422.htm">IT之家</a> ｜ 核实于 12-30 00:12（IT之家原文全文读过；商品页 403 未回读）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款在列 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75 / 双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 收档</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-30 00:12 再读官方促销接口，九款价格与前一天一致，都带 <code>discount_expiration=2027-01-04T18:00:00Z</code>，即北京时间 <strong>2027-01-05 02:00</strong>。价格抄在这里：</p>
    <p><strong>Red Dead Redemption 2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门 3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>胡闹厨房 2</strong> ¥98 → <strong>¥24.50</strong>（-75%）。</p>
    <p>和前一天那份的差别只在<strong>返回顺序与构成</strong>：这一轮 <code>Overcooked! 2</code> 进了列表，<code>赛博朋克 2077</code> 没出现在本轮返回里（不是涨价，是接口返回的清单变了），所以本轮不写它的价。这九款是库存里跟踪的固定清单，不是「冬促最值得」的排名；还有六天，<strong>不急</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-30 00:12（Steam 官方促销接口，价格与 <code>discount_expiration</code> 来自接口字段，未逐款打开商品页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Anthropic 移除 Claude 的设备扫描代码 ｜ <span style="color:#6b7280;">测试 12-15 至 12-27、覆盖不到 10%</span> ｜ <span style="color:#1a7f37;">更新即去除</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>前一天那条「Anthropic 承认手机端也带过测试代码」，这一轮有了明确的收尾口径。官方支持页已更新为：<strong>已把这项反滥用测试代码从 Claude Desktop 移除</strong>，测试跑在 <strong>12-15 至 12-27</strong>，覆盖 <strong>不到 10%</strong> 的 Free / Pro / Max / Ultra 账号；<strong>没有在 Team、Enterprise、API 与终端里的 Claude Code 上跑过</strong>；<strong>没有读取聊天、文档或你输入的任何内容</strong>；采集到的数据正在删除。官方自己承认这段代码「比测试所需的范围更宽」，本来可能触及<strong>并没有实际采集</strong>的数据。</p>
    <p>你要做的只有一件：<strong>把 Claude Desktop 更新到最新版</strong>。它会自动更新，除非你用 Linux 或用组织托管的更新——Linux 用 apt 装的执行 <code>sudo apt update &amp;&amp; sudo apt upgrade</code>，企业环境找 IT 推包。移动端官方说测试已关闭、无需额外操作。</p>
    <p>边界：版本号这一轮没有在页面上逐字回读到，所以不写具体版本号；「未读取聊天与文档」是官方原文，未做本机取证验证。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Anthropic 官方说明</a> ｜ 核实于 12-30 00:13（官方页全文读过）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">字节跳动发布 SeedWorld 世界模型 ｜ <span style="color:#6b7280;">4D 场景、子弹时间、可优化 VLA</span> ｜ <span style="color:#6b7280;">企业邀测</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>字节 12-29 正式推出 <strong>SeedWorld</strong> 世界模型，提法是 Programmable World Model（可编程世界模型）。官方介绍的能力可以归成四块：<strong>①</strong> 用文本、图片、视频、草图、三维几何体建世界，把多个静态场景串成随时间变化的 <strong>4D 世界</strong>；<strong>②</strong> 新视角生成与时间控制——给视频和相机轨迹就能生成原素材里没有的视角，还能让场景时间停住、相机继续移动，做出<strong>子弹时间</strong>；<strong>③</strong> 交互与物理：键盘、鼠标、自然语言控制角色与物体，模拟重力、惯性、碰撞，并做<strong>长时间场景记忆</strong>；<strong>④</strong> 视频、环境音、对白、音乐联合生成。</p>
    <p>对做具身智能的人，最值得看的是官方那句用法：VLA 选动作 → SeedWorld 预测环境变化 → VLA 再决策，用多步交互轨迹做强化学习，官方称真机任务成功率随训练算力上升。这条比「又一个视频模型」有用，因为它把世界模型放进了策略训练的循环里。</p>
    <p>边界：<strong>能力全部来自字节官方稿与 IT之家转述，本轮没有拿到模型卡、权重、接口文档，也没有实测</strong>；「多项公开基准最佳」是官方口径，未经第三方复核。开放状态是<strong>企业邀测</strong>，个人暂时用不上。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/049/429.htm">IT之家（含官方介绍）</a> ｜ <a href="https://www.panewslab.com/zh/articles/01a2c281-dbd1-7316-bb05-d2a1e7535397">PANews</a> ｜ 核实于 12-30 00:12（两家同日稿互证，未拿到官方模型页）</p>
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
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">六六云七周年：常规 VPS 循环 8 折（首购 + 续费），优惠码 <code>666NY80</code>，截至 <strong>2027-01-03 23:59</strong>；美西 NTT 年付 1 核 1GB <strong>¥199/年</strong>、续费同价、限量 166 台</td><td>只有美国主机侦探转述，<strong>六六云官网本轮仍 403</strong>，价格与库存没在官方页核到，所以不放进「值得」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">UCloud 精品原生 IP 云主机：月付 76 元、季付 221 元、年付 840 元，香港 / 泰国 / 日本 / 美国等机房</td><td>同上，只有主机侦探转述，未打开 UCloud 官方活动页核价与截止</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">InMotion Hosting 荷兰服务器 $35/月起，1Gbps 不限流量、阿姆斯特丹机房</td><td>转述稿；<strong>没有截止时间</strong>，也没核续费是否同价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;"><strong>OpenSSH 10.7</strong> 发布（lobsters 45 赞）</td><td>只核到官方 release notes 链接，<strong>没逐条读变更项</strong>，不知道有没有需要立刻跟进的安全修复，先不写成「赶紧升」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;"><strong>Linux man-pages 因缺资金停止维护</strong>（lobsters 113 赞）</td><td>只有 LWN 邮件列表页与讨论，<strong>未核 maintainer 的正式声明</strong>；影响面要等发行版表态</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;"><strong>Morris Worm 源码 38 年后找回</strong>（HN 322 分 / lobsters 31 赞）</td><td>安全团队的复盘长文，属阅读材料，不影响今天的操作</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">谷歌 Gemini 测试<strong>端侧离线对话</strong>，支持下载 Gemma 4 模型</td><td>「测试中」，没有开放范围与机型清单；未实测</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">深圳：2027-01-01 起 6000 元以上电子产品购新定额补贴 <strong>500 元</strong>（手机国补停、地方继续）</td><td>政策类转述，<strong>未打开政府原文</strong>；补贴按地区和资格变，别当全国通用</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">华为 MatePad Pro 13.2（2023）等获 HarmonyOS 7.0.0.130；Mate X8 获 7.0.0.136</td><td>机型相关，未核官方更新日志；不影响非华为设备</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">元点机器人称达成全球首个 <strong>5000 台</strong>消费级人形机器人量产交付</td><td>厂商单方口径，无第三方核验与交付对象</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">《GTA 6》发售一个多月，Twitch 直播观众数远落后《GTA 5》；《复联 5》密钥延期至 2027-02-15</td><td>对比口径与档期消息，属娱乐资讯，无操作价值</td></tr>
<tr><td style="padding:7px 8px 7px 0;">GitHub trending 11 条：Horizon、agent-wechat、ragflow、hermes-agent、Decepticon 等</td><td>未读 README 判断是否真解决自己关心的事，按名字不吹</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：媒体源正常，交易所公告与行情接口仍全断</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这一轮的进展是<strong>媒体转述稳定</strong>：<code>theblock</code> 9 条、<code>panews</code> 15 条。影响资产可得性的两条要单独记住：<strong>① Initia 宣布关停 L1 网络并迁移到以太坊，拟于 2027 年 1 月下旬开放资产申领</strong>；<strong>② 巴西交易所 Brasil Bitcoin 确认钱包遇袭并暂停平台访问</strong>。另有 <strong>Velo 披露 2.2 亿枚代币被盗的根因是管理员钱包绕过了时间锁</strong>——这条对自建多签的团队比行情有用。</p>
    <p>其余是转述：Mt. Gox 停手六个月后转出约 16.6 亿美元 BTC；Strategy 暂停买币、花 2.43 亿美元回购 STRC；韩国公布金融与加密业后量子密码计划、FSC 拟要求新上币项目披露后量子安全评估；越南发出首张加密交易所牌照；普京签署非法挖矿最高五年刑期；Artemis 被 Token Terminal 收购后关停加密业务；Injective 推出后量子测试网 Frontier；Starknet 社区 94.08% 赞成 L1 采用 PoW 与比特币合并挖矿；Conflux v3.3.0 主网硬分叉、<strong>节点须在 2027-01-08 前升级</strong>；Zakura 为 Zcash 提抗量子方案 Hinoki。</p>
    <p><strong>交易所公告</strong>（<code>binance</code>）、<strong>服务状态</strong>（<code>exstatus</code>）、<strong>行情榜单</strong>（<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>）、<strong>项目方一手</strong>（<code>ethblog</code>）与 <code>coindesk</code> 仍是 <code>URLError</code>。行情改用手工快照：<code>data-api.binance.vision</code> 读到 BTC/USDT <strong>47,984.45</strong>（24 小时 <strong>-1.14%</strong>，00:13 取），情绪指数 <strong>12 / Extreme Fear</strong>（与前一天持平）。</p>
    <p>所以这一段仍然<strong>没有「今天该买该卖」的解读</strong>：只有快照与转述。Initia 与 Brasil Bitcoin 两条都<strong>只有 PANews 一家转述</strong>，没拿到项目方公告原文，所以压在👀这一层，不升 🔥。</p>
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
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>DeClaude、Gemini 4 入侵、man-pages、Morris Worm</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>SeedWorld、Gemini 4、Epic 两张限免、端侧离线</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>19</td><td>正常</td><td>man-pages、OpenSSH 10.7、Morris Worm、Game of Trees</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>Initia 关停、Brasil Bitcoin、Velo、SeedWorld</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>11</td><td>正常</td><td>Horizon、agent-wechat、ragflow、hermes-agent</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>六六云、UCloud、InMotion、FlyWP、HostGator</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，截止 2027-01-05 02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>9</td><td>正常</td><td>Mt.Gox、Strategy、韩国 PQC、越南牌照、普京签法</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425「数学末日」、424</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>1</td><td>正常</td><td>Synology 15 条安全清单，非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>Epic《纪念碑谷 3》转述（12-28，已过期，未采用）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>情绪指数 12</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补核</td><td>脚本判 <code>empty</code>（两价字段都是 0），回官方接口核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>hf-mirror</code> 可通，本轮未改脚本）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（公告 bapi 不通；行情改读 vision 取到快照）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">creleases</td><td>0</td><td style="color:#c0392b;">空窗</td><td style="color:#c0392b;">取到 4 条但都超出 2 天窗口，未进稿</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>curl</code> 直连 <code>000</code>）</td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>t.me/s/TossTF</code> 代理与直连都 <code>000</code>，iOS 限免整块缺失</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">11 个 ERR 里 6 个是币圈接口、3 个是社区 / 镜像 / 播报通道、1 个是交易所公告、1 个是 CoinDesk；<strong>境内源与两个币圈媒体源全绿</strong>。连续五天同形的 <code>binance</code> 公告与 <code>coindesk</code> 建议合并成一条「币圈接口组」，单源超时 15 秒，避免一个源拖住整轮。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 仓库里的 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code> 执行。<strong>② 编排偏离</strong>：脚本默认代理端口 <code>7897</code> 在本环境不可用，已用 <code>INFO_PROXY</code> 覆盖为实际出口 <code>127.0.0.1:18080</code>；全量串行一轮超过单次命令时限，本轮改成<strong>按源并发、单源 120 秒超时</strong>跑到 25 个源，再手核 <code>epic</code>、<code>fng</code> 与 BTC 快照。这属于环境补救，不是 skill 的标准路径。<strong>③ 验真</strong>：优惠/限免以本轮实际回读的官方接口为准；安全类以官方页 / 项目公告为准，只有媒体转述的降观察；<strong>④ 分级</strong>：🔥0 / ⭐6 / 👀12，宁严勿松。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
  </div>
</details>
