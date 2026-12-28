---
title: "资讯雷达 2026-12-28｜Epic《纪念碑谷 3》、GOG 最后一天、AI 开发环境木马预警"
author: OxYGC
date: 2026-12-28 12:26:00 +0800
permalink: /posts/info-radar-2026-12-28/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, GOG限免, Steam冬促, AI安全, SHA-512, 币圈]
description: "2026-12-28 午间版（12:05–12:26 取数与复核）：25 个来源 16 个有回应、9 个境外源 URLError（epic / panews / hf 三个是手工救回），取回 154 条。Epic《纪念碑谷 3》剩约 11 小时；GOG《Memoria》今天最后一天；CVERC 通报 Windows 人工智能开发环境木马，会挖矿并窃取 AI 编程助手与 18 款浏览器凭据；Claude Desktop 设备检查被逐步拆解；SHA-512 37/38 步首次实用碰撞。"
---

<p>这是 <strong>2026-12-28 的午间版</strong>（12:05–12:26 取数与复核）；当天凌晨那份稿子已就地更新成这一版，按「一天一份」规则不另开文件。25 个来源里 <strong>16 个有回应、9 个境外源仍是 <code>URLError</code></strong>（币圈的交易所公告、行情与热搜那一整片没通）。三个源是手工救回来的，没照着失败抄：<code>epic</code> 被脚本判 <code>empty</code>（解析器要求「原价 &gt; 0」，这一轮两个价格字段都是 0），回官方接口手工核；<code>panews</code> 的 RSS 带非法字符把 XML 解析撞崩，改宽松解析；<code>hf</code> 的域名不通，走 <code>hf-mirror</code>。另外 <code>creleases</code> 抓到 4 条但都超两天窗口，按旧闻算。最终取回 <strong>154 条</strong>（自动 123 + 手工救回 31）。</p>

<p>今天真正会过期的是两条免费游戏：Epic 的 <strong>《纪念碑谷 3》</strong>剩约 11 小时（12-29 00:00 换 Mystery Game 13），GOG 的 <strong>《黑暗之眼：记忆 / Memoria》</strong>官方 <code>priceValidUntil</code> 就写着 2026-12-28，今天最后一天。开发侧今天信息量最大的不是模型发布，而是安全：<strong>国家计算机病毒应急处理中心通报了专门针对 Windows 人工智能开发环境的木马</strong>，会拿本机 GPU 挖 30 余个币种，并窃取流行 AI 编程助手与 18 款浏览器的登录凭据；同一时间线上，<strong>Claude Desktop 的 <code>umber-finch</code> 设备检查</strong>被完整拆开——153 次原生查询、136 个字段，Anthropic 的回应是「打击账号倒卖的测试，已关闭」。分级结果 <strong>🔥 0 / ⭐ 14 / 👀 10</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-28<br><span style="font-weight:400;font-size:12px;">官方只给日期</span></td>
<td style="padding:9px 8px 9px 0;"><strong>GOG《Memoria》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元入库、DRM-free；<strong>没有官方中文</strong>，看到 0 元就领</td>
<td style="padding:9px 8px 9px 0;">GOG 商品页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-29 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《纪念碑谷 3》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 13</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天内<br><span style="font-weight:400;font-size:12px;">安全自查</span></td>
<td style="padding:9px 8px 9px 0;"><strong>AI 开发环境木马</strong></td>
<td style="padding:9px 8px 9px 0;">查 Windows 上没有签名来源的服务与异常 GPU 占用；<strong>不吃官方建议之外的操作</strong></td>
<td style="padding:9px 8px 9px 0;">CVERC 通报</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-28T16:00:00Z</code>；GOG 的 <code>priceValidUntil</code> 只有日期、没有时分，不要当成「今晚 23:59」这种官方口径；Steam 截止来自 <code>discount_expiration=2027-01-04T18:00:00Z</code>；木马那条没有截止时间，只有「发现感染就隔离并改凭据」的处置建议。</p>
</div>

