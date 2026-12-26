---
title: "资讯雷达 2026-12-27｜Epic 换成《UNBEATABLE》、GOG 送《Memoria》、Steam 冬促 9 款与星际 2 地图发布暂停"
author: OxYGC
date: 2026-12-27 00:10:00 +0800
permalink: /posts/info-radar-2026-12-27/
categories: [Info, Deals]
tags: [资讯雷达, Epic限免, GOG限免, Steam冬促, C3, 星际争霸2, 币圈]
description: "2026-12-27 凌晨档（00:02–00:15 取数与复核）：25 个来源 14 正常、11 异常（10 个 URLError、epic 判空），自动取回 147 条、窗口内 134 条。Epic 第 11 弹揭晓为《UNBEATABLE》0 元，12-28 00:00 截止；GOG《黑暗之眼：记忆》官方价 0 CNY、划线 ¥79；Steam 冬促 9 款至 2027-01-05 02:00；暴雪暂停《星际争霸 2》Arcade 地图发布；C3 0.8.7 首次引入静态分析。"
---

<p>这是 <strong>2026-12-27 的凌晨档</strong>（00:02–00:15 取数与复核）。25 个来源里 <strong>14 个正常出数、11 个异常</strong>——10 个是境外源 <code>URLError</code>，<code>epic</code> 又被脚本判 <code>empty</code>；自动取回 <strong>147 条</strong>，按两天窗口去掉 13 条旧条目后 <strong>134 条</strong>进分级，Epic 与 GOG 各手工补 1 条。和昨天午间那版相比，变化只有一处但很关键：<strong>Epic 的免费位换人了</strong>。</p>

<p>圣诞第 10 弹《DEATHLOOP》已在 <strong>12-27 00:00 收档</strong>，接口里它的 <code>promotionalOffers</code> 已经消失；接棒的是第 11 弹 <strong>《UNBEATABLE》0 元</strong>，窗口 <strong>12-27 00:00 → 12-28 00:00</strong>，明晚同一时点由 <strong>Mystery Game 12</strong> 接手。GOG 那边冬促也在送：<strong>《黑暗之眼：记忆 / Memoria》</strong>官方商品页的 JSON-LD 直接写 <strong>0 CNY</strong>、划线价 <strong>¥79</strong>、<code>priceValidUntil</code> 2026-12-28，DRM-free、Win/macOS，<strong>没有官方中文</strong>。开发侧今天最值得看的是<strong>暴雪把《星际争霸 2》Arcade 的地图发布停了</strong>（官方称在查玩家自制地图相关的可疑文件，涉事账号已封、关联地图已删，但没发现文件被执行），以及 <strong>C3 0.8.7</strong> 首次引入静态分析阶段。分级结果 <strong>🔥 0 / ⭐ 5 / 👀 19</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28 00:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《UNBEATABLE》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；这是第 11 弹揭晓后的完整 24 小时窗口</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28 22:00<br><span style="font-weight:400;font-size:12px;">官方页只给到日期</span></td>
<td style="padding:9px 8px 9px 0;"><strong>GOG《黑暗之眼：记忆》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元入库、DRM-free；官方 <code>priceValidUntil</code> 是 12-28，时点来自转述</td>
<td style="padding:9px 8px 9px 0;">GOG 商品页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">12-28 00:00<br><span style="font-weight:400;font-size:12px;">接棒</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic Mystery Game 12</strong></td>
<td style="padding:9px 8px 9px 0;"><code>upcomingPromotionalOffers</code> 已挂出，明晚揭晓；先别为猜游戏做任何操作</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款未变：双人成行 ¥39.6、荒野大镖客2 ¥69.75、赛博朋克 2077 ¥89.4；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>startDate=2026-12-26T16:00:00Z</code>、<code>endDate=2026-12-27T16:00:00Z</code>，Mystery 12 的 <code>upcomingPromotionalOffers</code> 从 <code>2026-12-27T16:00:00Z</code> 起；GOG 的 <code>priceValidUntil</code> 只到 2026-12-28（无时分），22:00 来自小众软件转述，兑现前以页面横幅为准；Steam 截止来自 <code>discount_expiration</code>。</p>
</div>

