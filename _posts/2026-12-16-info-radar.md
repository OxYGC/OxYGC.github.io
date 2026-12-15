---
title: "资讯雷达 2026-12-16｜DeepSeek-V4.1-Flash-1214、OpenAI Skydive、Gemini Live 免费智能体"
author: OxYGC
date: 2026-12-16 00:22:00 +0800
last_modified_at: 2026-12-16 00:22:00 +0800
permalink: /posts/info-radar-2026-12-16/
categories: [Info, Deals, Dev]
tags: [资讯雷达, AI, 开发者工具, 免费软件, 币圈]
description: "2026-12-16 凌晨取数（00:05–00:22）：25 源里 12 正常、13 异常（8 源超时、5 源报错），取回 157 条、去重后 139 条。核实到 DeepSeek-V4.1-Flash-1214 官方更新、OpenAI Skydive（macOS 10× 电脑操作）、Gemini Live 全球免费升级、仙剑98 HD 免费重制；今天没有 ≤3 小时的硬截止，🔥 0 条、⭐ 4 条、👀 10 条。"
---

本篇是 2026-12-16 的**当日唯一一份**。取数窗口 **00:05–00:22（北京时间）**，25 个来源里 **12 源正常、13 源异常**（8 源 45 秒内无响应、5 源直接报错），取回 **157 条**、去重后 **139 条**。境外源这一轮掉得比较多：Binance、CoinGecko、CMC、GitHub Releases 等整批超时，行情只能引用 TheBlock 的 **$44,000 快照**与 alternative.me 的**恐惧贪婪指数 5**，不报实时价。今天没有 3 小时内到期的硬截止，**🔥 0 条、⭐ 4 条、👀 10 条**；真正值得花时间的是三条 AI 侧更新和一份免费游戏重制，优惠类因为官方截止与价格口径没核全，统一压进观察。

## 值得看（4）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:20%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">尽快</td>
<td style="padding:9px 8px 9px 0;"><strong>Ledger Taproot 自检</strong></td>
<td style="padding:9px 8px 9px 0;">旧版 Bitcoin app 签过名的 bc1p 地址：先升级到 2.6.0，再转移资金；本条仅媒体转述</td>
<td style="padding:9px 8px 9px 0;">TheBlock</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-31</td>
<td style="padding:9px 8px 9px 0;"><strong>Hostinger 12 月活动</strong></td>
<td style="padding:9px 8px 9px 0;">官网 WordPress Premium <strong>$2.99/月</strong>（48 个月付，续费 $10.99/月）；idcspy 的 $2.69/81% 与官网不一致</td>
<td style="padding:9px 8px 9px 0;">Hostinger 官网</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">12-31</td>
<td style="padding:9px 8px 9px 0;"><strong>阿里云 AI 年终大促</strong></td>
<td style="padding:9px 8px 9px 0;">万小智 9.9 元/月起、轻量版+域名 100 元/年；仅 idcspy 转述</td>
<td style="padding:9px 8px 9px 0;">idcspy</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-11</td>
<td style="padding:9px 8px 9px 0;"><strong>.web 商标优先注册</strong></td>
<td style="padding:9px 8px 9px 0;">需通过 TMCH 商标验证；仅 idcspy 转述 VeriSign 时间表</td>
<td style="padding:9px 8px 9px 0;">idcspy</td></tr>
</tbody></table>
<p style="font-size:12px;color:#8a9099;margin:12px 0 0;">截止时间逐条标了来源：Hostinger 的结束日来自 idcspy、官网未标注；阿里云与 .web 未回官方页核对。未核到的数字不当事实用，详见「观察」。</p>
</div>

<details open>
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
<p><strong>该做什么</strong>：如果你按模型别名调用，什么都不用改；只有把 snapshot 写死成旧版本号的脚本需要手动改。<strong>没有截止时间</strong>——这是版本更新，不是促销。核实于 2026-12-16 00:10（<a href="https://api-docs.deepseek.com/zh-cn/updates/">DeepSeek 官方更新日志</a>）。</p>
</details>