## 值得看（14）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《纪念碑谷 3 / Monument Valley 3》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-29 00:00 截止，剩约 11 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-28 12:21 回读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位上是 <strong>《纪念碑谷 3》</strong>，窗口 <code>2026-12-27T16:00:00Z</code> → <code>2026-12-28T16:00:00Z</code>，折成北京时间就是 <strong>12-28 00:00 → 12-29 00:00</strong>；<code>appliedRules</code> 里 <code>discountPercentage=0</code>，<code>totalPrice</code> 的原价与折后价都是 0。</p>
    <p>两点口径：<strong>① 脚本这轮仍判 <code>epic</code> 为 <code>empty</code></strong>——解析器要求「原价 &gt; 0」，这一轮两个字段都是 0，整批被当成空结果，所以本条是手工回接口核的，不是脚本直出；<strong>② 下一款</strong>挂在 <code>upcomingPromotionalOffers</code> 里，标题 <strong>Mystery Game 13 - Holiday Sale 2026</strong>，窗口 <code>2026-12-28T16:00:00Z</code> → <code>2026-12-29T16:00:00Z</code>，即 <strong>12-29 00:00 揭晓、12-30 00:00 收档</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-28 12:21（官方接口，<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GOG 限时免费：《黑暗之眼：记忆 / Memoria》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">官方只给到 2026-12-28，今天最后一天</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Daedalic 2013 年的手绘点击解谜，双主角、双时间线，领取后<strong>永久入库</strong>，GOG 一贯 DRM-free。12-28 12:22 回读商品页的 <code>application/ld+json</code>：<code>offers.price</code> <strong>0</strong>、<code>priceCurrency</code> <strong>CNY</strong>、划线价 <code>priceSpecification.price</code> <strong>79</strong>、<code>priceValidUntil</code> <strong>2026-12-28</strong>、库存状态 <code>InStock</code>，页面横幅写着 <strong>Now on giveaway</strong>。评分 4.4（463 个评分）。</p>
    <p>三点别弄混：<strong>① 今天就是价格有效期最后一天</strong>，官方只给日期、没有时分；<strong>② 原价</strong>：国区划线 <strong>¥79</strong>；<strong>③ 语言</strong>——<strong>没有官方中文</strong>，主打英文/俄文。支持 Windows 与 macOS。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.gog.com/en/game/memoria">GOG 商品页</a> ｜ 核实于 12-28 12:22（ld+json 直读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75 / 双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 <code>featuredcategories</code>（<code>cc=cn</code>）12-28 12:12 直出 9 款在促：<strong>Red Dead Redemption 2 ¥69.75</strong>（原价 ¥279，-75%）、<strong>双人成行 ¥39.60</strong>（¥198，-80%）、<strong>赛博朋克 2077 ¥89.40</strong>（¥298，-70%）、<strong>博德之门 3 ¥174.20</strong>（¥268，-35%）、<strong>艾尔登法环 ¥193.70</strong>（¥298，-35%）、<strong>双影奇境 ¥118.80</strong>（¥198，-40%）、<strong>GTA V 增强版 ¥74.50</strong>（¥149，-50%）、<strong>星露谷物语 ¥28.80</strong>（¥48，-40%）、<strong>Sons Of The Forest ¥29.16</strong>（¥108，-73%）。</p>
    <p>全部 <code>discount_expiration</code> 都是 <code>2027-01-04T18:00:00Z</code>，即北京时间 <strong>2027-01-05 02:00</strong>，不必今天下单。价格是国区人民币结算价，脚本直出、未逐款回商店页复核。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-28 12:12（官方接口）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Windows AI 开发环境木马：挖矿 + 偷 AI 编程助手凭据 ｜ <span style="color:#c0392b;">今天通报</span> ｜ <span style="color:#6b7280;">无截止，发现即处置</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-28 11:41，IT之家转国家计算机病毒应急处理中心（CVERC）与计算机病毒防治技术国家工程实验室的通报：在我国境内发现针对 <strong>Windows 平台人工智能开发环境</strong>的木马病毒，伪装成 Windows 系统服务长期驻留后台，<strong>用本机 CPU 与 GPU 算力挖矿</strong>，并<strong>窃取流行 AI 编程助手与浏览器里保存的登录凭据</strong>。</p>
    <p>原文给的三个特点值得照抄：<strong>对抗性强</strong>——ConfuserEx 代码保护、敏感数据二次加密、延时休眠、反调试、伪造签名证书、进程镂空、多级持久化；<strong>隐蔽性强</strong>——加密 WebSocket C2 加多节点容灾，主动避让进程监测工具，还能按 GPU 温度与系统空闲度调节挖矿强度；<strong>趋利性强</strong>——后台跑 7 款主流挖矿程序、挖 30 余个币种，窃取 AI 编程助手与即时通信软件凭据，以及 <strong>18 款主流浏览器</strong>保存的登录凭据。</p>
    <p>处置口径就按官方那几句来：单位内网与 AI 开发终端先做排查；<strong>确认感染就隔离主机、改掉可能泄露的登录凭据</strong>，再做备份与系统恢复。别把「换个密码」当成全部——凭据被拿走的是你本机浏览器里的整片登录态。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/361.htm">IT之家原文</a> ｜ <a href="https://virus.cverc.org.cn">国家计算机病毒协同分析平台</a> ｜ 核实于 12-28 12:23（原文三个「特点」与处置建议已逐句抄录）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Claude Desktop 的 <code>umber-finch</code> 设备检查被完整拆解 ｜ <span style="color:#6b7280;">技术分析 + 官方回应</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>一份 12-25 的静态 + 动态分析报告把 Windows 桌面端的设备检查拆到了底：代码里这块叫 <strong><code>umber-finch</code></strong>，只在 <strong>1p 账号登录模式</strong>下运行（3p 不触发），受远程开关与账号/组织合规条件限制。外层采集硬件、显示、固件、语言时区、电源与锁屏、安装与调试状态、TLS 根异常、硬件密钥证明、5 秒键鼠计数等；内层在离线 harness 里实跑了 <strong>153 次原生查询</strong>、生成 <strong>136 个字段</strong>的报告——查调试器与虚拟机特征、比对注入/Hook 工具特征表、读进程命令行、Defender/Secure Boot/TPM/BitLocker、MachineGuid 等机器标识、显卡与固件、hosts 改写、代理与远程访问状态。</p>
    <p>加密文件 <code>resources/umber-finch.bin</code> 里是多个互斥 AES-256-GCM 候选块，key 来自服务器首次响应里 <code>grant</code> 的前 32 字节，不是本地写死。作者也明说这份离线报告<strong>不等于真实 Claude 当时上报的内容</strong>——这点别在转述里丢掉。</p>
    <p>传播侧的两条：HN 上前端圈子里传得最凶的是 <strong>「Anthropic 工程师确认在 Claude Desktop 里放了 trojan」</strong>（297 分，源头是一条推文），PANews 则记录了 Anthropic 的回应——<strong>称这是为打击账号倒卖的测试，已经关闭</strong>。两条都只有转述层级，官方 changelog 没见同步。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/LiteLoaderCC/LiteloaderCC/blob/main/docs/device-check-umber-finch-conclusions.md">技术分析（含更正说明）</a> ｜ 核实于 12-28 12:24（报告正文；「trojan」一说只到推文与 PANews 转述层级）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">SHA-512 的 37/38 步碰撞第一次做成实用攻击 ｜ <span style="color:#6b7280;">清华 Yuan / Yu</span> ｜ <span style="color:#6b7280;">完整 80 步未被破</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>ePrint 2026/3595：在此之前 SHA-512 的标准 IV 实用碰撞只到 <strong>36 步</strong>，37/38/39 步都停在理论值（2^75.2 / 2^99.0 / 约 2^101）。这篇把 37 步压到 <strong>2^52.39 次压缩（约 99.29 MiB）</strong>、38 步压到 <strong>2^53.58 次压缩（约 7.06 GiB）</strong>，并给出了具体的碰撞消息对；39 步的理论攻击改进到 2^93.01。</p>
    <p>方法上两件事：新的消息差分结构（比之前早一步结束）+ 基于 SAT 的特征搜索（38 步时固定早期 A 字差分为 0、控制 12–17 步条件），再配针对步数的消息修改与表匹配算法——37 步在 <code>CV[0]</code> 上做快速早退过滤，38 步用缓存分组的窗口位图匹配。</p>
    <p><strong>别读成「SHA-512 被破」</strong>：SHA-512 一共 80 步，这是 step-reduced 分析，意义在于把安全余量的实测边界从 36 步推到 38 步。真要动手改算法选型，先看你的场景用不用得上 512 位，而不是看这条标题。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://eprint.iacr.org/2026/3595">ePrint 2026/3595</a> ｜ 核实于 12-28 12:24（摘要原文；HN 570 分）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Asahi Linux 7.4 进度报告：M5 能亮屏、M3 补工作点 ｜ <span style="color:#6b7280;">上游化进展</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这一期的干货：<strong>M5 家族的首批 DeviceTree 已提交</strong>，足够在 framebuffer 上亮到「企鹅」界面；<strong>M3 家族 SoC 的 CPU 工作点信息</strong>已提交，这对 Energy-Aware Scheduling 与 CPU 频率控制是前置件；AVD 驱动、macaudio 驱动、M3 设备的 USB 支持仍在邮件列表里推进。</p>
    <p>同一天 HN 上还有一条相关实测：<strong>M4 Max 上跑 Linux 的续航最高到原来的 2.8 倍</strong>（10-15 小时级）。两条拼起来看，Apple 芯片跑 Linux 这条线今年是真的在补硬件底子，不是在刷版本号。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Asahi 进度报告</a> ｜ 核实于 12-28 12:25（原文首段）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">JSON Huang：把 JSON 解析搬到 GPU 上 ｜ <span style="color:#6b7280;">HN 502 分</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>思路是把解析拆成 map / 幺半群 / 前缀扫描三段，让结构化程度高的 JSON 在 GPU 上做并行扫描，而不是像传统解析器那样单线程逐字符推进。对做数据管道、日志/事件批量解析的人有直接参考价值：先看你的数据形态能不能被前缀扫描吃掉。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://chunkofcoal.com/posts/gpu-json/">原文</a> ｜ 核实于 12-28 12:25（HN 条目 502 分；未跑作者代码）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">我国人工智能法草案今日提请审议 ｜ <span style="color:#6b7280;">立法进程</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>今天提请审议。对做 AI 产品与内容生成的人，这条是后面的合规基线；这一轮只核到标题级，草案条文没有展开，所以不给任何「会怎么管」的推断。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/329.htm">IT之家</a> ｜ 核实于 12-28 12:23（标题级）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Ansible Galaxy 宕机超 24 小时 ｜ <span style="color:#6b7280;">影响用 Galaxy 的流水线</span> ｜ <span style="color:#6b7280;">无恢复时间</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>社区状态页本身能打开，但 HN 上报了「超过 24 小时、没有 ETA」。如果你的 CI 里有 <code>ansible-galaxy collection install</code> 这类步骤，先确认是不是被这个拖红的——别去怀疑自己的 token 或版本。状态页是社区自建的（Upptime），不是 Red Hat 官方页。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://status.ansible.community">Ansible Community Status</a> ｜ 核实于 12-28 12:25（状态页可达，未见明确 ETA 文本）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">科技爱好者周刊 425 期：数学末日 ｜ <span style="color:#6b7280;">阮一峰</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本期主题是「数学末日」，与 423 期「密码学发生了什么事」连起来看，正好是这半年 AI 冲击形式化/密码学这两块的一条线。RSS 里同期还有 423 期。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-425.html">周刊 425</a> ｜ <a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-423.html">周刊 423</a> ｜ 核实于 12-28 12:12（RSS 标题级）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币安开放 Monad 网络的 USDC / USDT 充提 ｜ <span style="color:#6b7280;">充提开关</span> ｜ <span style="color:#6b7280;">已生效</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这是今天币圈里唯一直接影响「在用资产可得性」的一条：Monad 网络的稳定币充提开了。真要从别的链搬稳定币过去，<strong>先自己回币安公告原文核合约地址</strong>——代币符号重名太多，只按符号认资产会认错链。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.panewslab.com/zh/articles/01a2bab9-36b1-7518-bf6c-211e0306c03f">PANews</a> ｜ 核实于 12-28 12:23（PANews 一手播报；币安公告原文与链上合约地址本轮未核）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Coinbase 圣诞日被盗约 8600 万美元 ｜ <span style="color:#6b7280;">链上数据口径</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>The Block 引链上数据：金额约 8600 万美元，超过 Coinbase 上一季度的经营收入。对普通用户的动作只有一条——<strong>别把这条读成「Coinbase 要出事」</strong>，它是交易所侧损失，未见用户资产受影响的官方说明；有仓位的按你自己的风控复查提现白名单与二次验证。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.theblock.co/news/business/2026-12-26-coinbase-loses-86-million-more-than-last-quarters-operating-income-to-christmas-day-hack-onchain-data-457852">The Block</a> ｜ 核实于 12-28 12:23（媒体转述，未见 Coinbase 官方公告）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">比特币挖矿难度降 5.9%，2026 成首个年度下降年 ｜ <span style="color:#6b7280;">矿工侧</span> ｜ <span style="color:#6b7280;">无截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>难度单次下调 5.9%，2026 全年算力增长首次收负。对不挖矿的人这条只是语境（配合恐惧贪婪 13 看情绪），对矿工是收入侧的边际改善——不给任何方向判断。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.theblock.co/news/ecosystems/2026-12-27-bitcoin-mining-difficulty-drops-5-9-making-2026-its-first-down-year-ever-457880">The Block</a> ｜ 核实于 12-28 12:23</p>
  </div>
