---
title: "资讯雷达 2026-12-20（午间更新）｜178 个官网被 Optimizely 投毒、IIS 9.8 已遭大规模利用、澳洲攻击潮、Booking 证件泄露"
author: OxYGC
date: 2026-12-20 12:00:00 +0800
permalink: /posts/info-radar-2026-12-20/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 安全漏洞, Optimizely, 供应链攻击, IIS, CVE2026142748, Booking, Shelly, RetroGamer, 澳大利亚, Mitel, LXD, Epic限免, 币圈]
description: "2026-12-20 午间更新：第二次取数 203 条、去重 199 条。国安部披露 Optimizely 供应链投毒波及 BBC、CNN、汇丰、Zoom、宜家等 178 个官网；微软 IIS CVE-2026-142748（9.8）补丁已发但仍被大规模利用，约 80 家美联邦机构成目标；澳大利亚内政部、Woolworths、Aldi 连续中招；Booking.com 第三方身份核验服务商泄露证件资料。凌晨首发的 MiCollab 八个在野利用漏洞与 LXD 九个 9.9 保留在下方。"
---

本篇是 2026-12-20 的**当日唯一一份**，按「一天一份、在原文件内更新」的规则在 **12:00** 做了第二次取数：凌晨首发（00:03–00:08）13 个来源 11 正常 / 2 异常，取回 **419 条**、去重 **411 条**；午间补采（12:00–12:05）13 个来源 9 正常 / 1 无新增 / 3 异常，取回 **203 条**、去重 **199 条**。两轮合计分级 **🔥 5 / ⭐ 13 / 👀 19**。

午间这一轮的标题换了主角：凌晨还是「某个产品自己出了漏洞」，到中午变成了「**一整条共享的第三方管道被人接管**」——Optimizely 的一处配置越权，让 BBC、CNN、汇丰、Zoom、宜家等 **178 个官网**同时向访客下发恶意脚本；微软 IIS 的 9.8 补丁发了十二天，仍有约 **80 家美国联邦机构**被同一漏洞打进来。这类攻击里，受害者什么都不用做错。

个人今天只有一个必须做的动作：**在名单里的站点（汇丰、宜家、Zoom、BBC、CNN 等）暂时不要输入银行卡号与登录凭据**；近 24 小时在这些站点付过款的，去翻一遍卡账单。

