---
title: "资讯雷达 2026-12-19（午间更新版）｜Apache Pinot 三个 9.8、PHP mod_php 9.2、Redis 签名密钥轮换、Steam 两款喜加一"
author: OxYGC
date: 2026-12-19 00:20:00 +0800
last_modified_at: 2026-12-19 12:08:00 +0800
permalink: /posts/info-radar-2026-12-19/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 安全漏洞, ApachePinot, PHP, Redis, HMRC, Immich, Steam, Epic限免, 币圈]
description: "2026-12-19 当日唯一一份文件的第二次就地更新：00:05–00:20 首轮 + 11:55–12:05 午间轮，13 个来源里 10 正常 / 3 异常，午间轮取回 205 条、去重 191 条。新增 Apache Pinot 认证绕过等三个 9.8、PHP apache2handler 9.2、Redis APT 签名密钥被轮换、HMRC 850 万人数据泄露；Steam 两款限免、Epic 下架幻兽帕鲁。"
---

本篇是 2026-12-19 的**当日唯一一份**：00:05–00:20 首轮取数，11:55–12:05 午间复跑后**就地更新**，不新开文件。两轮都是 13 个来源、10 源正常 / 3 源异常；首轮取回 183 条、去重 165 条，午间轮取回 205 条、去重 191 条。分级上，凌晨是 **🔥 3 / ⭐ 5 / 👀 10**，午间**新增 🔥 2 / ⭐ 3 / 👀 4**，新增内容集中在下面的「午间更新」。

凌晨那批的线索仍然成立：三张 10.0 的安全单（Mitel MiCollab 未授权 RCE、Perfex CRM 反序列化、SpamAssassin spamd 可被打瘫），加上 Immich 直接跳到 **4.0**、图库扫描改用 Rust 重写。午间这一轮又压上来三张 9.8（Apache Pinot）和一张 9.2（PHP mod_php），性质比凌晨那批更偏「中间件存量部署」。

## 午间更新（12:05）

