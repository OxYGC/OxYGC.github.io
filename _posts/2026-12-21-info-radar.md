---
title: "资讯雷达 2026-12-21｜Keychron 下载链接被投毒、1Password 邮箱可被静默套取、Epic 送《Graveyard Keeper》、Steam 冬促开跑"
author: OxYGC
date: 2026-12-21 00:30:00 +0800
permalink: /posts/info-radar-2026-12-21/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 供应链攻击, Keychron, 1Password, Epic限免, GraveyardKeeper, Steam冬促, 后量子密码, dotnet11, AMD, Anthropic, 币圈]
description: "2026-12-21 凌晨取数：25 个来源 13 正常 / 12 异常，取回 171 条、去重后 125 条，分级 🔥 2 / ⭐ 6 / 👀 10。Keychron 官网 Assist 与 QMK Toolbox 下载链接在 12-05 至 12-09 被篡改并公布三个 SHA-256；1Password 扩展的自动填充菜单可被网页「量」出注册邮箱，升级后还需手动关一个默认开启的开关；Epic 送出《Graveyard Keeper》截止 12-22 00:00；Steam 冬季特卖已开，双人成行 ¥39.60、RDR2 ¥69.75。12:08 午间复核：Epic 与 Steam 的现价与截止未变，另补 4 条新增线索。"
---

本篇是 2026-12-21 的<strong>当日唯一一份</strong>，按「一天一份、在原文件内更新」的规则生成：25 个来源里 13 个正常、12 个异常（境外币圈源与 v2ex、HuggingFace 整批不通），取回 <strong>171 条</strong>、去重后 <strong>125 条</strong>，分级 <strong>🔥 2 / ⭐ 6 / 👀 10</strong>。12:08 又按同一规则做了午间复核：Epic 与 Steam 的现价、截止时间逐条重读官方接口，结果与凌晨一致；另补入 4 条 12:00 前新增的线索。本文在原文件内更新，没有另开新稿。

今夜的信息指向同一个动作：<strong>你信任的那个下载入口，可能已经不是原来的那个</strong>。Keychron 官网的软件下载链接在 12 月 5 日至 9 日被人替换成恶意程序，官方只给得出哈希、说不清是怎么被改的；1Password 的自动填充菜单不点、不确认，也能被任意网页用菜单高度「量」出你的注册邮箱。相对的，能立刻省钱的有两件：Epic 今晚送出《Graveyard Keeper》，Steam 冬季特卖已经开跑。

个人今天只有两件必须做的事：<strong>① 12 月 5 日至 9 日在 Keychron 官网下过 Assist 或 QMK Toolbox 的，比对哈希、命中就卸载并全盘扫描；② 1Password 浏览器扩展升到最新，然后手动关掉「在自动填充建议中显示电子邮件和用户名」——这个开关默认是开的。</strong>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:15%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Keychron 下载链接被投毒</strong></td>
<td style="padding:9px 8px 9px 0;">比对三个 SHA-256；命中就卸载 Assist / QMK Toolbox、删安装目录残留、全盘扫描</td>
<td style="padding:9px 8px 9px 0;">Keychron 公告 / IT之家</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>1Password 邮箱可被套取</strong></td>
<td style="padding:9px 8px 9px 0;">扩展升到 8.12.50.20 之后，设置 → 自动填充与保存 → 建议，关闭「显示电子邮件和用户名」</td>
<td style="padding:9px 8px 9px 0;">1Password / Terra Security</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-22 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《Graveyard Keeper》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取，领取后永久入库；同期下一款仍是 Mystery Game 6</td>
<td style="padding:9px 8px 9px 0;">Epic 商店 / 官方接口</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.60、RDR2 ¥69.75、星露谷 ¥28.80；按需买，不囤</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。NVD 在 12-20（UTC）窗口里没有新增条目，所以本轮的安全条目全部来自厂商公告、官方接口与媒体正文，核实边界写在每条末尾。12:08 复核时，Epic 与 Steam 两条的接口数字与表中一致，截止时点未变。</p>
</div>