<details open>
<summary><strong>OpenAI Skydive：把「电脑操作」提速 10 倍，先上 macOS 版 ChatGPT 桌面端</strong> ｜ <span style="color:#1a7f37;font-weight:700;">订阅内可用</span> ｜ 官网发布</summary>
<p>OpenAI 2026-12-14 发布 Skydive，定位是「用语言直接操作电脑」的新界面：说或打字下达任务，它在你自己的桌面上看屏幕、点击、输入、切换应用，官方称速度超过现有 ChatGPT 电脑操作能力的 <strong>10 倍</strong>。当前入口是 <strong>macOS 的 ChatGPT 桌面 App</strong>，可以在执行过程中随时打断、改方向，也能在屏幕上叠加图形标注。</p>
<p><strong>该做什么</strong>：macOS 用户更新 ChatGPT 桌面端后找 Skydive 入口；先拿不涉及账号密码的杂活试（整理文件、填表草稿），别一上来就让它碰支付与生产环境。<strong>没有独立定价页，随 ChatGPT 订阅提供</strong>；官网未公布结束时间。核实于 2026-12-16 00:14（<a href="https://openai.com/index/meet-skydive/">OpenAI 官方发布页</a>）。</p>
</details>

<details open>
<summary><strong>Gemini Live 升级为主动智能体：全球 Android / iOS 免费，挂断或锁屏后仍继续干活</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 全球推送中</summary>
<p>Google 官方博客确认，Gemini Live 这次升级向全球 Android 与 iOS 用户<strong>免费</strong>开放，覆盖 70 多种语言：可以在一次连续语音对话里并行委派多个任务，挂断或锁屏后后台任务继续跑，完成后发通知；摄像头与屏幕共享也能直接接到 Google Docs / Sheets 的操作上。活动管理器里能看到任务进度，开启记忆后还能在下次对话里接上进度。</p>
<p>另有一条容易混淆：全新的「Agent」标签页只在<strong>美国、加拿大、澳大利亚、韩国</strong>先行免费开放，明年扩到更多国家；<strong>Gemini Live 的这次升级是全球免费</strong>，两者不要当成同一个可用范围。</p>
<p><strong>该做什么</strong>：把 Gemini App 更新到最新版，先用「查资料 + 建表格」这类低风险任务试后台执行。<strong>没有截止时间</strong>，属滚动推送。核实于 2026-12-16 00:16（<a href="https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-live-agent/">Google 官方博客</a> + <a href="https://www.ithome.com/1/042/492.htm">IT之家 12-15 23:03 转述</a>）。</p>
</details>

<details open>
<summary><strong>《仙剑奇侠传 98 柔情版》第三方高清重制 PAL98 HD：免费下载，手机也能玩</strong> ｜ <span style="color:#1a7f37;font-weight:700;">0 元</span> ｜ 长期免费（无促销截止）</summary>
<p>独立开发者基于开源引擎 SDLPal 做的第三方高清重制，保留原版剧情、数值、地图布局与难度，重做了 <strong>5,407 帧过场动画、223 张地图、6,160 张人物/怪物/物件素材、837 帧仙术特效</strong>，支持 60 FPS 与触屏操作，也能一键切回原版画面。项目提供完整资源包，约 <strong>1.89 GB</strong>；程序本体只有几十 MB，覆盖 iPhone / iPad（需自签名）、macOS（Apple Silicon）、Android 12+、原生鸿蒙 5.0.4+。</p>
<p><strong>该做什么</strong>：从项目仓库或小众软件文中给的入口下载；iOS 需要自签名安装，不想折腾就用 Android / macOS。<strong>注意</strong>：这是第三方重制，原作版权仍归原权利人，项目页与转载页都没有给出商业授权说明；本轮只核到仓库存在（无 Release 产物）与文章描述。<strong>长期免费，没有促销截止</strong>。核实于 2026-12-16 00:18（<a href="https://www.appinn.com/pal98-hd/">小众软件 2026-12-13 原文</a> + GitHub 仓库 <a href="https://github.com/jhaizhou-ops/pal98-hd"><code>jhaizhou-ops/pal98-hd</code></a> 可达）。</p>
</details>