<p>这一轮复跑同一批来源：<code>ithome</code> 40 / <code>hn</code> 30 / <code>lobsters</code> 25 / <code>nvd</code> 30（其中 ≥9.0 有 22 条）/ <code>steam</code> 35 / <code>producthunt</code> 25 / <code>appinn</code> 10 / <code>fng</code> 5 / <code>ruanyifeng</code> 3 / <code>epic</code> 2，合计 <strong>205 条</strong>、去重 <strong>191 条</strong>；<code>v2ex</code>、<code>github-trending</code>、<code>oss-sec</code> 仍是 0 条，原因与凌晨一致。凌晨那 7 张长卡保留不动，下面是本轮新增。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">午间新增行动清单</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>PHP apache2handler 9.2</strong></td>
<td style="padding:9px 8px 9px 0;">升 8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1；PHP-FPM 与 PHP-CGI 不受影响</td>
<td style="padding:9px 8px 9px 0;">PHP 安全公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Apache Pinot 三个 9.8</strong></td>
<td style="padding:9px 8px 9px 0;">升 1.6.1；升级不会轮换旧管理员密码，controller / broker / server 三条记录要手工改</td>
<td style="padding:9px 8px 9px 0;">Apache Pinot 公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Redis APT 签名密钥</strong></td>
<td style="padding:9px 8px 9px 0;">删旧 key 装新 key；<code>NO_PUBKEY</code> 是旧 key 失效，不是镜像坏了</td>
<td style="padding:9px 8px 9px 0;">Redis 安装文档</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-21 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 喜加一 ×2</strong></td>
<td style="padding:9px 8px 9px 0;">《Vampire Party》国区 0 元（原价 ¥6）；《The Holiday Express》DLC 免本体</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">现在</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic 下架《幻兽帕鲁》</strong></td>
<td style="padding:9px 8px 9px 0;">已购用户退款并保留游戏；页面显示「即将推出」，别在第三方站补票</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">持续</td>
<td style="padding:9px 8px 9px 0;"><strong>HMRC 850 万人数据泄露</strong></td>
<td style="padding:9px 8px 9px 0;">对个人没有补救动作；收到自称英国税务署的电话 / 短信 / 邮件一律不点不回复</td>
<td style="padding:9px 8px 9px 0;">ICO 谴责函</td></tr>
</tbody></table>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Apache Pinot 一次三个 9.8：认证绕过、固定初始密码、Protobuf 反序列化 ｜ <span style="color:#c0392b;">1.6.1 已修</span> ｜ <span style="color:#6b7280;">升级不换旧密码</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>三条都是 9.8，指向同一批 1.6.0 及以前的部署：</p>
    <p><strong>① CVE-2026-136456（1.0.0–1.6.0）</strong>：broker 启用 ZooKeeper Basic Auth 时，broker 管理接口存在认证绕过。能摸到该接口的调用方不需要 Pinot 凭据，就能读实例标签等运行元数据，还能改 broker 的运行日志级别。</p>
    <p><strong>② CVE-2026-138351（0.11.0–1.6.0）</strong>：控制器在空用户库初始化时使用<strong>固定 bootstrap 密码</strong>（当操作员没写 <code>access.control.init.password</code>），controller / broker / server 三个管理员记录同一口令。能访问任一未改密记录的人直接拿到管理员权限。</p>
    <p><strong>③ CVE-2026-138352（1.2.0–1.6.0）</strong>：Protobuf codegen 解码器允许实时表配置从<strong>不可信方可写的位置</strong>选 JAR，表初始化时以 Pinot Server 的 OS 权限执行代码。如果 Controller 管理 API 可达且允许匿名写表 / 段，远程无凭据也能打。</p>
    <p>同批还有 9.1 的 <strong>CVE-2026-148701</strong>（0.10.0–1.6.0，部分单阶段 server gRPC 查询可绕过 broker 策略直接调 Groovy）以及 9.1/9.2 若干。修复版统一是 <strong>1.6.1</strong>（2026-12-16 发布）。</p>
    <p><strong>两个坑</strong>：升级<strong>不会</strong>轮换已经存在的管理员密码，得手工改三条记录；用 Protobuf codegen 的，要先在每个消费 Server 上配 <code>pinot.protobuf.codegen.decoder.allowed.jar.locations</code>（只放可信管理员可写的目录），这个属性在 1.6.0 上不生效。升不了就先把 Controller 管理面收到内网并强制认证，禁掉匿名表 / 段写入。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://lists.apache.org/thread/mtnd0bzpq2r2qkfx05n6r78m59r0xgst">Apache Pinot 公告</a> ｜ <a href="https://github.com/apache/pinot/pull/20370">修复 PR #20370</a> ｜ 核实于 12-19 12:00（NVD API 原始描述 + 修复版本号；未复现）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">PHP 以 Apache 模块运行时的内存破坏（9.2）｜ <span style="color:#c0392b;">abort 的 include 把 VM 栈搞坏</span> ｜ <span style="color:#6b7280;">FPM / CGI 不受影响</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>CVE-2026-150630：PHP 作为 <strong>apache2handler</strong> 运行时，如果被 <code>virtual()</code> 或服务端包含引入的脚本因致命错误、超时，或在未开 <code>ignore_user_abort</code> 时因客户端断开而中止，<strong>外层脚本仍会继续执行</strong>。此时共享变量与 VM 栈处于非法状态，外层脚本可能读到已释放的值或越界写。能触发这种 abort 的远程攻击者可以让 worker 崩溃、泄露进程内存，或以 Apache worker 权限执行任意代码。</p>
    <p>影响版本：8.2.* &lt; 8.2.37、8.3.* &lt; 8.3.38、8.4.* &lt; 8.4.29、8.5.* &lt; 8.5.14、8.6.* &lt; 8.6.1。<strong>PHP-FPM 与 PHP-CGI 不在影响范围</strong>，这条只打还在用 mod_php 的老部署。</p>
    <p><strong>动作</strong>：先确认运行方式（<code>apachectl -M | grep php</code>，或 phpinfo 的 Server API），是 apache2handler 就按自己的分支升到对应修复版；短期升不了的，把公网暴露面先排优先级——这类漏洞的入口是「能触发 include 中止」的请求，不是所有站点都可打。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r">PHP 安全公告 GHSA-q3c8-9r63-7m6r</a> ｜ 核实于 12-19 12:00（NVD API 原始描述与版本区间；未复现）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Redis 确认 GitHub 被入侵：签名密钥已轮换，装官方源的机器会报 NO_PUBKEY ｜ <span style="color:#c0392b;">本月第三起 CI 供应链事件</span> ｜ <span style="color:#6b7280;">26 个客户库备份外泄</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Redis 12-16 确认：攻击者先拿下一个<strong>第三方测试结果服务</strong>的访问密钥，再用两名 Redis 工程师被劫持的 GitHub token，在 12-14 18:45–19:00 UTC 往至少 9 个公开仓库推了 27 个提交（1 个 <code>echo hi</code> 探针 + 26 个 secrets dump），分支推完即删。</p>
    <p>恶意 workflow 用 GitHub Actions 的 <code>toJSON(secrets)</code> 把 job 可见的全部 secret 序列化成一个字符串，涉及 AWS / EC2 凭据、GitHub App 私钥、AI API token、crates.io 发布 token，以及存放 APT 签名私钥的构建环境。Redis 12-15 在 208 个仓库禁用 Actions，12-16 18:00 UTC <strong>换掉 Open Source 签名密钥</strong>，并新发独立的 APT / RPM key（在 AWS KMS 生成，私钥不再放在 CI runner 里）。26 个入门级客户库的备份被复制，外泄 8.4MB。</p>
    <p><strong>装 <code>packages.redis.io</code> 的机器今天就要处理</strong>：从 keyring 删旧 key、按官方文档装新 key，否则下一次 <code>apt-get update</code> / <code>yum install</code> 会报 <code>NO_PUBKEY</code>——那是旧 key 失效，不是镜像坏了。Redis 说没发现被篡改的包 / 客户端 / 镜像，但结论基于日志复核，不是密码学保证，所以照轮换后的流程走。</p>
    <p><strong>CI 侧自查三条</strong>：有没有 job 用 <code>toJSON(secrets)</code> 或通配方式把 secret 整个 dump；写权限是不是按仓库 / 按 job 收敛；单个真人账号能不能推一个 workflow 就触达组织全部的 secret。同月 HashiCorp（12-05）和 bex-co/bex（12-15）是同型事件，这不是 Redis 一家的问题。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://knoxcall.com/blog/article/redis-github-breach-package-signing-key">事件时间线（含 SOCRadar / Aikido / BleepingComputer 出处）</a> ｜ 核实于 12-19 12:02（读了确认时间、轮换时间与影响面；未独立验证 Redis 官方公告页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">英国税务署 HMRC 被利用 6 年前的 WebLogic 漏洞，850 万人数据被拿走且未通知 ｜ <span style="color:#c0392b;">ICO 12-18 谴责</span> ｜ <span style="color:#6b7280;">CVE-2017-10271</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>英国信息委员会（ICO）12-18 谴责 HMRC：该机构 2023-03 就知道一台服务器上存在 Oracle WebLogic 的 <strong>CVE-2017-10271</strong>，判断「马上要迁出这个机房、风险可接受」而没有修；迁移延期后，同年攻击者利用该漏洞进入系统，HMRC 没有检测到，数据被<strong>多次</strong>取走，攻击者活动至少持续到 2023-10-25。2024-01 才由英国 NCSC 通知。</p>
    <p>被拿走的是呼叫中心记录里的姓名、地址和联系时间，涉及 <strong>850 万人</strong>，至今未逐一通知。ICO 认定这起泄露「本可避免」，HMRC 违反了数据保护法；HMRC 表示接受结论，称没有客户账户被访问、没有发现财务损失。</p>
    <p><strong>对读者的实际动作只有一条</strong>：这类事件之后会跟着「税务退款 / 账户异常」的钓鱼。HMRC 明确说不会因此联系用户，收到自称 HMRC 的电话、短信、邮件，不回复、不点链接、不给个人信息。对运维的教训更直接：<strong>「等迁移再修」在迁移延期时就是裸奔</strong>，高危洞按 14 / 30 天窗口修，别拿迁移计划当豁免。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://therecord.media/british-tax-agency-hacked-and-never-told-victims">The Record 原文（含 ICO 谴责函要点）</a> ｜ 核实于 12-19 12:03（读了时间线、CVE 编号与影响人数；未打开 ICO 原始 PDF）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 两款喜加一、2077 补进折扣表、Epic 下架《幻兽帕鲁》 ｜ <span style="color:#c0392b;">Vampire Party 到 12-21 00:00</span> ｜ <span style="color:#6b7280;">不代领、不转兑换码</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① Vampire Party</strong>（poncle，《吸血鬼幸存者》团队）：12-18 上架的 4 人 3D 派对游戏，国区原价 <strong>¥6</strong>，首发限免 48 小时，<strong>12-21 00:00（北京时间）前</strong>在商店页点「添加到账户」即可永久保留。目前仅英文界面，支持本地同屏、在线联机与 Steam 远程同乐。<a href="https://store.steampowered.com/app/5711280/Vampire_Party/?l=schinese">商店页</a></p>
    <p><strong>② Train Simulator Classic DLC《The Holiday Express》</strong>：商店页标着「需要本体」，但官方说明<strong>无需购买本体也能独立游玩</strong>，领取后直接入库。本体正在冬季特卖 -80%（¥21.6），截止 2027-01-05。<a href="https://store.steampowered.com/app/222621/The_Holiday_Express/">商店页</a></p>
    <p><strong>③ 更正凌晨那处读数</strong>：00:11 的 <code>specials</code> 只有 10 条、没有《赛博朋克 2077》；12:03 复跑时它以 <strong>¥89.4（-70%）</strong>出现在同一接口，截止仍是 2027-01-05 02:00。说明是接口分批返回，不是下架——以 12:03 读数为准，补进上面的折扣表。</p>
    <p><strong>④ Epic 下架《幻兽帕鲁》</strong>：Epic 称「自身操作失误」导致无法兑现与《堡垒之夜》的联动奖励，已把游戏从商店下架（页面显示「即将推出」）；<strong>在可购买期间买过的玩家退款并免费保留游戏</strong>，联动皮肤取消，重返时间未公布。</p>
    <p style="font-size:12.5px;color:#6b7280;">IT之家 12-19 03:30 / 03:42 / 02:36 ｜ <a href="https://www.ithome.com/1/044/411.htm">Vampire Party</a> ｜ <a href="https://www.ithome.com/1/044/413.htm">The Holiday Express</a> ｜ <a href="https://www.ithome.com/1/044/401.htm">幻兽帕鲁下架</a> ｜ Steam 官方接口复核于 12:03（价格与截止时间戳）</p>
  </div>
