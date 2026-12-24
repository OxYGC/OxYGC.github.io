---
title: "资讯雷达 2026-12-25｜Epic《星之海》0 元、Steam 冬促复价、Rust 1.101 与 Futhark 1.0"
author: OxYGC
date: 2026-12-25 00:18:00 +0800
permalink: /posts/info-radar-2026-12-25/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, Rust, Futhark, Agent, 币圈]
description: "2026-12-25 当天首版（00:05–00:22）：25 个来源 13 正常、12 异常，自动取回 174 条、去重后 149 条，Epic 手工补 1 条。Epic 圣诞第 9 弹《星之海：日落版》0 元、12-26 00:00 截止；Steam 冬促 9 款复价，荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40；Rust 1.101.0 与 Futhark 1.0 同日发布。"
---

<p>这一轮 25 个来源里 <strong>13 个正常、12 个异常</strong>，自动取回 <strong>174 条</strong>、按两天窗口与去重后留下 <strong>149 条</strong>；Epic 的接口照旧把 0 元条目判成空，手工补了 <strong>1 条</strong>，合计 <strong>150 条</strong>。异常集中在一批境外 API——币圈 8 个源（币安公告、两家交易所状态页、CoinGecko 两个接口、CMC、以太坊博客、客户端发版）与 iOS 限免的 Telegram 发现层、v2ex、HF 论文全部走不通；境内源（IT之家、美国主机侦探、小众软件、阮一峰、PANews）与 HN、lobsters、GitHub trending、Steam、Product Hunt 全绿。</p>

<p>今天最值得动手的是 Epic 圣诞第 9 弹：<strong>《星之海：日落版》0 元领取</strong>，官方接口写着 <code>2026-12-24T16:00Z → 2026-12-25T16:00Z</code>，折成北京时间就是 <strong>12-25 00:00 → 12-26 00:00</strong>，还剩约 24 小时；原价 165 元，领取后永久入库。Steam 冬促 9 款价格与昨天一致，荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40，截止 <strong>2027-01-05 02:00</strong>。开发侧同日两件实事：<strong>Rust 1.101.0</strong> 发布（Cargo 可配置默认编译 profile、稳定 per-function <code>#[optimize]</code>），<strong>Futhark 1.0</strong> 发布（十年后首次进大版本，所有通过类型检查的程序原则上都能编到 GPU）。分级结果 <strong>🔥 0 / ⭐ 5 / 👀 9</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-26 00:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《星之海：日落版》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；错过要等下一次促销</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-26 00:00 起<br><span style="font-weight:400;font-size:12px;">档期未公布</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic 圣诞第 10 弹</strong></td>
<td style="padding:9px 8px 9px 0;">接口里已出现「Mystery Game 10」的预告窗口，但未给名称；到点再回接口看一眼，别按猜测提前写</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40；不必今天下单，先看会不会真的玩</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>promotions.promotionalOffers[0].endDate=2026-12-25T16:00:00Z</code>；Steam 统一截止 <code>discount_expiration</code> 折合 2027-01-05 02:00。</p>
</div>

