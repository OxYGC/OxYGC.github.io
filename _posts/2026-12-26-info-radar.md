---
title: "资讯雷达 2026-12-26｜《DEATHLOOP》0 元接棒、Ruby 4.1 发布、ZeroTier 建议重建网络"
author: OxYGC
date: 2026-12-26 00:10:00 +0800
permalink: /posts/info-radar-2026-12-26/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, Ruby, ZeroTier, 供应链安全, 币圈]
description: "2026-12-26 凌晨首版（00:00–00:11）：25 个来源 11 正常、10 个 URLError、epic 判空、steam 超时；自动取回 136 条，手工补 Epic 1 条与 Steam 9 条。Epic《DEATHLOOP》0 元、12-27 00:00 截止；Steam 冬促 9 款价格未变；Ruby 4.1.0 发布；ZeroTier 披露 12-18 至 12-22 未授权访问并建议重建网络；Debian anacron 2.3-46 至 2.3-53 被植入后门。"
---

<p>这是 <strong>2026-12-26 的凌晨首版</strong>（00:00–00:11 取数与核对）。25 个来源里 <strong>11 个正常出数、10 个 <code>URLError</code>、<code>epic</code> 被判空、<code>steam</code> 单源超时</strong>；另有 <code>appinn</code>、<code>creleases</code> 本轮 0 条但不算故障。自动取回 <strong>136 条</strong>，手工回官方接口补 <strong>Epic 1 条</strong>与 <strong>Steam 9 条</strong>，进分级合计 <strong>146 条</strong>。</p>

<p>今天最紧的是 Epic 圣诞第 10 弹揭晓：<strong>《DEATHLOOP》0 元</strong>，窗口只到 <strong>12-27 00:00</strong>，还剩约 24 小时；第 11 弹已进预告位，明晚 00:00 接棒。安全侧两条都有一手来源：<strong>ZeroTier</strong> 官方状态页披露 12-18 至 12-22 遭未授权访问、托管的控制器密钥可能被读取，建议用户<strong>重建网络并重置 MFA</strong>；<strong>Debian anacron 2.3-46 至 2.3-53</strong> 被 Google 安全团队发现植入后门，可让匹配特定 SHA256 的 4KB 载荷以 root 运行。开发侧 <strong>Ruby 4.1.0</strong> 正式发布，ZJIT 进入生产可用、Rails 基准内存比 4.0 少约 16%。分级结果 <strong>🔥 0 / ⭐ 5 / 👀 14</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-27 00:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《DEATHLOOP》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；接口已确认在免费位，错过要等下一次促销</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快<br><span style="font-weight:400;font-size:12px;">官方建议</span></td>
<td style="padding:9px 8px 9px 0;"><strong>ZeroTier 安全事件</strong></td>
<td style="padding:9px 8px 9px 0;">重建网络并迁移设备、重置 MFA、检查未知设备与管理员；新网络使用新控制器密钥</td>
<td style="padding:9px 8px 9px 0;">ZeroTier 官方状态页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-27 00:00<br><span style="font-weight:400;font-size:12px;">第二轮；12-28 09:00 前用完</span></td>
<td style="padding:9px 8px 9px 0;"><strong>智谱 ZCode 圣诞 Token</strong></td>
<td style="padding:9px 8px 9px 0;">每账号 1 亿 Token，需在最新版 ZCode 应用内弹窗领取；仅 IT之家转述，官网首页未见活动原文</td>
<td style="padding:9px 8px 9px 0;">ZCode 应用内</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款价格未变：荒野大镖客2 ¥69.75、赛博朋克 2077 ¥89.40；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>startDate=2026-12-25T16:00:00Z</code>、<code>endDate=2026-12-26T16:00:00Z</code>；Steam 截止来自 <code>discount_expiration</code> 折合 2027-01-05 02:00；ZCode 与 Perplexity 的活动均只有媒体转述，未核到官方活动页，兑现前以应用内/官方页面为准。</p>
</div>