</details>

<details>
<summary><strong>午间只进观察的 5 条（附原因）</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Wasmtime Cranelift 整数回绕（9.8）</strong><br><span style="color:#8a9099;font-size:12px;">CVE-2026-147383 / 147386，12-17 发布</span></td><td style="padding:8px 8px 8px 0;">只在你于服务端跑<strong>不可信</strong> Wasm 时才够得上 9.8：超大函数帧让 spill slot 偏移回绕，进而内存破坏。修复在 PR #15567，crates.io 当前稳定版 51.0.2，先确认你的版本包含该提交。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>WordPress RSVPMaker ≤ 12.3.7（9.8）</strong><br><span style="color:#8a9099;font-size:12px;">CVE-2026-110683</span></td><td style="padding:8px 8px 8px 0;">缺权限校验，未登录即可改任意 option，把默认注册角色改成 administrator 再开注册就能接管站点。只在装了该插件时相关；NVD 未给明确修复版本，先停用等更新。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Gemini Helium 跑分追平 Opus 5.5</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-19 02:15，HN 636 分</span></td><td style="padding:8px 8px 8px 0;">只有转述（称成本约 1/3），没有独立评测、没有 API 价格页；分数口径不明，不当结论用。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CockroachDB 新版本转闭源</strong><br><span style="color:#8a9099;font-size:12px;">HN 260 分，官方 blog</span></td><td style="padding:8px 8px 8px 0;">读了官方「源码保护」说明，老版本仍开源；对已经在跑的部署没有当日动作，只影响选型。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>Git 准备 3.0</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 24 分</span></td><td style="padding:8px 8px 8px 0;">只有邮件列表讨论与版本号话题，没有发布日期和破坏性变更清单，现在没有可执行动作。</td></tr>
</tbody></table>
</details>