## 值得看（5）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《UNBEATABLE》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-28 00:00 截止，剩约 24 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>接口里它的 <code>pageSlug</code> 是 <code>holidaysale-mysterygame11-2026</code>，也就是昨天还在预告的<strong>第 11 弹</strong>，今天已经落到免费位；<code>promotionalOffers[0]</code> 的窗口是 <code>2026-12-26T16:00:00Z</code> → <code>2026-12-27T16:00:00Z</code>，折到北京时间就是 <strong>12-27 00:00 → 12-28 00:00</strong>。<strong>《DEATHLOOP》已在本轮 00:00 收档</strong>：它的 <code>promotionalOffers</code> 已从接口里消失，只剩商品条目。</p>
    <p><strong>脚本仍判它 <code>empty</code></strong>：解析器要求「原价 &gt; 0」，而国区 <code>originalPrice</code> 与 <code>discountPrice</code> 都回 0，于是整批被当成空结果；本条是手工回接口、<strong>US 与 CN 两区各读一遍</strong>确认的（两区同为 0/0、同一窗口）。修法仍是老一条：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定。<strong>不写人民币原价</strong>，因为官方字段没给。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-27 00:04（官方 <code>freeGamesPromotions</code> 接口；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GOG 限时免费：《黑暗之眼：记忆 / Memoria》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#6b7280;">官方只给到 2026-12-28</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Daedalic 2013 年的手绘点击解谜，双主角、双时间线（相隔 500 多年），领取后<strong>永久入库</strong>，GOG 一贯的 <strong>DRM-free</strong>。本轮直接读了商品页的 <code>application/ld+json</code>：<code>offers.price</code> 是 <strong>0</strong>、<code>priceCurrency</code> 为 <strong>CNY</strong>、<code>priceSpecification</code> 的划线价 <strong>79</strong>、<code>priceValidUntil</code> <strong>2026-12-28</strong>、<code>sku=1207659803</code>，库存状态 <code>InStock</code>。</p>
    <p>三点要说清楚：<strong>① 截止时间官方只给日期</strong>，没有时分，「12-28 22:00」是小众软件的转述，别当成官方字段；<strong>② 原价</strong>：国区划线 <strong>¥79</strong>，转述里的 $19.99 是国际价，两者别混；<strong>③ 语言</strong>——<strong>没有官方中文</strong>，主打英文/俄文，冲着剧情去的人先想清楚。支持 Windows 与 macOS。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.gog.com/en/game/memoria">GOG 商品页</a> ｜ 核实于 12-27 00:13（页面 <code>ld+json</code> 的 <code>offers.price</code>；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">¥24.5 起</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 <code>featuredcategories</code> 国区到手价，本轮直出 9 款、截止时间统一：<strong>双人成行 ¥39.6</strong>（原 198，-80%）、<strong>博德之门3 ¥174.2</strong>（268，-35%）、<strong>艾尔登法环 ¥193.7</strong>（298，-35%）、<strong>赛博朋克 2077 ¥89.4</strong>（298，-70%）、<strong>荒野大镖客2 ¥69.75</strong>（279，-75%）、<strong>星露谷物语 ¥28.8</strong>（48，-40%）、<strong>森林之子 ¥29.16</strong>（108，-73%）、<strong>双影奇境 ¥118.8</strong>（198，-40%）、<strong>胡闹厨房2 ¥24.5</strong>（98，-75%）。</p>
    <p>和昨天午间那版比，9 款里 8 款价格一分未动；本轮名单里出现的是<strong>胡闹厨房2</strong>，昨天那版里的 GTA V 增强版这次没进 specials 列表——<strong>不以「没有就是下架」来解读</strong>，Steam 的 specials 列表本身会轮换。要买就照自己愿望单来，别为了凑折扣。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-27 00:06（官方 <code>featuredcategories</code> 接口，价格为国区到手价；胡闹厨房2 的 <code>initial/final</code> 另经 <code>appdetails</code> 复核）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">暴雪暂停《星际争霸 2》Arcade 地图发布 ｜ <span style="color:#6b7280;">官方论坛声明</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方帖原文（2026-12-24 发布）写了三件事：<strong>「temporarily disabled map publishing in Arcade」</strong>，因为团队在调查<strong>部分玩家自制地图</strong>相关的问题；<strong>已封禁确认违规的账号、删除关联地图</strong>；问题看起来只涉及<strong>少数玩家电脑上被缓存的可疑文件</strong>，目前<strong>没有证据表明这些文件被执行过</strong>。</p>
    <p>对玩家的实际影响：<strong>Arcade 里暂时不能发布新地图</strong>，已发布地图的游玩未在声明里被叫停；如果你近期在 Arcade 下载过来源不明的地图包，按官方说法风险面在「被缓存」，可自行做一次常规杀毒与异常文件排查，但<strong>不要照着论坛里的野路子脚本去删系统文件</strong>。这是一条<strong>安全类公告</strong>，不构成对任何具体地图作者的指控。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://us.forums.blizzard.com/en/sc2/t/map-publishing-disabled/33305">暴雪官方论坛帖</a> ｜ 核实于 12-27 00:14（已读帖文正文；<strong>未复现、未下载任何地图</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">C3 0.8.7 发布 ｜ <span style="color:#6b7280;">首次引入静态分析阶段</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 release 里四条实质变化：<strong>① 静态分析器</strong>——以前很多 <code>contract</code> 只在 safe 模式的运行时才检查，0.8.7 开始做编译期的第一版静态分析；<strong>② <code>$featdef</code></strong>——库可以声明自己能配哪些 feature，用 <code>-D NAME</code> 开关、<code>@feat(NAME)</code> 判断，拼错一边不再静默变成「永远关闭」，派生型 feature（如 <code>GFX_ENABLED</code>）不允许被 <code>-D</code>/<code>-U</code> 覆盖；<strong>③ debug 构建变快</strong>——大模块被拆开并行编译；<strong>④ 切片</strong>在所有目标上统一按「指针 + 长度」传递，C 后端新增 <strong>MSVC 与 tcc</strong> 支持。</p>
    <p>对写 C 的人，值得留意的是 <code>$featdef</code> 把「特性声明」和「特性检测」接上了，这类拼写错误以往只会在很后面炸；静态分析还在早期阶段，别当成能替代 <code>-fsanitize</code> 的东西。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://c3-lang.org/blog/c3_0_8_7_a_big_heap_of_cleanup/">C3 官方 release 正文</a> ｜ 核实于 12-27 00:12（已读官方博客全文；<strong>未安装编译</strong>）</p>
  </div>