## 午间更新（12:00 取数）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">午间行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:15%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>178 站被投毒（Optimizely）</strong></td>
<td style="padding:9px 8px 9px 0;">在受影响站点别输卡号 / 密码；查近 24 小时卡账单；浏览器与系统升到最新</td>
<td style="padding:9px 8px 9px 0;">国安部通报 / IT之家</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>IIS CVE-2026-142748（9.8）</strong></td>
<td style="padding:9px 8px 9px 0;">确认 IIS 已装 12-08 的 12 月补丁；对公网开 80/443 的 IIS 优先处理，单次请求即可 RCE</td>
<td style="padding:9px 8px 9px 0;">NVD / 微软</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Shelly Cloud 用户</strong></td>
<td style="padding:9px 8px 9px 0;">在官方 App 内改密并开 2FA，重新绑定 Alexa / Google Home / SmartThings；别点邮件里的改密链接</td>
<td style="padding:9px 8px 9px 0;">Shelly 安全通报</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Booking.com / Retro Gamer 用户</strong></td>
<td style="padding:9px 8px 9px 0;">防「订单异常 / 退款 / 工单回复」钓鱼；支付平台开 2FA；同密码的其它站点一并改</td>
<td style="padding:9px 8px 9px 0;">Booking 通知 / Retro Gamer 通报</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-21 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《1000xRESIST》</strong></td>
<td style="padding:9px 8px 9px 0;">仍可 0 元领取，接口给的结束时间是 12-21 00:00（北京时间）；同一时刻起换成 Mystery Game 5</td>
<td style="padding:9px 8px 9px 0;">Epic 接口 / 商店页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Steam 这一轮**没有更新**：<code>store.steampowered.com</code> 的 https 与 http 两个入口都失败（TLS EOF / 502 forwarding error），价格沿用凌晨读数，见下方凌晨段。</p>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;" open>
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">178 个官网同时「中毒」：Optimizely 配置被越权，恶意脚本走官方 CDN 下发 ｜ <span style="color:#c0392b;">服务器没被攻破</span> ｜ <span style="color:#6b7280;">当天载荷改写 26 次</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>国家安全部 12-20 披露：攻击者利用网站优化平台 <strong>Optimizely</strong> 的漏洞，向 <strong>BBC、CNN、汇丰银行、Zoom、宜家等 178 个机构的官网</strong>注入恶意代码（IT之家 12-20 10:33 转述）。覆盖金融、科技、零售、传媒、航空、医疗等行业，访客遍布全球。</p>
    <p>这次最值得记住的是攻击路径：<strong>受害网站的服务器和业务代码都没被攻破</strong>。攻击者利用平台注册机制的漏洞拿到项目修改权限，把恶意脚本写进项目自定义代码字段；这些站点默认加载该平台的前端脚本，载荷经<strong>平台官方 CDN</strong> 分发，域名与证书都是可信状态——所以浏览器地址栏没有任何异常。用通报里的话说，是「一处突破、多站波及」。</p>
    <p>处置侧的信息同样重要：公开监测显示事发当日恶意载荷被<strong>改写 26 次</strong>，先后篡改加密货币收款地址、窃取表单中的银行卡信息、新增针对移动端的攻击逻辑，并预置多条备用加载链路对抗封堵。链上记录显示攻击者钱包<strong>已收到多笔加密货币</strong>；有多少银行卡号与登录凭据流向攻击者服务器，目前仍不清楚。</p>
    <p><strong>今天怎么处置</strong>：① 名单内站点今天不要输入卡号、CVV 或登录凭据，能用官方 App 就别在网页表单里填；② 近 24 小时在这些站点付过款的，逐笔核对卡账单，发现小额试探性扣款立刻挂失换卡；③ 浏览器、系统与常用软件升到最新（另有一篇相关报道的标题提到旧版 iOS 访问即中招，本轮<strong>没有读到正文</strong>，不采信细节，但「先升级」这个动作不受影响）。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/682.htm">IT之家报道</a> ｜ 核实于 12-20 12:04（IT之家正文读取通报全文的攻击路径、改写次数与链上收款描述；<strong>未直接打开国安部原文</strong>，也<strong>未拿到 178 站完整名单</strong>，名单与逐站影响未核实）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">IIS 9.8 补丁发了十二天，约 80 家美国联邦机构仍在被打 ｜ <span style="color:#c0392b;">CVE-2026-142748</span> ｜ <span style="color:#6b7280;">单次 Web 请求即可 RCE</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>NVD 里 <strong>CVE-2026-142748</strong> 的读数是 CVSS 3.1 <strong>9.8 CRITICAL</strong>，向量 <code>AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H</code>，12-08 发布、状态 Analyzed。路透社与福克斯新闻的报道把后果写清楚了：攻击者<strong>只发一次 Web 请求</strong>就能在目标服务器上远程执行代码；微软 12-08 已发补丁，但在管理员完成更新前，攻击者已用自动化工具对全球数千台服务器发起攻击。</p>
    <p>已经确认的受害面：美国司法部一套正在淘汰的旧版紧急警报系统被入侵，系统已关闭，攻击者可能访问了含政府雇员电话号码与短信内容的数据库（司法部尚未证实个人数据泄露）；国务院一份内部备忘录显示，该部门在调查「可能与同一微软漏洞有关」的安全事件期间<strong>关闭了多个系统</strong>，发言人只确认「已装补丁并加强防护」，未确认入侵。路透社称近期约 <strong>80 个美国联邦机构</strong>成为目标，含 NASA、能源部与专利商标局。</p>
    <p>发现过程也值得记一笔：安全机构 Gambit Security 最先发现入侵，原因是攻击者使用一款名为 ARTEX 的 AI 测试工具时<strong>把日志暴露在公网</strong>——攻防两侧都在用 AI 工具，这一侧的错误把行动暴露了。</p>
    <p><strong>今天怎么处置</strong>：把你手上所有 IIS 列出来，确认装的是微软 12-08 那批 12 月补丁（不是「上个月刚打过」）；对公网提供 80/443 的实例优先，装完重启 w3wp 再验一次版本；同机上的 Windows 补丁与 IIS 模块版本一起查，别只补一半。没有 IIS 的忽略此条。</p>
    <p style="font-size:12.5px;color:#6b7280;">NVD CVE-2026-142748（9.8 / Analyzed）｜ <a href="https://www.ithome.com/1/044/648.htm">IT之家转述路透社与福克斯</a> ｜ 核实于 12-20 12:03（NVD API 读取评分、向量与发布时间；IT之家正文读取机构数量与处置描述；<strong>未读微软官方公告原文</strong>，未拿到 KB 号）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">澳大利亚「空前攻击潮」：内政部关停部分在线服务，Woolworths 线上业务瘫痪数周 ｜ <span style="color:#c0392b;">原因未明</span> ｜ <span style="color:#6b7280;">别急着归因到 IIS</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>彭博社报道，澳大利亚内政部 12-20 在官网发声明，确认遭到网络攻击，影响「少量非核心在线服务」，调查期间已<strong>暂时关闭部分在线表单和门户</strong>，但没说是哪些服务。这轮攻击潮里它是最受关注的政府机构。</p>
    <p>本月以来澳大利亚连续中招：零售巨头 <strong>Woolworths Group</strong> 的线上业务已瘫痪数周，公司预计在线购物服务要到 <strong>2027 年</strong>才能恢复；连锁超市 <strong>Aldi</strong> 在周六确认一起「安全事件」影响了当地部分应用与系统。</p>
    <p><strong>怎么读这条</strong>：目前<strong>没有任何一方把澳洲这一轮与 IIS 漏洞或 Optimizely 事件挂钩</strong>，时间上重合不等于同源。对读者的实际意义只有一条：如果你在这些平台有账户或订阅，近期收到「订单异常 / 退款 / 补偿」的邮件短信，按钓鱼处理——大规模事件后钓鱼邮件通常会跟进一到两周。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/662.htm">IT之家转述彭博社</a> ｜ 核实于 12-20 12:02（正文读取内政部声明要点与 Woolworths / Aldi 的时间线；未读内政部声明原文，未获攻击手法与归因）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">一上午三起泄露，都出在「外包与后台」：Booking 证件、Shelly 账号库、Retro Gamer 工单 ｜ <span style="color:#c0392b;">自身系统没事不等于数据没事</span> ｜ <span style="color:#6b7280;">密码哈希也在风险里</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>Booking.com（第三方身份核验服务商）</strong>：平台发安全警告，称一家负责核验用户身份的<strong>外部服务商</strong>发生泄露，未授权人员可能获取了用户<strong>身份证件资料、身份核验过程中提交的图片，以及相关审核结果</strong>。Booking 强调自身系统未被影响；但没说涉及哪类证件、泄露了证件中的哪些字段、涉事服务商是谁、影响多少人，也没说受影响的是旅客还是住宿方。前一天住宿平台 <strong>Hostelworld</strong> 也披露泄露，已有用户报告收到用真实预订信息做诱饵的 <strong>WhatsApp 钓鱼</strong>。</p>
    <p><strong>Shelly（智能家居云）</strong>：12-17 攻击者侵入部分 IT 基础设施，公司当天阻断访问，但在此之前攻击者<strong>已经拿到了 Shelly Cloud 账户数据库备份</strong>的访问权限。可能涉及邮箱地址与设备 IP；官方特别提醒<strong>较短或重复使用的密码可能被从库中还原</strong>。影响面包括 Shelly Cloud、Shelly Smart Control App 与平台云服务，新固件推送已暂停（官方称未发现固件被篡改，也未发现固件或云服务本身存在漏洞）。已处置：移除攻击者账户与工具、禁用泄露凭据、更换受影响安全密钥。要求用户改密，并<strong>重新绑定 Alexa / Google Home / SmartThings</strong>。</p>
    <p><strong>Retro Gamer（德国游戏媒体）</strong>：12-18 22:50，攻击者<strong>通过网站客服工单系统</strong>入侵服务器，拿到一个管理员账户权限，改密并植入后门；运营方推测可能借助了 AI 工具。12-19 13:45 发现，14:40 控制，重建管理员账户、关闭工单系统、删除后门文件。由于后门外传数据用 <strong>AES 加密</strong>，运营方无法确认到底被拿走什么，只知道<strong>部分用户支付信息可能泄露</strong>，密码哈希也可能在列（加盐也存在被批量爆破的风险）。</p>
    <p><strong>今天怎么处置</strong>：这三起的共同点是「你自己的系统没被打，但你的数据在别人那里」。① Shelly 用户在<strong>官方 App 内</strong>改密并开 2FA，别从邮件链接进去改；② Booking 用户不必恐慌式改密，但要按「证件 + 核验图片可能外泄」的假设防身份冒用，警惕要求补充证件照片的来电；③ 有 Retro Gamer 账户的把密码改掉，并在支付平台开 2FA；④ 三起都适用同一条：同一个密码在别处用过，就改那一处。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/655.htm">Booking / IT之家</a> ｜ <a href="https://www.ithome.com/1/044/642.htm">Shelly / IT之家</a> ｜ <a href="https://www.ithome.com/1/044/653.htm">Retro Gamer / IT之家</a> ｜ 核实于 12-20 12:03（三篇正文分别读取字段、时间线与处置建议；<strong>未读三家官方通报原文</strong>，人数与完整影响面均未公布）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">开发侧三条：会带 AI 智能体的高级开发薪资溢价 57%、Perplexity 上 Mac 编程智能体、Linux 7.5 删掉失效五年的检测 ｜ <span style="color:#c0392b;">都不需要今天动手</span> ｜ <span style="color:#6b7280;">但值得看一眼</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>薪资分化</strong>：英国《金融时报》援引 Indeed 数据——英国招聘信息中提及 AI 智能体技术的高级软件工程师岗位，年薪中位数 <strong>11 万英镑</strong>，比不提该技术的同类岗位<strong>高 57%</strong>；其他软件开发岗位英国溢价约 30%、美国最高 29%。提及 AI 智能体的岗位占比从今年 1 月的 5% 升到 11 月的<strong>逾 12.5%</strong>；但职位空缺总量仍远低于 2022 年峰值。Harrison Clarke 的统计称，美国为大型科技公司做 AI 智能体的高级开发，年薪中位数可达 <strong>55.5 万美元</strong>，略高于机器学习工程师。</p>
    <p><strong>Perplexity for Engineering（Mac）</strong>：本周上线，可从 <strong>Codex 与 Claude Code 一键导入</strong>项目配置、技能与连接器；不迁移聊天记录，导入的连接器要重新登录，之后在 Codex 里的修改也不会同步。同时加了内置浏览器、iPhone 远程看任务进度。值得注意的是 <strong>26.50.0 起</strong>新增「允许访问的文件夹」限制，<strong>默认关闭</strong>，要手动开——让智能体在自己机器上跑，这个开关比多一个功能更重要。</p>
    <p><strong>Linux 7.5 移除 BIOS 内存检测</strong>：Phoronix 报道，红帽工程师的补丁把 x86 上「检测 BIOS 是否改写物理内存前 64 KiB」的功能删掉，涉及 9 个文件、<strong>删 266 行</strong>，11-12 已合入 tip 的 x86/cleanups 分支。理由是这项检测在 <strong>Linux 5.13（2021 年年中）就已失效</strong>，五年来没人报告——内核改了预留内存的顺序，检测程序找不到可扫描区域，等于被弃用。纯清理，无安全影响。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/675.htm">薪资 / IT之家</a> ｜ <a href="https://www.ithome.com/1/044/664.htm">Perplexity / IT之家</a> ｜ <a href="https://www.ithome.com/1/044/685.htm">Linux / IT之家转述 Phoronix</a> ｜ 核实于 12-20 12:04（三篇正文读取数字与版本号；薪资为招聘平台统计口径，未独立复核样本）</p>
  </div>
