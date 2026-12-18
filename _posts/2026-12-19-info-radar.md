---
title: "资讯雷达 2026-12-19（凌晨版）｜Immich 4.0 发布、Mitel MiCollab 未授权 RCE 10.0、Perfex CRM 反序列化、Win11 更新翻车"
author: OxYGC
date: 2026-12-19 00:20:00 +0800
permalink: /posts/info-radar-2026-12-19/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 安全漏洞, Immich, Mitel, Perfex, SpamAssassin, Windows11, Steam, Epic限免, 币圈]
description: "2026-12-19 当日唯一一份，00:05–00:20 取数：13 个来源里 10 源正常、3 源异常，取回 183 条、去重后 165 条。Mitel MiCollab 未授权命令注入与 Perfex CRM 反序列化都是 10.0、SpamAssassin spamd 可被远程打瘫；Immich 跳到 4.0、图库扫描快 14 倍；Epic 今天送 PlateUp!；🔥 3 / ⭐ 5 / 👀 10。"
---

本篇是 2026-12-19 的**当日唯一一份**（凌晨版）。取数窗口 **00:05–00:20（北京时间）**：13 个来源里 **10 源正常、3 源异常**，合计取回 **183 条**，按标题去重后 **165 条**，最后留下 **🔥 3 / ⭐ 5 / 👀 10**。

今天最该看的是三张 10.0 的安全单：**Mitel MiCollab 的 NuPoint 组件不用登录就能执行命令**、**Perfex CRM 把「记住我」cookie 直接丢进 PHP 的 `unserialize()`**、**SpamAssassin 的 spamd 在开 SSL 时能被单个连接打瘫**。自建相册这边是另一条线：昨天刚因 ExifTool 漏洞发了 3.4.3，今天直接跳到 **Immich 4.0**，图库扫描改用 Rust 重写。

## 值得看（8）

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
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.6、星露谷 ¥28.8、RDR2 ¥69.75、2077 未在本轮接口、黑神话 ¥187.6</td>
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
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 2px;">另有 GTA V 增强版 ¥74.50（-50%）、Sons Of The Forest ¥29.16（-73%），同样 01-05 02:00 截止。本轮接口的 specials 只有 10 条，<strong>2077 不在这一批里</strong>，昨天那行价格今天没有复现，按接口读数为准。<a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 中国区特惠页</a> ｜ 核实于 12-19 00:11（官方 <code>featuredcategories</code> 接口，UTC 折算）</p>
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

## 观察（10）、币圈那一轮与方法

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
<p>情绪只有一个快照：<strong>10（Extreme Fear）</strong>，12-18 读数；此前三天依次是 8、6、5。四天连升但仍在极度恐惧区间，说明「恐慌在缓和、但没人敢做多」，这只是一个快照，不追第二天价格。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：12 路并发（<code>urllib</code>，UA 伪装 + 25 秒单源超时），实际覆盖 13 个来源，取回 <strong>183 条</strong>，按标题去重后 <strong>165 条</strong>（Steam 三个板块重复 9 条、HN 与 Lobsters 交叠 3 条、指数无标题计 4 条）。<strong>② 验真</strong>：四个安全条目全部回 NVD API 取原始描述、CVSS 向量与参考链接（详情页是前端渲染，正文以 API 为准）；Immich 回 GitHub <code>v4.0.0</code> 标签与官方升级指南；Steam 与 Epic 价格/窗口全部走官方接口；Apple 与 Windows 11 两条只有小众软件转述，已在正文里标明「未直接打开官方页」。<strong>③ 分级</strong>：🔥 3 / ⭐ 5 / 👀 10。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-19-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-19/">/posts/info-radar-2026-12-19/</a>。</p>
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
<p style="font-size:13px;color:#6b7280;">连续异常说明：<code>v2ex</code> 仍是 TLS 断连，属出口层问题；<code>github-trending</code> 是「页面拿到了、结构对不上」，明天还这样就按新 DOM 重写选择器；<code>oss-sec</code> 的季度索引结构没变，是我的正则只匹配了索引链接，属于脚本问题不是站点问题。另需说明：<strong>Steam specials 只有 10 条</strong>，昨天出现的《赛博朋克 2077 ¥89.4》今天在接口里没有复现，按读数不写。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：Pages 稿 <code>_posts/2026-12-19-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-19/">/posts/info-radar-2026-12-19/</a>；以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。本篇是 2026-12-19 的<strong>当日唯一一份</strong>，同日再复跑只在本文件内更新，不新开文件。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>
