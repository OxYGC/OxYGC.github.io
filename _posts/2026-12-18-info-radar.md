---
title: "资讯雷达 2026-12-18（12:20 更新）｜PHP 命令注入 CVE 细节公开、ExifTool 9.8 分 RCE 打到 Immich、Keycloak 能登成管理员、Steam 冬季大促已开"
author: OxYGC
date: 2026-12-18 12:20:00 +0800
permalink: /posts/info-radar-2026-12-18/
categories: [Info, Deals, Dev]
tags: [资讯雷达, 安全漏洞, PHP, ExifTool, Immich, Keycloak, Steam, Epic限免, 币圈]
description: "2026-12-18 当日唯一一份，12:00–12:20 更新取数：14 源里 10 源正常、4 源异常，币圈 11 源本轮未覆盖，取回 95 条、去重后 90 条。三个 9 分以上的洞同一天落地：PHP 命令注入 CVE-2026-128988、ExifTool CVE-2026-151084 打到 Immich、Keycloak CVE-2026-127227 可登成域管理员；Steam 新一轮特卖已开、Epic 沙石镇时光只剩不到 12 小时；🔥 3 / ⭐ 4 / 👀 12。"
---

本篇是 2026-12-18 的**当日唯一一份**，早间 00:25 那版已被这次取数覆盖。本轮取数窗口 **12:00–12:20（北京时间）**：14 个来源里 **10 源正常、4 源异常**，币圈那 11 个源本轮没有覆盖（下面写清了为什么），合计取回 **95 条**，合并去重后 **90 条**，最后留下 **🔥 3 / ⭐ 4 / 👀 12**。

凌晨那份里的三件事已经翻篇：**Steam 冬促 02:00 已收口**，但官方的下一轮大促已经开跑；**PHP 五个分支的补丁**今天拿到了带编号的完整公告（CVE-2026-128988，Critical）；**Dirty Wrap** 一天过去仍在 HN 和 Lobsters 上挂着，没有新的补丁消息。

这半天真正该动手的是三个 9 分以上的洞：PHP 的 `escapeshellcmd()` 在 GBK/Big5 这类多字节 locale 下会把管道符放过去；ExifTool 的 JSON 元数据能 `eval` Perl 代码，**Immich 3.4.3 和 4.0.0-rc.3 已修，GitLab 前一天也紧急发过版**；Keycloak 的 broker 登录流程能让你直接登成域管理员，**不用密码也不用 MFA**。

