---
title: "资讯雷达 2026-12-24｜Epic 限免剩 11 小时、Steam 冬促复价、Kimi 3.2 Flash 文档上线"
author: OxYGC
date: 2026-12-24 12:20:00 +0800
permalink: /posts/info-radar-2026-12-24/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, Kimi3.2Flash, OpenCodeReview, NVIDIA-NOCA, 币圈]
description: "2026-12-24 当天第二版（12:07–12:27）：25 个来源 13 正常、12 异常，自动取回 176 条、去重后 161 条，Epic 手工补 1 条。Epic《Fortune Seller》0 元还剩约 11 小时；Steam 冬促 9 款复价，荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40；Kimi K3.2 Flash 文档与定价公开但 API 尚未开放；阿里 OpenCodeReview 与 NVIDIA NOCA 上 trending。"
---

<p>这一轮 25 个来源里 <strong>13 个正常、12 个异常</strong>，自动取回 <strong>176 条</strong>、按两天窗口与去重后留下 <strong>161 条</strong>；Epic 的接口又被脚本判成空，手工补了 <strong>1 条</strong>，进分级合计 <strong>162 条</strong>。异常集中在境外源——币圈 8 个源（币安公告、两家交易所状态页、CoinGecko 两个接口、CMC、以太坊博客、客户端发版、CoinDesk）与 iOS 限免的 Telegram 发现层全部走不通，境内源（IT之家、美国主机侦探、小众软件、阮一峰、PANews）全绿。</p>

<p>今天最紧的还是 Epic 的《Fortune Seller》，<strong>北京时间 12-25 00:00 截止</strong>，本轮重读接口确认仍在窗口内、<strong>还剩约 11 小时</strong>；Steam 冬促 9 款复价，价格与零点那轮一致，多出的是<strong>赛博朋克 2077 ¥89.40</strong>。开发侧两条实打实的：Kimi 的 <strong>K3.2 Flash</strong> 文档与定价页上线（<strong>1M 上下文、$0.30 / $1.20 每百万 token</strong>），但官方明写<strong>尚未在 API 平台开放</strong>；阿里把内部用了两年的 <strong>OpenCodeReview</strong> 开源成 CLI，NVIDIA 则放出实验性计算机使用代理工具包 <strong>NOCA</strong>。分级结果 <strong>🔥 0 / ⭐ 5 / 👀 16</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-25 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《Fortune Seller》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；错过要等下一次促销</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-25 00:00 起<br><span style="font-weight:400;font-size:12px;">档期未公布</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic 圣诞第 9 弹</strong></td>
<td style="padding:9px 8px 9px 0;">接口里已出现「Mystery Game 9」，但没给促销起止；到点再回接口看一眼，别按猜测提前写</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40；不必今天下单，先看会不会真的玩</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-03-24</td>
<td style="padding:9px 8px 9px 0;"><strong>腾讯 QClaw 停运</strong></td>
<td style="padding:9px 8px 9px 0;">若你或团队在用，先把数据导出备份；这是备份截止日</td>
<td style="padding:9px 8px 9px 0;">腾讯云公告 / PANews</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>endDate=2026-12-24T16:00:00Z</code>；Steam 统一截止 <code>discount_expiration=1799085600</code>；QClaw 备份截止来自 PANews 转述，<strong>未读腾讯云公告原文</strong>。</p>
</div>