</details>

## 午间观察（9）

<details>
<summary><strong>观察清单：9 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>1Password 停止在 Linux 设备上使用</strong><br><span style="color:#8a9099;font-size:12px;">HN 301 分，The Register 12-18</span></td><td style="padding:8px 8px 8px 0;">标题点多清楚：假面试导致入侵后，1Password 弃用企业 Linux 设备。但 The Register 正文在本机被反爬拦住（只返回 “Are we human?”），<strong>没读到入侵路径、影响范围与官方声明</strong>，不写细节。公司设备管理策略值得参考，个人无需动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Signal Desktop 删除聊天后仍保留联系人信息</strong><br><span style="color:#8a9099;font-size:12px;">HN 57 分，resident.ngo 实验室文章</span></td><td style="padding:8px 8px 8px 0;">属于隐私设计取舍而非漏洞，作者给的是数据库层面的观测方法；本轮没做本地复现，也没看到 Signal 官方回应。对普通用户没有当日动作，只提醒「删聊天不等于删元数据」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Zoom 自定义视频编解码的 0-day RCE</strong><br><span style="color:#8a9099;font-size:12px;">HN 24 分，mrbruh.com 技术长文</span></td><td style="padding:8px 8px 8px 0;">只有研究者的单篇利用分析，没有 Zoom 公告、CVE 编号与修复版本；热度也低。按「没有厂商确认不进重点」处理，等公告。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>OpenAI 称又攻克一道「千禧年大奖难题」</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-20 10:25</span></td><td style="padding:8px 8px 8px 0;">继「黎曼猜想」之后的第二回。只有官方说法与转述，<strong>没有论文、没有同行评审、没有可复现的证明文本</strong>；数学界尚未表态。按「厂商自述不当成果」处理。HN 上 108 分的 BSD 秩猜想论文是另一回事，两件别混。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Grok Bot 额度限制：要么收支平衡，要么用用户数据训练</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-20 09:35</span></td><td style="padding:8px 8px 8px 0;">马斯克的公开表态，属于商业策略信号；没有给出具体额度、时间表与数据条款变更。真正要看的是隐私政策怎么改，现在还没改。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>微软 365 订阅「涨价又缩水」、Office 2016 停在线视频</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-20 09:30 / 11:15</span></td><td style="padding:8px 8px 8px 0;">外媒吐槽的是定价策略，不是漏洞；Office 2016 停的是「在线视频插入」一项功能，买断版用户按既有文档操作即可。对今天没有动作，续订前比一下价即可。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>AI 编程 Agent 的「许可证之战」</strong><br><span style="color:#8a9099;font-size:12px;">HN 1754 分（MIT + NO CLAUDE）、1196 分（Opus 5.5 拒绝生物学相关代码）</span></td><td style="padding:8px 8px 8px 0;">前者是社区自发的新许可证草案，后者是个人在 Tell HN 里的描述；两边都<strong>没有厂商确认与条款原文</strong>。信号是真的——AI 使用边界正在变成许可证条款——但今天没有可执行动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>GitHub Trending 被「Skills 仓库」占了三席</strong><br><span style="color:#8a9099;font-size:12px;">12-20 12:05 抓取</span></td><td style="padding:8px 8px 8px 0;"><code>mattpocock/skills</code>（1,170 stars today）、<code>sickn33/agentic-awesome-skills</code>（宣称 3,823+ 技能）、<code>google-gemini/gemini-skills</code> 同时在榜。趋势成立，但这些仓库质量差异极大，<strong>不建议直接装进生产环境的 agent</strong>；今天只记录信号。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>阮一峰周刊第 424 期：Awesome 仓库不再 awesome</strong><br><span style="color:#8a9099;font-size:12px;">12-20 09:20 发布</span></td><td style="padding:8px 8px 8px 0;">本期主线是「清单仓库被 AI 灌水」——和上面 Trending 的 Skills 仓库是同一件事的两面。属于阅读材料，不是当日动作。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>午间币圈：指数再升到 13，仍在极度恐惧；交易所源第三轮未通</strong></summary>
<p><code>alternative.me</code> 12-20 08:00（北京时间）读数 <strong>13（Extreme Fear）</strong>，前五天依次是 <strong>12、10、8、6、5</strong>——连续第六天回升，但仍在极度恐惧区间。回升速度在放缓，和「恐慌在退、但没人敢加仓」的读数一致。</p>
<p><code>api.binance.com</code> 与 <code>api.coingecko.com</code> 这一轮仍返回 <code>000</code>，<strong>本篇依旧没有任何上币、下架、充提开关或服务降级条目</strong>——不是没消息，是没取到公告原文，按规则不写。边界照旧：不连钱包、不签名、不导私钥、不代充提；不给买卖建议与目标价。</p>
</details>

