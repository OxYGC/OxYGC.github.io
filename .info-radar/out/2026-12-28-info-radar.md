---
title: "资讯雷达 2026-12-28｜Epic《纪念碑谷 3》0 元、GOG《Memoria》最后一天、Steam 冬促 9 款"
author: OxYGC
date: 2026-12-28 00:20:00 +0800
permalink: /posts/info-radar-2026-12-28/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, GOG限免, Steam冬促, Gemini, SHA-512, dav1d, 币圈]
description: "2026-12-28 凌晨版（00:03–00:20 取数与复核）：25 个来源 14 正常、11 异常（10 个 URLError、epic 判空），取回 173 条、去重后 127 条。Epic 免费位换成《纪念碑谷 3》，截止 12-29 00:00；GOG《Memoria》0 元只到 12-28；Gemini 上线密码分析防护；SHA-512 37/38 步首次实用碰撞；dav1d 1.6.0 64 线程解码快约 40%。"
---

<p>这是 <strong>2026-12-28 的凌晨版</strong>（00:03–00:20 取数与复核）。25 个来源里 <strong>14 个正常出数、11 个异常</strong>——10 个境外源仍是 <code>URLError</code>（币圈的交易所公告、行情那一整片没通），<code>epic</code> 又被脚本判 <code>empty</code>（解析器要求「原价 &gt; 0」，这轮两个价格字段都是 0）；自动取回 <strong>172 条</strong>，去重后 <strong>126 条</strong>进分级，Epic 那条是手工回官方接口补的，最终 <strong>173 / 127</strong>。</p>

<p>今天换位了：Epic 的免费位从《UNBEATABLE》换成圣诞神秘游戏 12 揭晓的 <strong>《纪念碑谷 3》</strong>，0 元、<strong>12-29 00:00 截止</strong>，下一款神秘游戏 13 也在 12-29 00:00 揭晓；GOG 的 <strong>《黑暗之眼：记忆 / Memoria》</strong>仍是 0 元，但 <code>priceValidUntil</code> 就写着 <strong>2026-12-28</strong>——今天不领就没了。开发侧今天真正有信息量的是三条：<strong>Gemini 开始对「用模型做密码分析」上护栏</strong>、<strong>SHA-512 的 37/38 步碰撞第一次做成实用攻击</strong>（完整 80 步，别误读成 SHA-512 被破）、<strong>dav1d 1.6.0 把调度器改成基本无锁</strong>。分级结果 <strong>🔥 0 / ⭐ 6 / 👀 15</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28<br><span style="font-weight:400;font-size:12px;">官方只给日期</span></td>
<td style="padding:9px 8px 9px 0;"><strong>GOG《Memoria》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元入库、DRM-free；<strong>没有官方中文</strong></td>
<td style="padding:9px 8px 9px 0;">GOG 商品页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-29 00:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《纪念碑谷 3》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 13</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.6</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">本周内<br><span style="font-weight:400;font-size:12px;">自查项</span></td>
<td style="padding:9px 8px 9px 0;"><strong>银企直联账户</strong></td>
<td style="padding:9px 8px 9px 0;">金蝶建议在<strong>银行端增加二次确认</strong>；用 ERP 直联付款的先自查</td>
<td style="padding:9px 8px 9px 0;">开户行网银</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-28T16:00:00Z</code>；GOG 的 <code>priceValidUntil</code> 只有日期、没有时分；Steam 截止来自 <code>discount_expiration=2027-01-04T18:00:00Z</code>；银企直联那行没有官方截止，只有金蝶通知的转述。</p>
</div>

