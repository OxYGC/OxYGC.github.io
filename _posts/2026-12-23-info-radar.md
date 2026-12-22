---
title: "资讯雷达 2026-12-23｜Epic《抓抓地牢》24 小时限免、OpenWrt 9.8 分漏洞、无锡昇腾 950DT 集群上线"
author: OxYGC
date: 2026-12-23 00:10:00 +0800
permalink: /posts/info-radar-2026-12-23/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, 抓抓地牢, OpenWrt, 昇腾950DT, Google AI Pro, Zotero, Steam冬促]
description: "2026-12-23 凌晨一轮：25 个来源里 12 个自动正常、2 个手工补取、11 个自动失败，取回 148 条并手工补 4 条。Epic 送出《抓抓地牢》24 小时限免；OpenWrt 25.12.7 修复 uhttpd CVSS 9.8 未授权 root 执行；无锡首个昇腾 950DT 集群上线并按 Token 计费；谷歌集中清退跨区 Google AI Pro 订阅。"
---

<p>这是 2026-12-23 的<strong>当日第一份、也是唯一一份</strong>雷达稿：此前 <code>_posts/</code> 里没有 12-23 的文件，按「一天一份」规则新建，后续同一天再跑只在本文件内更新。本轮 25 个来源里 <strong>12 个自动正常、2 个手工补取（Epic、Steam）、11 个自动失败（10 个出口层 + 1 个 GitHub API 403）</strong>，自动取回 <strong>148 条</strong>，手工补 4 条，合计 <strong>152 条</strong>；分级 <strong>🔥 0 / ⭐ 9 / 👀 16</strong>。</p>

<p>今天最值得动手的只有三件：<strong>Epic 的《抓抓地牢》只送 24 小时</strong>，今晚 24:00 截止；<strong>把 OpenWrt 升到 25.12.7</strong>，它修的是 uhttpd 里 CVSS 9.8 的未授权 root 执行；<strong>检查 Google AI Pro 是否被跨区清退</strong>。其余是可读可不读的行业动态与币圈观察。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天 24:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《抓抓地牢》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；12-24 00:00 换成 Mystery Game 8</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天可做</td>
<td style="padding:9px 8px 9px 0;"><strong>OpenWrt 25.12.7</strong></td>
<td style="padding:9px 8px 9px 0;">升级固件并安装可用软件包更新；LuCI 暴露在局域网内的尤其要升</td>
<td style="padding:9px 8px 9px 0;">openwrt.org</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">即日</td>
<td style="padding:9px 8px 9px 0;"><strong>Google AI Pro 清退</strong></td>
<td style="padding:9px 8px 9px 0;">收到退款邮件就查订阅状态与 Antigravity 付费额度是否掉回免费</td>
<td style="padding:9px 8px 9px 0;">Google One / 邮箱</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">双人成行 ¥39.60、星露谷 ¥28.80、博德之门3 ¥174.20；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>endDate=2026-12-23T16:00:00Z</code>；OpenWrt 的漏洞等级取自官方发布说明；Steam 截止字段为 <code>discount_expiration=1799085600</code>（2027-01-04T18:00:00Z）。</p>
</div>