</details>

## 观察（10）、来源健康度与这一轮的口径

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">👀 观察（10 条，逐条写存疑原因）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;width:30%;">条目</th><th style="padding:6px 8px 6px 0;">存疑原因</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">恐惧贪婪指数 <strong>13</strong>（Extreme Fear）</td><td>alternative.me 直出，情绪是底数不是信号，不给方向</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">朝鲜黑客先入侵两名币安高管电脑</td><td>只有 WSJ 转述（The Block 二次转述），未见交易所或执法方一手公告</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HawkHost 双旦促销：最高 80%、Starter $1.72/月、截至 2027-01-01 23:59 EST</td><td>官网 <code>403</code> 未回官方页核价，只有主机侦探转述；且明写是<strong>一次性折扣、非循环</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">NameCrane Crates：5TB $15/月（约 $3/TB）</td><td>LowEndBox 作者自购体验文，未回官方价目页；同类参考 BackBlaze B2 是 $7/TB/月</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">iOS 限免（本轮整块缺失）</td><td><code>t.me/s/TossTF</code> URLError，取不到播报就无法回 iTunes 核价，不拿旧数据冒充</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">行情快照与热搜（CoinGecko / CMC / 币安）</td><td>三个接口本轮全部 URLError，今天没有任何可写的价格快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Product Hunt 15 条：T3 Code v0.1.18、ElevenLabs Voice Design v4、Google Flow Agent 等</td><td>只到标题与时间，未逐个核价、可用性与地区限制</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">GitHub trending：Horizon、Agent-Reach、google-gemini/demolab、or-tools</td><td>未读 README 判断是否真解决自己关心的事，按名字不吹</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">三星完成 1.4nm 基础技术研发</td><td>「消息称」口径，三星未公告，只有制程路线传闻</td></tr>
<tr><td style="padding:7px 8px 7px 0;">《Science》：AI 被反复反驳后放弃正确医疗建议</td><td>媒体转述论文结论，未见论文原文与实验规模</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：11 个源只剩 3 个能出数</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>币圈四轴里，今天能落地的只有两条半：<strong>媒体转述</strong>（PANews 15 条、The Block 6 条）与<strong>情绪指数</strong>（恐惧贪婪 13）。四轴中的<strong>交易所公告</strong>（<code>binance</code>）、<strong>行情与热搜</strong>（<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>）、<strong>交易所服务状态</strong>（<code>exstatus</code>）、<strong>项目方一手</strong>（<code>ethblog</code>）以及 <code>coindesk</code>，六个源全是 <code>URLError</code>，跟 12-27、12-28 凌晨两轮完全同形——先怀疑出口节点，不是站点改版。</p>
    <p>所以这一轮不给任何「今天涨了跌了」的段落：没有快照就不写数字。<code>creleases</code>（go-ethereum / agave 发版）抓到 4 条，但都超出两天窗口，按旧闻处理。</p>
    <p>边界照旧：只收集、验证、报告——不连钱包、不签名、不导私钥、不代充代提，不给买卖建议与目标价，产物里不出现钱包地址与带 <code>?ref=</code> 的返利链接。今天那两条安全新闻（Coinbase 损失、朝鲜黑客）只作为「发生过的损失」记录，不推导任何币价结论。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度：25 个源，16 个有回应、9 个 ERR</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:12.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>24</td><td>正常</td><td>SHA-512、Claude Desktop trojan、Asahi、Ansible Galaxy</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>AI 开发环境木马、AI 法草案、Science</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>Asahi 7.4、Windows 3.1 源码泄露、Rust LLM 政策</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>feed，只到标题层</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>13</td><td>正常</td><td>GitHub daily；Horizon、Agent-Reach、demolab</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，官方接口直出</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>6</td><td>正常</td><td>Coinbase 被盗、朝鲜黑客、挖矿难度</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>4</td><td>正常</td><td>HostDare 调价、HawkHost 双旦、RakSmart、DO 配额 API</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>raindog308 访谈、NameCrane Crates</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>周刊 425 / 423</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>2</td><td>正常</td><td>Epic、GOG 两条转述（<code>allow_empty</code>）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪 13（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td>正常</td><td>抓到 4 条但均超两天窗口，非故障</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td style="color:#1a7f37;">手工救回</td><td>RSS 含非法字符触发 ParseError（line 198），改宽松解析取回 15 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>15</td><td style="color:#1a7f37;">手工救回</td><td>huggingface.co 不通，走 hf-mirror 取回 daily papers</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#1a7f37;">手工救回</td><td>脚本判 <code>empty</code>（原价与折后都是 0），回官方接口手工确认</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，t.me 预览页不通，iOS 限免整块未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，公告接口未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，无市值/异动快照</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，热搜榜未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，交易所状态页未取到</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，项目方一手缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，RSS 未取到</td></tr>
