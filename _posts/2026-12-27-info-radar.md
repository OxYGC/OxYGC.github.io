---
title: "资讯雷达 2026-12-27｜Epic《UNBEATABLE》剩约 11 小时、GOG《Memoria》0 元、Antigravity 送 10 个线上应用"
author: OxYGC
date: 2026-12-27 12:30:00 +0800
permalink: /posts/info-radar-2026-12-27/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, GOG限免, Steam冬促, Proxmox, Antigravity, Ruby, 币圈]
description: "2026-12-27 午间第二版（12:02–12:38 取数与复核）：25 个来源 13 正常、12 异常（10 个 URLError、epic 判空、creleases 403），取回 172 条、去重后 143 条。Epic《UNBEATABLE》0 元剩约 11 小时；GOG《Memoria》0 CNY、划线 ¥79、priceValidUntil 2026-12-28；Proxmox VE 修 CVSS 9.9 的 CVE-2026-157312；Antigravity 官方文档确认最多 10 个线上应用免托管费；Steam 冬促 9 款至 2027-01-05 02:00。"
---

<p>这是 <strong>2026-12-27 的午间第二版</strong>（12:02–12:38 取数与复核），同一篇日报在凌晨档的基础上更新。25 个来源里 <strong>13 个正常出数、12 个异常</strong>——10 个境外源报 <code>URLError</code>（本机出口只放行部分域名，币圈那一片几乎全挂）、<code>epic</code> 又被脚本判 <code>empty</code>、<code>creleases</code> 回 403；自动取回 <strong>172 条</strong>，去重后 <strong>143 条</strong>进分级，Epic 那条是手工回官方接口补的。</p>

<p>和凌晨那版相比，<strong>免费的位子没变、形态变了</strong>：Epic 的免费位仍是 <strong>《UNBEATABLE》0 元</strong>，官方接口写着 <strong>12-28 00:00</strong> 截止，写完这篇只剩 <strong>约 11 小时</strong>；GOG 的 <strong>《黑暗之眼：记忆 / Memoria》</strong>也还在 0 元，商品页 <code>ld+json</code> 的 <code>priceValidUntil</code> 只到 <strong>2026-12-28</strong>。今天真正新增的是三件事：<strong>Proxmox VE 修掉一个 CVSS 9.9 的容器逃逸</strong>（谁在跑 PVE 今天就该升）、<strong>Antigravity 的「10 个线上应用免托管费」在官方文档里核实到了</strong>、<strong>Ruby 4.1.0 把 ZJIT 推到生产可用</strong>。分级结果 <strong>🔥 0 / ⭐ 6 / 👀 17</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《UNBEATABLE》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；今晚 00:00 换成 Mystery Game 12</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28<br><span style="font-weight:400;font-size:12px;">官方只给日期</span></td>
<td style="padding:9px 8px 9px 0;"><strong>GOG《Memoria》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元入库、DRM-free；<strong>没有官方中文</strong>，冲剧情先想清楚</td>
<td style="padding:9px 8px 9px 0;">GOG 商品页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天<br><span style="font-weight:400;font-size:12px;">无固定截止</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Proxmox VE 补丁</strong></td>
<td style="padding:9px 8px 9px 0;">把 <code>spiceterm</code> 升到 3.4.3、<code>vncterm</code> 升到 1.9.3；在跑 PVE 就别拖</td>
<td style="padding:9px 8px 9px 0;">Proxmox 官方仓库</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款轮换过一轮，<strong>GTA V 增强版</strong>回到名单；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>endDate=2026-12-27T16:00:00Z</code>；Mystery Game 12 的 <code>upcomingPromotionalOffers</code> 是 <code>2026-12-27T16:00:00Z</code> → <code>2026-12-28T16:00:00Z</code>，即 <strong>12-28 00:00 揭晓</strong>、<strong>12-29 00:00 收档</strong>；GOG 的 <code>priceValidUntil</code> 只有日期、没有时分；Steam 截止来自 <code>discount_expiration</code>。</p>
</div>