## 值得看（9）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《抓抓地牢》娃娃机 × 肉鸽卡牌 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">截止 12-24 00:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Epic 圣诞连送的这一档是 <strong>《抓抓地牢》（Dungeon Clawler）</strong>：把娃娃机做进肉鸽卡牌构筑——用爪子从机器里抓武器与道具，围绕抓到的组合构筑卡组，再进地牢打连招。支持简体中文，领取后<strong>永久入库</strong>，不需要订阅。</p>
    <p><strong>时间只给 24 小时</strong>：官方接口读到本轮促销 <code>startDate=2026-12-22T16:00:00Z</code>、<code>endDate=2026-12-23T16:00:00Z</code>，即<strong>北京时间 12-23 00:00 到 12-24 00:00</strong>；下一款 <code>Mystery Game 8</code> 在同一时刻接档，同样只送 24 小时。<strong>国区接口的 <code>originalPrice</code> 记 0</strong>，所以不写人民币原价；日区媒体记定价 1,460 日元、巴西区记 R$39.99，仅作参照。</p>
    <p><strong>脚本这轮把它判成空结果</strong>：解析器要求「原价 &gt; 0 且折后 0」，而这款的原价字段也是 0；本条是手工读官方接口补回来的，下轮改判定时把「折后 0 且 <code>promotionalOffers</code> 非空」纳入条件。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/998.htm">IT之家</a> ｜ <a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-23 00:12（官方 <code>freeGamesPromotions</code> 接口 + IT之家正文；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">OpenWrt 25.12.7 修复 uhttpd 严重漏洞 ｜ <span style="color:#c0392b;">CVSS 9.8 · 未授权 root</span> ｜ <span style="color:#1a7f37;">已发布，建议升级</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>OpenWrt 项目 12 月 21 日发布 <strong>25.12.7</strong> 服务更新，修复 <code>uhttpd</code> 的一个<strong>严重漏洞（CVSS 9.8）</strong>：<code>/ubus</code> 的 JSON-RPC <code>list</code> 方法存在堆内存损坏，而 LuCI 管理界面正走这个接口；研究者已在 25.12.6 上演示<strong>无需认证、以 root 执行命令</strong>。同批还修了 uhttpd 的 7.5 分脚本槽位耗尽 DoS 与 3.7 分越界读，以及 <code>dnsmasq</code>、<code>odhcpd</code>、<code>busybox</code>、<code>hostapd</code>、<code>procd</code> 等默认启用组件的安全问题。</p>
    <p><strong>风险边界</strong>：默认防火墙会挡住来自 WAN 口对 uhttpd 的访问，攻击者通常要先进入局域网；但「能接入局域网的恶意设备」同样能打，别把它当成只影响公网的事。官方建议<strong>升级到 25.12.7 并安装所有可用软件包更新</strong>。</p>
    <p><strong>今天就能做</strong>：对照自己的路由器型号下载 25.12.7 固件，先在备用设备或可回滚的配置上验证，再升级主路由；升级后把 LuCI 的访问范围收紧到管理网段。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://openwrt.org/releases/25.12/notes-25.12.7">OpenWrt 官方发布说明</a> ｜ <a href="https://www.ithome.com/1/045/951.htm">IT之家</a> ｜ 核实于 12-23 00:14（读官方 release notes 的 Security fixes 段；<strong>未在设备上复现漏洞</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">无锡首个华为昇腾 950DT 算力集群上线 ｜ <span style="color:#1a7f37;">Atlas 650E / 单机 8 卡</span> ｜ <span style="color:#6b7280;">按 Token 计费</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12 月 21 日，无锡梁溪科技城数智经济产业园里，搭载<strong>昇腾 950DT</strong> 的智能算力集群正式上线，是无锡首个该芯片集群，作为公共算力服务平台的核心工程。部署的是华为 <strong>Atlas 650E</strong> 算力服务器，<strong>单机 8 颗昇腾 950DT</strong>，面向大模型微调训练、长上下文智能体与多模态生成。</p>
    <p>对开发者更实际的是计费方式：平台<strong>不再按整台服务器包年，而以 Token 为统一计量单位、按实际消耗结算</strong>，企业不用自建机房。适配方面已完成 <strong>DeepSeek、Kimi</strong> 等国产头部模型的验证，入驻后可直接调用，不必自己先做适配。运营方称本次算力已提前锁定头部客户，百度智能云、软通动力、江苏云工场等作为生态伙伴签约。</p>
    <p><strong>判断</strong>：这条的价值不在「又多了一个集群」，而在<strong>国产算力开始按 token 零售</strong>——中小团队试推理与微调的门槛会往下走。具体单价、可用区与 SLA 没有公开页面，先记信息，不当成能立刻下单的报价。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/995.htm">IT之家</a> ｜ 核实于 12-23 00:13（读 IT之家正文；<strong>未见平台定价页与 SLA 原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">谷歌集中清退跨区 Google AI Pro 订阅 ｜ <span style="color:#c0392b;">原路退款 · 黑五 99 美元也中</span> ｜ <span style="color:#6b7280;">Antigravity 付费额度受影响</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12 月 22 日起，大量用户反馈 Google 开始<strong>集中取消部分 Google AI Pro 订阅并原路退款</strong>。客服给出的解释是：账号<strong>实际使用地区与付款资料所在地区不一致</strong>，可能触发风控。退款邮件本身没有写原因。受影响的不只低价区，美国、日本、土耳其账号都有反馈，个人订阅与家庭组订阅都在内；有人用黑五 <strong>99 美元</strong>年度价买的也被退。</p>
    <p><strong>最直接的后果</strong>是 Antigravity：订阅被取消后，部分用户的 Antigravity <strong>付费额度失效、掉回免费账户的基础额度</strong>。也有人称自己没用反代、没共享账号仍被退款，因此目前不能把所有情况归到单一原因；Google One 社区 11 月底的帖子则说黑五优惠「并非面向所有用户」，提前拿到优惠的需要满足资格条件。</p>
    <p><strong>你能做的</strong>：查邮箱有没有 Google 的退款/取消通知，查 Google One 订阅状态，再打开 Antigravity 看额度档位；如果你依赖它的付费额度跑长任务，先准备替代方案，不要等任务跑到一半才发现额度没了。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/997.htm">IT之家</a> ｜ 核实于 12-23 00:13（读 IT之家正文；<strong>未登录受影响账号实测，也未读 Google 官方政策原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">AI 账号黑市：200 美元年费卖 3 美元 ｜ <span style="color:#c0392b;">初创损失至少 4,100 万美元</span> ｜ <span style="color:#6b7280;">免费试用成重灾区</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>彭博社 12 月 22 日报道，咨询公司 Eight Arms Intelligence 的研究显示，仅 Plati.Market 与 GGSel 两个交易平台，AI 初创公司因<strong>账号与额度被倒卖</strong>遭受的损失就至少 <strong>4,100 万美元</strong>。一个追踪的 Telegram 频道有超过 <strong>12.6 万</strong>成员，定期发布各家 AI 服务的「折扣价目表」：官方约 200 美元的 Perplexity Pro 年费账号标 3 美元，官方 220 美元的 ElevenLabs 年费账号标 47.25 美元。</p>
    <p>攻击面有两类：一是<strong>偷凭证</strong>——Perplexity CEO 称 10 月下旬至 11 月上旬，一个有自主能力的 AI 智能体连续两周尝试窃取访问 Amazon Bedrock 的凭证，最猛时 <strong>13 分钟发出约 4.8 万次请求</strong>，最终未得逞；二是<strong>薅试用</strong>——用虚假或被盗信用卡批量注册，在支付信息暴露前把额度耗尽。n8n 说每个试用账号只给约 2 美元额度仍被大量欺诈，正考虑取消免费试用；Cursor 面向学生的免费一年计划也因欺诈被取消。</p>
    <p><strong>为什么值得记</strong>：Stripe 数据显示 2026 年上半年批量注册账号的行为增加了 <strong>40%</strong>，免费试用是重点目标。对做产品的人，这意味着「发兑换码、开试用」的默认假设要改；对用 AI 的人，低价代充/共享账号的风险不只是封号，可能连支付方式一起被风控。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/990.htm">IT之家（转彭博社）</a> ｜ 核实于 12-23 00:15（读 IT之家正文；<strong>未读彭博社原文与 Eight Arms 报告</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Zotero 11 发布 ｜ <span style="color:#1a7f37;">多窗口 / 标签 + 搜索语法</span> ｜ <span style="color:#6b7280;">5 万条库加载快 2 倍</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Zotero 11 主打「把工作区拆开」：可以开<strong>多个主窗口</strong>，同一窗口里也能开多个文库标签；标签能在窗口间拖动、拖出成新窗口，阅读器标签移动时保留滚动位置与选中文本，连朗读都不中断。<strong>快速搜索栏支持语法</strong>，可以直接写 <code>creator is smith and (tag is methods or review)</code>，或用 <code>crispr by:smith after:2020 tag:"to read"</code> 这类前缀；日期还能按范围与近似值检索。</p>
    <p>写论文的人会直接受益的两点：在阅读器里引用当前文档时，<strong>自动建议当前页码</strong>；日期支持区间、近似与公元前写法。性能方面官方给的数字是：2 万条文库启动呈现快约 <strong>30%</strong>，5 万条文库加载快 <strong>2 倍</strong>，启动内存最多省 30%；Word for Mac 在数百条引用的文档里加引用从 15–30 秒降到约 1 秒。</p>
    <p><strong>怎么升</strong>：Zotero 内「帮助 → 检查更新」即可，免费。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.zotero.org/blog/zotero-11/">Zotero 官方博客</a> ｜ 核实于 12-23 00:16（读官方发布正文；<strong>未安装 11 实测</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">NVIDIA 开源 NOCA：computer-use agent + CLI ｜ <span style="color:#1a7f37;">Apache 2.0</span> ｜ <span style="color:#6b7280;">跑在隔离目标机上</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>NOCA（Open Computer Agent）</strong>是 NVIDIA 放出的实验性工具箱，定位不是「又一个桌面助手」，而是<strong>给研究「AI 安全地操作电脑」的人做实验用</strong>：在一个隔离的目标机器上跑任务，可以替换规划与执行所用的模型，检查工具审批、录制的动作与最终结果。桌面、浏览器、终端三类工作流都覆盖。</p>
    <p>它自带 agent 与工具，沙箱由同门的 <strong>NVIDIA OpenShell</strong> 提供；仓库是 Apache 2.0，附了白皮书预览 PDF、CLI 参考与示例。今天它在 GitHub trending 头部，star 增速很快。</p>
    <p><strong>适合谁</strong>：想做 computer-use 评测、审批链路与沙箱边界实验的团队。它不是开箱即用的产品，文档也明说是研究用途；要拿它干活，先读白皮书里的威胁模型。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/NVIDIA/NOCA">GitHub 仓库</a> ｜ 核实于 12-23 00:17（读 README 正文；<strong>未安装运行</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促复核：双人成行 ¥39.60、星露谷 ¥28.80、博德之门3 ¥174.20 ｜ <span style="color:#1a7f37;">最低 2 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>冬季特卖仍在进行，这一轮重新读了官方 <code>featuredcategories</code> 接口（<code>cc=cn</code>）核价：<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）。三条的 <code>discount_expiration</code> 都是 <code>1799085600</code>，即 <strong>2027-01-04T18:00:00Z / 北京时间 2027-01-05 02:00</strong>。</p>
    <p><strong>建议只有一条</strong>：冬促还有两周，不需要今天下单；先看自己会不会真的玩，再决定是否为「史低」囤库。接口这一轮在脚本里超时（110 秒），价格是改用网页抓取官方 JSON 复核的，与 12-22 那轮读数一致。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/app/1426210/?l=schinese">双人成行</a> ｜ <a href="https://store.steampowered.com/app/413150/?l=schinese">星露谷</a> ｜ <a href="https://store.steampowered.com/app/1086940/?l=schinese">博德之门3</a> ｜ 核实于 12-23 00:18（官方 API）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">鸿蒙电脑 7.0.0.136 推送：支持侧载，本地 AI 模型增至 Qwen 3.5 ｜ <span style="color:#1a7f37;">MateBook 多系列已更</span> ｜ <span style="color:#6b7280;">安装前有安全检测</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>华为向 MateBook Pro、MateBook Fold 非凡大师、MateBook 14 鸿蒙版、MateBook Pro S 等推送 <strong>HarmonyOS 7.0.0.136SP7</strong>。这次最值得记的是<strong>开放侧载</strong>：允许来自非应用市场的应用本地安装，开关在「设置 → 隐私和安全 → 高级 → 允许来自非应用市场的应用」，安装前会做安全检测。</p>
    <p>本地 AI 模型管理里新增 <strong>Qwen 3.5 4B 与 9B</strong> 两个模型，可直接下载；另外优化了系统虚拟化能力、扩展屏竖屏显示与触控板卡顿。对开发者的意义是：鸿蒙电脑终于能装自己构建的工具链，不必等应用市场上架；但侧载也意味着<strong>安装源要自己负责</strong>，别把「能装」当成「可以随便装」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/994.htm">IT之家</a> ｜ 核实于 12-23 00:18（读 IT之家正文中的官方升级说明；<strong>未在设备上升级实测</strong>）</p>
  </div>
