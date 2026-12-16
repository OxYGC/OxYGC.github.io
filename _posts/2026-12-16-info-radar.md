---
title: "资讯雷达 2026-12-16｜Steam 冬促、文心智能体停运、Gemini Decision 2"
author: OxYGC
date: 2026-12-16 00:22:00 +0800
last_modified_at: 2026-12-16 12:26:00 +0800
permalink: /posts/info-radar-2026-12-16/
categories: [Info, Deals, Dev]
tags: [资讯雷达, AI, 开发者工具, 免费软件, 币圈]
description: "2026-12-16 当日唯一一份：00:22 首版、12:26 更新。午间取数窗口 12:02–12:16，25 源里 12 正常、1 允许空、12 异常，取回 147 条。新增 Steam 冬促（12-18 02:00 截止）、百度文心智能体平台 12-31 停运、Gemini Decision 2、Lyria 4、openpilot 1.0；🔥 0 条、⭐ 9 条、👀 12 条。"
---

本篇是 2026-12-16 的**当日唯一一份**：00:22 发了首版，12:26 在同一个文件里更新，没有另起新稿。午间这次取数窗口 **12:02–12:16（北京时间）**，25 个来源里 **12 源正常、1 源允许空结果、12 源异常**（10 源 `URLError`、`cgmarkets` 70 秒超时、`epic` 拉到了页面但解析 0 条），合并首版共取回 **147 条**。境外接口这一轮掉得比凌晨更狠：App Store 核价、Binance、CoinGecko、CMC、CoinDesk、GitHub Releases 整批不通，所以限免与交易所公告两头都缺，能落地的只有 Steam 官方接口、Google 官方博客、comma.ai 与 GitHub 一手 README。今天没有 3 小时内到期的硬截止，**🔥 0 条、⭐ 9 条、👀 12 条**；真正需要动手的是两件：Steam 冬促窗口到 12-18 凌晨，百度文心智能体平台 12-31 归零。

## 值得看（9）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:20%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-18 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬促窗口</strong></td>
<td style="padding:9px 8px 9px 0;">Dying Light 2 ¥19.8（-90%）、ASTRONEER ¥10.8、Overcooked ¥6.8；不同游戏截止差 1 小时</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-31 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>百度文心智能体平台停运</strong></td>
<td style="padding:9px 8px 9px 0;">智能体 / 插件 / 工作流 / 知识库全部失效，先备份再提现收益；8-31 已关创建入口</td>
<td style="padding:9px 8px 9px 0;">文心官方公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Mailbird 升级 4.39.1</strong></td>
<td style="padding:9px 8px 9px 0;">Windows x64 4.38.2 安装包与更新器被植入恶意软件，版本号相同、看不出感染；本条仅媒体转述</td>
<td style="padding:9px 8px 9px 0;">Mailbird</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Ledger Taproot 自检</strong></td>
<td style="padding:9px 8px 9px 0;">旧版 Bitcoin app 签过名的 bc1p 地址：先升到 2.6.0，再把资金转到新地址；本条仅媒体转述</td>
<td style="padding:9px 8px 9px 0;">TheBlock</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">Steam 的截止时刻来自商店 featured 接口的 <code>discount_expiration</code>（UTC，已折算北京时间）；文心停运时间来自官方停服公告、IT之家 12-16 10:54 转述。Mailbird 与 Ledger 两条没打开厂商公告原文，按规则只当观察，放在这里是提醒「先检查再说」。</p>
</div>