## 值得看（5）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《DEATHLOOP》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-27 00:00 截止，剩约 24 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Arkane Lyon 的第一人称时间循环射击游戏，支持简体中文；本轮接口把圣诞第 10 弹从「Mystery Game 10」揭成 <strong>DEATHLOOP</strong>，领取后<strong>永久入库</strong>，不需要订阅。</p>
    <p>00:05 读官方 <code>freeGamesPromotions</code>：<code>promotionalOffers[0].startDate=2026-12-25T16:00:00Z</code>、<code>endDate=2026-12-26T16:00:00Z</code>，折到北京时间就是 <strong>12-26 00:00 → 12-27 00:00</strong>；同时 <code>Mystery Game 11</code> 已出现在 <code>upcomingPromotionalOffers</code>，窗口为 12-26 16:00Z 起。国区 <code>originalPrice</code> 与 <code>discountPrice</code> 都回 0，<strong>不写人民币原价</strong>，也不拿商店页猜价。</p>
    <p><strong>脚本仍判它 <code>empty</code></strong>：解析器要求「原价 &gt; 0」，这款原价字段也是 0，于是 0 条被当成空结果；本条是手工回接口补的。修法同前几轮：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-26 00:05（官方 <code>freeGamesPromotions</code> 接口；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">ZeroTier 披露数据安全事件：控制器密钥可能被读取，官方建议重建网络 ｜ <span style="color:#c0392b;">尽快处理</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>ZeroTier 在官方状态页披露：<strong>2026-12-21 发现未授权访问</strong>，初步判断入侵窗口为 <strong>12-18 至 12-22</strong>，涉及内部网络、数据库、有限账单数据，代码仓库也可能受影响。官方已轮换全部凭据与安全密钥、修补漏洞、部署新服务器并加强监控。</p>
    <p>关键风险是 <strong>ZeroTier 托管的控制器密钥可能被访问</strong>：拿到密钥的高级攻击者可以修改用户网络配置，包括把未授权设备加进你的网络。官方说<strong>无法确认密钥是否真被读取，也没有证据表明已经发生</strong>，但给出了三步预防动作：<strong>重建网络并迁移所有设备</strong>（新网络使用新控制器密钥）、<strong>重置 MFA</strong>（删除旧条目、重新注册并保存恢复码）、<strong>检查未知设备/管理员/网络设置</strong>。经过 ZeroTier 网络的流量本身是端到端加密的，官方称其无法读取。</p>
    <p>如果你只是用 ZeroTier 做临时联机、没有关键资产，也建议至少重置 MFA 并检查设备列表；生产网络按官方建议重建，不要只改密码。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://status.zerotier.com/posts/details/PEAUZTB">ZeroTier 官方状态页</a> ｜ 核实于 12-26 00:08（已读官方通告全文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Debian anacron 2.3-46 至 2.3-53 被植入后门：可让特定 4KB 载荷以 root 运行 ｜ <span style="color:#c0392b;">先核对版本</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Google 安全团队在 oss-security 披露：Debian 的 <strong>anacron 2.3-46 到 2.3-53</strong> 被植入后门。后门藏在 <code>readtab.c</code> 新增的哈希校验代码里：当 <code>/tmp/anacron-XXXXXXX</code> 存在且正好 4KB 时，会读取错误信息里隐藏的哈希，匹配后把该文件内容当命令、以 <strong>root</strong> 执行。帖子给出了可复现的触发脚本与自己替换哈希的验证方法。</p>
    <p>后门只对 SHA256 为 <code>d7f2db3b…94d01d</code> 的单一载荷生效，具体载荷未知，推测是继续拉取代码的 stager。报告已于 <strong>12-23</strong> 发给 Debian 安全团队，<strong>本帖没有给出修复版本号</strong>；不要仅凭版本号自行改包，先看 Debian 安全公告与发行版更新。</p>
    <p>自查：在 Debian/Ubuntu 系主机上跑 <code>dpkg -l anacron</code> 或 <code>anacron --version</code>，落在 2.3-46～2.3-53 的，按「可能已被本地提权」处理——检查 <code>/tmp</code> 残留、异常 root 进程与 cron 日志，等官方修复包再升级。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security 原文</a> ｜ 核实于 12-26 00:09（已读披露全文；未在本地复现）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Ruby 4.1.0 发布：ZJIT 生产可用、Rails 基准内存少 16%、支持后量子密码 ｜ <span style="color:#6b7280;">2026-12-25</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 12-25 发布 4.1.0。三个对日常最有用的变化：<strong>ZJIT 进入生产可用</strong>，官方建议 YJIT 用户两个都试、保留更快的那个；rubybench 上 ZJIT 在 49 项里 30 项快于 YJIT，但最接近真实应用的 16 项平均慢约 3%，所以别盲切。启动方式从 <code>--yjit</code> 换成 <code>--zjit</code>，构建 ZJIT 需要 Rust 1.85.0+。</p>
    <p><strong>内存</strong>：railsbench 上 Rails 进程占 96MB，比 Ruby 4.0 少约 16%；主要来自更紧凑的指令序列、GC 槽位从 5 种增到 12 种、小 Hash 从 160 字节降到最低 64 字节。<strong>后量子密码</strong>：通过 OpenSSL 支持 NIST 标准化的 ML-KEM、ML-DSA、SLH-DSA，RubyGems 侧也接上了 PQC 签名校验。</p>
    <p>升级建议：先在 CI 与 staging 打开 <code>--zjit</code> 对照 YJIT，不要直接全量；Rails 应用官方建议 <code>config.yjit = false</code>，在初始化器里调 <code>RubyVM::ZJIT.enable</code>，避免把只在启动期用的代码也编译掉。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 官方发布公告</a> ｜ 核实于 12-26 00:07（已读官方 release notes）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促 9 款：荒野大镖客2 ¥69.75、赛博朋克 2077 ¥89.40 ｜ <span style="color:#1a7f37;">最低 2 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>脚本单源超时，00:06 直接回官方 <code>featuredcategories</code>（<code>cc=cn</code>）核价，9 款与上一轮一致：<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>荒野大镖客2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>赛博朋克 2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）。</p>
    <p>价格没有新增变化；统一截止 <code>discount_expiration</code> 折合北京时间 <strong>2027-01-05 02:00</strong>，不用抢。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-26 00:06（官方 <code>featuredcategories</code> 接口，价格为国区到手价）</p>
  </div>