## 凌晨值得看（8）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Mitel MiCollab 未授权 RCE</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-155120 / 155121，影响 ≤ 10.3（10.3.0.18）；升厂商修复版，升不了先把 NuPoint 的 Web 入口收到内网</td>
<td style="padding:9px 8px 9px 0;">MISA-2026-0015</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Perfex CRM 反序列化</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-132058，CVSS 4.0 = 10.0；升 3.4.1（建议 3.4.2），并让所有已登录用户重新登录清 cookie</td>
<td style="padding:9px 8px 9px 0;">cert.pl 通告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>SpamAssassin spamd</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-116373（10.0），升 4.0.3；临时用防火墙只放可信 IP 到 spamd 的 SSL 端口，<code>--allowed-ips</code> 不算防护</td>
<td style="padding:9px 8px 9px 0;">Apache 公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Immich 4.0</strong></td>
<td style="padding:9px 8px 9px 0;">先备份库和照片 → <code>IMMICH_VERSION=v4</code> → 可选升 PG19 专用镜像；新增 <code>./cache:/cache</code></td>
<td style="padding:9px 8px 9px 0;">官方升级指南</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-20 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic：PlateUp!</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取永久入库，窗口 12-19 00:00 至 12-20 00:00（北京时间）</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Windows 11 12 月补丁 0x800f081f</strong></td>
<td style="padding:9px 8px 9px 0;">24H2 / 25H2 / 26H2 中招；用「系统 → 恢复 → 使用 Windows 更新修复问题」，别点「重置此电脑」</td>
<td style="padding:9px 8px 9px 0;">微软已知问题公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 跨年大促</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.6、星露谷 ¥28.8、RDR2 ¥69.75、赛博朋克 2077 ¥89.4（12:03 补入）、黑神话 ¥187.6</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-21</td>
<td style="padding:9px 8px 9px 0;"><strong>Apple 国区转区 90 天冷却</strong></td>
<td style="padding:9px 8px 9px 0;">国区转出后再转回国区要等 90 天；家庭共享组织者会连带全组</td>
<td style="padding:9px 8px 9px 0;">Apple 支持文档</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;margin:14px 0 8px;"><strong>Steam 在售折扣（官方接口，12-19 00:11 取；10 个头部条目 <code>discount_expiration</code> 全部指向 2027-01-05 02:00 北京时间）</strong></p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:5px 8px 5px 0;">游戏</th><th style="padding:5px 8px 5px 0;">现价</th><th style="padding:5px 8px 5px 0;">折扣</th><th style="padding:5px 8px 5px 0;">原价</th><th style="padding:5px 8px 5px 0;">截止</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">双人成行</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥39.60</td><td style="padding:6px 8px 6px 0;">-80%</td><td style="padding:6px 8px 6px 0;">¥198.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Red Dead Redemption 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥69.75</td><td style="padding:6px 8px 6px 0;">-75%</td><td style="padding:6px 8px 6px 0;">¥279.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Overcooked! 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥24.50</td><td style="padding:6px 8px 6px 0;">-75%</td><td style="padding:6px 8px 6px 0;">¥98.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Stardew Valley</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥28.80</td><td style="padding:6px 8px 6px 0;">-40%</td><td style="padding:6px 8px 6px 0;">¥48.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">艾尔登法环</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥193.70</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥298.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">博德之门 3</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥174.20</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr><td style="padding:6px 8px 6px 0;">黑神话：悟空</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥187.60</td><td style="padding:6px 8px 6px 0;">-30%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 2px;">另有 GTA V 增强版 ¥74.50（-50%）、Sons Of The Forest ¥29.16（-73%），同样 01-05 02:00 截止。00:11 那轮接口的 specials 只有 10 条，<strong>2077 没出现</strong>；12:03 复跑时它以 ¥89.4（-70%）回到同一接口，说明是分批返回而非下架，已按 12:03 读数补进上表。<a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 中国区特惠页</a> ｜ 核实于 12-19 12:03（官方 <code>featuredcategories</code> 接口，UTC 折算）</p>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Mitel MiCollab：NuPoint 组件未授权命令注入，两个 10.0 ｜ <span style="color:#c0392b;">不用登录就能 RCE</span> ｜ <span style="color:#6b7280;">影响 ≤ 10.3（10.3.0.18）</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>NVD 原始描述（CVE-2026-155120，CVSS 3.1 = <strong>10.0</strong>，向量 <code>AV:N/AC:L/PR:N/UI:N/S:C/C:N/I:H/A:H</code>）：MiCollab 的 NuPoint Unified Messaging（NPM）组件<strong>参数清洗不足</strong>，未认证攻击者可以在系统上下文里执行任意命令，直接拿到 RCE，影响完整性与可用性。同批的 <strong>CVE-2026-155121</strong> 是同一处代码的另一个注入点，评分同为 10.0。</p>
    <p>这是企业统一通信那一层的东西：语音信箱、传真、IVR 都挂在 NPM 上，通常和办公网在同一个 VLAN。也就是说，<strong>只要 80/443 能摸到 MiCollab 的 NPM Web 入口，就已经在攻击面里</strong>，不需要任何账号。</p>
    <p><strong>今天怎么处置</strong>：先按厂商公告 <a href="https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015">MISA-2026-0015</a> 上的修复版本升级；升不了就把 NPM 的 Web 入口收到内网或放在 VPN 后面，并在边界日志里查一遍有没有异常 POST 打到 NPM 路径。别只升 MiCollab 主程序——NPM 是独立组件，版本得单独确认。</p>
    <p style="font-size:12.5px;color:#6b7280;">NVD CVE-2026-155120 / CVE-2026-155121 ｜ 核实于 12-19 00:13（NVD API 原始描述、CVSS 向量与 <code>Received</code> 状态；详情页为前端渲染，正文取自 API）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Perfex CRM CVE-2026-132058（10.0）：「记住我」cookie 进 unserialize，未登录即 RCE ｜ <span style="color:#c0392b;">3.4.1 已修</span> ｜ <span style="color:#6b7280;">建议直接上 3.4.2</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>漏洞点在 <code>/admin/authentication/</code>：Perfex 的自动登录（remember me）cookie 在<strong>认证之前</strong>就被丢进 PHP 的 <code>unserialize()</code>，攻击者构造一个 cookie 就能触发对象注入并执行任意代码。NVD 给到 CVSS 4.0 = <strong>10.0</strong>，向量里 <code>PR:N</code>、<code>UI:N</code>——不需要账号、不需要用户点任何东西。</p>
    <p>这类 CRM 一般直接暴露在公网（客户门户、API、邮件追踪都会用到），所以「有没有被扫」不是问题，问题是<strong>什么时候被扫到</strong>。原文来自 CERT Polska 的披露，厂商在 <strong>3.4.1</strong> 修掉，<strong>3.4.2</strong> 是当前推荐版本。</p>
    <p><strong>动作</strong>：升到 3.4.2；升级后把所有会话作废（改 <code>config.php</code> 里的加密密钥或清 sessions 表），因为老的 autologin cookie 本身可能就是攻击载荷；再翻一遍 Web 日志里 <code>/admin/authentication/</code> 的异常请求。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://cert.pl/posts/2026/12/CVE-2026-132058">cert.pl 通告</a> ｜ <a href="https://perfexcrm.com/docs/classic/3.x/changelog/version-3-4-1-security-maintenance-release">3.4.1 安全维护版 changelog</a> ｜ 核实于 12-19 00:14（NVD API 原文 + 厂商 changelog 版本号；未实测利用）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">SpamAssassin spamd 开 SSL 就能被打瘫 ｜ <span style="color:#c0392b;">CVSS 4.0 = 10.0</span> ｜ <span style="color:#6b7280;">4.0.3 修，防火墙比 --allowed-ips 有用</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Apache SpamAssassin 公告口径：<strong>4.0.3 之前</strong>的 spamd 在启用 SSL 时，任何能连上 spamd 的远程攻击者只要开 SSL 连接就能造成拒绝服务。NVD 标记 <code>Awaiting Analysis</code>、评分取自 CNA，CVSS 4.0 向量 <code>AV:N/AC:L/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H</code>，也就是 10.0。</p>
    <p>公告里有一句值得抄下来：<strong>spamd 自己的 <code>--allowed-ips</code> 挡不住这个</strong>，必须在防火墙上把 spamd 的 SSL 端口限制到可信来源。很多邮件网关的部署方式是「spamd 和内网应用在同一台机器、端口对 0.0.0.0 开」，这种就是标准中招姿势。</p>
    <p><strong>动作</strong>：能升就升 4.0.3；不能升就先把 783（或你自定义的 SSL 端口）从公网和办公网段撤掉，只留 MTA 的地址；顺手确认一下 spamd 是不是还在用 <code>-A</code> 之外的方式做访问控制。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://lists.apache.org/thread.html/7o6skkx9zto3jdtofrtns0qkwd8yoq99">Apache 邮件列表公告</a> ｜ 核实于 12-19 00:15（NVD API 原始描述与缓解措施；未复现 DoS）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Immich 4.0 发布：图库扫描 Rust 重写、快 14 倍，官方云备份开放 ｜ <span style="color:#c0392b;">昨天刚修 RCE</span> ｜ <span style="color:#6b7280;">备份 → 改标签 → 拉镜像</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>GitHub 上 <code>immich-app/immich</code> 已经打了 <a href="https://github.com/immich-app/immich/releases/tag/v4.0.0">v4.0.0</a> 标签，小众软件 12-18 的稿子给了完整升级路径。距离 3.0 只有 5 个月，节奏明显在加快。</p>
    <p><strong>升级顺序（照抄官方）</strong>：备份数据库和照片 → 手机客户端先更到 3.x/4.x → <code>docker compose down</code> → <code>.env</code> 里 <code>IMMICH_VERSION=v4</code> → 可选把 database 镜像换成 <code>ghcr.io/immich-app/postgres:19-vectorchord1.5.0-upgrade</code>（官方测过 14–18 直升 19）→ 给 <code>immich-server</code> 加 <code>./cache:/cache</code> 卷 → <code>docker compose pull &amp;&amp; docker compose up -d</code>。</p>
    <p><strong>升级完别急着关终端</strong>：4.0 默认启用第二代机器学习模型，ML 服务要联网重新下载模型，这期间智能搜索是空的；数据库迁移过程中出现短暂连接错误属正常。图库扫描这块换成了 Rust 实现，官方给的数是 100 万文件快 12.9 倍、500 万文件快 14.1 倍、1000 万文件旧版跑不完新版能跑完，内存占用也降了。</p>
    <p><strong>安全这条线要接上</strong>：昨天 3.4.3 修的是 ExifTool 上传即 RCE，今天跳 4.0 等于把两条一起解决——但如果你现在还停在 3.4.3 以下，<strong>先按昨天的办法升到 3.4.3 再考虑跨大版本</strong>，别为了追新把安全补丁拖到周末。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/immich/">小众软件：Immich v4 发布</a> ｜ <a href="https://immich.app/docs/install/upgrade">官方升级指南</a> ｜ 核实于 12-19 00:16（GitHub release tag 存在性 + 文章升级步骤；未在本机实际升级）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Windows 11 12 月安全更新装不上：0x800f081f，微软建议修复安装 ｜ <span style="color:#c0392b;">10 月的预览更新埋的雷</span> ｜ <span style="color:#6b7280;">24H2 / 25H2 / 26H2</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>时间线很清楚：10-28 的预览更新 <strong>KB5127936</strong> 引入了自定义右键菜单等改动；12-08 的年度最后一次例行更新 <strong>KB5135566</strong> 在部分机器上卡到 99% 后报 <strong>0x800f081f</strong>；12-10、12-11 两次紧急修补之后仍有人装不上。12-16 微软更新已知问题公告，给出的兜底方案是<strong>用 Windows 11 自带的修复性重装</strong>。</p>
    <p>操作路径：设置 → 系统 → 恢复 → 「使用 Windows 更新修复问题」→ 立即重新安装。它会重新下载安装系统文件与组件，<strong>保留已装软件、个人文件和设置</strong>。注意同一页面下面的「重置此电脑」是另一个东西，点错就是清盘级别的麻烦。</p>
    <p>如果你本来就不及时更新，这条对你只有一条信息价值：<strong>12 月的安全更新里包含本月已披露漏洞的修复</strong>，装不上等于这个月的补丁窗口空着。受影响的是 24H2、25H2、26H2 三个版本。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/windows-11-update-error-0x800f081f/">小众软件原文</a> ｜ 核实于 12-19 00:17（原文转述微软已知问题公告的 KB 号与时间线；未直接打开微软公告页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Apple 收紧国区转区：转出中国大陆也要等 90 天 ｜ <span style="color:#c0392b;">2027-01-21 生效</span> ｜ <span style="color:#6b7280;">家庭共享全组连坐</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Apple 在 12-15 更新了账户转区支持文档：从 <strong>2027-01-21</strong> 起，把 Apple 账户从中国大陆转到其他地区后，<strong>90 天内不能转回中国大陆</strong>。此前已有的限制是「转入国区必须绑 +86 手机号」和「转入后 90 天内不得再转」。</p>
    <p>细则里有个容易忽略的对比：国区 → 美区 → 国区要等 90 天；国区 → 美区 → 日区<strong>不受这条新限制影响</strong>。家庭共享组织者受这条约束时，<strong>整组成员一起被限制</strong>。Apple 明确说支持渠道不能缩短或解除等待期。</p>
    <p>还有个常被误解的点：转区不只是换 App Store，还涉及 iCloud 数据跨境迁移——从国区转出即视为同意云上贵州把 iCloud 内容传到境外服务器并删除本地副本。如果你只是想下几个国区没上架的应用，<strong>换 App Store 账号比转区代价小得多</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/apple-account-china-region-change-90-days/">小众软件原文</a> ｜ 核实于 12-19 00:18（原文引用了 Apple 支持文档的更新日期与生效日期；未直接打开 Apple 支持页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">RackTables CVE-2026-74910（9.9）：安装器写配置不转义，未授权就能写 PHP ｜ <span style="color:#c0392b;">9.9</span> ｜ <span style="color:#6b7280;">有 commit 可核对</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>两处弱点叠加：<code>init_config()</code> 把用户提交的 MySQL/MariaDB 连接参数写进 <code>wwwroot/inc/secret.php</code>，<strong>不做转义</strong>，于是可以往配置文件里注入 PHP 代码；同时它不检查该文件是否已有内容，特定条件下能<strong>覆盖</strong>已存在的配置。NVD 描述里写的是「未认证远程代码执行」，CVSS 3.1 给到 9.9，向量 <code>PR:L</code>——描述与向量在「是否需要认证」上口径不完全一致，按更严的那条做假设。</p>
    <p>还开着安装器（<code>install.php</code>）的 RackTables 一律先删或改名，这条比升版本更快。修复提交在 <code>RackTables/racktables@a3aa825</code>，打过这个 commit 的版本即可。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/RackTables/racktables/commit/a3aa825f0689b1ac61b363024d46b217b132b83d">修复 commit</a> ｜ <a href="https://www.openwall.com/lists/oss-security/2026/12/17/11">oss-security 12-17 原文</a> ｜ 核实于 12-19 00:19（NVD API 原文 + commit 链接；未复现）</p>
  </div>