## 值得看（5）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《星之海：日落版》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-26 00:00 截止，剩约 24 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Sabotage Studio 的回合制像素 RPG，支持简体中文；这次送的是包含全部已发布内容的 <strong>Sunset Edition</strong>，领取后<strong>永久入库</strong>，不需要订阅。</p>
    <p>本轮 00:08 读官方接口：<code>promotions.promotionalOffers[0].startDate=2026-12-24T16:00:00Z</code>、<code>endDate=2026-12-25T16:00:00Z</code>，折到北京时间就是 <strong>12-25 00:00 → 12-26 00:00</strong>，窗口刚开；国区 <code>discountPrice=0</code>。原价 165 元来自 IT之家同轮报道，官方接口的 <code>originalPrice</code> 同样返回 0，所以不把「165」写成接口实测值。</p>
    <p><strong>脚本仍把它判成空结果</strong>：解析器要求「原价 &gt; 0 且折后 0」，这款原价字段也是 0，于是报 <code>ERR source=epic empty</code>；本条是手工读 <code>freeGamesPromotions</code> 补回来的。修法：把「折后 0 且 <code>promotions.promotionalOffers</code> 非空」纳入判定条件。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-25 00:08（官方 <code>freeGamesPromotions</code> 接口；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促复价 9 款：荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40 ｜ <span style="color:#1a7f37;">最低 2 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>00:10 重读官方 <code>featuredcategories</code> 接口（<code>cc=cn</code>），拿到 9 款冬促价：<strong>荒野大镖客2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>赛博朋克 2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）。</p>
    <p>价格与昨天中午那轮一致，没有新增折扣；统一截止 <code>discount_expiration</code> 折合北京时间 <strong>2027-01-05 02:00</strong>，不用抢。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-25 00:10（官方 <code>featuredcategories</code> 接口，价格为国区到手价）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Rust 1.101.0 发布：Cargo 可配置默认编译 profile、稳定 per-function 优化属性 ｜ <span style="color:#6b7280;">2026-12-24</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方博客 12-24 发布 1.101.0。两个对日常构建最直接的变化：Cargo 新增 <code>build.profile</code> 与 <code>install.profile</code>，可以给大多数构建命令和 <code>cargo install</code> 指定默认 profile；同时稳定了 per-function 的 <code>#[optimize(size)]</code>、<code>#[optimize(speed)]</code>、<code>#[optimize(none)]</code>（只在开启优化时生效）。</p>
    <p>如果你在 CI 里靠 <code>--profile</code> 反复覆盖，升级后可以把默认值收进 <code>.cargo/config.toml</code>，命令更短；要调试就显式设 <code>build.profile = "debug"</code>，别指望 dev profile 永远保留完整调试信息。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://blog.rust-lang.org/2026/12/24/Rust-1.101.0/">Rust 官方发布公告</a> ｜ 核实于 12-25 00:12（已读官方博客正文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Futhark 1.0 发布：十年后首次进大版本，任意通过类型检查的程序原则上可编到 GPU ｜ <span style="color:#6b7280;">2026-12-24</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>作者把 1.0 的技术门槛定成「所有通过类型检查的 Futhark 程序都能编到 GPU」；这次补上的关键一块是非一致嵌套并行（nonuniform nested parallelism），例如 <code>map (\n -&gt; i64.sum (iota n)) ns</code> 这种每轮长度不同的写法，以前常被 GPU 后端拒绝、只能退回 CPU。</p>
    <p>这次版本号的实际代码变化不大，价值在信号：数据并行 DSL 的 GPU 编译覆盖面上了一个台阶。要试就按官方博客里的安装方式升到 1.0.1（版本策略导致的补丁号）。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://futhark-lang.org/blog/2026-12-24-futhark-1.0-released.html">Futhark 官方发布公告</a> ｜ 核实于 12-25 00:13（已读官方博客正文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GitHub trending 今日：NOCA 11,951★、google/skills 27,296★、open-code-review 60,705★、litellm 65,719★ ｜ <span style="color:#6b7280;">00:15 快照</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>四条都与 Agent / 编码工作流直接相关：<strong>NVIDIA/NOCA</strong> 是桌面、浏览器、终端上的 computer-use agent 与 CLI；<strong>google/skills</strong> 收集 Google 产品的 Agent Skills；<strong>alibaba/open-code-review</strong> 是阿里内部用了两年的混合架构代码审查工具；<strong>BerriAI/litellm</strong> 把 100+ LLM API 统一成 OpenAI 格式并做成本追踪。</p>
    <p>star 数只是 trending 页面在 00:15 的快照，不等于质量结论；NOCA 与 open-code-review 昨天已在榜上，今天继续升温。要不要引入，先读 README 与许可证，再拿自己仓库跑一遍。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/NVIDIA/NOCA">NOCA</a> ｜ <a href="https://github.com/google/skills">google/skills</a> ｜ <a href="https://github.com/alibaba/open-code-review">open-code-review</a> ｜ <a href="https://github.com/BerriAI/litellm">litellm</a> ｜ 核实于 12-25 00:15（trending 页面快照）</p>
  </div>
</details>