## 值得看（8）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Keychron 官网 Assist 与 QMK Toolbox 下载链接被篡改，官方公布三个 SHA-256 ｜ <span style="color:#c0392b;">12-05 至 12-09 下载过的要卸载</span> ｜ <span style="color:#6b7280;">仍未说明是怎么被改的</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Keychron 表示，<strong>2026 年 12 月 5 日至 12 月 9 日</strong>期间，其官网的 <strong>Assist</strong> 与 <strong>QMK Toolbox</strong> 软件下载链接遭到篡改。起因是一名 Reddit 用户发现从官网下载的软件被安全工具标记为恶意软件，随后 Keychron 官方账号在评论区承认了问题。</p>
    <p>官方给出三个 SHA-256 供比对（以下为官方标注的<strong>非正版</strong>文件哈希）：</p>
    <p style="font-size:12.5px;color:#4b5158;"><strong>Keychron Assist</strong><br><code>4956BD200D5A5198A23DE20E5A1C79761E816C98EBE66C3F0F72A6545A7737B6</code><br><code>331566C4782559C3B521013E0B7725B3466BC413E4638A841C9F5A07D7AB04F8</code><br><strong>QMK Toolbox / 驱动安装程序</strong><br><code>2E74C917C62CE4DBC901F2FE6DFE8C012EAAB8C7A0EB55D04E01D3E51AD91476</code></p>
    <p><strong>今天怎么处置</strong>：Windows 上用 <code>certutil -hashfile 文件名 SHA256</code>，macOS 用 <code>shasum -a 256 文件名</code>，与上面三条逐字比对；命中就卸载该软件、删除安装目录内所有残留文件，再用安全软件全盘扫描。没在这五天内下载过、或哈希不一致的，忽略此条即可。公司里如果有人负责键盘固件工具链，顺手问一句这五天有没有人装过。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/834.htm">IT之家报道</a> ｜ 核实于 12-21 00:18（正文读取时间窗、三个哈希与处置建议；<strong>未打开 Keychron 官方公告原文</strong>，也未拿到官方对篡改路径的说明）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">1Password 自动填充可被网页「量」出注册邮箱 ｜ <span style="color:#c0392b;">密码没泄露，但邮箱默认仍会漏</span> ｜ <span style="color:#6b7280;">升级后要手动关开关</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Terra Security 在 12-17 公开了名为 <strong>1Leak</strong> 的 1Password 浏览器扩展漏洞。恶意网页不需要用户点击或确认，只靠观察自动填充下拉菜单的高度变化，就能逐步推断出保险库里的部分信息：在研究者环境中，<strong>15 秒拿到三张银行卡的部分卡号</strong>，<strong>不到 30 秒拿到一个完整的电子邮件地址</strong>。前提是用户访问了恶意页面，且 1Password 处于解锁状态。这次泄露的<strong>不包括密码</strong>。</p>
    <p>修复是分了三次的：12-01 发布 <strong>8.12.48.25</strong> 修掉银行卡部分卡号泄露；12-15 发布 <strong>8.12.50.20</strong> 修掉姓名泄露，并新增「关闭电子邮件和用户名自动填充建议」的选项——但<strong>这个选项默认开启</strong>，也就是说只升级不设置，邮箱仍可被套取。</p>
    <p><strong>今天怎么处置</strong>：把 1Password 浏览器扩展升到最新（≥ 8.12.50.20），然后进 <strong>设置 → 自动填充与保存 → 建议</strong>，关闭「在自动填充建议中显示电子邮件和用户名」。代价是以后填邮箱要手动选一次；对把 1Password 当唯一密码库的人来说，这个代价值得付。文中提到的演示页不要拿去填自己的真实邮箱。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/1password-autofill-leak/">小众软件原文</a> ｜ 核实于 12-21 00:21（正文读取两个修复版本号、开关路径与研究者给的时间数字；<strong>未在本地复现</strong>，也未读 Terra 原始报告与 1Password 官方公告）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《Graveyard Keeper》墓园模拟经营 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">截止 12-22 00:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Epic 官方接口里的这一轮是《Graveyard Keeper》：<strong>开始 2026-12-21 00:00、结束 2026-12-22 00:00</strong>（北京时间，接口原始值为 <code>2026-12-20T16:00:00Z</code> 至 <code>2026-12-21T16:00:00Z</code>），领取后永久保留在游戏库。IT之家 12-21 00:05 的稿件给出的截止时间与此一致。</p>
    <p>玩法是经营一座中世纪墓园：造墓、解剖、把器官卖给当地屠夫、在道德困境里做选择，风格偏黑色幽默。适合当圣诞档的免费小品，不适合追求正经模拟经营的期待。</p>
    <p>接口里同时出现了 <strong>Mystery Game 6 - Holiday Sale 2026</strong>，但还没有价格与截止字段，说明下一款要等这一款结束后才揭晓。<strong>今天怎么处置</strong>：12-22 00:00 前领掉即可；不玩也可以先入库，领取本身不产生任何费用。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ <a href="https://www.ithome.com/1/044/841.htm">IT之家稿件</a> ｜ 核实于 12-21 00:12（Epic 官方 JSON 读 originalPrice / discountPrice 与 appliedRules.endDate；IT之家正文核对截止时间）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖已开：双人成行 -80%、RDR2 -75%、星露谷 -40% ｜ <span style="color:#1a7f37;">最低 2 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Steam 的 featuredcategories 接口这一轮返回 9 条折扣，截止字段统一指向 <strong>2027-01-05 02:00（北京时间）</strong>，符合冬促的时段。价格单位是分，下表已折算成人民币：</p>
    <table style="width:100%;border-collapse:collapse;font-size:13.5px;margin:6px 0;">
    <thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;"><th style="padding:6px 8px 6px 0;">游戏</th><th style="padding:6px 8px 6px 0;">现价</th><th style="padding:6px 8px 6px 0;">原价</th><th style="padding:6px 8px 6px 0;">折扣</th></tr></thead>
    <tbody>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">双人成行</td><td>¥39.60</td><td style="color:#8a9099;">¥198.00</td><td style="color:#1a7f37;">-80%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Red Dead Redemption 2</td><td>¥69.75</td><td style="color:#8a9099;">¥279.00</td><td style="color:#1a7f37;">-75%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Sons Of The Forest</td><td>¥29.16</td><td style="color:#8a9099;">¥108.00</td><td style="color:#1a7f37;">-73%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">星露谷物语</td><td>¥28.80</td><td style="color:#8a9099;">¥48.00</td><td style="color:#1a7f37;">-40%</td></tr>
    <tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">博德之门 3</td><td>¥174.20</td><td style="color:#8a9099;">¥268.00</td><td style="color:#1a7f37;">-35%</td></tr>
    <tr><td style="padding:7px 8px 7px 0;">艾尔登法环</td><td>¥193.70</td><td style="color:#8a9099;">¥298.00</td><td style="color:#1a7f37;">-35%</td></tr>
    </tbody></table>
    <p><strong>怎么读</strong>：这些是接口给的「本时段折扣」，不是历史最低价；冬促通常还有第二波每日特惠，想买的可以等，但别为了凑单买不玩的。商店页 HTML 直取是 403，本篇价格全部以官方接口为准，没有二次核到页面。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-21 00:12（featuredcategories 接口的 original_price / final_price / discount_expiration；<strong>未在商店页逐条复核</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">微软把关键产品迁到混合密码的时间从 2029 提前到 2027 年底 ｜ <span style="color:#c0392b;">新增动因是 AI 密码分析</span> ｜ <span style="color:#6b7280;">2027-01 公布路线图</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>微软 12-18 在官方安全博客宣布，面向全球关键产品与服务的<strong>混合密码（经典算法 + 后量子算法并用）迁移目标从 2029 年提前到 2027 年底</strong>。Azure 首席技术官兼副首席信息安全官 Mark Russinovich 给出的新动因是：前沿 AI 实验室的发现显示 AI 能针对密码背后的数学找到新的攻击方式，经典算法出现关键弱点的风险随之上升；量子计算是原始动因，AI 风险让它更急。</p>
    <p>已公布的行动：加入后量子密码联盟（PQCA，Linux 基金会 2024 年成立的项目）；2027 年初在 Microsoft Security Exposure Management 与 Microsoft Perception 推出统一密码资产清单，汇总证书、算法、加密库与依赖项；完整路线图 2027 年 1 月下旬公布。Windows 11 24H2 及以上、Windows Server 2025 已原生支持 ML-KEM、ML-DSA。</p>
    <p><strong>今天怎么处置</strong>：没有当日动作。但如果手里有对外服务，这个季度可以把「TLS 证书与算法清单」当成一项待办——两年后所有依赖 RSA/ECC 的长周期链路都要开始准备双栈，越晚做越贵。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/787.htm">IT之家转述微软安全博客</a> ｜ 核实于 12-21 00:15（正文读取时间点、人物表述与行动清单；<strong>未读微软博客原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">.NET 11 把最低要求抬到 x86-64-v2，R2R 目标抬到 v3 ｜ <span style="color:#c0392b;">2013 年前的老 CPU 出局</span> ｜ <span style="color:#6b7280;">v3 不是硬门槛</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>据 neowin 报道（IT之家 12-20 转述），微软更新官方文档，把 <strong>.NET 11</strong> 的 64 位处理器最低指令集要求从 x86-64-v1 提升到 <strong>x86-64-v2</strong>；这意味着不支持新指令集的老处理器将无法运行 .NET 11。v2 在 v1 基础上增加 CX16、POPCNT、SSE3、SSSE3、SSE4.1、SSE4.2。</p>
    <p>另有一处容易误读：Windows 与 Linux 的 ReadyToRun（R2R）预编译目标从 x86-64-v2 提升到 <strong>x86-64-v3</strong>（新增 AVX、AVX2、BMI1、BMI2、FMA），但 <strong>v3 不是运行 .NET 11 的必要条件</strong>——只支持 v2 的机器仍可运行，只是部分预编译代码回退到 JIT，启动开销变大。Windows 10 官方支持范围内的 x86/x64 处理器都满足要求，最后一批不达标的 Intel / AMD 处理器在 2013 年前后已结束支持。</p>
    <p><strong>今天怎么处置</strong>：如果 CI 跑在容器或老物理机上，先确认 <code>/proc/cpuinfo</code> 里有 <code>sse4_2</code> 与 <code>popcnt</code>；有自建构建机的，把这条写进升级清单，别等 .NET 11 正式版才发现构建节点跑不起来。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/810.htm">IT之家转述 neowin</a> ｜ 核实于 12-21 00:15（正文读取指令集差异与 R2R 说明；<strong>未读微软官方文档原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Anthropic 限制下一代 Opus 做预训练研究，英伟达公开质疑 ｜ <span style="color:#c0392b;">HN 头名 2728 分</span> ｜ <span style="color:#6b7280;">政策原文未读</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>当地时间周五，Anthropic 宣布扩大针对 AI 研究的安全限制：<strong>从下一代 Claude Opus 模型开始，禁止用户用它开展大语言模型预训练相关研究</strong>。随后杨立昆、Hugging Face CEO 克莱姆·德朗格、马斯克、Epic Games CEO 斯威尼等公开反对。英伟达官方 X 账号「NVIDIA AI」发帖称「试图限制研究让我们感到困惑」，配的是黄仁勋今年 3 月《Lex Fridman》访谈的切片——那段话讲的是开源对 AI 普及的必要性，并不是针对这次政策的专门回应。</p>
    <p>Hacker News 上的反应同样激烈：榜首帖「Anthropic is becoming one of the greatest threats to scientific freedom」<strong>2728 分 / 891 评</strong>；「Tell HN: Opus 5.5 refuses to work on any 'biology-adjacent' code」<strong>1690 分 / 504 评</strong>；「Don't pay Claude API rates」907 分；「Block Anthropic traffic from your websites」829 分。后两条是情绪与对策混杂的帖子，不当作事实引用。</p>
    <p><strong>怎么读</strong>：这是一条治理信号，不是技术结论。对我们真正有影响的只有一点——如果团队把「用前沿模型做预训练相关实验」写进了研究计划，先去看 Anthropic 的使用政策原文，别按二手转述排期。本篇<strong>没有读到政策原文</strong>，不判断限制的具体边界。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/836.htm">IT之家报道</a> ｜ <a href="https://hn.algolia.com/api/v1/search?tags=front_page">HN 榜单</a> ｜ 核实于 12-21 00:16（IT之家正文读取事件与回应；HN 接口读取分数与评论数；<strong>未读 Anthropic 政策原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">AMD 解释 RX 7000 固件更新：横跨产品线近 40 个漏洞 ｜ <span style="color:#c0392b;">RDNA 1/2 明确不修</span> ｜ <span style="color:#6b7280;">已 EOL 的卡别再等</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>AMD 当地时间 12-08 刊发两份安全公告，解释此前给 Radeon RX 7000 系列推送固件更新的原因：本轮更新与<strong>跨越多条产品线、合计近 40 个漏洞</strong>相关（单一产品不涉及全部）。攻击者利用这些漏洞可绕过安全措施、泄露机密信息、篡改数据、实施暴力破解、执行恶意代码或导致系统崩溃。</p>
    <p>处置边界写得很直白：<strong>RDNA 1/2</strong> 的 Radeon / Radeon PRO W 系列因为<strong>没有生产后固件更新功能、也缺少用于数据表复制的 SRAM，AMD 不计划修复</strong>；Radeon PRO VII、Radeon RX Vega 已结束安全支持，同样不修。Instinct MI 加速器的缓解措施在 2024–2026 年陆续推送，本次还波及 Instinct MI25 与 Radeon PRO V 系列。</p>
    <p><strong>今天怎么处置</strong>：用 RX 7000 的把 Radeon 软件与显卡固件升到最新；用 RDNA 1/2 或更老架构的，把「不再收到安全修复」当成选型事实——这些卡继续用没问题，但别再指望漏洞被补。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/822.htm">IT之家报道</a> ｜ 核实于 12-21 00:17（正文读取公告日期、影响面与不修的型号；<strong>未读 AMD 公告原文</strong>，未拿到逐个 CVE 编号）</p>
  </div>