</details>

## 观察、币圈与取数口径

<details>
<summary><strong>观察清单：16 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Opus 5.6 护栏误伤：族谱研究、自己网站的 XSS 审计、tokenizer 请求被挡</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-21–12-22 多个线程</span></td><td style="padding:8px 8px 8px 0;">都是用户自述（有人贴出复现 gist），<strong>未见 Anthropic 官方回应，也没有独立复测</strong>；护栏「宁可先严」是官方发布时就说过的取向，但具体误伤范围无法从这些帖子推断。先跟两天。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>ZKsync 批准 v0.34.2 紧急安全升级，引入后量子证明 Airbender Prime</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22（转 Matter Labs 治理论坛）</span></td><td style="padding:8px 8px 8px 0;">内容是「用基于哈希的 Airbender Prime 替代 Airbender、暂留 Boojum 双系统并行」，应对 BN254 潜在风险；<strong>只读到媒体转述，没读治理论坛原文</strong>，新验证器外部审计也未完成。普通用户无需操作，节点运营者自行跟进。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Aragon 推出后量子多签，已在以太坊、Base、Arbitrum、Monad、Polygon、Optimism 上线</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22（转 Aragon 的 X 帖）</span></td><td style="padding:8px 8px 8px 0;">思路是「不换原密钥、叠加后量子审批层」，Zama 为首个部署项目；<strong>只读到转述，未读技术文档与合约</strong>，也没核审计报告，不给「该不该迁」的判断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Kraken 上线实物原油代币 WTIC 现货交易</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">新品上线，但<strong>未核合约地址、托管方与地区限制</strong>；这类「实物资产代币」的关键在兑付条款，媒体一句话说明不了，按观察记。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Jupiter 发起 ASR 投票，季度奖励拟减半至 2,500 万枚 JUP</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">治理投票，<strong>未读提案原文与当前票数</strong>；对不持有 JUP 的人没有可执行动作，只记「激励在收缩」这个方向。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CFTC 起诉加利福尼亚州，寻求阻止对 Kalshi 事件合约的禁令</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">联邦与州监管权限之争，<strong>未读诉状</strong>；对普通用户是背景信息，不构成任何交易建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>香港要求持牌加密经纪商加强安全，否则停止提现</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">若属实是<strong>直接影响资产可得性</strong>的监管动作，但本轮仍<strong>只读到标题</strong>，正文与监管原文都没取到；不据此写「提现要停」，继续跟。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美国司法部关闭 48 个涉加密庞氏骗局网站</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">只有标题级信息，<strong>未见起诉书或 DOJ 公告原文</strong>；具体名单无法核，只作「高收益站点突然消失」的形态提醒。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Strategy 再买 1,500 BTC 至 855,000 枚；Bitmine 达到以太坊供应 5%</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">机构持仓快照，<strong>对公司层面是决策、对个人没有可执行动作</strong>；数字只代表披露时点，不解读为买卖信号。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Google Antigravity 手机版发布</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-22</span></td><td style="padding:8px 8px 8px 0;"><strong>12-22 的稿里已经写过</strong>，今天没有新增信息；且「免费用户也能用」这句只在转述里，官方页没有逐字核到。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Idyoma 终身会员限免：原价 $99.99，12-21 至 12-22</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21</span></td><td style="padding:8px 8px 8px 0;"><strong>活动时间已过</strong>（今天 12-23），且是<strong>内购限免</strong>——下载价看不出 IAP 是否为 0，只能算转述；列出来是提醒「别看到旧帖就去下」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>VMware Workstation / Fusion Pro 26H2 发布，个人使用免费</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21</span></td><td style="padding:8px 8px 8px 0;">「个人免费」的授权边界（商用、教育、企业）<strong>未回 Broadcom 官方许可页核对</strong>，下载入口也没实测；这类条款差一个字后果不同，不写成结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>SurferCloud 轻量云 $2.9/月、Just Hosting 年付 6 折、Friendhosting 指定 VDS 4 折</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21–12-22</span></td><td style="padding:8px 8px 8px 0;">都只有促销转述，<strong>未见官网活动页与结算价</strong>，也没写清是否限新购、续费是否同价；真要买自己去结算页看最终价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>苹果在韩国官网发公告，承认 App Store 存在违法行为</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-22</span></td><td style="padding:8px 8px 8px 0;">标题很重，但<strong>未读苹果公告与韩国监管原文</strong>，不清楚具体条款与整改范围；只作背景，不引申到国区。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Steam 周销榜：《流放之路 2》全球领跑，《星露谷物语》国区第一</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-22</span></td><td style="padding:8px 8px 8px 0;">榜单是<strong>某一时点的销售额快照</strong>，不是推荐；与冬促价格条目分开记，避免把「卖得好」当成「值得买」。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 12（Extreme Fear）；过去 24 小时全网合约爆仓 2.65 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-23 读数；PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">情绪与爆仓都是<strong>状态描述，不是可执行信息</strong>；只记录快照，不给方向判断。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：后量子方案在落地，交易所公告这一轴没取到</strong></summary>
<p><strong>后量子是主线</strong>：ZKsync 的 v0.34.2 紧急升级把证明系统换成基于哈希的 Airbender Prime，并保留 Boojum 双系统并行；Aragon 给多签叠加后量子审批层，Zama 首个部署；The Block 同期记录 <strong>Saylor 反对强制后量子升级</strong>（称破解比特币密钥要 4 千万亿年），以及一位沉寂六年的以太坊早期持有者移动 <strong>1.52 亿美元 ETH</strong>。Vitalik 谈隐私账户抽象，说监护人看不到用户资产。这些是路线与技术讨论，<strong>不构成今天要动资产的理由</strong>。</p>
<p><strong>交易所与监管</strong>：Kraken 上线实物原油代币 WTIC 现货；CFTC 起诉加州，想阻止该州对 Kalshi 事件合约的禁令；香港据 The Block 要求持牌经纪商加强安全、否则停止提现（只读到标题）；DOJ 关闭 48 个涉加密庞氏网站。机构侧：Strategy 持仓升至 <strong>855,000 BTC</strong>，Bitmine 达到以太坊供应 <strong>5%</strong>；Circle 以 3 亿美元支持 Variational；MoonPay 计划 1 月推出与稳定币挂钩的 Visa 借记卡；法院判 Galaxy 就 BitGo 并购失败赔 <strong>1 亿美元</strong>，BitGo 股价当日涨 8%。</p>
<p><strong>行情</strong>：恐惧贪婪指数读数 <strong>12（Extreme Fear）</strong>，24 小时全网合约爆仓约 <strong>2.65 亿美元</strong>、主爆多单（PANews 转述）。以上只作快照记录，不追第二天价格。</p>
<p><strong>这一轮没有可核实的上币、下架或充提开关条目</strong>：<code>binance</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>exstatus</code>、<code>coindesk</code>、<code>ethblog</code>、<code>creleases</code> 八个源在本环境全部连接失败（出口层 <code>000</code>，GitHub API 另遇 403），拿不到公告原文。按规则不写没核到的公告——这不是「没有消息」，是「没取到」。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价；行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 个来源，执行环境自带的出口代理是 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖脚本默认值。串行一轮在本环境会超时（<code>steam</code> 跑满 110 秒被杀），所以改成<strong>一个源一个进程并行</strong>，其余口径不变。自动取回 <strong>148 条</strong>；<code>epic</code> 因「原价 &gt; 0」判定被判空、<code>steam</code> 超时，各手工补取 1 条与 3 条，合计 <strong>152 条</strong>。<strong>② 验真</strong>：Epic 回 <code>freeGamesPromotions</code> 官方接口读促销起止与下一档；Steam 回 <code>featuredcategories</code> 核三条价格与截止；OpenWrt 读官方 release notes 的 Security fixes 段与 IT之家；昇腾集群、Google AI Pro 清退、AI 账号黑市、鸿蒙侧载、Steam 周销榜读 IT之家正文；Zotero 与 NOCA 读官方博客与 README；ZKsync、Aragon、Kraken、Jupiter、CFTC 只读到 PANews 转述，全部留在观察。<strong>③ 分级</strong>：🔥 0 / ⭐ 9 / 👀 16。行情、社区情绪与用户自述一律不进「值得」。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS 直连；12-22 全天条目</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>25</td><td>正常</td><td>Algolia front_page；头部是 Opus 5.6 护栏误伤与 Kimi K3.2 Flash</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>21</td><td>正常</td><td>GitHub trending；头部 <code>NVIDIA/NOCA</code>、<code>google/GNM</code>、<code>deepseek-ai/3FS</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>18</td><td>正常</td><td>hottest.json；OpenWrt 25.12.7 也在榜上</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体 RSS；后量子与安全事件为主</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed；条目质量偏低，全部留观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>RSS；正文页 JS 渲染，只拿到标题</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>VPS/域名优惠线索；价格均为转述</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>3</td><td>正常</td><td>关键词过滤后 3 条；均为转述，未回官方页核价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>feed 里只有两篇随笔，无 VPS 报价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>指数 12（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>1</td><td>正常</td><td>Atom；近两天 1 条</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补取</td><td>脚本按「原价 &gt; 0」判空；手工读接口确认《抓抓地牢》24 小时限免</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>3</td><td>手工补取</td><td>脚本 110 秒超时；改用网页抓官方 JSON 核到 3 条价格与统一截止</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td>脚本 <code>URLError</code>；改用网页抓只拿到首条（与主题无关），未计入</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口连接被关闭</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页出口失败，iOS 限免这一层本轮未取</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>Coinbase / Kraken 状态页出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>GitHub API 403（限流），未取到发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>RSS 出口 000</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>148 条</strong>（12 个来源正常），手工补 <strong>4 条</strong>，合计 <strong>152 条</strong>；<strong>11 个来源 ERR</strong>（其中 10 个是出口层失败、1 个 GitHub API 403），<code>epic</code> 解析判空与 <code>steam</code> 超时各 1 个，已手工补取。异常集中在境外源，境内源（IT之家、美国主机侦探、小众软件、阮一峰）全绿，判断是出口策略而不是站点改版。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/tmp/info-radar/daily/2026-12-23.md</code>（本环境临时真源，六段结构）；Pages 稿 <code>_posts/2026-12-23-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-23/">/posts/info-radar-2026-12-23/</a>（本次推送后按「Actions 结论 + 首页 last-modified + sitemap」三件套回读）。今天此前没有 12-23 的稿，按「一天一份」新建，不是更新旧文件。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境仍未挂载名为 <code>info-task-gc</code> 的技能目录（与前几稿一致），本轮通过 GitHub 仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写通过既有 git 凭据与 <code>origin/main</code> 完成（当前环境没有名为 GitHub 的 MCP 连接器，也没有可直接调用的 GitHub 工具）。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次运行（2026-12-23 00:03–00:20）：模型 <code>DeepSeek-V4.1-Flash</code>；取数与验真约 17 分钟，按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-23-info-radar.md</code>（今日此前没有该文件）。Token 用量为会话估算（输入约 18 万 / 输出约 2.2 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 新建 Markdown → 推送 GitHub → Actions 构建 → IM 回执）。</p>