## 值得看（7）

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">价格 / 动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>PHP 命令注入（Critical）</strong></td>
<td style="padding:9px 8px 9px 0;">升 8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1；不能升就先统一 <code>LC_CTYPE</code> 到 C 或 UTF-8</td>
<td style="padding:9px 8px 9px 0;">GHSA-8w5p-3fr7-83xp</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Immich / ExifTool RCE</strong></td>
<td style="padding:9px 8px 9px 0;">Immich 升 v3.4.3（RC 线 v4.0.0-rc.3）；ExifTool 升 13.68；开了分享上传的先断外网</td>
<td style="padding:9px 8px 9px 0;">Immich 公告</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Keycloak 认证绕过</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-127227，CVSS 9.6，可登成任意本地用户含域管理员；按 Red Hat 构建线打补丁</td>
<td style="padding:9px 8px 9px 0;">NVD / Red Hat</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>1Password 扩展</strong></td>
<td style="padding:9px 8px 9px 0;">升 8.12.50.20 以上，再关掉「在自动填充建议里显示邮箱和用户名」</td>
<td style="padding:9px 8px 9px 0;">Terra Security 原文</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-19 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic：沙石镇时光</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取永久入库，还剩不到 12 小时；下一棒是 Mystery Game 3</td>
<td style="padding:9px 8px 9px 0;">Epic 领取页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 新一轮大促</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.6、星露谷 ¥28.8、RDR2 ¥69.75、2077 ¥89.4、黑神话 ¥187.6</td>
<td style="padding:9px 8px 9px 0;">Steam 商店</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">随时</td>
<td style="padding:9px 8px 9px 0;"><strong>Dirty Wrap 内核提权</strong></td>
<td style="padding:9px 8px 9px 0;">CVE-2026-145930 仍未修，跟发行版内核更新或先禁用 <code>tls</code> 模块</td>
<td style="padding:9px 8px 9px 0;">发行版安全源</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;margin:14px 0 8px;"><strong>Steam 在售折扣（官方接口，12-18 12:06 取；原「冬促」已于 02:00 收口，本轮是接档的新一期）</strong></p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:5px 8px 5px 0;">游戏</th><th style="padding:5px 8px 5px 0;">现价</th><th style="padding:5px 8px 5px 0;">折扣</th><th style="padding:5px 8px 5px 0;">原价</th><th style="padding:5px 8px 5px 0;">截止</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">双人成行</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥39.60</td><td style="padding:6px 8px 6px 0;">-80%</td><td style="padding:6px 8px 6px 0;">¥198.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Red Dead Redemption 2</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥69.75</td><td style="padding:6px 8px 6px 0;">-75%</td><td style="padding:6px 8px 6px 0;">¥279.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">赛博朋克 2077</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥89.40</td><td style="padding:6px 8px 6px 0;">-70%</td><td style="padding:6px 8px 6px 0;">¥298.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">Stardew Valley</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥28.80</td><td style="padding:6px 8px 6px 0;">-40%</td><td style="padding:6px 8px 6px 0;">¥48.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">艾尔登法环</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥193.70</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥298.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">博德之门 3</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥174.20</td><td style="padding:6px 8px 6px 0;">-35%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
<tr><td style="padding:6px 8px 6px 0;">黑神话：悟空</td><td style="padding:6px 8px 6px 0;color:#1a7f37;font-weight:700;">¥187.60</td><td style="padding:6px 8px 6px 0;">-30%</td><td style="padding:6px 8px 6px 0;">¥268.00</td><td style="padding:6px 8px 6px 0;color:#c0392b;">01-05</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:10px 0 2px;">另有 GTA V 增强版 ¥74.50（-50%）、双影奇境 ¥118.80（-40%），同样 01-05 02:00 截止。接口读数里 10 个头部条目的 <code>discount_expiration</code> 全部指向 <code>2027-01-05 02:00</code>（北京时间，由 UTC 折算），符合一期跨年大促的窗口特征；但本轮没有打开商店页核对活动名称，标题层不要当官方口径引用。<a href="https://store.steampowered.com/specials?cc=cn&amp;l=schinese">Steam 中国区特惠页</a> ｜ 核实于 12-18 12:06（官方 <code>featuredcategories</code> 接口）</p>
</div>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">PHP CVE-2026-128988：GBK 下管道符逃逸，能直接命令注入 ｜ <span style="color:#c0392b;">Critical</span> ｜ <span style="color:#6b7280;">五个分支已修，今天升完</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>凌晨只知道「五个分支同时发补丁」，现在拿到了带编号的完整公告：<strong>GHSA-8w5p-3fr7-83xp / CVE-2026-128988</strong>，GHSA 页标注 <strong>Critical</strong>，CVSS 4.0 向量为 <code>AV:N/AC:H/AT:N/PR:N/UI:N/VC:H/VI:H/VA:H</code>。</p>
    <p>根子在 <code>php_escape_shell_cmd()</code> 用 <code>php_mblen()</code> 加进程的 <code>LC_CTYPE</code> 判断字符长度。当 locale 认得出多字节字符时，PHP 会把整段字节原样拷出去、跳过 shell 元字符检查——<code>zh_CN.gbk</code> 下 <code>0xB5 0x7C</code> 被当成一个汉字，而 <code>0x7C</code> 正是管道符，POSIX shell 按字节切词就把它当管道执行了。Windows 上反过来也会出问题：转码后的字符可能把 PHP 补的反斜杠吃掉。</p>
    <p><strong>两条真实入口</strong>：<code>mail()</code> 的第五个参数 <code>additional_parameters</code>（未设 <code>mail.force_extra_parameters</code> 时会被 <code>php_escape_shell_cmd()</code> 处理后拼进 <code>sendmail_path</code> 再 <code>popen()</code>），以及应用先把 <code>escapeshellcmd()</code> 结果拼成命令再执行。也就是说，凡是把请求参数塞进这两个地方的表单、发信、老式运维脚本，暴露面都在。</p>
    <p><strong>怎么修</strong>：升到 8.2.37 / 8.3.38 / 8.4.29 / 8.5.14 / 8.6.1。升不了就先降温：把 PHP 的 <code>LC_CTYPE</code> 和 <code>/bin/sh</code> 继承的 <code>LANG</code>/<code>LC_ALL</code> 一起锁到 C 或 UTF-8，并且别再让请求数据进 <code>mail()</code> 第五参。官方还提示：修完之后如果命令文本里被转义值前面紧贴着非 ASCII 字节（或非 ASCII 加数字），换个字符集的 shell 仍可能把它们拼成一个字，所以<strong>非 ASCII 文本和待转义值之间留一个空格</strong>。</p>
    <p>公告里写了这条代码路径是 PHP 5.2.6 为修 CVE-2008-2051 引入多字节处理时进来的——也就是说它躺了 18 年。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp">GitHub 安全公告</a> ｜ <a href="https://www.php.net/archive/2026.php">php.net 2026 发布存档</a> ｜ 核实于 12-18 12:11（GHSA 页全文，含受影响/修复版本与缓解措施）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">ExifTool CVE-2026-151084（9.8）已打到 Immich / GitLab ｜ <span style="color:#c0392b;">上传一张图就可能 RCE</span> ｜ <span style="color:#6b7280;">Immich v3.4.3 已修</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>链路是这样的：<code>Image::ExifTool</code> 13.20 到 13.67 的 Perl 版，在带 <code>Struct</code> 选项读 JSON 元数据、并在拷贝标签时会 <code>eval</code> 掉 JSON 对象里的 <code>ValueConv</code> 字符串；一张 JPEG 的 EXIF 就够塞进这段 JSON。NVD 给的是 <strong>CVSS 3.1 = 9.8 CRITICAL</strong>，13.68 修掉。</p>
    <p>落到具体产品上，<strong>Immich</strong> 在 12-16 发了 v3.4.3（RC 线 v4.0.0-rc.3）堵住这条路：它读上传图片的元数据用的就是 ExifTool，所以「往相册传一张带恶意元数据的图」= 在服务端执行任意代码，危害大小取决于容器权限。官方没在公告里点名 CVE 编号，但从修复 diff 看就是这条；<strong>GitLab 在前一天已因同一漏洞紧急发版</strong>。</p>
    <p><strong>自建 NAS 的人今天该做的</strong>：<code>IMMICH_VERSION</code> 改成 <code>v3.4.3</code> → <code>docker compose pull &amp;&amp; docker compose up -d</code>；如果有分享链接开放上传、或多人共用一个实例，先把这个入口关掉再升级。顺带把宿主机上独立的 <code>exiftool</code> 也升到 13.68——WordPress、图床、老式相册脚本都可能直接调它。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/immich-3-4-3-rce-security-update/">小众软件说明</a> ｜ NVD CVE-2026-151084（9.8，2026-12-13 发布）｜ 核实于 12-18 12:14（NVD 原始描述与 Immich 3.4.3 公告口径交叉核对）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Keycloak CVE-2026-127227（9.6）：绕过 MFA 直接登成域管理员 ｜ <span style="color:#c0392b;">无需密码</span> ｜ <span style="color:#6b7280;">按 Red Hat 构建线升级</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>NVD 原文：Keycloak 走完 identity provider broker 登录流程时，只在认证会话里记「流程已完成」，<strong>没记是谁完成的</strong>。于是一个持有合法 brokered 账号的远程攻击者，可以改会话里的 active user，绕开认证<strong>登录成任意本地用户——包括 realm 管理员——既不需要受害者密码，也不需要绕 MFA</strong>。CVSS 3.1 = 9.6 CRITICAL，12-15 发布。</p>
    <p>这意味着只要你的 Keycloak 开了「通过外部 IdP 登录」，并且攻击者能注册到那个 IdP（很多企业 IdP 允许自助注册，或能接一个自建 IdP），就等于一个管理员后门。Red Hat 侧受影响的构建线里出现了 <code>26.4.19</code> 这一条目，具体修复版本以 Red Hat 的 errata 为准。</p>
    <p><strong>临时处置顺序</strong>：先查 realm 的 Identity Providers 配置里有没有你不需要的 IdP，有就禁用；再查 admin 事件日志里有没有「broker 登录完成但用户跳变」的记录；最后再补版本。这条比补丁更急，因为利用不需要任何受害者配合。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://nvd.nist.gov/vuln/detail/cve-2026-127227">NVD 条目</a> ｜ 核实于 12-18 12:15（NVD 原始描述 + 受影响产品列表；NVD 状态仍为 Awaiting Analysis，评分取自 CNA）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">1Password 自动填充「1Leak」：靠菜单高度把姓名、邮箱、卡号猜出来 ｜ <span style="color:#c0392b;">邮箱默认设置下仍在泄露</span> ｜ <span style="color:#6b7280;">升 8.12.50.20 并关选项</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Terra Security 12-17 公开的侧信道：页面看不到 1Password 的内联菜单内容（浏览器把这层隔离住了），但能读到<strong>菜单高度</strong>。菜单会随输入过滤，于是页面往自己的输入框里逐字符塞猜测值、量一次高度，就能一位一位把「保存过的姓名、邮箱、每张卡的首尾四位」问出来——全程后台完成，输入框和菜单都藏起来，用户看不到任何异常。</p>
    <p>修复进度是分批的：<strong>8.12.48.25</strong> 修掉了卡号（改成按条目标题匹配），<strong>8.12.50.20</strong> 修掉了姓名，但<strong>邮箱在默认设置下仍然泄露</strong>——1Password 的理由是字段匹配对「找到正确条目」有帮助，一度决定接受这部分残余暴露，12-08 才改口要给邮箱/用户名加开关。所以只升级不够，还要手动关掉「在自动填充建议里显示邮箱和用户名」。</p>
    <p>顺手检查一遍：浏览器里同时装了多个密码管理器扩展的（尤其是加了 Bitwarden/Chrome 自带填充的），任意一个的内联菜单高度都可能成为同类信道，别只盯 1Password。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.terra.security/blog/1leak-1password-autofill-leak">Terra Security 原文（含 demo 页）</a> ｜ 核实于 12-18 12:16（原文含披露时间线与版本号）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">安娜的档案宣布停止运营：7200 万本电子书、2.4 亿篇论文 ｜ <span style="color:#c0392b;">12-16 告别公告</span> ｜ <span style="color:#6b7280;">别再赌它长期可用</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-16，Anna's Archive 在它目前还掌握的多个域名首页同时发了同一则公告「The end of Anna's Archive」：疑似遭到执法行动，团队已失去对服务器、数据以及<strong>大部分捐款资金</strong>的控制，无法继续运营；首页留下 PGP 公钥。规模按公告口径是 7200 万本电子书、2.4 亿篇论文、1100 TB 文件。</p>
    <p>这对做数据/训练/检索的人有实际影响：如果你有流水线依赖它的元数据快照或种子，现在就把它当成「随时消失」的上游——该归档的归档，别把唯一副本放在那里。HN 上同一条目 197 分、Lobsters 上也在热榜，说明这轮是社区共识级的关停，不是临时 502。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/the-end-of-annas-archive/">小众软件追踪（含 8 篇时间线）</a> ｜ 核实于 12-18 12:17（公告措辞与时间线；未打开首页原文核验 PGP 指纹）</p>
  </div>