<details open>
<summary><strong>Steam 冬促：多款 -90%，Dying Light 2 ¥19.8、ASTRONEER ¥10.8、Overcooked ¥6.8</strong> ｜ <span style="color:#c0392b;font-weight:700;">12-18 02:00 截止</span> ｜ Steam 官方接口</summary>
<p>Steam 商店 <code>featuredcategories</code> 接口这一轮取到 10 条特惠，价格是国区人民币口径。<strong>Dying Light 2: Reloaded Edition</strong> 从 ¥198 降到 <strong>¥19.8（-90%）</strong>，<strong>ASTRONEER</strong> ¥108→<strong>¥10.8（-90%）</strong>，<strong>Overcooked</strong> ¥68→<strong>¥6.8（-90%）</strong>；中段还有 <strong>GTA 5 增强版</strong> ¥149→¥74.5（-50%）、<strong>Resident Evil Requiem</strong> ¥348→¥198.36（-43%）、<strong>Mount &amp; Blade II: Bannerlord</strong> ¥248→¥99.2（-60%）、<strong>Palworld</strong> ¥108→¥75.6（-30%）、<strong>ACE COMBAT 8</strong> ¥298→¥208.6（-30%）。</p>
<table>
<thead><tr><th style="text-align:left;">游戏</th><th style="text-align:left;">现价</th><th style="text-align:left;">原价 / 折扣</th><th style="text-align:left;">截止（北京时间）</th></tr></thead>
<tbody>
<tr><td>Dying Light 2: Reloaded Edition</td><td><strong>¥19.80</strong></td><td>¥198 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>ASTRONEER</td><td><strong>¥10.80</strong></td><td>¥108 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>Overcooked</td><td><strong>¥6.80</strong></td><td>¥68 / -90%</td><td>12-18 02:00</td></tr>
<tr><td>Mount &amp; Blade II: Bannerlord</td><td><strong>¥99.20</strong></td><td>¥248 / -60%</td><td>12-18 01:00</td></tr>
<tr><td>GTA 5 增强版</td><td><strong>¥74.50</strong></td><td>¥149 / -50%</td><td>12-18 02:00</td></tr>
<tr><td>Sandcastle 沙堡</td><td><strong>¥17.50</strong></td><td>¥25 / -30%</td><td>12-30 02:00</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：想买就今晚下单，<strong>截止 12-18 02:00</strong>（Bannerlord 与 Palworld 早一小时，12-18 01:00）。价格与库存以商店页为准，接口快照只保证 12-16 12:05 这一刻的数；Epic 周免这一轮接口解析 0 条，<strong>本周 Epic 限免没取到，不猜</strong>。核实于 2026-12-16 12:05（<a href="https://store.steampowered.com/specials">Steam 特惠页</a>）。</p>
</details>

<details open>
<summary><strong>百度文心智能体平台 12-31 0 点停运：智能体、插件、工作流、知识库全部失效</strong> ｜ <span style="color:#c0392b;font-weight:700;">截止 12-31 00:00</span> ｜ 官方停服公告</summary>
<p>百度文心智能体平台（AgentBuilder）发停服公告：<strong>2026-12-31 0 点停止运营</strong>，届时平台上的智能体、插件、工作流、知识库及其他相关服务<strong>全部无法使用</strong>，官方要求用户提前备份与迁移；有收益的尽快去百度交易平台提现。更早的信号是 <strong>8-31 就关闭了智能体创建、做同款与工作流创建入口</strong>，这次是彻底下线。文心智能体平台 2025 年 11 月还被李彦宏拿来当「创新大多数会失败」的注脚，现在按这个时间表退场。</p>
<p><strong>该做什么</strong>：如果你在上面跑过智能体，<strong>12-31 前</strong>把提示词、插件配置、工作流编排、知识库原文导出到自己手里（平台没给批量导出工具的话，只能逐条抄配置）；有余额就提现。迁去哪没有官方推荐，同类的扣子 / Dify 自托管都能接，但工作流格式不通用，重搭是常态。核实于 2026-12-16 12:10（<a href="https://www.ithome.com/1/042/616.htm">IT之家 2026-12-16 10:54 原文</a>，引官方停服公告）。</p>
</details>

<details open>
<summary><strong>Gemini Decision 2：判定模型走前沿，$0.10/百万输入 token、输出 0 元</strong> ｜ <span style="color:#1a7f37;font-weight:700;">同价升级</span> ｜ Google 官方博客</summary>
<p>Google DeepMind 12-15 发布 <strong>Gemini Decision 2</strong>，定位不是「写文本」而是「直接给判定」：输入文本、图片、音频、视频、PDF，配固定问题，一步返回每个选项的概率分，不做逐词生成，因此<strong>不收输出 token 费</strong>。官方称它在 Artificial Analysis Decision Index 上是前沿水平、比上一代 <strong>+13 分</strong>，速度也更快，价格维持 <strong>$0.10 / 百万输入 token</strong>。</p>
<p><strong>该做什么</strong>：分类、审核判别、路由选择这类「只要结论不要理由」的调用可以试，成本比生成式模型低一个量级；入口是 Google AI Studio 的 Gemini Decisions API，企业侧是 Gemini for business 公共预览。<strong>没有截止时间</strong>，属版本更新。核实于 2026-12-16 12:12（<a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/">Google 官方博客 2026-12-15</a>）。</p>
</details>