## 观察（10）、币圈那一轮与方法

<details open>
<summary><strong>观察清单（10 条）：价格口径冲突、只有二手转述、或属于行情与路线图</strong></summary>
<table>
<thead><tr><th style="text-align:left;width:30%;">条目</th><th style="text-align:left;">为什么只到观察</th></tr></thead>
<tbody>
<tr><td><strong><a href="https://www.hostinger.com/wordpress-hosting">Hostinger 12 月活动</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-15</span></td><td>官网 WordPress Premium <strong>$2.99/月</strong>（48 个月付，75% off，续费 $10.99/月，送 1 年域名）；idcspy 写的 <strong>$2.69/月、81% off</strong> 与官网不一致，且官网未标活动结束日，12-31 只出现在 idcspy。</td></tr>
<tr><td><strong><a href="https://www.idcspy.com/171805.html">阿里云 AI 年终大促</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-15</span></td><td>万小智 9.9 元/月起、轻量版+域名 100 元/年，页面写至 12-31；未回阿里云后台核价与新人门槛，可能要求实名/新用户。</td></tr>
<tr><td><strong><a href="https://www.idcspy.com/171843.html">荫云 VPS 年末七折</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-15</span></td><td>全场常规 VPS 七折、低至 $4.2/月起，香港/日本/新加坡/欧美节点；未核续费是否同价、库存与优惠码有效期。</td></tr>
<tr><td><strong><a href="https://lowendbox.com/blog/i-heard-a-rumor-about-godlike-host-their-2gb-kvm-vps-for-1-83-month-first-year-offer-is-going-away/">Godlike.Host 2GB KVM</a></strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 2026-12-14</span></td><td>EPYC 2GB 首年 <strong>$1.83/月</strong>（年付），续费 $3.67/月；Ryzen 版首年 $2.25/月。原文只说「未来几周下架」，<strong>没有具体截止日期</strong>，不能进「值得」。</td></tr>
<tr><td><strong><a href="https://www.idcspy.com/171872.html">DMIT 洛杉矶补货</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-15</span></td><td>LAX Pro / LAX Tier1 开放库存；仅二手转述，未核官网库存与实时价格，补货类通常很快售罄。</td></tr>
<tr><td><strong><a href="https://www.idcspy.com/171851.html">.web 商标优先注册</a></strong><br><span style="color:#8a9099;font-size:12px;">idcspy 2026-12-15</span></td><td>商标优先期 2026-12-10 至 <strong>2027-01-11</strong>，需 TMCH 验证；Namecheap 页面被 Cloudflare 403、Verisign 页未给时间表，未核注册局原文。</td></tr>
<tr><td><strong><a href="https://www.theblock.co/news/business/2026-12-15-ledger-details-randomness-flaw-affecting-some-bitcoin-taproot-users-and-multiple-wallet-apps-in-postmortem-455465">Ledger 随机数缺陷</a></strong><br><span style="color:#8a9099;font-size:12px;">TheBlock 2026-12-15</span></td><td>Ledger OS 随机数低 6 位固定，旧版 Bitcoin app 签过名的 Taproot（bc1p）地址可能暴露私钥；升级 2.6.0 只能保护新签名，<strong>旧地址仍需转移</strong>。仅媒体与安全站转述，未直接打开 Ledger 事后报告，版本区间未逐条比对。</td></tr>
<tr><td><strong><a href="https://status.hashicorp.com">HashiCorp HCP Terraform</a></strong><br><span style="color:#8a9099;font-size:12px;">status 2026-12-15 05:43Z</span></td><td>HN 标题称「周末后仍宕机」，但官方状态 API 此刻返回 <strong>All Systems Operational</strong>；以状态页快照为准，故障时段与影响面未核。</td></tr>
<tr><td><strong><a href="https://www.ithome.com/1/042/496.htm">Steam 周销榜</a></strong><br><span style="color:#8a9099;font-size:12px;">IT之家 2026-12-15 23:20</span></td><td>12-08 至 12-15 全球收费榜《酒鬼女神的酒诡》登顶、《GTA 5 增强版》仍在榜；仅媒体汇总，未回 Steam 官方榜，榜单也不是价格。</td></tr>
<tr><td><strong>币圈行情与产品动态</strong><br><span style="color:#8a9099;font-size:12px;">TheBlock / PANews / alternative.me</span></td><td>BTC 约 <strong>$44,000</strong>、亏损供应占比 <strong>60.7%</strong> 创 11 年新高、ETH 质押退出队列 4:1、恐惧贪婪指数 <strong>5（极度恐惧）</strong>；Coinbase 美国上线 57 个股票永续、Bybit 上线天然气/铜/铂金/钯金 TradFi 永续、英国央行稳定币框架维持 £40bn 上限、Circle 目标 2027-03 让 USDC 量子安全。全是状态描述或路线图，不构成任何操作建议。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：11 源里 3 源正常，取回 28 条；行情只作快照，安全事件压到观察</strong></summary>
<p><strong>取数</strong>：<code>--source crypto</code> 的 11 个源里，<code>fng</code>、<code>theblock</code>、<code>panews</code> 正常，共 28 条；<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code> 在 45 秒内无响应，<code>coindesk</code> 报错。所以本篇没有交易所公告原文、没有 CoinGecko/CMC 热搜，BTC 价格只引用 TheBlock 标题里的 $44,000 快照。</p>
<table>
<thead><tr><th style="text-align:left;">事件</th><th style="text-align:left;">已确认内容</th><th style="text-align:left;">来源</th></tr></thead>
<tbody>
<tr><td>BTC 跌至 $44,000</td><td>美股抛售叠加年末税损收割，ETF 资金流出</td><td><a href="https://www.theblock.co/news/markets/2026-12-15-bitcoin-slides-44000-etf-outflows-455411">TheBlock</a></td></tr>
<tr><td>亏损供应占比 60.7%</td><td>创 11 年新高；BTC 抹去 10 月以来首次周涨幅</td><td><a href="https://www.theblock.co/news/markets/2026-12-15-share-bitcoin-supply-held-at-loss-11-year-high-btc-erases-first-weekly-gain-since-october-455632">TheBlock</a>／<a href="https://www.panewslab.com/zh/articles/01a27a6c-3d85-7234-afd0-19d62e1ea22d">PANews</a></td></tr>
<tr><td>ETH 质押退出队列 4:1</td><td>市场抛售后退出请求明显多于进入</td><td><a href="https://www.theblock.co/news/defi/2026-12-15-ethereum-staking-queues-tilt-more-than-4-to-1-toward-exits-after-market-selloff-455432">TheBlock</a></td></tr>
<tr><td>Coinbase 股票永续</td><td>美国上线 57 个标的，含 JPMorgan、Visa、Tesla</td><td><a href="https://www.theblock.co/news/business/2026-12-15-coinbase-stock-perps-the-us-57-listings-jpmorgan-visa-tesla-455631">TheBlock</a>／<a href="https://www.panewslab.com/zh/articles/01a27a71-2f9a-7119-a8ca-af1b7472e60a">PANews</a></td></tr>
<tr><td>Bybit TradFi 永续</td><td>新增天然气、铜、铂金、钯金合约</td><td><a href="https://www.panewslab.com/zh/articles/01a27a6c-f649-767b-9d87-5dd136e85ad1">PANews</a></td></tr>
<tr><td>英国稳定币框架</td><td>最终框架维持 £40 billion 上限</td><td><a href="https://www.theblock.co/news/regulation/2026-12-15-bank-england-keeps-40-billion-cap-final-uk-stablecoin-framework-455499">TheBlock</a></td></tr>
<tr><td>Circle 量子安全时间表</td><td>目标 2027-03 让 USDC 与核心产品密钥量子安全</td><td><a href="https://www.theblock.co/news/business/2026-12-15-circle-march-2027-deadline-quantum-safe-455418">TheBlock</a></td></tr>
<tr><td>美国制裁电诈园区</td><td>制裁 6 家实体、2 名个人，涉东南亚电诈园区</td><td><a href="https://www.panewslab.com/zh/articles/01a27a6d-00b6-7215-b0ba-216dcbe792e6">PANews</a></td></tr>
<tr><td>恐惧贪婪指数</td><td><strong>5</strong>（Extreme Fear），只作语境底数</td><td><a href="https://alternative.me/crypto/fear-and-greed-index/">alternative.me</a></td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">边界：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情数字只在「HH:MM 快照」意义上成立，不追第二天价格。合约地址与交易所公告原文这一轮没取到，涉及上币/充提的条目一律没写。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：<code>radar_fetch.py --all --days 2</code>，25 源，<strong>157 条 / 去重后 139 条</strong>，12 源正常、13 源异常（8 源超时、5 源报错）。<strong>② 验真</strong>：逐条打开 DeepSeek 更新日志、OpenAI Skydive 发布页、Google Gemini 官方博客、Hostinger WordPress 定价页、HashiCorp 状态 API、小众软件原文与 GitHub 仓库；优惠类只拿到 idcspy / LowEndBox 二手转述的，全部压进观察，不写进「值得」。<strong>③ 分级</strong>：🔥 0 / ⭐ 4 / 👀 10。<strong>④ 存档与发布</strong>：本地日报、Pages 稿、<code>_posts/2026-12-16-info-radar.md</code> 三段落盘，线上地址 <a href="https://oxygc.github.io/posts/info-radar-2026-12-16/">/posts/info-radar-2026-12-16/</a>，上线以 Actions 结论 + 首页 last-modified + sitemap 三件套为准。</p>
<table>
<thead><tr><th style="text-align:left;">来源</th><th>条数</th><th style="text-align:left;">状态</th><th style="text-align:left;">备注</th></tr></thead>
<tbody>
<tr><td>hackernews</td><td>25</td><td>正常</td><td>HN 首页 30 条里取 25 条</td></tr>
<tr><td>ithome</td><td>25</td><td>正常</td><td>直连</td></tr>
<tr><td>lobsters</td><td>20</td><td>正常</td><td>—</td></tr>
<tr><td>producthunt</td><td>15</td><td>正常</td><td>—</td></tr>
<tr><td>github-trending</td><td>11</td><td>正常</td><td>star 数与描述已按页面字段取</td></tr>
<tr><td>theblock</td><td>12</td><td>正常</td><td>RSS</td></tr>
<tr><td>panews</td><td>15</td><td>正常</td><td>中文转述</td></tr>
<tr><td>idcspy</td><td>10</td><td>正常</td><td>优惠类二手源，进观察</td></tr>
<tr><td>lowendbox</td><td>3</td><td>正常</td><td>Godlike 促销</td></tr>
<tr><td>appinn</td><td>1</td><td>正常</td><td>允许空结果，本轮 1 条</td></tr>
<tr><td>fng</td><td>1</td><td>正常</td><td>恐惧贪婪指数 5</td></tr>
<tr><td>ruanyifeng</td><td>1</td><td>正常</td><td>周刊第 423 期</td></tr>
<tr><td>v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td>URLError</td></tr>
<tr><td>epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>限免接口失败</td></tr>
<tr><td>steam</td><td>0</td><td style="color:#c0392b;">ERR</td><td>45 秒超时</td></tr>
<tr><td>appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td>TossTF 预览页失败，iOS 限免本轮为 0</td></tr>
<tr><td>binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，交易所公告缺失</td></tr>
<tr><td>exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时</td></tr>
<tr><td>coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时</td></tr>
<tr><td>cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，无 24h 异动榜</td></tr>
<tr><td>cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时</td></tr>
<tr><td>ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时</td></tr>
<tr><td>creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>超时，无客户端发版信息</td></tr>
<tr><td>coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>RSS 报错</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：Binance / CoinGecko / CMC 这一组同时超时，优先怀疑出口代理节点，不是站点改版；<code>appstore</code> 与它们同通道，所以 iOS 限免整源失效。明天若仍是同一批，先做 direct 与代理对照，再考虑改脚本。</p>
</details>