</details>

## 观察（19）、币圈那一轮与取数口径

<details>
<summary><strong>观察清单：19 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Steam 引入 Sumsub 身份验证，开发者等待从 3 个月缩到 5 分钟</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-26</span></td><td style="padding:8px 8px 8px 0;">只有 IT之家 转述，<strong>未核 Steamworks 官方公告</strong>；对玩家无动作，对开发者是流程变化，等官方文档再动。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Steam Deck 2026 年销量预计仅 27 万台、同比约 -76%</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-26</span></td><td style="padding:8px 8px 8px 0;">第三方估算，<strong>Valve 不公布分季度销量</strong>；涨价与供应短缺是背景，不据此判断产品生命周期。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>贝恩调查：美英 25% 的 PC 与主机玩家拒绝 AI 生成游戏</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-26</span></td><td style="padding:8px 8px 8px 0;"><strong>未读贝恩原始报告</strong>，样本与提问口径都不清楚；只作行业情绪参考，不当结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>卡普空社长：创意环节应由人类完成</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-26</span></td><td style="padding:8px 8px 8px 0;">访谈表态，<strong>没有对应的产品政策或工具限制</strong>；年内多家厂商都说过类似的话，属风向而非事实。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>namios：更简单更快的 Nix 替代</strong><br><span style="color:#8a9099;font-size:12px;">HN 12-26</span></td><td style="padding:8px 8px 8px 0;">单一项目落地页，<strong>未读设计文档、未装</strong>；包管理器换血的代价历来在生态不在语法，观望。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>辟谣：OpenAI 智能体「失控并生出女儿」是假消息</strong><br><span style="color:#8a9099;font-size:12px;">HN / Futurism 12-26</span></td><td style="padding:8px 8px 8px 0;">读的是 Futurism 的更正报道，<strong>未见最初发布方的撤回声明</strong>；这类「AI 失控」叙事传播快、成本低，值得记住这次是被谁拆穿的。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>GrapheneOS 一年使用报告</strong><br><span style="color:#8a9099;font-size:12px;">HN 12-26</span></td><td style="padding:8px 8px 8px 0;">个人体验博客，<strong>非安全审计</strong>；对想换机的人有参考价值，但不构成安全背书。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>KDE 的新设计系统提案</strong><br><span style="color:#8a9099;font-size:12px;">HN / thelibre.news</span></td><td style="padding:8px 8px 8px 0;"><strong>媒体转述 + 提案文本</strong>，未在 KDE 官方仓库或邮件列表核实是否进入流程；桌面用户暂无动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Glibc 的 <code>cbrt</code> 不是单调函数</strong><br><span style="color:#8a9099;font-size:12px;">HN / nick-black wiki</span></td><td style="padding:8px 8px 8px 0;">单一 wiki 页的推导，<strong>本轮未本地复现</strong>；如果你有依赖 <code>cbrt</code> 单调性的代码，值得自己加一组断言测一下。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Firefox 的 Happy Eyeballs v3</strong><br><span style="color:#8a9099;font-size:12px;">IETF 125 材料 12-26</span></td><td style="padding:8px 8px 8px 0;">读的是<strong>会议幻灯片</strong>，不是正式标准文本；v3 细节还会变，别照幻灯片改实现。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Product Hunt：GPT-6.2 Cyber / Figma for ChatGPT / Google Stitch Skills</strong><br><span style="color:#8a9099;font-size:12px;">Product Hunt 12-26</span></td><td style="padding:8px 8px 8px 0;">都是榜单条目，<strong>未核官方发布页与可用地区</strong>；名字里带版本号的产品尤其要回官网看，PH 上重名与蹭名都多。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>GitHub trending：meta/astryx、future-agi、google-gemini/demolab 等</strong><br><span style="color:#8a9099;font-size:12px;">GitHub daily 12-27</span></td><td style="padding:8px 8px 8px 0;">只读了榜单标题与 star 位，<strong>未读 README</strong>；<code>alibaba/open-code-review</code> 12-24 已报过，属<strong>旧闻重推</strong>，本轮不重复展开。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Curve：修复旧版资金池问题，FPI/FRAX 池此前损失约 5.5 万美元</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-27 00:03</span></td><td style="padding:8px 8px 8px 0;">媒体转述「已修复」，<strong>未核 Curve 官方 advisory 与具体池合约</strong>；在 Curve 上有仓位的先看官方公告与自己的池，不据转述操作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Antarctic Wallet 确认内部系统被黑，已关服务器并承诺全额储备赔偿</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-26</span></td><td style="padding:8px 8px 8px 0;">只有媒体转述，<strong>未核项目方公告与赔偿细则</strong>；涉及钱包，按币圈口径只提醒别在这类钱包里继续放资产，不给操作建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>BitMart 创始人指责清算人延误资产转移导致近期被盗</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-26</span></td><td style="padding:8px 8px 8px 0;"><strong>单方说法</strong>，未见清算人回应；这种争执对用户的可执行信息只有一条——别把资产留在争议中的平台。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>黑客借 AI 攻击多家银企直联支付账户，有企业被盗划数百万元</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-26</span></td><td style="padding:8px 8px 8px 0;">媒体个案，<strong>无官方通报与银行侧确认</strong>；对企业的提醒是二次确认与限额，不写攻击手法细节。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>币圈资金与提案三条</strong>：Adam Back 提议后量子签名可选切换；贝莱德 ETHB 年内净流入 6.19 亿美元、ETHA 净流出 17.7 亿美元；Kyle Samani 本月累计卖出 191 万枚 SOL<br><span style="color:#8a9099;font-size:12px;">PANews 12-26</span></td><td style="padding:8px 8px 8px 0;">三条均为 PANews 转述，<strong>未核提案文本、ETF 官方资金流与地址归属</strong>；资金流数据只作语境，不带方向判断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>服务器优惠九条</strong>：恒创 2027 新年（年付 1.5 折起）、衡天云元旦（12 元/月起）、CloudCone 圣诞（$14.24/年 起、续费同价）、DMIT 流量重置（20%×2）、Rank Math 41%、店雷达年终、Hostinger 备份说明、DigitalOcean 配额查询 API、LowEndBox NameCrane 存储<br><span style="color:#8a9099;font-size:12px;">美国主机侦探 / LowEndBox 12-25~26</span></td><td style="padding:8px 8px 8px 0;">全部只有<strong>导购站转述</strong>，本轮<strong>未打开厂商活动页</strong>核最终价与续费价；买 VPS 前必看「续费同价」条款，别照标题价的「起」字下单。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>The Block 年度回顾三篇 / 24h 全网合约爆仓 1.25 亿美元 / 恐惧贪婪 15</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-25、PANews 12-26、alternative.me 12-27</span></td><td style="padding:8px 8px 8px 0;">回顾类与行情类，<strong>本轮 CoinGecko/CMC 直取全挂、没有可核行情快照</strong>；恐惧贪婪 15（Extreme Fear）来自 <code>alternative.me</code> 直连。只作语境，不写买卖建议与目标价。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：4 个源有数，8 个源全挂，仍然没有行情快照</strong></summary>
<p>币圈 11 个源里只有 <code>panews</code>（15 条）、<code>theblock</code>（3 条）、<code>fng</code>（1 条）、<code>creleases</code>（两天窗口内 0 条，非故障）有数据；<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>coindesk</code> 全部 <code>URLError</code>。所以这一轮<strong>仍没有交易所公告原文、没有 CoinGecko/CMC 行情快照、没有项目方一手发版</strong>——和昨天同一形态，先怀疑出口而不是站点改版。</p>
<p>今天唯一称得上「事件」的是 <strong>Curve 说旧版资金池问题已修</strong>（FPI/FRAX 池此前损失约 5.5 万美元），但只有 PANews 转述，<strong>未核官方 advisory</strong>，所以压到观察；<strong>Antarctic Wallet</strong> 承认内部系统被黑、关服务器并承诺全额储备赔偿，同样只有转述；<strong>BitMart 创始人</strong>把近期被盗归咎于清算人延误资产转移，属单方说法。行情侧只剩情绪底数：恐惧贪婪 <strong>15（Extreme Fear）</strong>，<code>alternative.me</code> 直连可取，<strong>CoinGecko/CMC 挂掉，不写完整价格表</strong>。</p>
<p>被过滤的两类写在这里，免得看起来像漏报：<strong>「比特币若站上 5.1 万重回看涨」「或回落至 4.4–4.5 万」</strong>这类带点位预测的条目按币圈口径直接 <strong>❌ 过滤</strong>——它们是观点不是信息；<strong>NUPL 转正、长期持有者活动创历史新高</strong>这组链上指标只作背景，不进正文。<strong>不构成任何操作建议</strong>；本段不出现钱包地址、私钥、邀请返利链接，也不给买卖建议与目标价。</p>
</details>