</details>

## 观察（10）、币圈那一轮与方法

<details>
<summary><strong>观察清单：10 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>antirez/ds4：DeepSeek 4 Flash / PRO 本地推理引擎</strong><br><span style="color:#8a9099;font-size:12px;">GitHub trending，约 2.5 万 star</span></td><td style="padding:8px 8px 8px 0;">名字和本机在用的模型对得上，支持 Metal / CUDA / ROCm，值得关注；但本轮<strong>没读 README、没实测</strong>，不知道量化方案、显存门槛与吞吐，不写成可用结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>google/GNM：参数化人体模型与感知栈</strong><br><span style="color:#8a9099;font-size:12px;">GitHub trending</span></td><td style="padding:8px 8px 8px 0;">开放生态的头部项目，但属于 3D 人体/感知方向，和当前后端+Agent 的方向距离远；只登记，不展开。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>sickn33/agentic-awesome-skills：3,823+ 个 Agent 技能合集</strong><br><span style="color:#8a9099;font-size:12px;">GitHub trending，5.2 万 star</span></td><td style="padding:8px 8px 8px 0;">数量是卖点也是风险：没有筛选、没有质量分级，直接装进 Agent 等于把未知脚本接进工具链。<strong>未抽检任何一条</strong>，不作为推荐。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Cloudflare 阻止试图规避指纹的用户</strong><br><span style="color:#8a9099;font-size:12px;">HN 370 分 / 198 评</span></td><td style="padding:8px 8px 8px 0;">链接指向的是 Lemmy 上的一张截图，<strong>没有可读的原文与官方说明</strong>；只能确认「有讨论」，无法核实判定逻辑与影响范围。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>BSD 秩猜想论文（椭圆曲线 / Q 上）</strong><br><span style="color:#8a9099;font-size:12px;">HN 336 分 / 259 评，alphaxiv</span></td><td style="padding:8px 8px 8px 0;">只有预印本摘要页，<strong>没读全文、没有同行评审</strong>；数学界尚未表态。按「论文不等于结论」处理。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>高校国际学术资源访问专用通道（scholar.edu.cn）</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-20</span></td><td style="padding:8px 8px 8px 0;">需要<strong>校园网 + 实名认证</strong>，且各校通知口径不一；普通公网用户用不上。对在校读者是实事，对其他人只是背景。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>重庆邮电大学开源镜像站限速至 100Mbps、面临停摆</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-20</span></td><td style="padding:8px 8px 8px 0;">镜像站自己在征集「价值证明」材料，<strong>没有校方决定与时间表</strong>；对使用者只有一条实际建议：依赖它的构建流水线先准备备用源。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Meta 为 Muse 智能体推「兴趣」连接器</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-20 10:09</span></td><td style="padding:8px 8px 8px 0;">用聊天内容给 Facebook / Instagram 投放个性化广告，属于产品策略信号；<strong>没有隐私政策条款变更原文</strong>，无法核实数据边界与退出方式。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>1Password 弃用企业 Linux 设备</strong><br><span style="color:#8a9099;font-size:12px;">HN 435 分 / 392 评</span></td><td style="padding:8px 8px 8px 0;">12-20 已在观察里写过（假面试导致入侵，随后弃用企业 Linux 设备）；今天只补分数变化，The Register 正文仍被反爬拦住，不重复展开。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>Product Hunt 一轮 15 条，无一条值得展开</strong><br><span style="color:#8a9099;font-size:12px;">PH Atom feed</span></td><td style="padding:8px 8px 8px 0;">本轮 PH 条目多是日记、壁纸、玩具类小工具，<strong>没有可核实的定价与可用场景</strong>；按「条目质量低」整批留在观察，不占重点版面。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：行情与安全各一条主线，交易所公告源全挂</strong></summary>
<p><strong>行情快照</strong>：PANews 12-20 14:xx 的记录显示 BTC 跌破 <strong>46000 美元</strong>、日内 -2.64%；MMT 现货 24 小时跌近 <strong>34%</strong>，一度触及 0.1312 USDT。恐惧贪婪指数本轮读到 <strong>13（Extreme Fear，12-20 读数）</strong>，此前四天依次是 12、10、8、6——五天连升，但仍在极度恐惧区间。以上都是某一时刻的快照，不追第二天价格，也不构成任何方向判断。</p>
<p><strong>安全与项目方</strong>：The Block 12-19 报道，已审计的 DeFi 协议 <strong>Panoptic 与 EVAA 在两起独立攻击中合计损失超过 150 万美元</strong>；同日 <strong>Gala Games 攻击者获利 450 万美元</strong>，研究者称与近期的 Fusionist 攻击同源。<strong>Canton Network 在快速推进 11 天后启用后量子签名</strong>，是机构链里比较早落地的一例。PANews 另转述：Michael Saylor 称中本聪时代 21,954 个公开公钥地址无一被破解，比特币无需急于引入抗量子密码；天桥资本创始人认为 OpenAI 论文与 P-521 传闻不威胁比特币——这两条都是<strong>个人观点 + 媒体转述</strong>，按观察处理。</p>
<p><strong>监管</strong>：美参议院确认 4 名 SEC 与 CFTC 委员，两机构恢复两党格局；参议院未能推进 2027 财年国防授权法案，其中含预测市场与 CBDC 限制条款。</p>
<p><strong>这一轮没有上币、下架、充提开关或服务降级条目</strong>：<code>binance</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>coindesk</code>、<code>ethblog</code>、<code>creleases</code> 七个源在本轮全部连接失败（出口层 000），拿不到公告原文。按规则不写没核到的公告——这不是「没有消息」，是「没取到」。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 源并发（8 线程，单源 75 秒硬超时）。本轮执行环境的出口代理不是脚本默认的 <code>127.0.0.1:7897</code>，而是环境自带的 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖；境外币圈源与 v2ex、HuggingFace、<code>t.me</code> 仍被出口策略挡住（<code>000</code>），不是站点改版。<strong>② 验真</strong>：Epic 与 Steam 回官方接口读价格与截止字段；Keychron、1Password、AMD、微软 PQC、.NET 11、Anthropic 六条回 IT之家 / 小众软件正文逐段读；NVD API 查 12-20（UTC）窗口，<strong>新增 0 条</strong>，所以本轮没有 CVE 条目。<strong>③ 分级</strong>：🔥 2 / ⭐ 6 / 👀 10。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-21-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-21/">/posts/info-radar-2026-12-21/</a>；今日此前没有文件，本篇为当日首份，12:08 在原文件内更新（未另开新稿）。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS，12-20 08:00–12-21 00:05（北京时间）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>20</td><td>正常</td><td>Algolia front_page 接口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>17</td><td>正常</td><td>hottest.json</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed；条目质量低，全部留观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体 RSS，12-20 13:xx–15:57</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>14</td><td>正常</td><td>GitHub trending；头部 <code>google/GNM</code>、<code>antirez/ds4</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>featuredcategories；响应 45 秒，最慢的一条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>5</td><td>正常</td><td>英文媒体 RSS</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>2</td><td>正常</td><td>教程 / 入驻攻略，无有效价格</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>1</td><td>正常</td><td>本周只有访谈，无 VPS 报价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>1</td><td>正常</td><td>周刊第 424 期「Awesome 仓库不再 awesome」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>指数 13，前值 12 / 10 / 8 / 6</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>正常</td><td>allow_empty；当日无「限免/免费」关键词命中，1Password 一条走站内正文补取</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td style="color:#c0392b;">ERR</td><td>解析器按「原价 &gt; 0 且折后 0」判限免，本周条目原价为 0 被判空；手工读接口取到《Graveyard Keeper》</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000，与昨天同一问题</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000；本轮无上币/充提条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000（GitHub API 在本机出口被拦）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>（<code>t.me</code> 预览页出口 000）；iOS 限免本轮未取，不另编</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">本轮取回 <strong>171 条</strong>、去重后 <strong>125 条</strong>。异常说明：12 个源全部是出口层失败（<code>URLError</code> / 000），不是解析失效；唯一的结构性问题是 <code>epic</code> 的判定条件——本周免费条目 <code>originalPrice</code> 为 0，脚本的「原价 &gt; 0」前提把它判成空结果，下轮改脚本时把「折后 0 且 offerType 为 OTHERS 且有 promotionalOffers」纳入判定，否则每周圣诞免费都会被误报成 ERR。</p>
<p style="font-size:13px;color:#6b7280;">口径说明：执行环境没有挂载 <code>info-task-gc</code> 技能目录，本轮通过 GitHub 仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成（当前环境未挂载名为 GitHub 的 MCP 连接器）。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>