## 值得看（6）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《纪念碑谷 3 / Monument Valley 3》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-29 00:00 截止，剩约 24 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 <code>freeGamesPromotions</code> 接口在 12-28 00:05 回读：免费位已经从《UNBEATABLE》换成 <strong>《纪念碑谷 3》</strong>，窗口 <code>2026-12-27T16:00:00Z</code> → <code>2026-12-28T16:00:00Z</code>，折成北京时间就是 <strong>12-28 00:00 → 12-29 00:00</strong>；价格字段 <code>discountPrice=0</code>、<code>originalPrice=0</code>、<code>currencyCode=CNY</code>。接口里这条的 <code>urlSlug</code> 是 <code>holidaysale-mysterygame12-2026</code>——也就是说，它就是昨晚 00:00 揭晓的「神秘游戏 12」。</p>
    <p>两点口径照旧：<strong>① 脚本这轮仍判 <code>epic</code> 为 <code>empty</code></strong>，因为解析器要求「原价 &gt; 0」，而这一轮原价与折后价都是 0，整批被当成空结果，所以本条是手工回接口核出来的；<strong>② 下一款</strong>挂在 <code>upcomingPromotionalOffers</code> 里，标题 <strong>Mystery Game 13 - Holiday Sale 2026</strong>，窗口 <code>2026-12-28T16:00:00Z</code> → <code>2026-12-29T16:00:00Z</code>，即 <strong>12-29 00:00 揭晓、12-30 00:00 收档</strong>；上一轮《UNBEATABLE》的 <code>promotionalOffers</code> 已从接口消失，按收档处理。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-28 00:05（官方 <code>freeGamesPromotions</code> 接口，<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GOG 限时免费：《黑暗之眼：记忆 / Memoria》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">官方只给到 2026-12-28，今天最后一天</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Daedalic 2013 年的手绘点击解谜，双主角、双时间线（相隔 500 多年），领取后<strong>永久入库</strong>，GOG 一贯的 <strong>DRM-free</strong>。12-28 00:12 回读商品页的 <code>application/ld+json</code>：<code>offers.price</code> <strong>0</strong>、<code>priceCurrency</code> <strong>CNY</strong>、划线价 <code>priceSpecification.price</code> <strong>79</strong>、<code>priceValidUntil</code> <strong>2026-12-28</strong>、库存状态 <code>InStock</code>，页面标题写着 <strong>91% off</strong>。</p>
    <p>三点别弄混：<strong>① 今天就是价格有效期最后一天</strong>，官方只给日期、没有时分，别把某家媒体写的钟点当成官方字段；<strong>② 原价</strong>：国区划线 <strong>¥79</strong>；<strong>③ 语言</strong>——<strong>没有官方中文</strong>，主打英文/俄文。支持 Windows 与 macOS。看到 0 元就领，别留到晚上。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.gog.com/en/game/memoria">GOG 商品页</a> ｜ 核实于 12-28 00:12（页面 <code>ld+json</code> 的 <code>offers.price</code> 与 <code>priceValidUntil</code>；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">最低 ¥24.5</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这一轮 <code>appdetails</code> 直出 9 款，价格都是国区现价：<strong>双人成行 ¥39.6</strong>（原价 ¥198，-80%）、<strong>RDR2 ¥69.75</strong>（原价 ¥279，-75%）、<strong>森林之子 ¥29.16</strong>（原价 ¥108，-73%）、<strong>胡闹厨房 2 ¥24.5</strong>（原价 ¥98，-75%）、<strong>博德之门 3 ¥174.2</strong>（原价 ¥268，-35%）、<strong>艾尔登法环 ¥193.7</strong>（原价 ¥298，-35%）、<strong>GTA V 增强版 ¥74.5</strong>（原价 ¥149，-50%）、<strong>星露谷物语 ¥28.8</strong>（原价 ¥48，-40%）、<strong>双影奇境 ¥118.8</strong>（原价 ¥198，-40%）。</p>
    <p>口径：<code>discount_expiration</code> 统一到 <strong>2027-01-04T18:00:00Z</strong>，折成北京时间 <strong>2027-01-05 02:00</strong>；冬促名单会轮换，别把今天这份当最终价，下单前以商品页为准。9 款里最值得先看的是《双人成行》（历史低位区间）和《RDR2》（-75%），其余按自己想玩的挑，不必为了折扣囤。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-28 00:08（官方 <code>appdetails</code> 接口，逐款读 <code>price_overview</code> 与 <code>discount_expiration</code>；<strong>未登录、未下单</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Gemini 上线「密码分析防护」 ｜ <span style="color:#6b7280;">防守用途不受影响</span> ｜ <span style="color:#6b7280;">无固定截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>DeepMind 12-27 官方博客：更新生成式 AI 禁止使用政策，<strong>明确禁止用模型降低广泛使用密码学的安全性</strong>，并对最新模型（文中称 <strong>Carbon</strong> 与 <strong>Neon</strong>）上线专门护栏，阻止用 Gemini 破解广泛使用的密码体系、削弱密码学硬度假设、或缩小会影响密码学的复杂度类差距。背景是 12-02 NSA/CISA/ONCD 那份敦促加速迁移到后量子加密的公告，以及八家 AI 实验室与互联网公司的联署。</p>
    <p>边界写清楚，别被标题吓到：<strong>防守侧照常</strong>——把代码迁到后量子算法、用密码库加固软件、做安全审查与防御性运维都可以；<strong>学术与教学</strong>——密码学与密码分析算法的教材式学习仍支持，数学证明的生成与校验也不受影响。官方承认双用途护栏<strong>会误拒</strong>，正在减少误报。如果你有跑密码学实验的脚本，先在小样本上试，别把关键链路直接压上去。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://deepmind.google/blog/dedicated-cryptanalysis-safeguards-for-gemini/">DeepMind 官方博客</a> ｜ 核实于 12-28 00:16（已读全文：政策变更、受影响模型、豁免范围、误拒说明；<strong>未实际触发护栏测试</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">SHA-512 37/38 步首次实用碰撞 ｜ <span style="color:#6b7280;">论文</span> ｜ <span style="color:#1a7f37;">完整 SHA-512 未受影响</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IACR ePrint <strong>2026/3595</strong>（清华大学 Sitong Yuan、Hongbo Yu）：<strong>37 步</strong>碰撞复杂度压到 <strong>2^52.39</strong> 次压缩（约 99.29 MiB）、<strong>38 步</strong>压到 <strong>2^53.58</strong>（约 7.06 GiB），两档都给出了<strong>具体碰撞消息对</strong>；此前 37/38 步分别只是 2^75.2 与 2^99.0 的理论值。39 步进一步降到 <strong>2^93.01</strong>（半自由起始、40 MiB、零预计算）。</p>
    <p>最重要的别误读：SHA-512 完整是 <strong>80 步</strong>，这篇是 <strong>step-reduced</strong> 分析，<strong>不构成对生产系统 SHA-512 的实用攻击</strong>，它的意义是「安全余量还剩多少」的度量。真要动手，先清点自家协议里还有没有 SHA-1/MD5，再谈 SHA-2 的迁移节奏；别因为这条标题就去改签名方案。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://eprint.iacr.org/2026/3595">论文摘要页</a> ｜ 核实于 12-28 00:17（已读摘要：步数、复杂度、验证方式；<strong>未复现，未读 PDF 全文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">dav1d 1.6.0「Concorde」 ｜ <span style="color:#1a7f37;">64 线程解码快约 40%</span> ｜ <span style="color:#6b7280;">无固定截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>VideoLAN 12-26 发布 dav1d 1.6.0，<strong>137 个提交、8 位贡献者</strong>，其中 100 多个来自 Henrik Gramner。核心改动是把调度器改成<strong>基本无锁</strong>：只在确实有任务时才唤醒线程、待处理任务放无锁栈、去掉每帧的互斥锁、内存序全部显式化。64 线程下上下文切换少了 <strong>20 倍</strong>；1080p 解码 <strong>32 线程快约 12%、64 线程快约 40%</strong>，只有 4/8 线程也有 <strong>2–3%</strong> 的免费提升。</p>
    <p>给自建媒体栈的人：VLC 与 FFmpeg 下游会陆续跟进，自己编译的话现在就能换；收益最大的是 4K/高帧率、多路转码的机器，低线程设备别期待惊喜。版本代号「Concorde」延续了 Road Runner、Sonic 的飞机梗。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://jbkempf.com/blog/2026/dav1d-1.6.0/">发布说明</a> ｜ 核实于 12-28 00:18（已读原文：调度器改动、线程数对照数据；<strong>未本地编译跑分</strong>）</p>
  </div>
