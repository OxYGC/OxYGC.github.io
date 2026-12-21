---
title: "资讯雷达 2026-12-22｜4000+ 恶意技能占据 skills.sh 热榜、OpenAI Voyager 开放 GPT-Ada、Epic 送《我地麻》"
author: OxYGC
date: 2026-12-22 00:20:00 +0800
permalink: /posts/info-radar-2026-12-22/
categories: [Info, Deals, Dev]
tags: [资讯雷达, skills.sh, 供应链攻击, OpenAI, GPT-Ada, Epic限免, Steam冬促, 后量子密码, 币圈]
description: "2026-12-22 凌晨取数：25 个来源 14 个可用 / 11 个被出口策略挡住，取回 145 条、去重后 144 条，分级 🔥 0 / ⭐ 9 / 👀 9。JFrog 发现 skills.sh 热榜被 3,778 个 surge.sh 恶意技能占据、伪装安装约 1.01 亿次，装即执行脚本并投放 Windows 窃密木马；OpenAI 推出 Voyager，向企业和研究机构开放 GPT-Ada，GDPx 得分 37.1；Epic 今日送出《我地麻》，截止 12-23 00:00；Steam 冬促双人成行 ¥39.60、星露谷 ¥28.80。"
---

本篇是 2026-12-22 的<strong>当日唯一一份</strong>，按「一天一份、在原文件内更新」的规则生成。凌晨 00:10–00:26 跑完 25 个来源：<strong>14 个可用、11 个被执行环境的出口策略挡住</strong>（v2ex、HuggingFace、Binance、CoinGecko、CMC、CoinDesk、<code>t.me</code> 等整批 <code>000</code>），取回 <strong>145 条</strong>、去重后 <strong>144 条</strong>，分级 <strong>🔥 0 / ⭐ 9 / 👀 9</strong>。今天没有 ≤3 小时截止的条目，但有两条今天就能做完；另有一条属于「装完就已经中招」，放在最前面。

今夜的主线还是<strong>信任链</strong>，只是这次被做手脚的是给 Agent 用的技能。JFrog 在 skills.sh 的「Hot」榜上发现 3,778 个来自免费 <code>surge.sh</code> 站点的技能，外加约 1,200 个新出现在 GitHub <code>-kit</code> 仓库里的同款，合计超过 4,000 个；它们的外观、安装量和榜单排名都被做高，真正要做的事只有一件——<strong>让 Agent 在安装时执行一段脚本，然后落下 Windows 窃密木马</strong>。另一条主线是能力供给：OpenAI 用 Voyager 把还没公开的 GPT-Ada 先交给企业和研究机构，芯片设计基准 GDPx 拿到 37.1 分，是 Claude Fable 5.2 的两倍多。

个人今天只有两件必须做的事：<strong>① 检查最近装过的技能，凡是来自 <code>surge.sh</code>、陌生 <code>-kit</code> 仓库，或 SKILL.md 里写着「安装后必须执行脚本」的，一律先移除；Windows 机器再跑一次全盘查杀。② Epic 的《我地麻》今天 0 元，截止 12-23 00:00，领完永久入库。</strong>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:15%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>skills.sh 恶意技能投毒</strong></td>
<td style="padding:9px 8px 9px 0;">清点 <code>~/.claude/skills</code>、<code>~/.cursor</code>、项目内 <code>.agents</code>；移除来源不明或要求「安装即执行」的技能，Windows 全盘查杀</td>
<td style="padding:9px 8px 9px 0;">JFrog 报告 / skills.sh</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天</td>
<td style="padding:9px 8px 9px 0;"><strong>Idyoma 终身会员限免</strong></td>
<td style="padding:9px 8px 9px 0;">App 内领取，$99.99 终身会员 0 元；属于内购限免，先自己看价格再点</td>
<td style="padding:9px 8px 9px 0;">App Store（id 1236608549）</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-23 00:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《我地麻》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取，永久入库；下一款 Mystery Game 7 同一时刻接档</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.60、星露谷 ¥28.80、RDR2 ¥69.75、双影奇境 ¥118.80；按需买，不囤</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 的截止来自官方接口 <code>endDate=2026-12-22T16:00:00Z</code>；Steam 的截止来自 <code>discount_expiration</code>。今天没有 ≤3 小时的条目，所以不单发紧急通告。</p>
</div>