<details>
<summary><strong>午间取数：来源健康度、与凌晨的差异</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>60</td><td>正常</td><td>RSS，12-19 15:40–12-20 11:50（北京时间）；本轮主要信源</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>31</td><td>正常</td><td>Algolia front_page；头部三条均为 AI 争议帖</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>25</td><td>正常</td><td>hottest.json；与 HN 重复 4 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">nvd</td><td>0</td><td>正常</td><td>12-19 16:00–12-20 04:05 UTC <strong>零新增</strong>；12-08 的 CVE-2026-142748 按单条查询核对</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>50</td><td>正常</td><td>Atom feed；仅 Perplexity for Engineering 与 Wring 2.0 值得看，其余未入选</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>10</td><td>正常</td><td>RSS；本轮无新增安全条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>8</td><td>正常</td><td>指数 13，前值 12 / 10 / 8 / 6 / 5</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>3</td><td>正常</td><td>周刊第 424 期 12-20 09:20 发布</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>2</td><td>正常</td><td>《1000xRESIST》结束 12-20 16:00 UTC；Mystery Game 5 紧随其后</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>14</td><td>正常</td><td>今日头部 <code>google/GNM</code> 351、<code>Leonxlnx/cinetic</code> 1,319、<code>mattpocock/skills</code> 1,170</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>0</td><td style="color:#c0392b;">ERR</td><td>https <code>SSL: UNEXPECTED_EOF_WHILE_READING</code>；http 返回 <code>502 forwarding error</code>，价格沿用凌晨读数</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>同一出口 TLS 断连，连续第二轮</td></tr>
<tr><td style="padding:6px 8px 6px 0;">oss-sec</td><td>0</td><td style="color:#c0392b;">ERR</td><td>季度索引页结构未变，仍取不到本期条目；安全条目改走 NVD 单条查询</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">本轮取回 <strong>203 条</strong>、去重 <strong>199 条</strong>（HN 与 Lobsters 重复 4 条）。与凌晨相比多出的失败是 Steam（凌晨 00:06 正常、12:00 两个入口都断），v2ex 与 oss-sec 为连续失败。NVD 本轮窗口内<strong>零新增</strong>不是故障——API 返回 <code>totalResults: 0</code>，属正常空窗。</p>
<p style="font-size:13px;color:#6b7280;">口径说明：执行环境仍未挂载 <code>info-task-gc</code> 技能文件（与凌晨、与 12-19 的情况一致），因此沿用仓库既有稿件的 13 源清单与四步流程（取数 → 回原文验真 → 分级 → 存档发布）。午间只补采增量，不改写凌晨已核实的内容；两轮的分级与失败源分开记录，便于回溯。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。涉及个人财产的条目只给处置动作，不推荐任何第三方「修复工具」。</p>
</details>

## 凌晨首发：值得看（9）


今晚的主线是「已经打起来」而不是「可能被打」：Mitel 在 12-17 的公告里直接确认 **8 个 CVE 正在被利用**，其中 CVE-2026-146888 不需要账号，只要知道一个正在进行的会议号；LXD 一次修掉 **9 个 9.9**，全部指向「受限项目里的普通用户拿到宿主机 root」；IBM Netezza 则是一个 9.8 的格式化字符串。

对个人更要紧的是科乐美 Style：**最多约 224 万条注册信息**可能外泄，时间跨度从 2003 年到 12-16，包含姓名、地址、电话、邮箱和购买记录，但密码与信用卡不在其中——这类数据最适合拿去做精准钓鱼。

福利这边，Epic 的《1000xRESIST》**12-21 00:00 前** 0 元入库；Steam 冬促还在，头部折扣统一到 **2027-01-05 02:00**。