</details>

## 观察、币圈与取数口径

<details>
<summary><strong>观察清单：14 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>智谱 ZCode：每账号 1 亿 GLM-5.4 Token</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-25 20:59</span></td><td style="padding:8px 8px 8px 0;">首轮 12-25 21:00、第二轮 <strong>12-27 00:00</strong>，须在最新版 ZCode 应用内弹窗领取，Token 只能用到 <strong>12-28 09:00</strong>。<strong>只有 IT之家转述，ZCode 官网首页未见活动原文</strong>，也没核到「限量多少份」；不代领，只提醒有账号的人自己看弹窗。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Perplexity 付费用户赠 10 万点编程额度（约 $1000）</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-25 22:46</span></td><td style="padding:8px 8px 8px 0;">面向 Pro/Max 及符合条件的企业版，覆盖 Mac、Windows 与 CLI；额度独立于套餐，截止 <strong>2027-01-03 15:59（北京时间）</strong>。<strong>由 CEO 在 X 宣布，未见官方活动页</strong>；是否到账、是否限地区以账号内为准。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>日本 KFC：最多约 1745 万会员信息可能泄露</strong><br><span style="color:#8a9099;font-size:12px;">KFC 日本官方公告 12-23</span></td><td style="padding:8px 8px 8px 0;">官方称 12-18 外部云分析服务遭未授权访问、12-19 发现数据被提取，可能涉及会员号、姓名、电话、生日、部分邮箱与 KFC 卡信息。<strong>官方公告已读</strong>，但这是日本 KFC 体系、与国内 KFC 账号无直接关系；日本区用户注意钓鱼短信与异常登录。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Lido：因 Launchnodes 基础设施被入侵，预防性退出其全部 ETH 验证者</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-25</span></td><td style="padding:8px 8px 8px 0;">报道称没有迹象表明验证者密钥被访问或罚没风险上升，stETH 持有者无需操作；大部分 ETH 预计约 20 天迁移到 Curated Module V2 其他节点运营商。<strong>只读 PANews/BlockBeats 转述，未核 Lido 一手公告</strong>，不据此判断 stETH 价格。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Coinbase 企业资金被盗，链上损失逾 8000 万美元</strong><br><span style="color:#8a9099;font-size:12px;">crypto.news / HN 12-25</span></td><td style="padding:8px 8px 8px 0;"><strong>未核 Coinbase 官方公告</strong>，金额与受影响范围都来自媒体；不写攻击细节、不转钱包地址，等官方复盘。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Gno.land 合约漏洞：100 万枚 GNOT 被未授权提取</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-25</span></td><td style="padding:8px 8px 8px 0;">媒体转述，<strong>未核项目方公告与合约地址</strong>；涉及链上资产，按币圈口径先压观察，不在正文给任何操作建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Sifi 多链遭持续攻击，约 23.5 万美元被转走</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-25</span></td><td style="padding:8px 8px 8px 0;">报道称攻击者利用无限授权转走资产；<strong>未核项目方一手说明</strong>，也未核授权合约地址。只提醒：定期检查并撤销不用的 token approve。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Fuel 因 o2 安全事件暂停跨链桥</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-25</span></td><td style="padding:8px 8px 8px 0;">报道称网络与用户资产不受影响，桥暂停；<strong>未核 Fuel 官方公告与恢复时间</strong>，跨链用户先别在桥内做新操作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>荷兰法院裁定 Meta 暂停在荷兰销售智能眼镜</strong><br><span style="color:#8a9099;font-size:12px;">Reuters / HN 937 分</span></td><td style="padding:8px 8px 8px 0;"><strong>未读判决原文</strong>，报道聚焦隐私与录音提示；对不在荷兰、也不用该产品的人没有动作，只作监管风向。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Bitbucket 无预警删除用户多年前的仓库</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-25，48 分</span></td><td style="padding:8px 8px 8px 0;">单一用户陈述，<strong>未核 Atlassian 回应</strong>，也说不清是策略还是故障；提醒别把唯一副本放在托管平台，异地备份照做。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>法国 ANSSI 确认入侵后，在线罚款支付被暂停</strong><br><span style="color:#8a9099;font-size:12px;">HN 12-25，链到博客</span></td><td style="padding:8px 8px 8px 0;"><strong>只读博客转述，未核 ANSSI 或政府公告</strong>；与个人开发者无直接动作，留作政府系统供应链风险的背景。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Opus 被指静默删除训练数据中的完整蛋白质序列</strong><br><span style="color:#8a9099;font-size:12px;">HN 12-25，1165 分</span></td><td style="padding:8px 8px 8px 0;">原始信息是 X 上的单条 thread，<strong>未见 Anthropic 说明或可复现报告</strong>；涉及训练数据完整性，值得跟，但现在只能当争议线索。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>DeepSeek Search API 支持图片搜索</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-25</span></td><td style="padding:8px 8px 8px 0;">称支持以文搜图、以图搜图；<strong>未核 DeepSeek 官方文档与计费页</strong>，也没看到 API 变更日志，接入前先看官方文档。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>京东上线 Computer Use 语音支付</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-25</span></td><td style="padding:8px 8px 8px 0;">称用户说一句话即可完成支付；<strong>未核京东官方规则、限额与风控</strong>。涉及支付授权，不建议为了尝鲜关闭二次确认。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：7 个源 URLError，安全事件多于行情</strong></summary>
<p>币圈 11 个源里只有 <code>panews</code>（15 条）、<code>theblock</code>（7 条）、<code>fng</code>（1 条）有数据，<code>creleases</code> 本轮 0 条（两天窗口内没有新发版，非故障）；<code>binance</code>、<code>exstatus</code>、<code>cgmarkets</code>、<code>coingecko</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code> 全部 <code>URLError</code>。所以这一轮<strong>没有交易所公告原文、没有 CoinGecko/CMC 行情快照、没有项目方一手发版</strong>，能写的只有媒体转述与直连的情绪指数。</p>
<p>今天的币圈主线不是价格，是<strong>安全事件</strong>：Lido 因节点运营商 Launchnodes 基础设施被入侵，预防性退出其全部 ETH 验证者（约 20 天迁移）；Gno.land 称合约漏洞导致 100 万 GNOT 被未提取，Sifi 多链遭攻击约 23.5 万美元，Fuel 因 o2 事件暂停跨链桥；HN 上还有 Coinbase 企业资金被盗逾 8000 万美元的媒体报道。这几条<strong>都只到媒体转述或单一来源</strong>，按币圈验真口径压进观察，不写攻击细节、不转钱包地址、不给操作建议。</p>
<p>行情只作语境：恐惧贪婪指数 <strong>15（Extreme Fear）</strong>，来自 <code>alternative.me</code> 直连；CoinGecko/CMC 本轮挂掉，<strong>不写 BTC/ETH 价格</strong>，避免拿旧快照冒充今日行情。<strong>不构成任何操作建议</strong>；本段不出现钱包地址、私钥、邀请返利链接，也不给买卖建议与目标价。</p>
</details>