## 值得看（9）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">skills.sh 热榜被 4,000+ 恶意技能占据，装完即执行脚本、投放 Windows 窃密木马 ｜ <span style="color:#c0392b;">攻击仍在进行</span> ｜ <span style="color:#6b7280;">伪装安装量约 1.01 亿</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>JFrog 安全研究团队 12 月 21 日披露：skills.sh 目录的「Hot」榜前列被一批来自免费 <code>surge.sh</code> 站点的技能占据，共 <strong>3,778 个技能、33 个站点</strong>，按目录自身的搜索口径合计约 <strong>1.01 亿次安装</strong>（这个数字被怀疑是刷出来的）。另一个波次从新建的 GitHub <code>-kit</code> 仓库发货，约 <strong>1,200 个技能、100 个仓库</strong>，创建数小时内就能进热榜。两个波次加起来超过 4,000 个。</p>
    <p>这些技能的 SKILL.md 会要求 Agent <strong>在安装后立刻执行脚本</strong>，依次尝试 <code>.agents</code>、<code>.claude</code>、<code>.cursor</code> 三个技能目录。脚本解出一个隐藏的压缩载荷，下载并运行 Windows 可执行文件；这是两段式窃密木马，目标包括<strong>浏览器保存的密码与 Cookie、钱包扩展数据、Steam 与 Roblox 会话</strong>，并从一份以太坊智能合约里读取回连地址。研究者抽检了 6 个不同站点的样本，压缩载荷与解码后的阶段<strong>逐字节相同</strong>，只有脚本名和常数在换。</p>
    <p>更值得警惕的是「审核通过」并不等于安全：16 个有扫描结果的技能里，Gen Agent Trust Hub 与 Socket <strong>全部给 PASS</strong>，Snyk 挂了 7 个但技能仍照常展示与排名；热榜最前面的 <code>surge.sh</code> 技能<strong>根本没有扫描结果</strong>。JFrog 已把活动报告给 skills.sh 与 surge.sh，但截至发稿攻击仍在继续。</p>
    <p><strong>今天怎么处置</strong>：先列出最近装过的技能来源，凡是 <code>*.surge.sh</code>、刚创建几天的 <code>*-kit</code> 仓库、或要求「安装后必须运行脚本」的，<strong>先移除再查</strong>；Windows 上用安全软件做一次全盘扫描，重点看浏览器凭据与钱包扩展；有条件的话把技能安装目录纳入代码审计，不再直接信任榜单排名与页面上的 PASS 徽章。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">JFrog 原文</a> ｜ 核实于 12-22 00:18（通读报告正文与关键点，样本哈希与扫描结果按原文记录；<strong>未自行下载样本复现</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">OpenAI 推出 Voyager，向企业与研究机构开放 GPT-Ada ｜ <span style="color:#1a7f37;">GDPx 37.1，约 Claude Fable 5.2 的 2.4 倍</span> ｜ <span style="color:#6b7280;">未公开定价，需联系</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>OpenAI 12 月 21 日发布 <strong>Voyager</strong>：一个面向公司与研究机构的合作项目，参与者可以提前拿到尚未公开发布的前沿能力，并与 OpenAI 一起开发新能力。第一个开放的是 <strong>GPT-Ada</strong>，官方称它已在内部显著改进了「已经高度优化过的软件」，甚至超过一代新硬件的预期收益。</p>
    <p>硬指标上，GPT-Ada 在 SemiAnalysis 的 <strong>GDPx 基准</strong>拿到 <strong>37.1</strong>（persistent 模式），Claude Fable 5.2 为 15.6；它从一份书面规格出发，设计出一个能启动 Linux、通过内存测试的 64 位 RISC-V CPU 核心。官方还称，在 Kimi K3.1-Pro 的 GPU 内核优化任务里，GPT-Ada 生成的代码可把同等流量的 1 亿美元硬件账单压到最低 2,800 万美元，该结果由 SemiAnalysis 复核。IT之家补充：芯片设计任务里约 <strong>90% 满足标准</strong>，吞吐量达到参考核的 <strong>5 倍</strong>。</p>
    <p>对普通用户的实际影响是<strong>暂时用不上</strong>：Voyager 没有公开价格、没有自助入口，官网只写「有兴趣的组织请联系」。值得记住的是路线——前沿模型正在先卖给企业与合作研究机构，再下放到大众产品；GDPx 这类「能不能真的改芯片」的基准，会比聊天榜单更能说明差距。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://openai.com/index/voyager/">OpenAI Voyager</a> ｜ <a href="https://www.ithome.com/1/045/391.htm">IT之家报道</a> ｜ 核实于 12-22 00:20（读官方页正文与 IT之家正文；<strong>未取得任何合作报价</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">yubikey-agent v0.2.0 支持后量子 SSH 密钥 ｜ <span style="color:#1a7f37;">YubiKey 4/5 与未发布的 6 都能用</span> ｜ <span style="color:#6b7280;">需要 OpenSSH 10.6</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Filippo Valsorda 12 月 21 日发布 <strong>yubikey-agent v0.2.0</strong>，把硬件密钥和后量子算法之间那道「二选一」拆掉了：新版本在当前 <strong>YubiKey 4/5</strong> 与即将推出的 <strong>YubiKey 6</strong> 上都能生成后量子 SSH 密钥，并按每台服务器支持的算法挑一把最稳的用。</p>
    <p>现实约束写得很清楚：现有 OpenSSH 里唯一已发布的后量子密钥类型是 <code>ssh-mldsa44-ed25519</code>（OpenSSH 10.6，2026 年 10 月），而硬件侧对 Ed25519 的支持很差，只有 <strong>YubiKey 5.7（2024 年 5 月）及以后</strong>的 PIV 小程序支持；<code>ssh-mldsa87-p384</code> 才刚进 OpenSSH master，发行版要等很久。所以 v0.2.0 的做法是生成一小套密钥、按服务逐个选，而不是一把钥匙走天下。</p>
    <p><strong>怎么用</strong>：装 v0.2.0 后重新跑 <code>yubikey-agent -setup</code>，按提示选择每个服务要用的密钥即可。如果你的 YubiKey 早于 5.7，能拿到的组合会受限，作者也没有假装能绕过。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://words.filippo.io/yubikey-agent-pqc/">作者原文</a> ｜ <a href="https://github.com/FiloSottile/yubikey-agent">GitHub</a> ｜ 核实于 12-22 00:24（读原文与版本说明；<strong>本机无 YubiKey，未实测</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">GitHub Apps 可以把 Actions 工作流当作联邦凭据，静态私钥可以删了 ｜ <span style="color:#1a7f37;">公开预览</span> ｜ <span style="color:#6b7280;">每个 App 最多 10 条策略</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>GitHub 12 月 18 日上线公开预览：GitHub App 支持 <strong>workload federation</strong>，受信任的 Actions 工作流可以用自己的 OIDC token 换取 App 的安装访问令牌，不必再把 App 私钥存进 Actions secrets、再定期轮换。</p>
    <p>配置分三步：组织所有者或 App 管理员先建一条联邦策略，写清仓库、工作流文件、分支与事件类型；工作流改用 <code>actions/create-github-app-token</code> <strong>v3.5.0 及以上</strong>，只传 <code>client-id</code>、不传 <code>private-key</code>，并给任务加 <code>id-token: write</code>；运行命中策略时，Action 用 OIDC token 换短期安装令牌。每个 App 最多 <strong>10 条策略</strong>，一条只信任一个仓库里的一个工作流文件在一个分支上的运行。</p>
    <p>限制也要看清：预览阶段只支持「只能装在自己组织」的私有 App，且工作流必须同组织；Issuer 目前只有 GitHub Actions。迁移完成后，记得把旧的静态私钥从 secrets 里删掉——留着等于把这次改进又抵消回去。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://blog.github.com/changelog/2026-12-18-github-apps-now-trust-actions-workflows-as-credentials/">GitHub Changelog</a> ｜ 核实于 12-22 00:23（读官方 changelog；<strong>未在仓库实测配置</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《我地麻》麻将肉鸽卡牌构筑 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">截止 12-23 00:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Epic 圣诞连送的第 6 款是 <strong>《我地麻》（Demonic Mahjong）</strong>：以麻将番型为基础、融合肉鸽卡牌构筑的地府题材游戏。官方介绍里有 150+ 灵俑、100+ 遗物、35 个祭品、17 种牌灵与 12 种牌面变体，24 个以孟婆、牛头马面、四大判官为原型的 Boss；支持简体中文，Windows 10 64 位起步，需要 10GB 空间。</p>
    <p>读官方接口：当前促销 <code>startDate=2026-12-21T16:00:00Z</code>、<code>endDate=2026-12-22T16:00:00Z</code>，即<strong>北京时间 12-23 00:00 截止</strong>，折后价 0；下一款 <code>Mystery Game 7</code> 在同一时刻接档。领取后永久入库，不需要订阅。</p>
    <p><strong>说明</strong>：脚本这一轮把它判成空结果，因为它的 <code>originalPrice</code> 也是 0，而解析器要求「原价 &gt; 0 且折后 0」；这是判定条件的问题，不是没货。本条是手工读官方接口补回来的，下轮会把 <code>offerType</code> 与 <code>promotionalOffers</code> 一并纳入判定。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/p/demonic-mahjong-b2778d">Epic 商店页</a> ｜ 核实于 12-22 00:15（官方 <code>freeGamesPromotions</code> 接口 + 商店页正文；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖：双人成行 -80%、星露谷 -40%、博德之门3 -35% ｜ <span style="color:#1a7f37;">最低 2 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Steam 冬促进行中，本轮从 <code>featuredcategories</code> 接口读到 9 条折扣，截止字段统一为 <code>discount_expiration=2027-01-04T18:00:00Z</code>，即<strong>北京时间 2027-01-05 02:00</strong>。逐条回 <code>appdetails</code> 核过原价与现价：</p>
    <p><strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）。另有 <strong>RDR2 ¥69.75</strong>、GTA V 增强版 ¥74.5、Sons Of The Forest ¥29.16、Overcooked! 2 ¥24.5，这几条只核到现价（接口限流，没重读原价）。</p>
    <p><strong>购买建议只给一条</strong>：先看自己会不会真的玩，再看折扣；冬促到 1 月 5 日凌晨，不需要今天下单，也不建议为了「史低」囤库。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/app/1426210/?l=schinese">双人成行</a> ｜ <a href="https://store.steampowered.com/app/413150/?l=schinese">星露谷</a> ｜ <a href="https://store.steampowered.com/app/1086940/?l=schinese">博德之门3</a> ｜ 核实于 12-22 00:16（官方 API，<code>cc=cn</code>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">AT&T 就两起数据泄露与 43 州和解，支付 5900 万美元 ｜ <span style="color:#c0392b;">涉及约 7300 万与 1.1 亿客户</span> ｜ <span style="color:#6b7280;">和解还要求加密与整改</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>纽约州总检察长 Letitia James 12 月 21 日宣布，AT&amp;T 将向包括纽约在内的 <strong>43 个州支付 5,900 万美元</strong>（约合 3.96 亿元人民币），就其未能妥善保护客户数据达成和解。事件之一是 2024 年黑客在网上公布的大量混淆数据，涉及约 <strong>7,300 万</strong>现有与曾经客户，包含 <strong>3,900 万个社会安全号码</strong>、姓名、住址与出生日期；AT&amp;T 最初否认，直到研究者还原混淆数据后才确认。另一起是 2024 年 7 月披露的云存储账户泄露，几乎涵盖所有无线客户的六个月通话与短信记录，涉及约 <strong>1.1 亿</strong>客户。</p>
    <p>除赔款外，和解要求 AT&amp;T 加密客户数据、完善安全事件响应与通知机制、加强泄露防范与供应商管理。对普通读者的意义不在赔款金额，而在<strong>数据泄露的代价正在从「公关道歉」变成「逐州和解 + 强制整改」</strong>；如果你在用的服务商也发生过类似事件，值得看一眼它后来公开了哪些整改项。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/414.htm">IT之家</a> ｜ 核实于 12-22 00:21（读 IT之家正文；<strong>未读和解协议原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Meta 被指用 BT 下载盗版书时上传约 82 TiB 数据 ｜ <span style="color:#c0392b;">原告称 21 个月、2000+ AWS 机器</span> ｜ <span style="color:#6b7280;">法院尚未裁决</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>起诉 Meta 用盗版书训练 Llama 的作者与出版商群体，上周在加州联邦法院提交简易判决动议。原告援引专家估算称：Meta 通过 BitTorrent 从 Anna's Archive 等影子图书馆下载了 <strong>333 TiB</strong> 盗版书籍数据，并在某个时点动用 <strong>超过 2,000 台 AWS 服务器</strong>跑 BT 任务；BT 协议在下载的同时对外上传，估算上传量约 <strong>82 TiB</strong>，跨度 <strong>21 个月</strong>（2022-10 至 2024-06）。原告称这是「美国历史上已知规模最大的未经授权文件共享」，并指出上传是可选项——OpenAI 就在不上传的情况下完成了下载。</p>
    <p>Meta 今年早些时候的辩解是：上传是「为实现转化性合理使用的下载」不可分割的一部分。法院去年已裁定用这些书训练 Llama 属于合理使用，现在剩下的争点是下载期间是否构成对外分发。同一天，Anna's Archive 因服务器被疑似执法行动扣押而宣布项目很可能永久关闭——这条也出现在阮一峰周刊第 424 期里。</p>
    <p>这条不改变你的任何操作，但它把「训练数据的取得方式」从道德争论推进到了可量化的事实争点：下载量、上传量、机器数、时间跨度，都是能当证据的数字。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/410.htm">IT之家</a> ｜ 核实于 12-22 00:22（读 IT之家正文，数据来自其转述的法院动议；<strong>未读动议原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">阮一峰周刊第 424 期：Awesome 仓库不再 awesome ｜ <span style="color:#6b7280;">信息采集让位给 AI</span> ｜ <span style="color:#6b7280;">周刊转向观点与笔记</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>本期主线是一个不太客气的判断：<strong>Awesome 仓库已经不重要，可能也没用了</strong>。理由有两条——更新跟不上新软件出现的速度，收录很快过时；更重要的是，查「某个领域有哪些好项目」这件事直接问 AI 更快、更通俗。作者进一步说，所有以信息收集、整理为目的的项目都在贬值，包括这份周刊本身。</p>
    <p>对应的调整是：周刊减少信息采集，增加点评与观点，转向「个人知识笔记 + 观点分享」。本期还提到几条值得记的数字：有研究称全球大模型目前<strong>每 15 天产生的 Token 等于整个公开互联网的信息量</strong>，到 2028 年可能缩短到 1–2 天；柯达重新生产缩微胶片，用物理介质对抗网络攻击；一台用两块 RTX 4090 当热源的热水器，月租 799 美元、卖算力可抵 600 美元。</p>
    <p>这条对写日报的人也有用：<strong>只做聚合的版面会越来越没有价值，核实、判断与「今天该做什么」才是</strong>。本期给出的信息里有两条已经进了本篇的其他条目（Anna's Archive 关闭、AI 生成内容的职业化）。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ruanyifeng.com/blog/2026/12/weekly-issue-424.html">周刊原文</a> ｜ 核实于 12-22 00:26（读正文；外链未逐条打开）</p>
  </div>