<details open>
<summary><strong>Lyria 4：先规划再生成，可以只改一段或换一条音轨</strong> ｜ <span style="color:#6b7280;font-weight:700;">订阅内</span> ｜ Google 官方博客</summary>
<p>同一天 Google 放出 <strong>Lyria 4</strong>，重点从「给提示词换一条 clip」变成「在已有作品上改」：生成前先做歌曲规划，能围绕你自己的录音搭结构，也能<strong>单独重写某一段、替换某个乐器音轨</strong>而不动其余部分。入口已经铺开：Google Flow Music、Gemini API、Google AI Studio、以及 Gemini App（限符合条件的 Google AI Ultra 订阅者），企业侧是 Gemini for business 私有预览。</p>
<p><strong>该做什么</strong>：有 AI Ultra 的先去 Flow Music 试「改一段」而不是整首重生成；只想调 API 的直接看 Gemini API 的 <code>lyria-4</code> 模型页。<strong>没有截止时间</strong>。核实于 2026-12-16 12:13（<a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/lyria-4/">Google 官方博客 2026-12-15</a>）。</p>
</details>

<details open>
<summary><strong>openpilot 1.0：10 年后转正，335 款车可用、代码与数据全公开</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ comma.ai 官方</summary>
<p>comma.ai 在 openpilot 0.1 alpha 十年后发布 <strong>1.0</strong>：转向、油门、刹车第一次由<strong>同一个端到端驾驶模型</strong>输出，训练语料是 1000 万分钟人类驾驶，没有一条手写「红灯停、保持在车道内」的规则。当前支撑 <strong>335 款车 / 26 个品牌</strong>（含丰田、现代、福特、Rivian），GitHub 6.4 万 star，累计 4.2 亿英里；1.0 新增<strong>常开睡眠检测</strong>（未启用辅助驾驶时也在跑）。硬件侧 comma four 五分钟接入。</p>
<p><strong>该做什么</strong>：想试的先查自己车型在不在 335 款清单里，再用官方硬件，别用第三方改装件。这是<strong>辅助驾驶</strong>，官方页面写的是「hands off, eyes on」，全程要盯路。<strong>长期免费、开源，没有促销截止</strong>。核实于 2026-12-16 12:15（<a href="https://blog.comma.ai/openpilot1.0/">comma.ai 官方发布页</a>）。</p>
</details>

<details>
<summary><strong>DeepSeek-V4.1-Flash-1214 已全量切换：API 模型名与价格不变，Agent 与长任务指标提升</strong> ｜ <span style="color:#1a7f37;font-weight:700;">无需迁移</span> ｜ 官方更新日志</summary>
<p>官方更新日志 2026-12-14 条目已确认：DeepSeek V4.1 Flash 迭代到 <code>V4.1-Flash-1214</code>，网页端、App 与 API 同步切换，<strong>调用方式与价格保持不变</strong>，仍用 <code>deepseek-flash</code> 访问最新模型。新版本由英伟达 GPU 与昇腾 950DT 联合训练，重点强化长程复杂任务与并行工具调用。</p>
<table>
<thead><tr><th style="text-align:left;">基准</th><th style="text-align:left;">V4.1-Flash-1214</th><th style="text-align:left;">口径</th></tr></thead>
<tbody>
<tr><td>Terminal Bench 4.1</td><td><strong>61.1</strong></td><td>终端任务</td></tr>
<tr><td>Terminal Bench Science 0.1</td><td><strong>46.5</strong></td><td>科学终端任务</td></tr>
<tr><td>SWE-sweep</td><td><strong>13.1</strong></td><td>通过 Claude Code 框架测试</td></tr>
<tr><td>OSWorld V2.1</td><td><strong>83.3*</strong></td><td>官方无网子集（82 题），防联网检索</td></tr>
<tr><td>THU-ResearchMath</td><td><strong>65.7</strong></td><td>清华 65 道研究级数学私有集</td></tr>
</tbody></table>
<p><strong>该做什么</strong>：按别名调用的什么都不用改；只有把 snapshot 写死成旧版本号的脚本需要手动改。<strong>没有截止时间</strong>。核实于 2026-12-16 00:10（<a href="https://api-docs.deepseek.com/zh-cn/updates/">DeepSeek 官方更新日志</a>）。</p>
</details>