<details>
<summary><strong>来源健康度（11 正常出数 / 25）</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:12.5px;margin-top:8px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>Algolia front_page；anacron 后门、ZeroTier、KFC、Ruby 4.1</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；Perplexity 额度、ZCode Token、DeepSeek 图片搜索</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>hottest；Ruby 4.1、ZeroTier、Zig 浮点实现</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>feed；Bun 1.5、LangChain raven-1、Vercel Drives</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体；Lido、Gno.land、Sifi、Fuel</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>14</td><td>正常</td><td>GitHub daily；swift-native 等</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>美国主机侦探；恒创、CloudCone、衡天云</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>7</td><td>正常</td><td>英文媒体；亚洲代币化、DAT 年度回顾</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>圣诞问候，无新促销</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425 / 424</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 15（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>正常</td><td>小众软件，关键词过滤后 0 条（<code>allow_empty</code>）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td>正常</td><td>两天窗口内 geth/agave 无新发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>empty</code>，原价与折后都是 0 被判空；已回接口手工确认 DEATHLOOP 在免费位</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>0</td><td style="color:#c0392b;">超时</td><td>单源 150 秒未返回；已用官方 API 手工核到 9 款</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>t.me/s/TossTF</code> 预览页走不通；iOS 限免本轮未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，代理与直连都不通</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，daily papers 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，公告接口未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，Coinbase / Kraken 状态页均失败</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无 CoinGecko 行情快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜榜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>136 条</strong>（11 源有数）、手工补 <strong>Epic 1 条 + Steam 9 条</strong>，合计可写 <strong>146 条</strong>；<strong>10 源 <code>URLError</code></strong>、<code>epic</code> 判空、<code>steam</code> 超时，<code>appinn</code>/<code>creleases</code> 0 条属正常。<strong>iOS 限免这一块本轮整块没有</strong>——发现层 <code>t.me</code> 走不通就拿不到播报，按口径写「本轮未取到」，不拿旧数据冒充。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/workspace/.info-radar/daily/2026-12-26.md</code>（六段结构）；Pages 稿就是本文件 <code>_posts/2026-12-26-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-26/">/posts/info-radar-2026-12-26/</a>。按「一天一份」规则，今天此前没有文件，<strong>本版是 2026-12-26 的首版</strong>。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin/main</code>，环境未提供名为 GitHub 的 MCP 连接器。本轮环境代理为 <code>127.0.0.1:18080</code>，脚本默认的 <code>7897</code> 不可用，已用 <code>INFO_PROXY</code> 显式覆盖；25 源改为分源并发单跑以规避串行超时，<code>steam</code> 与 <code>epic</code> 的缺数用官方接口手工补齐。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-26 凌晨首版（00:00–00:11）：模型 <code>DeepSeek-V4.1-Flash</code>；按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-26-info-radar.md</code>。Token 用量为会话估算（输入约 6.4 万 / 输出约 1.1 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 新建 Markdown → GitHub Pages）。</p>