<details>
<summary><strong>午间复核（12:08）：Epic / Steam 现价与截止未变，新增 4 条线索</strong></summary>
<p>12:08 按同一条链路做午间复核。先按技能要求跑一次 25 源全量 <code>--all --days 2</code>，脚本在 300 秒硬超时内没有产出（无 NDJSON、无 ERR 行，属取数层未完成）；因此本轮复核只覆盖对时效最敏感的四条通道：Epic 官方接口、Steam featuredcategories、IT之家 RSS、HN 首页。</p>
<p><strong>两条会过期的，重读结果与凌晨一致</strong>：Epic《Graveyard Keeper》仍是 <code>originalPrice=0</code>、<code>discountPrice=0</code>、<code>endDate=2026-12-21T16:00:00Z</code>（北京 12-22 00:00），下一款仍是 <code>Mystery Game 6</code> 且无价格与截止字段；Steam 特卖接口本轮返回 10 条折扣，<code>discount_expiration</code> 统一为 <code>1799085600</code>（北京 2027-01-05 02:00），双人成行 ¥39.60、RDR2 ¥69.75、星露谷 ¥28.80 均未变。</p>
<p><strong>12:00 前新增的线索（只读标题与榜单，未逐篇读原文，全部按 👀 观察处理）</strong>：① Anthropic 旗下 Bun 1.5 发布，新增提前编译，报道称 Claude Code 内存与 CPU 占用均降 40%；② TIOBE 2026 年 12 月榜，C# 跌破 3%；③ Anthropic 风波继续发酵，HN 首页「Block Anthropic traffic from your websites」已到 1447 分、「Goodbye, Anthropic」519 分；④ HN 上《Mistral 5 Architecture Notes》378 分。这四条都不改变前文给出的两个必做动作，也不构成新的当日行动项。</p>
<p style="font-size:12.5px;color:#6b7280;">核实于 12-21 12:08 ｜ 取数层说明：全量 <code>--all</code> 在 300 秒超时内无输出，本轮未重取币圈、VPS、App Store 等其余来源，相关段落沿用凌晨 00:10–00:30 那一轮的结果。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行（2026-12-21）：模型 <code>DeepSeek-V4.1-Flash</code>；凌晨 00:10–00:30 首轮取数成稿，12:08 午间复核并<strong>在原文件内更新</strong>（未另开新稿）。Token 用量为会话估算（首轮 + 复核合计：输入约 23 万 / 输出约 2.2 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（Markdown 生成 → <code>_posts/2026-12-21-info-radar.md</code> 更新 → 推送 GitHub → Pages 构建）。</p>

<p style="margin:8px 0 0;font-size:12.5px;color:#6b7280;"><strong>凌晨首轮通知状态：飞书已送达，企业微信未送达</strong>。飞书（用户身份）00:39:49 发出，<code>message_id om_x100b7db4039a1ca0b172c7c191164b9</code>，内容为本篇状态、分级计数、模型与 Token 估算、线上链接；企业微信机器人返回 <code>850003 authorization expired</code>（「消息」使用权限已过期），需机器人创建者到企业微信「工作台 - 智能机器人」重新授权，本轮<strong>没有可用的企业微信会话</strong>可发。因生成与发布状态均为成功，按「失败才加邮箱」的约定<strong>未触发邮件回退</strong>。12:08 午间复核后的通知按同一通道重发，结果记录在运行日志，不重复写进正文；企业微信侧仍是 <code>850003</code>，授权完成后重跑通知即可，正文不受影响。</p>