<details>
<summary><strong>来源健康度（14 正常出数 / 25）</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:12.5px;margin-top:8px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th>条数</th><th>状态</th><th>备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>Algolia front_page；Freenet 1.0、SC2 地图事件、Glibc cbrt</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；Steam Sumsub、Steam Deck 销量、贝恩调查、卡普空</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>15</td><td>正常</td><td>hottest；C3 0.8.7、Ruby 4.1、Happy Eyeballs</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>Curve、Antarctic Wallet、BitMart、资金流向</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>14</td><td>正常</td><td>feed；GPT-6.2 Cyber、Figma for ChatGPT</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>14</td><td>正常</td><td>GitHub daily；meta/astryx、future-agi、demolab</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td><code>featuredcategories</code> 直出 9 款冬促</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>8</td><td>正常</td><td>美国主机侦探；恒创、衡天云、CloudCone、DMIT</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>3</td><td>正常</td><td>年度回顾三篇</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>NameCrane 存储、圣诞问候</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425 / 424</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 15（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>GOG《Memoria》线索，已回官方页核价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td>正常</td><td>两天窗口内 geth/agave 无新发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>empty</code>，原价与折后都是 0 被判空；已回接口手工确认 UNBEATABLE 在免费位</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，代理与直连都不通</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，daily papers 未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，公告接口未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，Coinbase / Kraken 状态页均失败</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无 CoinGecko 行情快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜榜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
<tr><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，<code>t.me/s/TossTF</code> 走不通；iOS 限免本轮整块未取到</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>147 条</strong>（14 源有数），按 <code>--days 2</code> 去掉 13 条旧条目后 <strong>134 条</strong>；手工补 <strong>Epic 1 条、GOG 1 条</strong>。<strong>11 源异常</strong>（10 个 <code>URLError</code> + <code>epic</code> 判空），<code>creleases</code> 0 条属正常。境外源整批挂、境内源（IT之家、美国主机侦探、小众软件、阮一峰）全绿，<strong>先怀疑出口而不是站点改版</strong>；<code>appstore</code> 的发现层 <code>t.me</code> 走不通，本轮 iOS 限免拿不到，<strong>不拿旧数据冒充</strong>。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin</code>。本轮环境出口代理为 <code>127.0.0.1:18080</code>（脚本默认的 <code>7897</code> 不通），已用 <code>INFO_PROXY</code> 显式覆盖；境外源串行重试会拖时长，25 源改为分批跑，<code>epic</code> 判空后手工读官方接口补齐，GOG 那条回商品页 <code>ld+json</code> 核价。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-27 凌晨档（00:02–00:15）：模型 <code>DeepSeek-V4.1-Flash</code>；按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-27-info-radar.md</code>（今日此前无稿，未覆盖任何同日文件）。Token 用量为会话估算（输入约 24 万 / 输出约 3.0 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 写 Markdown → GitHub Pages → IM 回执）。</p>