## 凌晨值得看（9）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作 / 价格</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Mitel MiCollab 10.3 HF1</strong></td>
<td style="padding:9px 8px 9px 0;">8 个 CVE 已确认在野利用；升 10.3.0.105 / MiVB SVI R2.1.0.9-06，并按 KB000129466 收紧对外接口</td>
<td style="padding:9px 8px 9px 0;">MISA-2026-0015</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>LXD 9 个 9.9</strong></td>
<td style="padding:9px 8px 9px 0;">升 6.10.4（6/candidate，snap rev 41726/41727）；4.0.18 / 5.0.14 / 5.21.12 待发布</td>
<td style="padding:9px 8px 9px 0;">Ubuntu 安全公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>IBM Netezza 9.8</strong></td>
<td style="padding:9px 8px 9px 0;">按组件升 CallHome 1.0.2.9 / NPS 与 Cyclops 11.3.1.5-IF2 / Platform 9.6.26.10.SP05；公告写明无缓解措施</td>
<td style="padding:9px 8px 9px 0;">IBM 公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>科乐美 Style 用户</strong></td>
<td style="padding:9px 8px 9px 0;">最多约 224 万条注册信息可能外泄；密码与信用卡未泄露；防「订单异常 / 退款」钓鱼，别在别处复用同一密码</td>
<td style="padding:9px 8px 9px 0;">科乐美公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-21 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《1000xRESIST》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取永久入库，窗口 12-20 00:00 至 12-21 00:00（北京时间）</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬促</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.6、星露谷 ¥28.8、RDR2 ¥69.75、2077 ¥89.4、黑神话 ¥187.6</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Budibase / llama.cpp / Agenta</strong></td>
<td style="padding:9px 8px 9px 0;">分别升 4.0.0、含 PR #34105 与 #35110 的构建、0.133.2；这些开发工具别裸奔在公网</td>
<td style="padding:9px 8px 9px 0;">GHSA / NVD</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Motrix 2.x</strong></td>
<td style="padding:9px 8px 9px 0;">升桌面端或服务端到 2.7.1；多目录部署要设 <code>MOTRIX_ALLOWED_SAVE_DIRS</code>；升不了就解除不受信设备配对</td>
<td style="padding:9px 8px 9px 0;">小众软件 / GitHub</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027 H2</td>
<td style="padding:9px 8px 9px 0;"><strong>Windows 驱动 WHCP</strong></td>
<td style="padding:9px 8px 9px 0;">面向零售的正式驱动须过 HLK + WHCP；已装驱动不会被追溯吊销，现有伙伴 2028 H1 前迁移</td>
<td style="padding:9px 8px 9px 0;">微软博客</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;margin:14px 0 8px;"><strong>Steam 在售折扣（官方接口，12-20 00:06 取；全部 <code>discount_expiration</code> 指向 2027-01-05 02:00 北京时间）</strong></p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:5px 8px 5px 0;">游戏</th><th style="padding:5px 8px 5px 0;">现价</th><th style="padding:5px 8px 5px 0;">折扣</th><th style="padding:5px 8px 5px 0;">原价</th><th style="padding:5px 8px 5px 0;">截止</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">双人成行</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥39.60</td><td style="padding:6px 8px 6px 0;">-80%</td><td style="padding:6px 8px 6px 0;">¥198.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Red Dead Redemption 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥69.75</td><td style="padding:6px 8px 6px 0;">-75%</td><td style="padding:6px 8px 6px 0;">¥279.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Overcooked! 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥24.50</td><td style="padding:6px 8px 6px 0;">-75%</td><td style="padding:6px 8px 6px 0;">¥98.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Stardew Valley</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥28.80</td><td style="padding:6px 8px 6px 0;">-40%</td><td style="padding:6px 8px 6px 0;">¥48.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">赛博朋克 2077</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥89.40</td><td style="padding:6px 8px 6px 0;">-70%</td><td style="padding:6px 8px 6px 0;">¥298.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">艾尔登法环</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥193.70</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥298.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">博德之门 3</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥174.20</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Grand Theft Auto V 增强版</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥74.50</td><td style="padding:6px 8px 6px 0;">-50%</td><td style="padding:6px 8px 6px 0;">¥149.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Sons Of The Forest</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥29.16</td><td style="padding:6px 8px 6px 0;">-73%</td><td style="padding:6px 8px 6px 0;">¥108.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr><td style="padding:6px 8px 6px 0;">黑神话：悟空</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥187.60</td><td style="padding:6px 8px 6px 0;">-30%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 2px;">表内均为中国区读数，价格按官方 <code>final_price / original_price</code> 的「分」换算；<code>discount_expiration</code> 的 epoch 统一折算为北京时间。另有双影奇境 ¥118.80（-40%）、Stardew Valley 之外的独立小品未列。<a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 中国区特惠页</a> ｜ 核实于 12-20 00:06（官方 <code>featuredcategories</code> 接口）</p>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Mitel MiCollab：8 个 CVE 已确认在野利用，其中一个不用账号 ｜ <span style="color:#c0392b;">10.3 HF1 已修</span> ｜ <span style="color:#6b7280;">会议号就是入口</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Mitel 在 <a href="https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015">MISA-2026-0015</a> 里写得很直接：已确认 <strong>8 个 CVE 存在活跃利用</strong>——CVE-2026-146888、146879、146868、146859、146857、155117、155111、155112。影响 MiCollab 10.3（10.3.0.18）及更早，以及 MiVoice Business Solution Virtual Instance 的 MiCollab Client Service 组件。</p>
    <p>最该先看的是 <strong>CVE-2026-146888</strong>：AWV（音频 / Web / 视频会议）组件参数清洗不足，<strong>未认证</strong>远程攻击者只要事先知道一个正在进行的会议号，就能在系统上下文里执行任意命令。NVD 给 CVSS 3.1 <strong>9.0</strong>，并已进 CISA KEV。同组还有 CVE-2026-155114（9.1，需要管理员权限）与 CVE-2026-155112（8.8）。</p>
    <p><strong>今天怎么处置</strong>：升 <strong>MiCollab 10.3 HF1（10.3.0.105）</strong>或更高，MiVB SVI 升 <strong>R2.1.0.9-06</strong>。HF1 附带一批「限制外部网络访问指定接口」的加固，Mitel 明确说这些加固会影响功能，但能降低暴露面；照着 <strong>KB000129466</strong> 评估后再开。升不了就先把 AWV / 管理面收到内网或 VPN 后面，并在边界日志里查会议相关路径的异常请求。</p>
    <p style="font-size:12.5px;color:#6b7280;">NVD CVE-2026-146888 / CVE-2026-155114 ｜ <a href="https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015">Mitel 公告</a> ｜ 核实于 12-20 00:07（NVD API 原始描述、CVSS 向量与 KEV 引用；Mitel 公告页面读取修复版本与在野利用清单）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">LXD 一次修 9 个 9.9：受限项目用户直接拿宿主机 root ｜ <span style="color:#c0392b;">6.10.4 已修</span> ｜ <span style="color:#6b7280;">LTS 回移还在路上</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Ubuntu 的公告说得很清楚：这一轮收到大量漏洞报告（含重复提交），优先处理了 <strong>9 个 Critical + 14 个 High</strong>，全部修在 <strong>LXD 6.10.4</strong>，snap 已进 <code>6/candidate</code>（amd64 rev 41726 / arm64 rev 41727，2026-12-18 发布）。4.0.18、5.0.14、5.21.12 三个 LTS 的回移标注为 TBA，还没落地。</p>
    <p><strong>CVE-2026-127164（9.9）</strong>：在非受限项目里有 profile 编辑权限的用户，可以往 profile 里塞 <code>security.privileged=true</code> 或 <code>raw.lxc</code> 的 pre-start hook。profile 更新会把合并后的配置推给所有使用它的实例，却只检查 profile 自己所在的项目，不跑受限项目的限制检查——于是受限项目里的实例继承了特权配置，启动后就是宿主机 root。</p>
    <p><strong>CVE-2026-153033（9.9）</strong>：迁移用的 rsync 接收端以 root 运行且带 <code>--devices</code>，不扫描收到的目录树；有建实例权限的受限用户可以在实例根文件系统里放设备节点，从容器里读写宿主机块设备。<strong>CVE-2026-153054（9.9）</strong>则是导入 / 迁移 / 刷新时的路径穿越、符号链接与竞态组合，能以 root 读写宿主机任意文件。</p>
    <p><strong>今天怎么处置</strong>：能接受 candidate 通道就 <code>sudo snap refresh lxd --channel=6/candidate</code>，确认到 6.10.4；MicroCloud 用户同步升对应 LXD。等 stable 的，先把「受限项目用户」当成不可信输入——别把 LXD 的 project 隔离当安全边界用，尤其是多租户环境。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://discourse.ubuntu.com/t/security-advisory-fixes-available-for-multiple-vulnerabilities-affecting-lxd/93377">Ubuntu 安全公告</a> ｜ 核实于 12-20 00:08（公告正文读取修复版本、snap revision 与三个 CVE 摘要；NVD API 核对 CVSS 9.9）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">IBM Netezza 9.8：无界 <code>%s</code> 格式化字符串，远程未认证可执行代码 ｜ <span style="color:#c0392b;">无缓解措施</span> ｜ <span style="color:#6b7280;">四个组件都要升</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>CVE-2026-128891，CVSS 3.1 <strong>9.8</strong>，向量 <code>AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H</code>：Netezza 的 CallHome 组件在处理外部输入时把无长度限制的 <code>%s</code> 交给格式化函数，远程攻击者可以借此读写内存并执行任意代码。</p>
    <p>受影响范围：CallHome 1.0.0.0–1.0.2.7、NPS 11.3.0.2-IF2–11.3.1.5、Cyclops 11.3.0.2-IF2–11.3.1.5、Platform 1.0.0.0–1.0.2.0 SP04。修复版本分别是 <strong>CallHome 1.0.2.9</strong>、<strong>NPS 11.3.1.5-IF2</strong>、<strong>Cyclops 11.3.1.5-IF2</strong>、<strong>Platform 9.6.26.10.SP05</strong>。</p>
    <p><strong>今天怎么处置</strong>：IBM 公告里 Workarounds 一栏写的是 <strong>None</strong>，没有配置层面的绕法，只能升级。这类设备通常在数据平台内网，但 CallHome 往往要往外连，先把「谁能访问管理面 / CallHome 端口」查清楚，再排升级窗口。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ibm.com/support/pages/node/7301484">IBM 安全公告</a> ｜ 核实于 12-20 00:08（公告页读取受影响版本、修复版本与「无缓解措施」；NVD 状态 Awaiting Analysis，评分取自 IBM CNA）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">科乐美 Style 商城被未授权访问：最多约 224 万条注册信息，跨 23 年 ｜ <span style="color:#c0392b;">密码与信用卡未泄露</span> ｜ <span style="color:#6b7280;">兑换码可能外泄</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>科乐美 12-17 公告、IT之家 12-19 23:33 报道：旗下日本在线商城「科乐美 Style」在 <strong>12-16</strong> 遭第三方未授权访问。可能外泄的注册信息覆盖 <strong>2003-07-24 至 2026-12-16</strong> 的客户记录，最多约 <strong>224 万件</strong>，字段包括姓名、出生日期、电话号码、地址、电子邮箱、购买记录（商品 ID、金额、日期）与登录 ID。</p>
    <p>两个「没泄露」要说清楚：<strong>密码不在外泄范围，信用卡信息也未泄露</strong>。另有最多约 <strong>600 万件配送信息</strong>（姓名、电话、地址）可能受影响，官方说明这是交易累计处理件数，与注册信息涉及对象可能重合。需要留意的是<strong>部分 PC 游戏与 DLC 的数字兑换码（含已售出）可能外泄</strong>。</p>
    <p><strong>今天怎么处置</strong>：密码没泄露，不必恐慌式改密；但「登录 ID + 邮箱 + 地址 + 购买记录」足够做很像样的精准钓鱼。收到自称科乐美、物流或支付平台的「订单异常 / 退款 / 补发兑换码」邮件短信，别点链接、别给验证码。如果你在别处复用了同一密码，改掉复用的那一处；买过数字兑换码的，先按官方公告核对，不要从第三方渠道补票。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/631.htm">IT之家报道</a> ｜ 核实于 12-20 00:05（IT之家正文转述科乐美 12-17 公告的时间线、字段与数量；未直接打开科乐美日文公告页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 送《1000xRESIST》，Steam 冬促头部折扣统一到 01-05 ｜ <span style="color:#c0392b;">12-21 00:00 截止</span> ｜ <span style="color:#6b7280;">不代领、不转码</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>Epic 本周免费</strong>：《1000xRESIST》当前 0 元，窗口从 <strong>12-20 00:00 到 12-21 00:00（北京时间）</strong>，在商店页点「获取」即永久入库。官方接口同时给出下一款「Mystery Game 5」从 <strong>12-21 00:00</strong> 开始，别把两个窗口记混。</p>
    <p><strong>Steam 冬促</strong>：头部 10 个条目的 <code>discount_expiration</code> 全部指向 <strong>2027-01-05 02:00</strong>，上表按官方「分」换算，未含捆绑包与区域差异。双人成行 ¥39.6、RDR2 ¥69.75、2077 ¥89.4 是这一轮的低点；黑神话 ¥187.6 比上轮再低一点。</p>
    <p><strong>边界</strong>：本站只报窗口与价格，不代领、不代注册、不转载兑换码。Epic 国区账号与支付方式请自行核对，别在第三方「代领」站登录。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/p/1000xresist-fd0537">Epic 商店页</a> ｜ <a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 特惠页</a> ｜ 核实于 12-20 00:06（Epic <code>freeGamesPromotions</code> 与 Steam <code>featuredcategories</code> 官方接口，UTC 折算北京时间）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Anthropic 开源 Rattle：给 AI 写的代码做端到端证明 ｜ <span style="color:#c0392b;">研究预览</span> ｜ <span style="color:#6b7280;">没审计、别进生产</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Anthropic 12-17 在 GitHub 开源了 <a href="https://github.com/anthropics/rattle">anthropics/rattle</a>：一门 Rust 风格、带依赖类型的语言，配套 <strong>AnTT</strong> 证明助手与 x86-64 / Linux 进程形式化模型。它的假设很直接——以后代码主要由模型写，那就让模型写的代码可以被证明检验，证明一直做到机器码。</p>
    <p>官方给出的能力：函数用 <code>requires / ensures</code> 写契约，编译器把契约变成证明义务；经过验证的 zlib 实现解压速度约为 libdeflate 的 <strong>1.5 倍</strong>；AnTT 已移植并检查 Mathlib 里 <strong>23 万条以上定理</strong>；还把一份广义黎曼猜想的证明转成 1.4GB 的证明项——不过官方明确说<strong>这份证明尚未经过同行评审</strong>。</p>
    <p>性能目标写的是 Debug 构建比 Rust 快 10 倍、增量改动到出二进制 100ms 内、运行性能对标 LLVM O3，但这些是目标不是现状。更值得看的是社区复核：HN 527 分的<a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">《Three bugs in Anthropic's verified parser》</a>指出这个「已验证」的解析器仍有 3 个 bug——<strong>“verified” 不等于 “没有 bug”</strong>，要看证明覆盖了什么。</p>
    <p><strong>今天怎么处置</strong>：只读、只做实验。官方说得很清楚：研究预览、不维护、不接受外部贡献、<strong>没有经过安全审计</strong>，不要用于生产，也不要拿去验证不可信或恶意代码。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/044/616.htm">IT之家报道</a> ｜ <a href="https://github.com/anthropics/rattle">GitHub 仓库</a> ｜ <a href="https://modulovalue.com/blog/bugs-in-a-verified-parser/">解析器 bug 分析</a> ｜ 核实于 12-20 00:07（IT之家正文与仓库 README 摘要；未本地编译，未复现 bug）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Gemini Helium 上线：$1.5 / $7.5 每百万 token，1M 上下文 ｜ <span style="color:#c0392b;">官方称输出 token 少 40%</span> ｜ <span style="color:#6b7280;">厂商自测，别照单全收</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Google 发布 <a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Gemini Helium</a>，定位高并发、低延迟、低成本：<strong>输入 $1.50 / 输出 $7.50 每百万 token</strong>，<strong>1M 上下文</strong>，当天在 Gemini API、AI Studio、Antigravity、Gemini App 与搜索 AI Mode（Pro / Ultra）铺开。</p>
    <p>官方数字：默认思考档位下智能分数追平 Hydrogen，输出 token 少 <strong>40% 以上</strong>；内部 live coding 测试里中等思考档成本降 20%–30%；Artificial Analysis Intelligence Index v5.1 上 xhigh 档 <strong>55</strong>（Hydrogen 50）；Code Arena WebDev 1,755 对 1,699；间接提示注入 15 次尝试成功率 <strong>1.3%</strong>（Hydrogen 3.7%）。</p>
    <p><strong>今天怎么处置</strong>：如果你在跑批量分类、长文档抽取或多 agent 编码，值得拿固定评测集 A/B 一次——把「每任务成本」和「一次通过率」一起记，不要只看单价。以上全部是厂商自测与内部基准，区域可用性、速率限制、数据条款要按你的账号实际确认。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/">Google 官方博客</a> ｜ 核实于 12-20 00:07（博客正文读取价格、上下文、基准与上线范围；未实测模型）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">三个「开发工具裸奔」漏洞：Budibase 9.4、llama.cpp 9.3、Agenta 9.3 ｜ <span style="color:#c0392b;">都能打到 RCE / 管理员</span> ｜ <span style="color:#6b7280;">先看有没有公网</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>Budibase（CVE-2026-152009，9.4）</strong>：4.0.0 之前，数据源插件加载器用 Node 的 <code>require()</code> 在主进程里加载上传的插件。一个有 builder 权限的已认证用户可以装插件并在服务端执行代码，默认容器里可能就是 root。修复版 4.0.0。</p>
    <p><strong>llama.cpp（CVE-2026-155920，9.3）</strong>：b12658–b13467 的 <code>ggml-rpc-server</code> 在处理 <code>GRAPH_COMPUTE</code> 时，零 stride 的 Q8_0 张量可以绕过边界检查，造成越界读写。修复提交在 PR #34105 与 #35110，升级到包含这两个提交的构建。</p>
    <p><strong>Agenta（CVE-2026-155908，9.3）</strong>：0.133.2 之前，<code>AGENTA_AUTH_KEY</code> 没设或还是默认值 <code>replace-me</code> 时，攻击者用 <code>Authorization: Access replace-me</code> 就能走管理员接口，重置密码、建账号、转组织所有权、伪造任意用户的 Secret。修复版 0.133.2。</p>
    <p><strong>今天怎么处置</strong>：这三类工具最常见的问题是「为了远程访问挂在公网 + 没上 SSO」。先扫一遍暴露面，再升级；升不了就先收到内网或加一层认证。Budibase 与 llama.cpp 的 NVD 状态仍是 Awaiting Analysis，分数来自 CNA，修复以厂商 commit / PR 为准。</p>
    <p style="font-size:12.5px;color:#6b7280;">NVD CVE-2026-152009 / CVE-2026-155920 / CVE-2026-155908 ｜ <a href="https://github.com/Budibase/budibase/security/advisories/GHSA-6wc7-w493-mw5m">Budibase GHSA</a> ｜ <a href="https://github.com/Agenta-AI/agenta/security/advisories/GHSA-8vcf-qp96-h3cw">Agenta GHSA</a> ｜ 核实于 12-20 00:08（NVD API 原始描述与参考链接；未复现）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Motrix 2.6.1 / 2.7.1 连续两次安全更新：限制外部工具写入目录 ｜ <span style="color:#c0392b;">桌面端与服务端都要升</span> ｜ <span style="color:#6b7280;">只升 CLI 没用</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>小众软件 12-19 的稿子把两次更新串起来了：Motrix 在 <strong>12-15（2.6.1）</strong>与 <strong>12-19（2.7.1）</strong>连续发了安全更新，重点都在「配对后的外部工具能干什么」：限制 CLI / AI Agent 可写入的下载目录；下载前校验文件名与保存路径，避免写到指定目录外；加强 HTTP 请求头与文件名校验；收紧插件调用 FFmpeg 时的沙箱。</p>
    <p><strong>升级姿势</strong>：要升的是<strong>接收下载任务的桌面端或服务端</strong>，只升 <code>@motrix/cli</code> 不修复问题。用 Node.js 部署服务端且需要多个下载目录的，升级后要用 <code>MOTRIX_ALLOWED_SAVE_DIRS</code> 显式列出允许目录，否则会被新限制挡住。</p>
    <p><strong>暂时升不了</strong>：官方建议解除不受信任设备的配对，或直接关闭外部客户端连接。Windows 安装包与便携版目前仍未签名，SmartScreen 会拦，属于预期行为，从官方渠道下载即可。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/motrix-2-7-1/">小众软件原文</a> ｜ 核实于 12-20 00:06（原文读取两次安全更新的版本号、限制项与升级说明；未在本机升级）</p>
  </div>