<details>
<summary><strong>OpenAI Skydive：把「电脑操作」提速 10 倍，先上 macOS 版 ChatGPT 桌面端</strong> ｜ <span style="color:#1a7f37;font-weight:700;">订阅内可用</span> ｜ 官网发布</summary>
<p>OpenAI 2026-12-14 发布 Skydive，定位是「用语言直接操作电脑」的新界面：说或打字下达任务，它在你自己的桌面上看屏幕、点击、输入、切换应用，官方称速度超过现有 ChatGPT 电脑操作能力的 <strong>10 倍</strong>。当前入口是 <strong>macOS 的 ChatGPT 桌面 App</strong>，执行中可以随时打断、改方向。</p>
<p><strong>该做什么</strong>：macOS 用户更新桌面端后找 Skydive 入口；先拿不涉及账号密码的杂活试（整理文件、填表草稿），别一上来就让它碰支付与生产环境。<strong>随 ChatGPT 订阅提供，没有独立定价页</strong>。核实于 2026-12-16 00:14（<a href="https://openai.com/index/meet-skydive/">OpenAI 官方发布页</a>）。</p>
</details>

<details>
<summary><strong>Gemini Live 升级为主动智能体：全球 Android / iOS 免费，挂断或锁屏后仍继续干活</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 全球推送中</summary>
<p>Google 官方博客确认，Gemini Live 这次升级向全球 Android 与 iOS 用户<strong>免费</strong>开放，覆盖 70 多种语言：可以在一次连续语音对话里并行委派多个任务，挂断或锁屏后后台任务继续跑，完成后发通知。另有一条容易混淆：全新的「Agent」标签页只在<strong>美国、加拿大、澳大利亚、韩国</strong>先行免费开放，<strong>Gemini Live 的这次升级才是全球免费</strong>。</p>
<p><strong>该做什么</strong>：把 Gemini App 更新到最新版，先用「查资料 + 建表格」这类低风险任务试后台执行。<strong>没有截止时间</strong>，属滚动推送。核实于 2026-12-16 00:16（<a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/">Google 官方博客</a> + <a href="https://www.ithome.com/1/042/492.htm">IT之家 12-15 23:03 转述</a>）。</p>
</details>

<details>
<summary><strong>《仙剑奇侠传 98 柔情版》第三方高清重制 PAL98 HD：免费下载，手机也能玩</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 长期免费（无促销截止）</summary>
<p>独立开发者基于开源引擎 SDLPal 做的第三方高清重制，保留原版剧情、数值、地图布局与难度，重做了 <strong>5,407 帧过场动画、223 张地图、6,160 张人物/怪物/物件素材、837 帧仙术特效</strong>，支持 60 FPS 与触屏操作，也能一键切回原版画面。资源包约 <strong>1.89 GB</strong>，程序本体几十 MB，覆盖 iPhone / iPad（需自签名）、macOS（Apple Silicon）、Android 12+、原生鸿蒙 5.0.4+。</p>
<p><strong>该做什么</strong>：从项目仓库或小众软件文中给的原帖入口下载；iOS 需要自签名。这是第三方重制，原作版权仍归原权利人，项目页没给商业授权说明；本轮只核到仓库可达（无 Release 产物）与文章描述。<strong>长期免费，没有促销截止</strong>。核实于 2026-12-16 00:18（<a href="https://www.appinn.com/pal98-hd/">小众软件 2026-12-13 原文</a> + GitHub 仓库 <a href="https://github.com/jhaizhou-ops/pal98-hd"><code>jhaizhou-ops/pal98-hd</code></a> 可达）。</p>
</details>