## 值得看（6）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《UNBEATABLE》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-28 00:00 截止，剩约 11 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 <code>freeGamesPromotions</code> 接口这一轮返回两个条目：免费位是 <strong>《UNBEATABLE》</strong>，窗口 <code>2026-12-26T16:00:00Z</code> → <code>2026-12-27T16:00:00Z</code>，折成北京时间就是 <strong>12-27 00:00 → 12-28 00:00</strong>；另一条是 <strong>Mystery Game 12</strong>，只挂在 <code>upcomingPromotionalOffers</code> 里，<strong>12-28 00:00 才揭晓</strong>。凌晨换位时<strong>《DEATHLOOP》已收档</strong>，它的 <code>promotionalOffers</code> 在接口里已经消失。</p>
    <p>两点口径照旧：<strong>① 脚本仍判 <code>epic</code> 为 <code>empty</code></strong>——解析器要求「原价 &gt; 0」，而这一轮 <code>originalPrice</code> 与 <code>discountPrice</code> 都回 0，整批被当成空结果，所以本条是手工回接口核出来的；<strong>② 不写人民币原价</strong>，官方字段没给。今天剩下的时间不多，看到 0 元就领，别拖到 23 点以后。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-27 12:31（官方 <code>freeGamesPromotions</code> 接口，<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GOG 限时免费：《黑暗之眼：记忆 / Memoria》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#6b7280;">官方只给到 2026-12-28</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Daedalic 2013 年的手绘点击解谜，双主角、双时间线（相隔 500 多年），领取后<strong>永久入库</strong>，GOG 一贯的 <strong>DRM-free</strong>。这一轮直接读了商品页的 <code>application/ld+json</code>：<code>offers.price</code> <strong>0</strong>、<code>priceCurrency</code> <strong>CNY</strong>、划线价 <code>priceSpecification.price</code> <strong>79</strong>、<code>priceValidUntil</code> <strong>2026-12-28</strong>、库存状态 <code>InStock</code>，页面标题写着 <strong>91% off</strong>。</p>
    <p>三点别弄混：<strong>① 截止只给日期</strong>，没有时分，别把某家媒体写的「22:00」当成官方字段；<strong>② 原价</strong>：国区划线 <strong>¥79</strong>，转述里的 $19.99 是国际价；<strong>③ 语言</strong>——<strong>没有官方中文</strong>，主打英文/俄文。支持 Windows 与 macOS。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.gog.com/en/game/memoria">GOG 商品页</a> ｜ 核实于 12-27 12:33（页面 <code>ld+json</code> 的 <code>offers.price</code> 与 <code>priceValidUntil</code>；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Proxmox VE 修掉 CVSS 9.9 的容器逃逸（CVE-2026-157312） ｜ <span style="color:#6b7280;">升级即修复</span> ｜ <span style="color:#c0392b;">无固定截止，今天做</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-22 Proxmox 发了 <strong>spiceterm 3.4.3</strong> 与 <strong>vncterm 1.9.3</strong>，一口气修掉控制台链路上的五个漏洞；其中 <strong>CVE-2026-157312</strong> 是 <code>spiceterm</code>（SPICE 控制台的终端模拟器，<strong>在宿主机上以 root 运行</strong>）里的整数溢出：<strong>只要能打开某个容器的控制台</strong>，就能发一个超大的屏幕尺寸打坏它的内存，进而在宿主机上<strong>以 root 执行命令</strong>。CVE 由 VulnCheck 分配，<strong>CVSS 3.1 = 9.9</strong>（4.0 口径 9.4），Proxmox 自己的公告不给分。编号落在 <strong>PSA-2026-00144-1</strong>。</p>
    <p>StepSecurity 的说法是「编译修复前后的 <code>spiceterm</code>、复现了内存破坏、确认补丁能挡住，<strong>但没有尝试代码执行</strong>」；漏洞由 John Jean（Wargan）12-17 报给 Proxmox，公开稿里没有利用代码。对读者的动作只有一条：<strong>把 <code>spiceterm</code> / <code>vncterm</code> 升到上述版本</strong>，多租户或给外部开了容器控制台的 PVE 尤其别等。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.stepsecurity.io/blog/proxmox-cve-2026-157312-spiceterm-console-root">StepSecurity 分析原文</a> ｜ 核实于 12-27 12:36（已读全文：发布版本、CVE 号、评分来源、复现边界；<strong>未在本地 PVE 复现，未装补丁</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Antigravity Apps：最多 10 个线上应用免托管费 ｜ <span style="color:#1a7f37;">0 元额度</span> ｜ <span style="color:#6b7280;">无固定截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>今天 11:32 起中文媒体在传「Antigravity 开放云端部署」，<strong>官方文档里核实到的原文</strong>是：<em>up to <strong>10 no-cost live apps</strong> and <strong>no credit card required</strong> for eligible personal accounts on Google AI Pro or Google AI Ultra</em>。一次对话就能把 Cloud Run 托管、<code>.cloud.run</code> 子域、Cloud Firestore 与 Firebase 登录配好，出来是一个可分享的 HTTPS 链接；<strong>额度不够时原地升级，不用重新部署</strong>。</p>
    <p>门槛要写清楚：<strong>① 只认个人 Google 账号</strong>，官方明写 Free / AI Plus / 工作或学校账号不在范围；<strong>② 免单靠 Google Cloud Starter Tier</strong>，是否签发取决于账号与地区资格，不 eligible 就只能拿自己的计费项目部署；<strong>③ 这是「托管 10 个应用」的额度</strong>，不是「10 个应用永远免费跑」，Starter Tier 的资源上限照旧管着你。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://antigravity.google/docs/apps">Antigravity 官方文档（Deploy and host apps）</a> ｜ 核实于 12-27 12:34（已读 <code>/docs/apps</code> 正文与 <code>/docs/llms.txt</code> 摘要；<strong>未登录、未部署</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">¥28.8 起</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 <code>featuredcategories</code> 国区到手价，这一轮直出 9 款：<strong>胡闹厨房2 已跌出名单</strong>，<strong>GTA V 增强版 ¥74.5</strong> 回到 specials。其余八款与凌晨一致：<strong>双人成行 ¥39.6</strong>、<strong>博德之门3 ¥174.2</strong>、<strong>艾尔登法环 ¥193.7</strong>、<strong>赛博朋克 2077 ¥89.4</strong>、<strong>荒野大镖客2 ¥69.75</strong>、<strong>星露谷物语 ¥28.8</strong>、<strong>森林之子 ¥29.16</strong>、<strong>双影奇境 ¥118.8</strong>，截止统一到 <strong>2027-01-05 02:00</strong>。</p>
    <p>specials 列表本身会轮换，<strong>「今天没进榜」不等于「下架」</strong>，要买照自己愿望单来。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-27 12:29（官方 <code>featuredcategories</code> 接口，价格为国区到手价；<strong>未登录、未下单</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Ruby 4.1.0 发布 ｜ <span style="color:#6b7280;">ZJIT 进入生产可用</span> ｜ <span style="color:#6b7280;">12-25 发布</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 release 里几条实质变化：<strong>① ZJIT 可以上生产</strong>——在 rubybench 的 49 个基准里有 30 个比 YJIT 快，但<strong>最接近真实应用的 16 个平均慢约 3%</strong>，所以官方话术是「两个都试、留快的那个」；<strong>② 内存下降、GC 按 Ractor 分</strong>；<strong>③ OpenSSL 与 RubyGems 支持后量子密码</strong>；<strong>④ YJIT 与官方 Windows 二进制</strong>齐了。ZJIT 的开关是 <code>--zjit</code>，替换 <code>--yjit</code>。</p>
    <p>它不是今天的新闻（12-25 发布），但这几天的技术源都在转，本刊第一次收进正文：<strong>升级前先跑自己的基准</strong>，别只看那 30/49。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruby-lang.org/en/news/2026/12/25/ruby-4-1-0-released/">Ruby 官方发布说明</a> ｜ 核实于 12-27 12:37（已读官方 release 正文；<strong>未安装、未跑基准</strong>）</p>
  </div>