</details>

## 凌晨首发：观察（10）与币圈那一轮

<details>
<summary><strong>观察清单：10 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>微软收紧 Win11 驱动签名</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-19，微软 12-18 博客</span></td><td style="padding:8px 8px 8px 0;">2027 年下半年才执行，现有伙伴到 2028 H1 迁移，已装驱动不会被追溯吊销；对个人今天没有动作。真正的影响在驱动开发者与 OEM 的认证排期。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Anna's Archive 种子群健康看板</strong><br><span style="color:#8a9099;font-size:12px;">HN 1348 分</span></td><td style="padding:8px 8px 8px 0;">页面是个救援工具（按剩余空间筛濒危种子），数据靠 JS 异步加载，本轮没取到具体数字；没有新的执法或关停进展，不重复开条。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Wix 退款后扣住 .com 域名并称归其所有</strong><br><span style="color:#8a9099;font-size:12px;">HN 665 分 / 单帖</span></td><td style="padding:8px 8px 8px 0;">只有当事人的 HN 帖与评论区，没有 Wix 回应、没有工单原文；「退款即失去所有权」的说法无法独立核实。可行动的部分只有一条：域名注册与主机托管分开。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>「GTA VI 在 Linux 上 30 FPS 可玩」</strong><br><span style="color:#8a9099;font-size:12px;">HN 608 分</span></td><td style="padding:8px 8px 8px 0;">点进去是 PortWatch VI 的进度页，页面自己写的是 <strong>Not yet</strong>、总体进度 0%；标题与内容不一致，按标题党处理，不当作可玩证据。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CockroachDB 新版本转闭源</strong><br><span style="color:#8a9099;font-size:12px;">HN 414 分，官方博客</span></td><td style="padding:8px 8px 8px 0;">读了官方「源码保护」说明，老版本仍开源；对已在跑的部署没有当日动作，只影响选型与 fork 预期。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>GitLab.com 支持后量子 SSH 密钥</strong><br><span style="color:#8a9099;font-size:12px;">HN 212 分</span></td><td style="padding:8px 8px 8px 0;">官方博客在本机出口 TLS 断连（<code>UNEXPECTED_EOF_WHILE_READING</code>），只拿到 HN 标题，没读到支持的算法、客户端版本与默认策略，不写细节。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Magnolia：欧洲运营的免费后量子 CA</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 211 分</span></td><td style="padding:8px 8px 8px 0;">站点同样 TLS 断连；昨天就在观察里，仍没有根证书是否进信任库、审计报告与责任主体信息，不重复展开。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Kimi K3.2 Flash 曝光</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-19 09:37</span></td><td style="padding:8px 8px 8px 0;">只有 X 博主爆料与「本月发布」的转述，没有官方发布页、价格或 API 文档；保留百万上下文与视觉 / 视频能力这点也未实测。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>日本 LEVEL∞ 用「认证再生内存」做游戏 PC</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-19 08:24</span></td><td style="padding:8px 8px 8px 0;">三款机型配置与日元价都读到了（约 ¥7,459 / ¥8,911 / ¥9,326），但这是行业信号：内存涨价把翻新条推上台面。对个人没有当日动作。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>复旦「面条电池」：吃下去给体内设备供电</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-19 12:16，成果登 Science</span></td><td style="padding:8px 8px 8px 0;">只有成果发布稿，没有剂量、续航与人体试验数据；属于科学进展，不是可用产品，今天没有动作。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：只跑了恐惧贪婪指数，交易所源仍未通</strong></summary>
<p>本轮只挂了 <code>alternative.me</code> 的指数接口：<strong>12（Extreme Fear）</strong>，12-19 读数；此前四天依次是 <strong>10、8、6、5</strong>。五天连升但仍在极度恐惧区间，和昨天「恐慌在缓和、但没人敢做多」的读数一致。</p>
<p><code>api.binance.com</code> 与 <code>api.coingecko.com</code> 本轮 curl 仍返回 <code>000</code>（与昨天同一出口问题），所以<strong>本篇没有任何上币、下架、充提开关或服务降级条目</strong>——不是没有消息，是没取到公告原文，按规则不写。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。指数只是一个快照，不追第二天价格。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：13 路并发（<code>urllib</code>，UA 伪装 + 25 秒单源超时）。<strong>② 验真</strong>：安全条目全部回 NVD API 取原始描述、CVSS 向量与参考链接（详情页为前端渲染，正文以 API 为准）；Mitel 与 LXD 另读了厂商公告正文的修复版本与在野利用清单；IBM 读了公告的受影响版本、修复版本与「无缓解措施」；科乐美读 IT之家转述的公告时间线与字段；Motrix 读小众软件原文；Gemini Helium 读 Google 官方博客。<strong>③ 分级</strong>：🔥 3 / ⭐ 6 / 👀 10。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-20-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-20/">/posts/info-radar-2026-12-20/</a>；同日在原文件内更新，不新开文件。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>60</td><td>正常</td><td>RSS，12-19 07:59–23:40（北京时间）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>30</td><td>正常</td><td>Algolia front_page 接口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>25</td><td>正常</td><td>hottest.json</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">nvd</td><td>188</td><td>正常</td><td>12-18 16:00–12-19 16:00 UTC；≥9.0 有 20 条，其中 9.9 九条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>50</td><td>正常</td><td>specials 10 / top 10 / new 30，跨板块重复 8 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>30</td><td>正常</td><td>Atom feed；条目质量低，未入选</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>10</td><td>正常</td><td>RSS；Motrix 一条出自此处</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>7</td><td>正常</td><td>指数 12，前值 10 / 8 / 6 / 5</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>3</td><td>正常</td><td>周刊第 424 期</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>2</td><td>正常</td><td>《1000xRESIST》+ 下一款 Mystery Game 5</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>14</td><td>正常</td><td>改选择器后恢复；今日头部有 <code>google/GNM</code>、<code>antirez/ds4</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>SSL: UNEXPECTED_EOF_WHILE_READING</code>，与昨天同一出口问题</td></tr>
<tr><td style="padding:6px 8px 6px 0;">oss-sec</td><td>0</td><td style="color:#c0392b;">ERR</td><td>只解析到季度索引页，未取到本期条目；安全条目改从 NVD 参考链接取</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">本轮取回 <strong>419 条</strong>、去重 <strong>411 条</strong>（Steam 跨板块重复 8 条）。异常说明：<code>v2ex</code> 仍是 TLS 断连，属出口层问题；<code>oss-sec</code> 的季度索引结构没变，是正则只匹配了索引链接，按脚本问题处理。另需说明：GitLab 官方博客与 Magnolia 站点在本机出口同样 TLS 断连，这两条只做观察，不写细节。</p>
<p style="font-size:13px;color:#6b7280;">口径说明：本轮执行环境同样没有挂载 <code>info-task-gc</code> 技能文件，因此按仓库既有稿件的 13 源清单与同一套四步流程执行；源名单、分级规则与边界与 12-19 稿件保持一致，差异只在当天数据与失败源集合。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行（2026-12-20）：模型 <code>DeepSeek-V4.1-Flash</code>；同日两轮取数（00:03–00:08 / 12:00–12:05）、一次成稿、原文件内更新，未新开文章。Token 用量为会话估算（两轮合计输入约 28.4 万 / 输出约 3.1 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（Markdown 生成 → <code>_posts/2026-12-20-info-radar.md</code> 更新 → 推送 GitHub → Pages 构建）。</p>

<p style="margin:8px 0 0;font-size:12.5px;color:#6b7280;"><strong>通知状态：IM 未送达</strong>。飞书（用户身份）返回 <code>230027 user_unauthorized</code>，缺 <code>im:message.send_as_user</code> 授权，bot 身份被 strict mode 关闭；企业微信机器人「消息」「通讯录」权限均已过期（<code>850003</code>），会话列表查询即被拦截，因此也没有可用的邮箱地址做失败回退。报告本体不受影响，授权完成后重跑通知即可。授权入口：飞书 <code>lark-cli auth login --scope "im:message.send_as_user im:message"</code>；企业微信由机器人创建者前往「工作台 - 智能机器人」授权。</p>