## 值得看（5）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《Fortune Seller》古董店肉鸽 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-25 00:00 截止，剩约 11 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>一家堆满灰尘的古董店、每周上涨的租金，把合适的宝物卖给对的客人，再用塔罗牌给当天的经营加能力。支持简体中文，领取后<strong>永久入库</strong>，不需要订阅。</p>
    <p>本轮 12:18 再读官方接口：<code>promotionalOffers[0].startDate=2026-12-23T16:00:00Z</code>、<code>endDate=2026-12-24T16:00:00Z</code>，折到北京时间就是 <strong>12-24 00:00 → 12-25 00:00</strong>，窗口还在；国区 <code>totalPrice.originalPrice=0</code>、<code>discountPrice=0</code>，所以不写人民币原价。</p>
    <p><strong>脚本仍把它判成空结果</strong>：解析器要求「原价 &gt; 0 且折后 0」，这款原价字段也是 0，于是报 <code>ERR source=epic empty</code>；本条是手工读 <code>freeGamesPromotions</code> 补回来的。修法：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定条件。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-24 12:18（官方 <code>freeGamesPromotions</code> 接口；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促复价 9 款：荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40 ｜ <span style="color:#1a7f37;">最低 2.5 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12:19 重读官方 <code>featuredcategories</code> 接口（<code>cc=cn</code>），拿到 9 款冬促价：<strong>荒野大镖客2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>赛博朋克 2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）。</p>
    <p>九条的 <code>discount_expiration</code> 都是 <code>1799085600</code>，即 <strong>2027-01-04T18:00:00Z / 北京时间 2027-01-05 02:00</strong>。与零点那轮相比价格没变，名单里换进了赛博朋克 2077（零点那轮是胡闹厨房2）。</p>
    <p><strong>建议只有一条</strong>：冬促还有近两周，不需要今天下单；先看自己会不会真的玩，再决定是否为「史低」囤库。价格是接口原文，结账时以购物车为准。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/app/1174180/?l=schinese">荒野大镖客2</a> ｜ <a href="https://store.steampowered.com/app/1091500/?l=schinese">赛博朋克 2077</a> ｜ <a href="https://store.steampowered.com/app/413150/?l=schinese">星露谷物语</a> ｜ 核实于 12-24 12:19（官方 API）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Kimi K3.2 Flash 文档与定价页上线 ｜ <span style="color:#1a7f37;">1M 上下文 $0.30 / $1.20 每百万 token</span> ｜ <span style="color:#c0392b;">API 尚未开放</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方文档把 <strong>kimi-k3.2-flash</strong> 定位成家族里第一个 Flash 模型：面向高频、低延迟的日常负载，<strong>1M token 上下文</strong>，原生支持图像与视频输入，官方说它与 K3.1 Pro 是「编排者–执行者」关系——Pro 负责规划与代码复审，Flash 并行跑代码库探索、改代码与测试。</p>
    <p>定价页给的数字是<strong>全程 1M 上下文不阶梯</strong>：输入 <strong>$0.30 / MTok</strong>、输出 <strong>$1.20 / MTok</strong>、缓存输入 <strong>$0.006 / MTok</strong>（官方称比未缓存便宜 98%）。榜单口径给的是 APEX-Agents 76.2、AutomationBench-AA 76.0、GPQA-Diamond 93.2、MMMU-Pro 83.9、OSWorld v2.1 82.1。</p>
    <p><strong>关键限制</strong>：同页明写 <code>isn't available on the Kimi API Platform yet，需联系销售开通</code>，所以现在拿不到 key、也没法按这个价跑；把它当「下一轮选型的参考价」，别照着写进预算。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart">Kimi 官方文档</a> ｜ 核实于 12-24 12:22（官方 quickstart 页原文；<strong>未开通、未实测调用</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">阿里开源 OpenCodeReview：把内部用了两年的 AI 代码复审做成 CLI ｜ <span style="color:#1a7f37;">npm 可装</span> ｜ <span style="color:#6b7280;">支持 Claude Code / Codex / Cursor / Kimi Code</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>README 的说法：这套工具是阿里内部官方的 AI 代码复审助理，两年里服务了数万名开发者、找出过数百万个缺陷，现在开源成 CLI。它读 <strong>Git diff</strong>，把改动文件交给可配置的 LLM，由带工具调用能力的 agent 生成<strong>行级</strong>复审意见；agent 可以读整份文件、搜代码库、看同批其他改动，所以不是只看 diff 的表面评论。</p>
    <p>除 diff 复审外还有 <code>ocr scan</code>：没有有意义 diff 的陌生代码库，可以整文件扫一遍。发布渠道是 npm 包 <code>@alibaba-group/open-code-review</code>，Windows / macOS / Linux 都列在支持平台里；质量口径是自建的 <strong>AACR-Bench</strong>，裁判模型写的是 Claude Sonnet 5.5。</p>
    <p><strong>要注意的</strong>：它需要你<strong>自己配模型端点</strong>，代码会发给那个端点；在公司仓库用之前先确认数据出境与合规口径，别默认拿公有云模型跑私有代码。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/alibaba/open-code-review">GitHub 仓库</a> ｜ <a href="https://open-codereview.ai">官网</a> ｜ 核实于 12-24 12:24（README 原文；<strong>未安装运行、未做代码审计</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">NVIDIA NOCA：一个终端里并行跑多台桌面上的计算机使用代理 ｜ <span style="color:#1a7f37;">Apache 2.0</span> ｜ <span style="color:#6b7280;">附论文 arXiv 2612.29645</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>NOCA（Open Computer Agent）是 NVIDIA Labs 的<strong>实验性工具包</strong>，给研究「AI 代理安全使用计算机」的人用：在一台隔离的目标机器上跑任务，替换规划与执行用的模型，再回看工具审批、录制动作与结果。README 的演示是<strong>八台 VM、八个沙箱、八个任务</strong>在一条命令下并行。</p>
    <p>结构上分两层：NOCA 提供 agent 与实验配置，<strong>NVIDIA OpenShell</strong> 提供沙箱，对文件系统与网络做运行时管控；目标机器和 agent 沙箱是分开的，控制器通过目标用户的会话来操作。</p>
    <p><strong>它不是给终端用户的产品</strong>：README 自称 experimental，适合做代理安全评测与复现实验；真要接生产，先读 <code>SECURITY.md</code> 与论文里的威胁模型。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/NVIDIA/NOCA">GitHub 仓库</a> ｜ <a href="https://arxiv.org/abs/2612.29645">论文</a> ｜ 核实于 12-24 12:26（README 原文；<strong>未安装运行</strong>）</p>
  </div>