</details>

## 观察（17）、币圈那一轮与取数口径

<details>
<summary><strong>观察清单：17 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Coinbase 圣诞被黑损失 8600 万美元（链上数据）</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-26</span></td><td style="padding:8px 8px 8px 0;">与凌晨档 PANews「<strong>只损失自有现金</strong>」的口径<strong>冲突</strong>，两边都没给到 Coinbase 官方口径原文；金额按链上数据估，只作风险提示，不据此判断客户资产。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Paribu 发布 1358 万美元被盗初报：第三方 SQL 注入致密钥失窃，封堵耗时 37 分钟</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">媒体转述，<strong>未核交易所公告原文与赔付方案</strong>；在 Paribu 有仓位的先看官方公告，不要按转述操作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>暴雪暂停《星际争霸 2》Arcade 地图发布</strong><br><span style="color:#8a9099;font-size:12px;">官方论坛 12-24，凌晨档已报</span></td><td style="padding:8px 8px 8px 0;">本轮<strong>无新增</strong>：仍是「停止发布、调查、已封号删图」，游玩未被叫停；官方帖没有给出恢复时间。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 16（Extreme Fear）</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-27</span></td><td style="padding:8px 8px 8px 0;">情绪读数，是数字不是信息；<strong>本轮 CoinGecko / CMC / Binance 直取全挂</strong>，没有可交叉的行情快照，只作语境。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Metaplanet 关联钱包收到约 2272 枚 BTC（约 1.12 亿美元）</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;"><strong>地址归属未核</strong>，链上标注来自第三方平台；金额随币价浮动，不构成对公司策略的判断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>某巨鲸一天内 803.3 枚 BTC 换 24,991 枚 ETH，10 月至今累计换仓 3.98 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">同上，<strong>地址归属与意图都不可核</strong>；单账户行为不当作趋势。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Arthur Hayes 再买 50 万美元 VVV</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">名人有持仓不等于有观点，<strong>不跟单、不推荐</strong>；只记「有人在买」这一事实层。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>韩国央行 2027 年政策报告首提 AI 网络攻击风险，转向存款代币</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">媒体转述，<strong>未读报告原文</strong>；政策方向类信息，落地还要看后续文件。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>西班牙 BBVA 拟修订合同，禁止客户向 AI 智能体共享银行密码</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">未见合同文本，属<strong>拟修订</strong>；对用 AI 代操作网银的人是个提醒，不是新规。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>OpenAI 完成 Plus 用户额度重置，明日将再次重置</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">只有转述，<strong>未核 OpenAI 官方公告</strong>；「明日再重置」尤其要等官方口径，别按传闻改自己的用量计划。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>英伟达开源 4B 循环语言模型 Dory 2.0，4 轮推理循环下 AIME25 达 94.6%</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">本机 <strong>HuggingFace 与 GitHub API 都不通</strong>，没能核仓库与评测口径；「4B + 94.6%」这种数字尤其要先看 pass@k 与提示设置。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>黑客借 AI 攻击国内支付机构结算账户，有企业被盗划数百万元</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27</span></td><td style="padding:8px 8px 8px 0;">个案报道，<strong>无官方通报与银行侧确认</strong>；对企业的提醒仍是二次确认与限额，不写攻击手法。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Sinty Desktop：基于 Wayland 的新桌面环境开放测试，自带 52 款应用</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27</span></td><td style="padding:8px 8px 8px 0;">只在中文媒体看到，<strong>未打开项目官网、未看许可证与打包方式</strong>；新桌面环境的价值在生态，先观望。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>任天堂 PlayStation 原型机失传文件被找到（含 SDK、BIOS 镜像）</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27</span></td><td style="padding:8px 8px 8px 0;">转述考古类新闻，<strong>涉版权与固件</strong>：只说「有这回事」，不给任何下载或获取路径。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>开发者让破解版 Switch 2 跑起 Steam 客户端（Wine 跑 Windows 游戏）</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-27</span></td><td style="padding:8px 8px 8px 0;">破解 + 规避平台限制，本刊<strong>不展开、不给路径</strong>；仅记录「有人在这么干」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>GitHub trending：Thysrael/Horizon（自建 AI 资讯雷达）、anthropics/claude-code-action、opendatalab/MinerU、google/or-tools 等</strong><br><span style="color:#8a9099;font-size:12px;">GitHub daily 12-27</span></td><td style="padding:8px 8px 8px 0;">只读榜单标题、描述与 star 位，<strong>未读 README</strong>；<code>alibaba/open-code-review</code>、<code>meta/astryx</code> 等 12-24~26 已报过，属旧闻重推。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阮一峰周刊第 425 期「数学末日」</strong><br><span style="color:#8a9099;font-size:12px;">ruanyifeng.com 12-26</span></td><td style="padding:8px 8px 8px 0;">周刊性质，不是当日新闻；<strong>站点对本机代理回 403，正文未读</strong>，只记录期号与标题。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>服务器 / 域名优惠九条</strong>：恒创 2027 新年（年付 1.5 折起）、衡天云元旦（12 元/月起、续费同价）、CloudCone 圣诞（$14.24/年 起、续费同价）、DMIT 流量重置（20%×2）、Rank Math 41%、店雷达年终、Hostinger 备份说明、DigitalOcean 配额查询 API、LowEndBox NameCrane 存储<br><span style="color:#8a9099;font-size:12px;">美国主机侦探 / LowEndBox 12-26~27</span></td><td style="padding:8px 8px 8px 0;">全部只有<strong>导购站转述</strong>，本轮<strong>未打开厂商活动页</strong>核最终价与续费价；VPS 先看「续费同价」条款，别照标题价的「起」字下单。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：只到「可得性」为止</strong></summary>
<p style="font-size:13.5px;color:#4b5158;line-height:1.9;">这一轮 <code>--source crypto</code> 的 11 个源里，只有 <strong>panews</strong>、<strong>theblock</strong>、<strong>fng</strong> 出数（<code>creleases</code> 回 403），<strong>binance 公告、Coinbase/Kraken 状态页、CoinGecko/CMC 行情与热搜、Ethereum 博客、CoinDesk 全部 <code>URLError</code></strong>。所以本段没有可交叉的交易所公告与行情快照，口径压到最低：</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;margin-top:6px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">口径</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Coinbase 圣诞攻击损失 8600 万美元</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-26（链上数据）</span></td><td style="padding:8px 8px 8px 0;">和凌晨档 PANews「只损失自有现金」并列看，<strong>两个来源、两种金额口径</strong>，等 Coinbase 官方说明再定论；这属于「影响在用资产」的边缘项，但它不是「充提暂停」，所以不升 🔥。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Paribu 1358 万美元被盗初报</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">第三方 SQL 注入 → 密钥失窃 → 37 分钟封堵。没看到「暂停充提」的官方公告原文，<strong>不写成服务中断</strong>。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>USDC 占 Solana 链上稳定币市值 48.64%，近 30 天减少 3.62 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27</span></td><td style="padding:8px 8px 8px 0;">行情类，只作快照记录；<strong>不给方向判断</strong>。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪 16（Extreme Fear）</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-27 直连</span></td><td style="padding:8px 8px 8px 0;">情绪读数，是数字不是信息；<strong>不据此写买卖建议与目标价</strong>。</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;margin:12px 0 0;">边界照旧：不连钱包、不签名、不导私钥、不代充代提，不出现钱包地址与带返利参数的链接。</p>
</details>