</details>

## 凌晨观察（10）、币圈那一轮与方法

<details>
<summary><strong>观察清单：10 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Own Your Phone：要求立法禁止厂商锁 bootloader</strong><br><span style="color:#8a9099;font-size:12px;">HN 1896 分 / 12-16 起挂榜</span></td><td style="padding:8px 8px 8px 0;">读了官网主张（银行与公共服务类 App 排斥非原厂系统），但没找到任何已提交的法案文本或立法进度；是倡议不是事件。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>加拿大 Bill C-22《合法访问法》通过众议院</strong><br><span style="color:#8a9099;font-size:12px;">HN 1586 分 / OpenMedia 12-09 声明</span></td><td style="padding:8px 8px 8px 0;">读了 OpenMedia 声明原文（含「保留批量监控与永久保密令」的批评），但参议院表决与御准时间未核实，对国内读者没有当日动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>NoModem：$5 的 ESP32-S3 跑 LTE，不用模组不用 SIM</strong><br><span style="color:#8a9099;font-size:12px;">HN 460 分</span></td><td style="padding:8px 8px 8px 0;">只看了仓库标题与榜单分数，没读代码也没验证合规性（这种玩法在很多地区有频谱与入网许可问题）。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Magnolia：欧洲运营的免费后量子 CA</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 181 分 / HN 449 分</span></td><td style="padding:8px 8px 8px 0;">昨天已在观察里；本轮仍只有站点首页，没查到根证书是否进主流信任库，也没审计报告。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>macOS securityd 把 System 钥匙串主密钥交给任意进程</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 27 分</span></td><td style="padding:8px 8px 8px 0;">只有一篇个人博客的分析，没有 CVE、没有 Apple 回应；「任意进程」的边界条件（是否需本地代码执行、是否需 root）没读清。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>VirtualBox 前开发者筹划 fork</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 55 分，Phoronix 源</span></td><td style="padding:8px 8px 8px 0;">昨天就在观察里，本轮没有新进展（无仓库、无发布日期）；对今天没有可执行动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Linux Mint 27「Adrien」发布</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-18 13:53</span></td><td style="padding:8px 8px 8px 0;">只有发布稿，没看 release notes 与三种桌面版本的具体差异；支持到 2031 年是唯一硬信息。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>FreeToken：RTX 4060 8GB 跑 350 亿参数</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-18 12:07，伯克利</span></td><td style="padding:8px 8px 8px 0;">转述口径（RTX 5090 83 token/s），没读论文也没看代码，量化/offload 的具体条件不明，不敢当性能结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>超微 Petascale：4U 塞 160 块 SSD、最高 20PB</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-18 14:39</span></td><td style="padding:8px 8px 8px 0;">单源发布稿，没拿到产品页与报价；对个人用户没有动作，只是行业风向。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>Anna's Archive 关停后的余波</strong><br><span style="color:#8a9099;font-size:12px;">HN「Long Live…」380 分、「The irony…」137 分 / Lobsters 37 分</span></td><td style="padding:8px 8px 8px 0;">昨天已作为值得看报过；今天两篇都是评论与悼念，没有新的执法或法律进展，不重复开条。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：本轮只跑了恐惧贪婪指数，其余源没覆盖</strong></summary>
<p>这一轮取数只挂了 <code>alternative.me</code> 的指数接口，币安、CoinGecko、CoinMarketCap 这些境外接口在本机仍然连不通（与昨天同一出口问题），所以<strong>本篇没有任何上币、下架、充提开关或服务降级的条目</strong>——不是没有消息，是没取到公告原文，按规则不写。</p>
<p>情绪快照：<strong>12（Extreme Fear）</strong>，12-19 读数；此前四天依次是 10、8、6、5。五天连升但仍在极度恐惧区间，说明「恐慌在缓和、但没人敢做多」。12:03 复跑 <code>alternative.me</code> 得到同一读数；这只是一个快照，不追第二天价格。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：两轮各 12 路并发（<code>urllib</code>，UA 伪装 + 25 秒单源超时），均覆盖 13 个来源。首轮（00:05–00:20）取回 <strong>183 条</strong>、去重 <strong>165 条</strong>；午间轮（11:55–12:05）取回 <strong>205 条</strong>、去重 <strong>191 条</strong>（Steam 三板块重复 9 条、指数无标题计 5 条）。<strong>② 验真</strong>：四个安全条目全部回 NVD API 取原始描述、CVSS 向量与参考链接（详情页是前端渲染，正文以 API 为准）；午间新增的 Pinot / PHP / Wasmtime / RSVPMaker 同样回 NVD 取原文与修复版本；Redis 与 HMRC 读了原文时间线；Immich 回 GitHub <code>v4.0.0</code> 标签与官方升级指南；Steam 与 Epic 价格/窗口全部走官方接口；Apple 与 Windows 11 两条只有小众软件转述，已在正文里标明「未直接打开官方页」。<strong>③ 分级</strong>：凌晨 🔥 3 / ⭐ 5 / 👀 10，午间新增 🔥 2 / ⭐ 3 / 👀 4。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-19-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-19/">/posts/info-radar-2026-12-19/</a>；同日在原文件内更新，不新开文件。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>30</td><td>正常</td><td>首页解析 0 条，改走 RSS</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>30</td><td>正常</td><td>Algolia front_page 接口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>25</td><td>正常</td><td>hottest.json</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>25</td><td>正常</td><td>Atom feed；条目质量低，未入选</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">nvd</td><td>20</td><td>正常</td><td>12-17 至 12-18 发布窗口，按分排序</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>35</td><td>正常</td><td>官方接口，含 9 条跨板块重复</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>10</td><td>正常</td><td>RSS，Immich / Apple / Win11 三条均出自此处</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>4</td><td>正常</td><td>指数 10，前值 8 / 6 / 5</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng / epic</td><td>3 / 1</td><td>正常</td><td>周刊 424 期；PlateUp! 窗口 12-19 00:00–12-20 00:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>SSL: UNEXPECTED_EOF_WHILE_READING</code>，与昨天同一出口问题</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>0</td><td style="color:#c0392b;">ERR</td><td>页面 200，但仓库卡片选择器解析 0 条（改版嫌疑）</td></tr>
<tr><td style="padding:6px 8px 6px 0;">oss-sec</td><td>0</td><td style="color:#c0392b;">ERR</td><td>只解析到季度索引页，未取到本期条目；RackTables 那条改从 NVD 参考链接取</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：<code>v2ex</code> 仍是 TLS 断连，属出口层问题；<code>github-trending</code> 是「页面拿到了、结构对不上」，明天还这样就按新 DOM 重写选择器；<code>oss-sec</code> 的季度索引结构没变，是我的正则只匹配了索引链接，属于脚本问题不是站点问题。另需说明：00:11 那轮 Steam specials 只有 10 条、2077 未出现，12:03 复跑时补上 ¥89.4，已在上文更正。</p>
<p style="font-size:13px;color:#6b7280;">午间轮（11:55–12:05）复跑读数：<code>ithome</code> 40 / <code>hn</code> 30 / <code>lobsters</code> 25 / <code>nvd</code> 30（≥9.0 共 22 条）/ <code>steam</code> 35（含重复 9 条）/ <code>producthunt</code> 25 / <code>appinn</code> 10 / <code>fng</code> 5 / <code>ruanyifeng</code> 3 / <code>epic</code> 2，合计 205 条、去重 191 条；<code>v2ex</code>、<code>github-trending</code>、<code>oss-sec</code> 仍为 0 条。NVD 这一轮用的是 12-17 12:00 至 12-19 12:00（UTC）的发布窗口。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：Pages 稿 <code>_posts/2026-12-19-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-19/">/posts/info-radar-2026-12-19/</a>；以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。本篇是 2026-12-19 的<strong>当日唯一一份</strong>，同日再复跑只在本文件内更新，不新开文件。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行：模型 <code>DeepSeek-V4.1-Flash</code>；Token 用量为会话估算（输入约 21.8 万 / 输出约 2.1 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：成功（Markdown 生成 → <code>_posts/</code> 就地更新 → 推送 GitHub）。发布与 IM 通知回执见同日通知。</p>