<tr><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code></td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>123 条</strong>（12 个源有数）、手工救回 <strong>31 条</strong>（Epic 1 + PANews 15 + HF 15），合计 <strong>154 条</strong>。异常仍是同一批境外源，与凌晨那轮完全同形；<strong>本轮 iOS 限免与全部行情快照都没有</strong>，按口径写「本轮未取到」，不拿旧数据冒充。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">四步口径、与凌晨版的差异、边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 与凌晨版（00:20）的差异</strong>：Epic 免费位没变（仍是《纪念碑谷 3》，窗口本来就到 12-29 00:00），GOG《Memoria》仍在免费位、<code>priceValidUntil</code> 仍写 2026-12-28；凌晨那两条开发新闻（Gemini 对「用模型做密码分析」上护栏、dav1d 1.6.0 无锁调度）今天没有新增进展，不再重复占版面。真正新增的是 11:41 的木马通报、Claude Desktop <code>umber-finch</code> 的拆解、以及币安 Monad 充提。</p>
    <p><strong>② 四步链路</strong>：取数（25 源，脚本 + 3 源手工救回）→ 验真（Epic 回 <code>freeGamesPromotions</code>、GOG 读 <code>ld+json</code>、SHA-512 读摘要原文、IT之家逐句抄原文、Steam 用官方接口字段）→ 分级（🔥0 / ⭐14 / 👀10）→ 存档与发布（本地六段稿 + <code>_posts/</code> 当天稿就地更新）。</p>
    <p><strong>③ 执行环境的偏离，明写在这里</strong>：本机没有挂载名为 <code>info-task-gc</code> 的技能目录，本轮从私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>scripts/radar_fetch.py</code> 后按该 skill 的 25 源清单与口径执行。环境出口是 <code>127.0.0.1:18080</code>（脚本默认的 <code>7897</code> 不可用，已用 <code>INFO_PROXY</code> 覆盖）；25 源改为分源并发单跑以规避串行超时；<code>hf</code> 走 <code>hf-mirror.com</code>、<code>panews</code> 改宽松解析、<code>epic</code> 回官方接口手工核——这三处都是本轮为拿到数据做的补救，不是 skill 的标准路径。</p>
    <p><strong>④ 边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
  </div>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-28 午间版（12:05–12:26）：模型 <code>DeepSeek-V4.1-Flash</code>；按「一天一份」规则<strong>就地更新</strong> <code>_posts/2026-12-28-info-radar.md</code>（凌晨版已被本版替换，历史留在 commit 里）。Token 用量为会话估算（输入约 41 万 / 输出约 3.1 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 更新 Markdown → GitHub Pages）。</p>