</details>

## 观察（12）、币圈那一轮与方法

<details>
<summary><strong>观察清单：12 条，全部标了存疑原因</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Dirty Wrap CVE-2026-145930 仍在热榜</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 48 分 / 20 评</span></td><td style="padding:8px 8px 8px 0;">凌晨报过，本轮没有任何新补丁或新利用消息，只有讨论热度；不提级、不重复开条。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Magnolia：欧洲运营的免费后量子 CA</strong><br><span style="color:#8a9099;font-size:12px;">Lobsters 107 分 / 5 评</span></td><td style="padding:8px 8px 8px 0;">只看了 Lobsters 标题与标签（cryptography / merkle-trees）；没有打开站点核验根证书是否已进主流信任库，也没查审计。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>VirtualBox 前开发者筹划 fork</strong></td><td style="padding:8px 8px 8px 0;">仅 Lobsters 转述，原报道与 Oracle 的回应都没读；对个人今天没有可执行动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Google 搜索 30 条结果后强制登录</strong><br><span style="color:#8a9099;font-size:12px;">HN 409 分 / 233 评</span></td><td style="padding:8px 8px 8px 0;">只有一个 SEO 行业站的报道，没打开 Google 官方说明；灰度范围与地域差异未知。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阮一峰周刊 424 期：Awesome 仓库不再 awesome</strong></td><td style="padding:8px 8px 8px 0;">只读到 feed 标题与发布时间（12-18 02:43Z），正文没逐段读；适合当周末读物，不是今日动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>地平线征程 7P / BPU 黎曼</strong></td><td style="padding:8px 8px 8px 0;">IT之家单源发布稿，参数来自发布会；2027 年才推向市场，对今天无动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Mistral 5 Nano / Flash</strong><br><span style="color:#8a9099;font-size:12px;">HN 1085 分；IT之家称「55% 参数同档」</span></td><td style="padding:8px 8px 8px 0;">官方页 <code>mistral.ai/news/mistral-5/</code> 本机取不到（连接被拒），只有 HN 标题与 IT之家转述，基准分未复核。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>英伟达与云厂商谈收入分成，股价 +11.75%</strong></td><td style="padding:8px 8px 8px 0;">IT之家转述，原始消息源与交易结构未核；不给方向、不给目标价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Paradox 内部强推 AI：「拒绝使用会有后果」</strong></td><td style="padding:8px 8px 8px 0;">单源转述，没看到内部邮件原文；当作行业风向，不作事实断言。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>xAI 因 Grok 赌博建议被诉</strong></td><td style="padding:8px 8px 8px 0;">只有 IT之家一条转述，起诉书与案号都没拿到。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Typora 2.0 Beta 开放下载</strong></td><td style="padding:8px 8px 8px 0;">只在小众软件 feed 里看到标题，未确认版本号与平台覆盖；写长文的人可以自己去看。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 8（Extreme Fear）</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 官方接口</span></td><td style="padding:8px 8px 8px 0;">数字本身不是信息；前两日分别为 6、5。只作语境，不给方向、不给目标价。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：本轮 11 个源一个都没跑，所以一条都没写</strong></summary>
<p>这次没有复跑币圈组。凌晨那轮 11 个源里只有恐惧贪婪指数返回，其余逐个超时、整组在 400 秒硬超时被截断；本机复测 <code>binance</code>、<code>coingecko</code> 这类境外接口仍然是连不通，与其再烧 400 秒换一条指数，不如把这轮时间放在安全公告的核验上。</p>
<p>所以本篇<strong>没有任何上币、下架、充提开关或服务降级的条目</strong>——不是没有消息，是公告原文没取到，按规则不写。情绪只有一个快照：恐惧贪婪指数 <strong>8</strong>（Extreme Fear，12-17 读数；前两日 6、5）。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。指数 8 只说明「某一刻的情绪」，不追第二天价格。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：本轮改用 12 路并发的取数脚本（<code>urllib</code> 与 <code>curl</code> 双通道，UA 伪装 + 25 秒单源超时），覆盖 14 个来源，取回 <strong>95 条</strong>，按标题与 <code>discount_expiration</code> 去重后 <strong>90 条</strong>。<strong>② 验真</strong>：PHP 公告逐段读 GHSA 全文（受影响/修复版本、CVSS 向量、缓解措施）；ExifTool 与 Keycloak 回 NVD 取原始描述与评分；Immich 回小众软件原文取版本号与修复 diff 线索；1Password 读 Terra 原文的披露时间线；Steam 与 Epic 价格/窗口全部走官方接口。<strong>③ 分级</strong>：🔥 3 / ⭐ 4 / 👀 12。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-18-info-radar.md</code>（本次为同日更新，未新开文件），线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-18/">/posts/info-radar-2026-12-18/</a>。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>20</td><td>正常</td><td>12-18 上午稿</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>15</td><td>正常</td><td>改走 Algolia 首页接口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>15</td><td>正常</td><td>hottest.json</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>10</td><td>正常</td><td>官方接口，UTC 折算，含 1 条重复已去重</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>10</td><td>正常</td><td>RSS，Immich 与安娜档案均出自此处</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng / ruanyifeng / epic</td><td>3 / 3 / 2</td><td>正常</td><td>指数 8；周刊 424 期；Epic 含 1 个未开窗条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">nvd</td><td>2</td><td>正常</td><td>ExifTool 9.8、Keycloak 9.6</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn-firebase</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>UNEXPECTED_EOF_WHILE_READING</code>，单条 item 接口也连不通，改走 Algolia</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>同类 TLS 断连</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">github-trending</td><td>0</td><td style="color:#c0392b;">ERR</td><td>页面取到 200，但仓库卡片选择器解析 0 条，改版嫌疑</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">oss-sec</td><td>0</td><td style="color:#c0392b;">ERR</td><td>列表页 HTML 结构与旧正则不符，解析 0 条</td></tr>
<tr><td style="padding:6px 8px 6px 0;">binance / exstatus / coingecko / cgmarkets / cmc / ethblog / creleases / coindesk / theblock / panews</td><td>0</td><td style="color:#c0392b;">本轮未跑</td><td>凌晨整组超时，本机复测仍不通，主动跳过</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">连续异常说明：三条 TLS 断连集中在 <code>firebaseio.com</code> 与 <code>v2ex.com</code>，是出口层问题，不是脚本解析坏了；<code>github-trending</code> 与 <code>oss-sec</code> 属于「页面拿到了、结构对不上」，明天还这样就按新 DOM 重写选择器。另有两点口径需要说明：<strong>Mistral 官方页在本机连不通</strong>，所以那条只按转述进观察；<strong>Steam 活动名称未在商店页核对</strong>，价格与截止只对接口读数负责。</p>
<p style="font-size:13px;color:#6b7280;">发布落点：Pages 稿 <code>_posts/2026-12-18-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-18/">/posts/info-radar-2026-12-18/</a>；以 Actions 结论 + 首页 last-modified + sitemap 三件套回读为准。本篇是 2026-12-18 的<strong>当日唯一一份</strong>，同日再复跑只在本文件内更新，不新开文件。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>