</details>

## 观察（15）、币圈那一轮与取数口径

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
<summary style="cursor:pointer;padding:12px 16px;font-size:15px;font-weight:600;color:#1f2329;">观察清单：15 条，每条都写了为什么只进观察</summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>支付机构银企直联端口遭 AI 入侵</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27 23:20 转财新 / 每日经济新闻</span></td><td style="padding:8px 8px 8px 0;">报道称 50 多家第三方支付机构的银企直连端口结算账户遭 AI 工具入侵，个别企业账户被盗划数百万元，最近一波在 12-24 夜间；多家机构向媒体证实「确实受到攻击」，金蝶紧急通知建议<strong>在银行端增加二次确认</strong>。但<strong>财新原文与金蝶通知原文本轮都没读到</strong>，金额与影响面无法独立核实，所以不进「值得」。有银企直联的企业今天就把二次确认打开，别等官方通告。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>OpenAI 宣称证明强 BSD 猜想</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27 22:42 / Hacker News</span></td><td style="padding:8px 8px 8px 0;">官方 GitHub 数学仓库 12-25 上传了阿贝尔簇版本论文与配套手稿，附带 Lean 形式化文件；但<strong>未经学术期刊同行评审</strong>，也未见独立核实报道，克雷数学研究所官网仍把 BSD 列为未解决。6 天前那篇弱形式的 Lean 证明过了 MIT 学者 48 项内核检查，这一点是加分项，但仍不能当定论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Asahi Linux 7.4 进展报告</strong><br><span style="color:#8a9099;font-size:12px;">Asahi 官方博客 12-26</span></td><td style="padding:8px 8px 8px 0;">已读原文：M5 设备树能让机器「启动到帧缓冲里的企鹅」、M3 的 CPU 运行点已提交待上游、AVD/macaudio/M3 USB 仍在邮件列表讨论；扬声器采样率放开到 96 kHz 后，M1 MacBook Air 与 13" M1 Pro 出现 <code>speakersafetyd</code> 崩溃，已回退处理。属<strong>进展汇报</strong>，不是稳定版承诺。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>「Rust 的 LLM 政策不起作用」</strong><br><span style="color:#8a9099;font-size:12px;">个人博客 + HN / lobsters 讨论</span></td><td style="padding:8px 8px 8px 0;">单篇评论文章，<strong>没有 Rust 项目方回应</strong>；观点是关于开源项目如何对待 LLM 生成贡献，只作社区争论看，不给结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Thysrael/Horizon（20,630 star）</strong><br><span style="color:#8a9099;font-size:12px;">GitHub trending 12-28</span></td><td style="padding:8px 8px 8px 0;">描述就是「你自己的 AI 新闻雷达，生成中英双语日报」，和本栏目撞题；但<strong>只看了描述与 star，未读 README 与代码</strong>，不知道它怎么处理来源失败与去重，先观察。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Panniantong/Agent-Reach（126,185 star）</strong><br><span style="color:#8a9099;font-size:12px;">GitHub trending 12-28</span></td><td style="padding:8px 8px 8px 0;">声称「给 agent 一双看整个互联网的眼睛」，可读 Twitter/Reddit/YouTube/GitHub/B 站/小红书。平台抓取的<strong>合规与稳定性未核</strong>，涉及登录态与反爬，别接进生产链路。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Dope OS：4.1MB PNG 里跑 Linux 与《毁灭战士》</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27 22:20 转 Tom's Hardware / Hackaday</span></td><td style="padding:8px 8px 8px 0;">同一文件同时是 PNG、网页、ZIP 与 DMG，改后缀为 <code>.html</code> 用浏览器打开即启动自研虚拟机（Linux 7.3.10，模拟单核 64 位 Arm、约 97MB 内存）。<strong>未打开项目仓库与作者说明</strong>；「能启动」与「能用」是两件事，别把它当正经虚拟机。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>《最终幻想 10》非官方原生 PC 移植 1.0.13</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27 21:21 转 VGTimes</span></td><td style="padding:8px 8px 8px 0;">ffx-recomp 把 PS2 原版代码静态重编译为 x86-64，支持插帧 60 FPS、本地神经网络高清、兼容 PCSX2 纹理包。但<strong>需自备原版游戏数据</strong>，项目非官方，<strong>未核仓库与法律状态</strong>，只作技术观察。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>比亚迪天神之眼 C 城市领航终身免费</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27 19:52</span></td><td style="padding:8px 8px 8px 0;">发布会转述：即日起分批 OTA，覆盖 300 万用户、承诺终身免费；首批钛 7/汉/宋 Pro/海豚/海狮 06，二批 2027 年 1 月底、三批 2 月底。只对车主有意义，且「终身免费」以车企后续政策为准，不替厂商背书。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>NameCrane Crates：5TB $15/月</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 12-26</span></td><td style="padding:8px 8px 8px 0;">作者自购体验：5TB 每月 $15，折合 <strong>$3/TB/月</strong>，支持 SFTP、Rsync、Borg、Restic、FTPS、WebDAV，可直接给 restic/Borg 当远端。但这是<strong>个人订阅体验文</strong>，不是促销页，<strong>没有官方活动原文与截止</strong>，别按「优惠」理解。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>DigitalOcean 新增资源配额查询 API</strong><br><span style="color:#8a9099;font-size:12px;">IDCSpy 12-26</span></td><td style="padding:8px 8px 8px 0;">二手转述，<strong>未核 DigitalOcean 官方文档</strong>；建实例被配额挡住时可以去查限额，但接口名与权限范围以官方为准。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Coinbase 圣诞盗币 8600 万美元</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-26 链上数据 / PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">The Block 引链上数据称损失约 8600 万美元；PANews 称调查人员发现攻击者用自动化脚本反复提取账户 99% 余额。<strong>Coinbase 官方未确认金额</strong>，两家口径也没统一，按币圈口径不写操作建议、不转地址。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>HBAR 等下周大额解锁（HBAR 近 1.79 亿美元）</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;"><strong>未核项目方解锁公告与链上时间表</strong>；解锁不等于抛压，只当日历看，别据此判断方向。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Jupiter DAO 通过 ASR 奖励减半</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">报道称季度分配降至 2500 万枚 JUP；<strong>未核提案原文与执行时间</strong>，只作治理动态。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪 16、24h 爆仓 1.13 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me / PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">情绪指数来自 <code>alternative.me</code> 直连（16，Extreme Fear）。行情与爆仓数据只作语境：<strong>CoinGecko/CMC 本轮仍挂，没有可核价格快照</strong>。不写方向判断、不给目标价。消费电子（九号电摩、华为发货目标、影驰 3070 Ti 在售、绿联耳机、飞利浦显示器、漫威票房、智元 NORA 预告）按噪音 <strong>❌ 过滤</strong>，只计入来源统计。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：3 个源有数，依旧没有交易所公告原文与行情快照</strong></summary>
<p>币圈 11 个源里只有 <code>panews</code>（15 条）、<code>theblock</code>（3 条）、<code>fng</code>（1 条）有数据；<code>creleases</code> 抓到 4 条但全部超两天窗口（0 条新，非故障）；<code>binance</code>、<code>exstatus</code>、<code>cgmarkets</code>、<code>coingecko</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code> <strong>全部 <code>URLError</code></strong>。所以这一轮<strong>没有上币/下架/充提公告原文，也没有 CoinGecko/CMC 行情快照</strong>，更没有项目方一手发版。</p>
<p>媒体侧今天有两条值得记：The Block 引 WSJ 称朝鲜黑客先入侵两名币安高管电脑，随后另一团体盗走约 63 亿美元（<strong>未读 WSJ 原文</strong>）；Coinbase 圣诞被盗的链上金额与 PANews 的「脚本提取 99% 余额」细节并行存在，官方仍未公布金额。其余如 Arthur Hayes「只有 SHA-256 被攻破才会失去对比特币的信心」、10x Research 称看涨信号显现，都属<strong>观点</strong>，按币圈口径只作语境。</p>
<p>行情只作语境：恐惧贪婪指数 <strong>16（Extreme Fear）</strong> 来自 <code>alternative.me</code> 直连；因为 CoinGecko/CMC 挂掉，本轮不写完整价格表。<strong>不构成任何操作建议</strong>；本段不出现钱包地址、私钥、邀请返利链接，也不给买卖建议与目标价。</p>
</details>