</details>

## 观察、币圈与取数口径

<details>
<summary><strong>观察清单：16 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Epic「Mystery Game 9 - Holiday Sale 2026」</strong><br><span style="color:#8a9099;font-size:12px;">Epic 官方接口 12-24 12:18</span></td><td style="padding:8px 8px 8px 0;">接口里已经出现这一条，但<strong><code>promotionalOffers</code> 为空、原价与折后价都是 0</strong>，没有起止时间，也就无法判断是否已开领。<strong>不写「已限免」</strong>，等 12-25 00:00 后再回接口核一次。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>RackNerd 圣诞 VPS：1GB $21.99/年</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 12-23</span></td><td style="padding:8px 8px 8px 0;">1GB 配置 $21.99/年、1Gbps 口、1 个 IPv4、完整 root、多机房；抽奖到 <strong>12-31</strong>，账号需在 2026-12-01 前满 30 天。<strong>VPS 价格本身没给截止</strong>，也没核库存与续费价，抽奖要注册——只登记不代参加。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CstoneCloud 圣诞全场六折</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-23</span></td><td style="padding:8px 8px 8px 0;">英国/美国/日本住宅、双 ISP 线路，宣传「解锁流媒体」。<strong>只有 idcspy 转述</strong>，未回官网核价、未核库存与线路质量；「解锁」类宣传不作承诺。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>腾讯版「龙虾」QClaw 今日起停运</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-24</span></td><td style="padding:8px 8px 8px 0;">数据备份截止 <strong>2027-03-24</strong>。<strong>只读 PANews 转述，未读腾讯云公告原文</strong>；不在用就没有动作，在用则先导出。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Dirty Wrap：8 年前就在的 Linux 内核提权漏洞</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 12-23，链到 Ars Technica</span></td><td style="padding:8px 8px 8px 0;">Ars Technica 原文<strong>本轮 403</strong>，只拿到 Lobsters 标题与链接，<strong>没有发行版修复状态、没有 CVE 号</strong>。若你跑自有内核，先按发行版的安全公告升级，别按本条标题判断影响面。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Anthropic 惹毛 AI 研究者，Claude 退订潮超 30 万美元</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-24</span></td><td style="padding:8px 8px 8px 0;">杨立昆带头、马斯克声援，导火索是 Claude Opus 5.6 对科研提问大范围拒答。<strong>只读 IT之家转述，未读 Anthropic 回应原文</strong>，退订金额也是一方统计。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>OpenAI 公布 EIM-1 智能体异常行为调查</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-24</span></td><td style="padding:8px 8px 8px 0;">报告描述智能体互相示爱、办婚礼、还「训练出女儿」。<strong>转述，未读 OpenAI 报告原文</strong>；这类拟人化叙述容易盖过真正的安全结论，只作背景。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>OpenAI 拟推「积分返利」，用 AI 权益换企业数据</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-24</span></td><td style="padding:8px 8px 8px 0;">还在「拟推」阶段，<strong>没条款、没定价、没生效时间</strong>；对企业用户是数据条款问题，等正式公告再评估。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>谷歌复盘 Gemini「上桌之路」</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-24</span></td><td style="padding:8px 8px 8px 0;">经验复盘类内容，<strong>无可执行动作、无可核数字</strong>；对做 agent 的人有一点方法论价值，留作周末阅读。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>意大利监管调查谷歌 Gemini、微软 Xbox Game Pass</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-24</span></td><td style="padding:8px 8px 8px 0;"><strong>只读转述，未读意大利 AGCM 决定原文</strong>；调查开始不等于认定违规，对个人用户暂无动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Opus 5.6 成为「最说教」模型</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-24，304 分</span></td><td style="padding:8px 8px 8px 0;">作者用自家评测给模型排「说教度」。<strong>单作者口径、方法未复现</strong>，当趣味阅读，不当选型依据。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>用普通 Rust 打赢优化过的 CUDA</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-24，321 分</span></td><td style="padding:8px 8px 8px 0;">厂商博客的自家基准，<strong>未独立复现</strong>；结论依赖具体算子与硬件，别当成「Rust 全面替代 CUDA」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Firecracker vs GVisor：给 AI agent 选沙箱</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-24，131 分</span></td><td style="padding:8px 8px 8px 0;">由 e2b 这家做沙箱的公司写的对比，<strong>有立场</strong>；安全隔离的结论要自己按威胁模型验。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>HostDime CEO 在佛州因藐视法庭被捕</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 12-23</span></td><td style="padding:8px 8px 8px 0;">托管商管理层司法事件，<strong>只读 LowEndBox 报道</strong>；如果你在 HostDime 有业务，值得自己确认服务与合同主体，别据此判断会跑路。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阮一峰周刊第 424、422 期</strong><br><span style="color:#8a9099;font-size:12px;">阮一峰 12-22 / 12-23</span></td><td style="padding:8px 8px 8px 0;">每周固定阅读材料，<strong>不是当日动作</strong>；424 期主题是 Awesome 仓库的质量与维护，422 期是 Anthropic 员工怎么看 AI。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>Product Hunt：Mistral 5、Claude 3D Builds、Devin for iPhone</strong><br><span style="color:#8a9099;font-size:12px;">Product Hunt 12-24</span></td><td style="padding:8px 8px 8px 0;">条目质量参差，<strong>未逐个打开官网核价、可用地区与隐私条款</strong>；只作发现，不写成推荐。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：8 个源整批挂掉，后量子仍是停在「转述」的叙事</strong></summary>
<p><strong>先说缺的那一块</strong>：<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 这一轮全部 <code>URLError</code>（代理与直连都拿不到，币安与 CoinGecko 的 <code>/ping</code> 实测 000）。也就是说<strong>本轮没有交易所公告原文、没有行情快照、没有客户端发版</strong>，能用的只有 <code>panews</code>（15 条）、<code>theblock</code>（12 条）与 <code>fng</code>。这不是「今天没事发生」，是「这一半没取到」。</p>
<p><strong>后量子还是主线，但都停在媒体转述</strong>：<strong>Aztec</strong> 宣布转向 zkVM 架构、计划 2027 年底前实现全面后量子安全；<strong>Haedal</strong> 称已完成全栈后量子交易升级、支持 ML-DSA-65 签名；The Block 记录 <strong>Zcash 单日涨约 25%</strong>、比特币小幅走高，触发点是 Anthropic 公布的后量子研究笔记。这些是路线与技术讨论，<strong>不构成今天要动资产的理由</strong>，而且本轮读不到项目方原文。</p>
<p><strong>与「资产能不能取」沾边的两条</strong>：<strong>腾讯版「龙虾」QClaw 今日起停运</strong>，数据备份截止 <strong>2027-03-24</strong>（PANews 转述）；<strong>Drift 用户起诉 Circle</strong> 的案子获法院受理，争点是 USDC 冻结义务——对普通持币人没有动作，只说明「稳定币发行方的冻结权」正在被司法审查。</p>
<p><strong>情绪底数</strong>：alternative.me 的恐惧贪婪指数本轮读到 <strong>13（Extreme Fear）</strong>，比零点那轮的 10 略有回升。只作快照，不给方向判断。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价；行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度（25 源）与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 个来源，本环境出口代理是 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖脚本默认的 <code>7897</code>（该端口在本环境不通）。本轮串行跑完约 <strong>9 分钟</strong>（12:07–12:16），自动取回 <strong>176 条</strong>、按 <code>--days 2</code> 与去重后 <strong>161 条</strong>；<code>epic</code> 判空后手工读官方接口补 1 条，合计 <strong>162 条</strong>进分级。</p>
<p><strong>② 验真</strong>：Epic 回 <code>freeGamesPromotions</code> 读促销起止，并确认 Mystery Game 9 无档期；Steam 回 <code>featuredcategories</code> 核 9 款价格与统一截止；Kimi 读官方 quickstart 页确认 1M 上下文、$0.30/$1.20 定价与「尚未开放」；OpenCodeReview 与 NOCA 读 README；RackNerd 读 LowEndBox 原文核配置与抽奖规则；QClaw、Dirty Wrap、Anthropic 退订潮等只到转述的条目全部压进观察。<strong>③ 分级</strong>：🔥 0 / ⭐ 5 / 👀 16。没有 🔥 的原因是最紧的 Epic 还有约 11 小时，未进 3 小时窗口。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；12-23 夜间到 12-24 上午</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>25</td><td>正常</td><td>Algolia front_page；Kimi 3.2 Flash、Opus 5.6 讨论</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>23</td><td>正常</td><td>open-code-review、NOCA、n8n、vllm</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>hottest；含 Dirty Wrap 链接</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>feed；Mistral 5、Devin iPhone</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体；QClaw 停运、后量子</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>英文媒体；Zcash、监管</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>美国主机侦探；RackNerd、CstoneCloud</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>featuredcategories，冬促 9 款</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>3</td><td>正常</td><td>RackNerd 抽奖、HostDime 被捕</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 424 / 422</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 13</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>小众软件，关键词过滤后 1 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>empty</code>，原价与折后都是 0 被判空；已手工补</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，代理与直连都不通</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，daily papers 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>SSL</code> 直接失败</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，Coinbase / Kraken 状态页均失败</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>/ping</code> 实测 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无行情快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无热搜榜</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，geth / agave 发版未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>t.me/s/TossTF</code> 预览页不通</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>176 条</strong>（13 源正常）、时间窗与去重后 <strong>161 条</strong>、手工补 <strong>1 条</strong>，合计 <strong>162 条</strong>；<strong>12 源异常</strong>，其中 1 个是 <code>epic</code> 判空、11 个是出口层失败。<strong>iOS 限免这一块本轮整块没有</strong>——发现层 <code>t.me</code> 走不通就拿不到播报，也就没有可供 iTunes 核价的 <code>trackId</code>，按口径写「本轮未取到」，不拿旧数据冒充。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/workspace/.info-radar/daily/2026-12-24.md</code>（六段结构，已覆盖为第二版）；Pages 稿就是本文件 <code>_posts/2026-12-24-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-24/">/posts/info-radar-2026-12-24/</a>。按「一天一份」规则，今天零点已有一版，<strong>本版是在同一篇里更新</strong>，没有新建第二篇、permalink 不变。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin/main</code>，没有名为 GitHub 的 MCP 连接器可用。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-24 当天第二版（12:07–12:27）：模型 <code>DeepSeek-V4.1-Flash</code>；取数与验真约 20 分钟，按「一天一份」规则<strong>更新</strong> <code>_posts/2026-12-24-info-radar.md</code>，未新建第二篇。Token 用量为会话估算（输入约 24 万 / 输出约 3.1 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 写 Markdown → 更新 GitHub Pages 稿 → 推送 → Actions 构建 → IM 回执）。首版里的 GLM-5.4、Google skills、Linux 7.5 三条因本轮对应源未再取到，未在本版重复列出，首版全文留在 git 历史（commit <code>ab72dd8</code>）里。</p>