## 观察（12）、币圈那一轮与方法

<details open>
<summary><strong>观察清单（12 条）：一手未核、只有二手转述、或属于行情描述</strong></summary>
<table>
<thead><tr><th style="text-align:left;width:30%;">条目</th><th style="text-align:left;">为什么只到观察</th></tr></thead>
<tbody>
<tr><td><strong><a href="https://www.ithome.com/1/042/665.htm">GPT-6.3 Astra 20 分钟还原碎纸文件</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16 12:01</span></td><td>单个博主用 P-4 碎纸机拍俯视图做的演示，官方没背书、也没人复现；「P-5/P-6 也许能还原」是原作者推测，不能当结论。模型本身 12-13 发布、Arena 前端榜 1951 分是真的（IT之家引榜），但这条演示只能算能力传闻。</td></tr>
<tr><td><strong><a href="https://github.com/lostfnm/hotd0g">hotd0g：iOS 15.0–27.3(RC) 沙箱逃逸</a></strong><br><span style="color:#8a9099;font-size:12px;">GitHub README 一手 / HN 1898 分</span></td><td>README 自述为 0-day：可读写 <code>/private/var/mobile/{Containers,Media,Library}</code>（不含 Keychain、TCC、实时健康数据），链路是 <code>siriactionsd</code> 的 XPC 解书签 + <code>PhotosFileProvider</code>。Apple 未回应、无补丁时间表，普通用户除「等系统更新、别装来路不明的描述文件」外没有可执行动作。</td></tr>
<tr><td><strong><a href="https://www.panewslab.com/zh/articles/01a27cdf-ba4d-707b-8b1c-c93e9d9bdc90">Mailbird Windows 安装包供应链攻击</a></strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-16 转 Crypto Briefing</span></td><td>4.38.2（11-19 发布）安装包与更新器被篡改，12-14 披露，4.39.1 可检测并移除；正版与篡改版版本号相同，只能靠杀软与重装判定。仅媒体转述，<strong>未打开 Mailbird 官方公告</strong>；只影响 Windows x64。</td></tr>
<tr><td><strong>英伟达 49 个交易日腰斩</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16</span></td><td>自历史高位跌约一半、市值蒸发 2.9 万亿美元，属行情描述，不构成任何方向判断；未回英交所/纳斯达克原始行情核对。</td></tr>
<tr><td><strong>OpenAI 自研芯片 Jalapeño</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16</span></td><td>称推理能效 17 倍、对标 Vera Rubin NVL72；只有 IT之家一处，未核 OpenAI 官方技术博客与实测条件（batch、精度、功耗口径）。</td></tr>
<tr><td><strong>Win11 新版 Outlook 塞广告</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-16</span></td><td>去广告每月最低 $1.99；未核微软定价页与国区是否同价，只能算转述。</td></tr>
<tr><td><strong>谷歌云关停区块链节点引擎与 RPC</strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-16 03:xx</span></td><td>建议客户迁移 QuickNode；未核 Google Cloud 官方公告与关停日期，影响面（在用的链、配额）不清楚。</td></tr>
<tr><td><strong>Coinbase 后量子托管时间表</strong><br><span style="color:#8a9099;font-size:12px;">PANews / TheBlock 2026-12-15/16</span></td><td>称托管系统接近完成，目标 <strong>2027-01-19</strong> 前为托管 BTC 提供后量子保护；属路线图，不是可操作福利。</td></tr>
<tr><td><strong>Hostinger / 阿里云 / 荫云 / Godlike / DMIT / .web</strong><br><span style="color:#8a9099;font-size:12px;">idcspy / LowEndBox 2026-12-14~16</span></td><td>Hostinger 官网 WordPress Premium $2.99/月（48 个月付，续费 $10.99），idcspy 写的 $2.69/81% 与官网不一致；阿里云 AI 年终大促 9.9 元/月起、荫云七折 $4.2/月起、Godlike 2GB KVM 首年 $1.83/月、DMIT 洛杉矶补货，全部只有二手转述，价格与库存未核；.web 商标优先期到 2027-01-11 需 TMCH 验证。一律不进「值得」。</td></tr>
<tr><td><strong>Ledger Taproot 随机数缺陷</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock 2026-12-15</span></td><td>Ledger OS 随机数低 6 位固定，旧版 Bitcoin app 签过名的 bc1p 地址可能暴露私钥；升级 2.6.0 只保护新签名，<strong>旧地址仍需转移</strong>。未直接打开 Ledger 事后报告，版本区间未逐条比对。</td></tr>
<tr><td><strong>BTC 跌破 $45,000、恐惧贪婪 6</strong><br><span style="color:#8a9099;font-size:12px;">PANews 2026-12-16 04:xx / alternative.me</span></td><td>日内 -0.17%、亏损供应占比 60.7% 创 11 年新高、公钥暴露 BTC 较 11 月高点减少 88 万枚；都是某一刻的快照，只作语境，不追第二天价格、不给方向。</td></tr>
<tr><td><strong>HashiCorp HCP Terraform / Steam 周销榜</strong><br><span style="color:#8a9099;font-size:12px;">status API 2026-12-15 / IT之家 12-15 23:20</span></td><td>HN 称「周末后仍宕机」，官方状态 API 此刻返回 All Systems Operational，以快照为准；Steam 周销榜为媒体汇总（12-08~12-15《酒鬼女神的酒诡》登顶），不是价格信息。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：11 源里 3 源正常，取回 28 条；行情只作快照，安全事件压到观察</strong></summary>
<p><strong>取数</strong>：<code>--source crypto</code> 的 11 个源里，<code>fng</code>、<code>theblock</code>、<code>panews</code> 正常，共 28 条（theblock 12 / panews 15 / fng 1）；<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 全部不通（超时或 URLError）。所以本篇没有交易所公告原文、没有 CoinGecko/CMC 热搜，行情只引用 PANews 标题里的「跌破 $45,000」与 alternative.me 的恐惧贪婪指数 6。</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认内容</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td>BTC 跌破 $45,000</td><td>日内 -0.17%，亏损供应占比 60.7% 创 11 年新高</td><td><a href="https://www.panewslab.com/">PANews</a>／<a href="https://www.theblock.co/news/markets/2026-12-15-share-bitcoin-supply-held-at-loss-11-year-high-btc-erases-first-weekly-gain-since-october-455632">TheBlock</a></td></tr>
<tr><td>恐惧贪婪指数</td><td><strong>6</strong>（Extreme Fear），只作语境底数</td><td><a href="https://alternative.me/crypto/fear-and-greed-index/">alternative.me</a></td></tr>
<tr><td>Coinbase 股票永续</td><td>美国上线 57 个标的，含 JPMorgan、Visa、Tesla</td><td><a href="https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631">TheBlock</a></td></tr>
<tr><td>Coinbase 后量子托管</td><td>接近完成，目标 2027-01-19 前保护托管 BTC</td><td><a href="https://www.theblock.co/news/business/2026-12-15-coinbase-fast-tracks-post-quantum-vault-upgrade-cryptography-chief-says-its-all-hands-on-deck-455546">TheBlock</a>／PANews</td></tr>
<tr><td>英国稳定币框架</td><td>最终框架维持 £40 billion 上限</td><td><a href="https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499">TheBlock</a></td></tr>
<tr><td>WisdomTree 代币化 ETF</td><td>SEC 无异议函，为 500 家公司代币化 ETF 开门</td><td><a href="https://www.theblock.co/news/regulation/2026-12-15-sec-no-action-letter-wisdomtree-tokenized-500-company-etf-455590">TheBlock</a></td></tr>
<tr><td>Chainlink 接入 NYSE 行情</td><td>实时股票与 ETF 数据上 70+ 条链</td><td>TheBlock</td></tr>
<tr><td>Base / BSC 代币被攻击</td><td>GDD、SOU 合计约 $7.16 万，YYDS 约 $6.91 万</td><td>PANews</td></tr>
<tr><td>稳定币支付卡消费</td><td>11 月 14.8 亿美元新高，较年初 +157%</td><td>PANews</td></tr>
<tr><td>美司法部起诉缅甸诈骗园区</td><td>指控一名「 facilitation 」中间人</td><td><a href="https://www.theblock.co/">TheBlock</a></td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">边界：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情数字只在「HH:MM 快照」意义上成立，不追第二天价格。交易所公告原文与合约地址这一轮全缺，涉及上币/充提的条目一律没写。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：<code>radar_fetch.py --all --days 2</code>，25 源，合并首版共 <strong>147 条 / 去重后 147 条</strong>，12 源正常、1 源允许空、12 源异常（11 源网络不通、<code>epic</code> 解析 0 条）。<strong>② 验真</strong>：逐条打开 Google Gemini Decision 2 与 Lyria 4 官方博客、comma.ai openpilot 1.0 发布页、GitHub <code>lostfnm/hotd0g</code> README、openintelligence.foundation 公开信、IT之家 GPT-6.3 与文心停运原文、PANews Mailbird 稿；Steam 价格走官方 featured 接口。二手转述的优惠与安全事件全部压进观察，不写进「值得」。<strong>③ 分级</strong>：🔥 0 / ⭐ 9 / 👀 12。<strong>④ 存档与发布</strong>：同一天只保留一个文件，本篇在 00:22 首版上原地更新，落盘 <code>_posts/2026-12-16-info-radar.md</code>，线上地址 <a href="https://oxygc.github.io/posts/info-radar-2026-12-16/">/posts/info-radar-2026-12-16/</a>，上线以 Actions 结论 + 首页 last-modified + sitemap 三件套为准。</p>
<p><strong>运行与计量</strong>：状态「成功」（取数、本地存档、Pages 三段完成，Pages 推送后以 Actions 与 sitemap 回读为准）。模型 <code>DeepSeek-V4.1-Flash</code>；本次任务未读取到平台精确回传的 token 与积分，Token 为会话估算值（输入约 8 万 / 输出约 1.6 万），积分按 0 计，最终以平台账单为准。技能来源：通过 GitHub 读取 <code>OxYGC/skills-manager-backup</code> 的 <code>info-task-gc/SKILL.md</code> 及 <code>references/publish.md</code>、<code>scripts/radar_fetch.py</code>，按 25 源清单、四步口径与边界执行；当前环境未挂载名为 GitHub 的 MCP 连接器，仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th>条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>hackernews</td><td>25</td><td>正常</td><td>HN 首页 30 条里取 25 条</td></tr>
<tr><td>ithome</td><td>25</td><td>正常</td><td>直连，12-16 当日稿为主</td></tr>
<tr><td>lobsters</td><td>20</td><td>正常</td><td>—</td></tr>
<tr><td>producthunt</td><td>15</td><td>正常</td><td>—</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>中文转述</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>github-trending</td><td>11</td><td>正常</td><td>star 数与描述已按页面字段取</td></tr>
<tr><td>steam</td><td>10</td><td>正常</td><td>官方 featured 接口，截止为 UTC 折算</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>优惠类二手源，进观察</td></tr>
<tr><td>lowendbox</td><td>2</td><td>正常</td><td>Godlike 促销、SLA 评论</td></tr>
<tr><td>ruanyifeng</td><td>1</td><td>正常</td><td>周刊第 423 期「密码学发生了什么事」</td></tr>
<tr><td>fng</td><td>1</td><td>正常</td><td>恐惧贪婪指数 6</td></tr>
<tr><td>appinn</td><td>0</td><td>允许空</td><td>该源本就常没货，空结果不计错</td></tr>
<tr><td>epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>拉到了页面但解析 0 条（改版嫌疑）</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，iOS 限免本轮为 0</td></tr>
<tr><td>v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，交易所公告缺失</td></tr>
<tr><td>exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td>70 秒超时，无 24h 异动榜</td></tr>
<tr><td>cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError，无客户端发版信息</td></tr>
<tr><td>coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：Binance / CoinGecko / CMC / App Store / CoinDesk 同一批同时不通，问题在出口与限流，不是站点改版；<code>epic</code> 是唯一「有响应但解析 0 条」的源，明天若仍是 0 条就先手工对照页面结构再改正则。境内源（IT之家、PANews、idcspy、阮一峰）全绿，说明脚本本身没问题。</p>
</details>