<details>
<summary><strong>来源健康度（14 正常出数 / 25）</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:12.5px;margin-top:8px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>21</td><td>正常</td><td>Algolia front_page；SHA-512、日本年度词、Asahi</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；银企直联、强 BSD、Gemini 防护</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>19</td><td>正常</td><td>hottest；Asahi 7.4、dav1d、Rust LLM 政策</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>11</td><td>正常</td><td>GitHub daily；Horizon、Agent-Reach</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>feed；T3 Code、ElevenLabs Voice Design v4</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体；Coinbase、解锁、爆仓</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>2</td><td>正常</td><td>DigitalOcean 配额 API、RakSmart 选购</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>3</td><td>正常</td><td>Coinbase 8600 万美元、WSJ 朝鲜黑客</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，脚本直出</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>NameCrane Crates、raindog308 访谈</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425 / 423</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 16（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>GOG《Memoria》转述（<code>allow_empty</code>）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td>正常</td><td>抓到 4 条但均超两天窗口，非故障</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>empty</code>，原价与折后都是 0 被判空；已回接口手工确认 MV3 在免费位</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，iOS 限免本轮未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，daily papers 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，公告接口未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无 CoinGecko 行情快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜榜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>172 条</strong>（14 源有数）、手工补 <strong>Epic 1 条</strong>，合计 <strong>173</strong>；去重后 <strong>127 条</strong>。异常仍是<strong>同一批 10 个 <code>URLError</code></strong>（appstore / v2ex / hf / binance / exstatus / cgmarkets / coingecko / cmc / ethblog / coindesk）加 <code>epic</code> 判空，与 12-27 那轮完全同形，先怀疑代理出口而不是站点改版；<strong>本轮 iOS 限免整块没有</strong>，按口径写「本轮未取到」，不拿旧数据冒充。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/workspace/.info-radar/daily/2026-12-28.md</code>（六段结构）；Pages 稿就是本文件 <code>_posts/2026-12-28-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-28/">/posts/info-radar-2026-12-28/</a>。今天此前没有稿件，按「一天一份」规则<strong>新建当日首版</strong>。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行。环境代理为 <code>127.0.0.1:18080</code>，脚本默认的 <code>7897</code> 不可用，已用 <code>INFO_PROXY</code> 显式覆盖；25 源改为分源并发单跑以规避串行超时，<code>epic</code> 缺数用官方接口手工补齐，<code>steam</code> 本轮直出。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-28 凌晨版（00:03–00:20）：模型 <code>DeepSeek-V4.1-Flash</code>；按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-28-info-radar.md</code>。Token 用量为会话估算（输入约 32 万 / 输出约 1.8 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 新建 Markdown → GitHub Pages）。</p>