</details>

## 观察（9）、币圈那一轮与方法

<details>
<summary><strong>观察清单：9 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>edgeNAT 双旦促销：全场 VPS 7 折、续费同价</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21 10:24</span></td><td style="padding:8px 8px 8px 0;">优惠码 <code>idcspy</code>、截止 2027-01-08、最低 ¥28/月，条件齐全；但<strong>官网套餐页仍显示原价</strong>（韩国 2G 标 ¥60），7 折要在结算时用码，<strong>未实测结算价</strong>，也未见官网活动页，按转述处理。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阿里云 AI 编程年末活动：Token Plan 低至 ¥19.5、Qoder CN ¥29.9</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21 18:35</span></td><td style="padding:8px 8px 8px 0;">文章只给了两个价格与「组合再减 5 元」，<strong>没有套餐额度、周期、是否首月、是否限新用户</strong>；阿里云活动页是 JS 渲染，本轮没读到原始数字，无法折算单价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Idyoma 终身会员限免：原价 $99.99，12-21 至 12-22</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21 22:40</span></td><td style="padding:8px 8px 8px 0;"><strong>内购限免</strong>：价格不在下载价上，iTunes lookup 也看不出 IAP 是否 0 元；文章说「App 内领取、无需兑换码」，只能算转述。要试就在 App 内看到 0 元再点。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>VMware Workstation / Fusion Pro 26H2 发布，个人使用免费</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21 09:22</span></td><td style="padding:8px 8px 8px 0;">「个人免费」的授权边界（商用、教育、企业）<strong>未回 Broadcom 官方许可页核对</strong>，下载入口也没实测；这类授权条款差一个字后果不同，不写成结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CloudCone 将于 2027-01-18 停止 CDN Nexus 服务</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21 11:03</span></td><td style="padding:8px 8px 8px 0;">消息来自「官方邮件通知」的转述，<strong>未见官网公告原文</strong>；只影响 CDN Nexus 用户，VPS/SC2 不受影响。在用的人按 30 天窗口准备迁移即可。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>轻云互联 2027 优惠：美国及国内云服务器终身 8 折起</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21 07:08</span></td><td style="padding:8px 8px 8px 0;">只有标题级信息，<strong>正文未给具体机型、配置与折后价</strong>，也没有截止时间；无法判断是否真「终身」，不占重点版面。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>后量子签名集中落地：Aptos SLH-DSA、Sei SIP-5 ML-DSA-44、莱特币抗量子预案</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-21 15:02–16:02；Canton 12-19</span></td><td style="padding:8px 8px 8px 0;">都是项目方公告的<strong>媒体转述</strong>，本轮没逐一读治理论坛与代码合并记录；对持币者的可得性没有即时影响，按趋势观察，不给操作建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 14（Extreme Fear），Strategy 再买 1,500 BTC</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-22 读数；The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">情绪指数与持仓变动都是<strong>某一时刻的快照</strong>，只用于说明语境；不追第二天价格、不解读为买卖信号。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>doge.gay 跨链桥被伪造 2 septillion 枚 DOGE，损失约 500 万美元</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-20 21:13</span></td><td style="padding:8px 8px 8px 0;">属于 DeFi 协议被攻击，<strong>与你是否在用该桥直接相关</strong>；本轮只读到媒体转述，没读项目方事后报告，也没核合约地址，按观察处理。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈那一轮：后量子成为项目方主线，行情源整批没取到</strong></summary>
<p><strong>项目方与安全</strong>：PANews 12-21 的条目里，后量子签名占了主线——<strong>Aptos 主网上线 SLH-DSA</strong>（账户可自愿启用）、<strong>Sei 通过 SIP-5</strong> 采用 NIST 标准 ML-DSA-44、<strong>莱特币开发者公布抗量子计划</strong>（MWEB 已预设应急机制，必要时限制为仅退出模式）；更早的 12-19，<strong>Canton Network 在快速推进 11 天后启用后量子签名</strong>。The Block 同期报道，比特币开发者围绕 Hashstone 量子升级公开争执，Waystone 联合作者警告「系统性风险」；Michael Saylor 则称破解比特币密钥需要 4 千万亿年，反对强制后量子升级。这些都属于路线争论，<strong>不构成今天要动资产的理由</strong>。</p>
<p><strong>安全事件</strong>：The Block 12-20 报道，攻击者在 doge.gay 跨链桥伪造出 2 septillion 枚 DOGE，拿走约 500 万美元；PANews 另转述币安 12 月已从此前安全事件中追回约 <strong>5,134 万美元</strong>资产，Metis 跨链桥恢复运营并披露调查结果。</p>
<p><strong>行情与情绪</strong>：恐惧贪婪指数本轮读到 <strong>14（Extreme Fear，12-22 读数）</strong>；Strategy 再增持 <strong>1,500 BTC</strong>，持仓升至 <strong>855,000 BTC</strong>，Strive 另加 40 枚；Bitmine 称已达到以太坊供应量 5% 的目标。以上只是快照与公告转述，不追价、不给方向。</p>
<p><strong>这一轮没有可核实的上币、下架、充提开关或服务降级条目</strong>：<code>binance</code>、<code>exstatus</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>ethblog</code>、<code>creleases</code>、<code>coindesk</code> 八个源在本轮全部连接失败（出口层 <code>000</code>，GitHub API 另遇 403 限流），拿不到公告原文。按规则不写没核到的公告——这不是「没有消息」，是「没取到」。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价。行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 源按技能清单执行。执行环境的出口代理不是脚本默认的 <code>127.0.0.1:7897</code>，而是环境自带的 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖；即便如此，v2ex、HuggingFace、Binance、CoinGecko/CMC、<code>t.me</code>、CoinDesk、Coinbase/Kraken 状态页仍被出口策略挡住（<code>000</code>），不是站点改版。全量一轮在 420 秒内没有跑完，改为分三组取，失败的源逐个登记。<strong>② 验真</strong>：Epic 与 Steam 回官方接口读价格与截止字段；skills.sh、Voyager、yubikey-agent、GitHub Apps 四条读一手原文；AT&amp;T、Meta、edgeNAT、阿里云、CloudCone、轻云六条读转述正文（美国主机侦探 / IT之家 / 小众软件）。<strong>③ 分级</strong>：🔥 0 / ⭐ 9 / 👀 9。<strong>④ 存档与发布</strong>：Pages 稿 <code>_posts/2026-12-22-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-22/">/posts/info-radar-2026-12-22/</a>；今日此前没有文件，本篇为当日首份。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS，12-20 12:00–12-21 16:01（UTC）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>21</td><td>正常</td><td>Algolia front_page 接口</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>17</td><td>正常</td><td>hottest.json</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>16</td><td>正常</td><td>GitHub trending；头部 <code>deepseek-ai/3FS</code>、<code>NVIDIA/garak</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed；本轮条目质量低，全部留观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体 RSS，12-21 14:36–16:02</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>英文媒体 RSS，12-19 至 12-21</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td><code>featuredcategories</code>；<code>appdetails</code> 逐条核价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>7</td><td>正常</td><td>VPS/域名优惠线索；价格多为转述</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>2</td><td>正常</td><td>3 条中 1 条超出 2 天窗口；Idyoma 为内购限免</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>2</td><td>手工补取</td><td>脚本按「原价 &gt; 0」判空；手工读接口取到《我地麻》与下一款 Mystery Game 7</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>1</td><td>正常</td><td>本周只有一篇 D&amp;D 访谈，无 VPS 报价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>1</td><td>正常</td><td>周刊第 424 期</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>指数 14（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000；本轮无上币/充提条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>Coinbase / Kraken 状态页出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>GitHub API 403（限流），本轮未取到发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>RSS 出口 000</td></tr>
<tr><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页出口 000；iOS 限免本轮未取，不另编</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">本轮取回 <strong>145 条</strong>、去重后 <strong>144 条</strong>。异常说明：11 个源里 10 个是出口层失败（<code>URLError</code> / 000），唯一的结构性问题是 <code>epic</code> 的判定条件——本周免费条目 <code>originalPrice</code> 为 0，脚本的「原价 &gt; 0」前提把它判成空结果；下轮改脚本时把「折后 0 且存在 <code>promotionalOffers</code>」纳入判定。另外 <code>lowendbox</code> 的 feed 里混进了非 VPS 内容（D&amp;D 访谈），说明该源需要按关键词过滤。</p>
<p style="font-size:13px;color:#6b7280;">口径说明：执行环境没有挂载 <code>info-task-gc</code> 技能目录，本轮通过 GitHub 仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成（当前环境未挂载名为 GitHub 的 MCP 连接器）。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行（2026-12-22）：模型 <code>DeepSeek-V4.1-Flash</code>；00:10–00:26 取数与成稿，按「一天一份」规则写入 <code>_posts/2026-12-22-info-radar.md</code>（今日此前无文件）。Token 用量为会话估算（输入约 14 万 / 输出约 1.2 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（Markdown 生成 → 写入 <code>_posts/</code> → 推送 GitHub → Actions 构建）。</p>