<details>
<summary><strong>取数口径与异常：这一轮挂在哪</strong></summary>
<p style="font-size:13.5px;color:#4b5158;line-height:1.9;">25 个来源里 <strong>13 个正常、12 个异常</strong>；<code>SUMMARY fetched=172 fresh=143 sources=14 errors=1</code>（这一轮把 14 个可达源合跑，另 11 个单独试过全部失败）。异常分三类：</p>
<p style="font-size:13.5px;color:#4b5158;line-height:1.9;"><strong>① 境外源整批 <code>URLError</code>（10 个）</strong>：<code>binance</code>、<code>exstatus</code>、<code>cgmarkets</code>、<code>coingecko</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code>、<code>v2ex</code>、<code>hf</code>、<code>appstore</code>。本机出口只放行部分域名，<code>api.coingecko.com</code>、<code>www.binance.com</code>、<code>huggingface.co</code>、<code>t.me</code>、<code>www.coindesk.com</code> 直连与走代理都是 <code>000</code>，不是站点改版。<strong>appstore</strong> 因此拿不到播报层，iOS 限免这一轮<strong>整层未取</strong>。</p>
<p style="font-size:13.5px;color:#4b5158;line-height:1.9;"><strong>② <code>epic</code> 判空</strong>：解析器要求「原价 &gt; 0」，官区这轮 <code>originalPrice</code>/<code>discountPrice</code> 都是 0，整批被当空结果；已手工回官方接口补齐（见「值得看」第一条）。修法仍是老一条：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定。</p>
<p style="font-size:13.5px;color:#4b5158;line-height:1.9;"><strong>③ <code>creleases</code> 回 403</strong>：<code>api.github.com</code> 这一轮拒绝匿名请求，go-ethereum / agave 的发版<strong>本轮未取到</strong>；<code>trending</code> 走 HTML 抓取不受影响。</p>
<p style="font-size:13px;color:#6b7280;margin:12px 0 0;">取数于 12-27 12:02–12:38（北京时间），代理经环境变量 <code>INFO_PROXY</code> 显式指定；脚本按 <code>--days 2</code> 过滤后进分级。全文只做收集、核实与报告：<strong>不注册、不绑卡、不代领券、不下单</strong>；币圈不连钱包、不签名。</p>
</details>