## 观察（9）、币圈那一轮与取数口径

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">观察（9）：未核实、门槛高或只影响特定人群</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <table style="width:100%;border-collapse:collapse;font-size:13px;">
      <thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;"><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">为什么只放观察</th><th style="padding:6px 8px 6px 0;">来源</th></tr></thead>
      <tbody>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">荷兰法院禁售 Meta 智能眼镜</td><td>法院文书是一手，但对你的技术栈没有可执行动作</td><td><a href="https://uitspraken.rechtspraak.nl/details?id=ECLI:NL:RBAMS:2026:12602">法院文书</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Nvidia 称将成为前沿 AI 模型公司</td><td>媒体转述，未见发布会原文</td><td><a href="https://vectorwire.ai/article/jensen-huang-says-nvidia-will-now-be-a-frontier-ai-model-company-9abdda">vectorwire</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Neutrino-2：26B 推理塞进 4.8 GB</td><td>论文页可读，权重与独立评测未核</td><td><a href="https://www.fermionresearch.com/research/neutrino-2/">论文页</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">币安钱包拉黑 Butter Network 涉事合约</td><td>PANews 转述，未见币安公告原文</td><td><a href="https://www.panewslab.com/zh/articles/01a2a8b8-4089-72a7-bd5c-8208628342ff">PANews</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Onyx 安全事件：约 99.85% 涉事 XCN 被阻止流出</td><td>项目方回应经 PANews 转述，未见一手公告</td><td><a href="https://www.panewslab.com/zh/articles/01a2a8b6-dd7b-719e-b67e-dd52fc317058">PANews</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Gunzilla 遭网络攻击，暂停 Off The Grid 与 GUNZ 服务</td><td>媒体转述，未见项目方公告</td><td><a href="https://www.panewslab.com/zh/articles/01a2a872-8036-7126-b6d3-8288f4e11ac6">PANews</a></td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">IDCSPY 5 条双旦 VPS / 软件促销（RakSmart、Just Hosting、凌霞、Maple-Hosting、CstoneCloud）</td><td>媒体转述，未回商家页核价与续费同价</td><td>IT之家系 / IDCSPY</td></tr>
        <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">RackNerd 1GB VPS $21.99/年</td><td>LowEndBox 文章，未回商家页核价</td><td><a href="https://lowendbox.com/blog/bonus-code-get-a-1gb-vps-for-only-21-99-year-from-racknerd-and-win-an-asus-rog-xbox-handheld-apple-airpods-pro-3-and-more/">LowEndBox</a></td></tr>
        <tr><td style="padding:7px 8px 7px 0;">行情快照：BTC $49,000（+4.99%）、ETH $1,600（+6.62%）、恐惧贪婪 13</td><td>CoinGecko 源本轮挂了，价格来自 PANews 转述；情绪指数直连 <code>alternative.me</code></td><td><a href="https://www.panewslab.com/zh/articles/01a2a889-e097-71ab-90f1-609d54ec7d61">PANews</a></td></tr>
      </tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：11 源只通 3 个，安全事件都停在「媒体转述」</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>币圈 11 个源里只有 <code>panews</code>（15 条）、<code>theblock</code>（9 条）、<code>fng</code>（1 条）通了；<code>binance</code>、<code>exstatus</code>、<code>cgmarkets</code>、<code>coingecko</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 全部 <code>URLError</code>。所以这一轮<strong>没有交易所公告原文、没有 CoinGecko/CMC 行情快照、没有项目方一手发版</strong>，能写的只有媒体转述与直连的情绪指数。</p>
    <p>PANews 三条安全相关：币安钱包称已拉黑 Butter Network 涉事合约、暂未发现用户受损；Onyx 称约 99.85% 涉事 XCN 被阻止经跨链桥流出、已提取的 0.15% 将全额赔付；Gunzilla Games 称遭网络攻击、临时暂停 Off The Grid 与 GUNZ 区块链等全部服务。三条都只到 PANews 转述这一层，按币圈验真口径压进观察，等对应项目方或交易所的一手公告再升级。</p>
    <p>行情只作语境：BTC $49,000、ETH $1,600、恐惧贪婪 13（Extreme Fear），均来自 PANews 与 <code>alternative.me</code> 的 12-24 晚间至 12-25 凌晨快照，<strong>不构成任何操作建议</strong>。本段不出现钱包地址、私钥、邀请返利链接，也不给买卖建议与目标价。</p>
  </div>
</details>

<details>
<summary><strong>来源健康度</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:12.5px;margin-top:8px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>30</td><td>正常</td><td>Algolia front_page；Rust 1.101、荷兰 Meta 眼镜</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；含 Epic《星之海》限免报道</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>hottest；Futhark 1.0、Rust 1.101</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>18</td><td>正常</td><td>NOCA、google/skills、open-code-review、litellm</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体；Butter、Onyx、Gunzilla</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>feed；Roblox Build、Railway Express</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>15</td><td>正常</td><td>RackNerd $21.99/年、HostDime 被捕</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>英文媒体；亚洲稳定币监管、Ondo</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>美国主机侦探；双旦 VPS 促销 5 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>10</td><td>正常</td><td>featuredcategories，冬促 9 款</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>3</td><td>正常</td><td>周刊 424 / 422</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 13</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>正常</td><td>小众软件，关键词过滤后 0 条（<code>allow_empty</code>）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>empty</code>，原价与折后都是 0 被判空；已手工补 1 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>t.me/s/TossTF</code> 预览页走不通；iOS 限免本轮未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，代理与直连都不通</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，daily papers 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，公告接口未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，Coinbase / Kraken 状态页均失败</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无 CoinGecko 行情快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜榜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，geth / agave 发版未取到</td></tr>
<tr><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>174 条</strong>（13 源正常）、时间窗与去重后 <strong>149 条</strong>、手工补 <strong>1 条</strong>，合计 <strong>150 条</strong>；<strong>12 源异常</strong>，其中 1 个是 <code>epic</code> 判空、11 个是出口层失败。<strong>iOS 限免这一块本轮整块没有</strong>——发现层 <code>t.me</code> 走不通就拿不到播报，也就没有可供 iTunes 核价的 <code>trackId</code>，按口径写「本轮未取到」，不拿旧数据冒充。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/workspace/.info-radar/daily/2026-12-25.md</code>（六段结构）；Pages 稿就是本文件 <code>_posts/2026-12-25-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-25/">/posts/info-radar-2026-12-25/</a>。按「一天一份」规则，今天此前没有稿，<strong>本版是新建</strong>。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin/main</code>，没有名为 GitHub 的 MCP 连接器可用。本轮环境代理为 <code>127.0.0.1:18080</code>，脚本默认的 <code>7897</code> 不可用，已用 <code>INFO_PROXY</code> 显式覆盖。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-25 当天首版（00:05–00:22）：模型 <code>DeepSeek-V4.1-Flash</code>；取数与验真约 17 分钟，按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-25-info-radar.md</code>。Token 用量为会话估算（输入约 6.2 万 / 输出约 0.9 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 写 Markdown → 新建 GitHub Pages 稿）。</p>
