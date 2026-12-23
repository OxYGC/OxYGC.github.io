---
title: "资讯雷达 2026-12-23｜Epic《抓抓地牢》今夜截止、OpenWrt 9.8 分漏洞、上海发放词元补贴"
author: OxYGC
date: 2026-12-23 00:10:00 +0800
permalink: /posts/info-radar-2026-12-23/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, 抓抓地牢, OpenWrt, 词元补贴, Claude5.6, Steam冬促]
description: "2026-12-23 当天第二版（12:13 补跑）：25 个来源 13 个正常、12 个异常，补跑取回 159 条。Epic《抓抓地牢》今夜 24:00 截止；上海对初创微型企业发放词元补贴，每月最高 5000 元；Claude 5.6 起结构化输出不再保证 JSON 且失败仍计费；Steam 冬促 9 款价格复核。"
---

<p>这是 2026-12-23 的<strong>当天第二版</strong>。按「一天一份」规则，12-23 的稿子凌晨已经建过，本轮 12:13 补跑不再新建文件，直接把新取到的内容并进这一份。</p>

<p>补跑覆盖 25 个来源：<strong>13 个正常、12 个异常</strong>（11 个出口层失败 + <code>epic</code> 解析判空），自动取回 <strong>159 条</strong>。和凌晨那轮（148 条自动 + 4 条手工）比，重复不少，但补出三条值得动手的：<strong>Epic 的 24 小时限免只剩不到 12 小时</strong>、<strong>上海开始给 OPC 发词元补贴</strong>、<strong>Claude 5.6 起结构化输出不再保证 JSON</strong>。分级合并后为 <strong>🔥 0 / ⭐ 12 / 👀 27</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天 24:00<br><span style="font-weight:400;font-size:12px;">剩约 11 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《抓抓地牢》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；12-24 00:00 换成 Mystery Game 8</td>
<td style="padding:9px 8px 9px 0;">Epic 商店</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天可做</td>
<td style="padding:9px 8px 9px 0;"><strong>OpenWrt 25.12.7</strong></td>
<td style="padding:9px 8px 9px 0;">升级固件并安装可用软件包更新；LuCI 暴露在局域网内的尤其要升</td>
<td style="padding:9px 8px 9px 0;">openwrt.org</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">今天可做</td>
<td style="padding:9px 8px 9px 0;"><strong>Claude 5.6 结构化输出</strong></td>
<td style="padding:9px 8px 9px 0;">凡是靠 schema 兜底的调用链，改成自己校验 + 读 <code>schema_enforcement_failed</code></td>
<td style="padding:9px 8px 9px 0;">Anthropic 文档</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款复核：双人成行 ¥39.60、荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>endDate=2026-12-23T16:00:00Z</code>；OpenWrt 的漏洞等级取自官方发布说明；Steam 今日 12:31 重读 <code>featuredcategories</code>，统一截止 <code>discount_expiration=1799085600</code>。</p>
</div>

## 值得看（12）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《抓抓地牢》娃娃机 × 肉鸽卡牌 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">今夜 24:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>只剩不到 12 小时</strong>（12:13 复核）。Epic 圣诞连送的这一档是 <strong>《抓抓地牢》（Dungeon Clawler）</strong>：把娃娃机做进肉鸽卡牌构筑，用爪子从机器里抓武器与道具，围绕抓到的组合建卡组再进地牢。支持简体中文，领取后<strong>永久入库</strong>，不需要订阅。</p>
    <p>官方接口今天再读一次，仍是 <code>startDate=2026-12-22T16:00:00Z</code>、<code>endDate=2026-12-23T16:00:00Z</code>，即<strong>北京时间 12-23 00:00 到 12-24 00:00</strong>；接档的 <code>Mystery Game 8 - Holiday Sale 2026</code> 已排在 <code>2026-12-23T16:00:00Z → 2026-12-24T16:00:00Z</code>，同样只送 24 小时。国区接口的 <code>originalPrice</code> 记 0，所以不写人民币原价。</p>
    <p><strong>脚本仍把它判成空结果</strong>：解析器要求「原价 &gt; 0 且折后 0」，这款原价字段也是 0，于是报 <code>ERR source=epic empty</code>；本条是手工读 <code>freeGamesPromotions</code> 接口补回来的。修法：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定条件。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-23 12:11（官方 <code>freeGamesPromotions</code> 接口，<strong>未登录账号，未代领</strong>）</p>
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
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Claude 5.6 起结构化输出不再保证 JSON，失败请求照样收费 ｜ <span style="color:#c0392b;">只在响应里挂标记</span> ｜ <span style="color:#6b7280;">5.5 及更早不受影响</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Anthropic 更新了结构化输出（Structured Outputs）文档：<strong>从 Claude 5.6 系列开始，不再提供「格式保证」</strong>，后续模型可能返回空响应、写了一半的 JSON，或丢掉结构化响应里的网络搜索引用；暂不影响 Claude 5.5、Fable 5.2 与 Mythos Preview。文档还提到一种具体退化：列表只生成一个项目就自动补缺失值停下。</p>
    <p><strong>最贵的一处</strong>是计费与报错方式：模型没遵守 schema 时，API 仍把这次调用报成成功，只在响应里附带 <code>schema_enforcement_failed</code> 标记，<strong>钱照扣</strong>；官方 SDK 不会自动重试，也不会清楚提示原因。不同平台表现还不一致——Amazon Bedrock 会直接拒绝，走 OpenAI 兼容方案的应用会被误报成「长度达到上限」。</p>
    <p><strong>要改的地方</strong>：凡是「拿到 JSON 就直接解析」的链路，都要加一层自己的校验与重试预算；解析失败时按失败计费预期做成本估算，别假设它一定会返回合法 JSON。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/046/092.htm">IT之家（转 Notebookcheck）</a> ｜ 核实于 12-23 12:15（读 IT之家正文引述的官方文档表述；<strong>未登录 Anthropic 文档页逐字比对</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">上海给 OPC 发词元补贴：每月最高 5000 元、每家累计 5 万元 ｜ <span style="color:#1a7f37;">免申即享、即用即补</span> ｜ <span style="color:#6b7280;">需在沪注册的初创微型企业</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>上海市政府办公厅 12 月 23 日发布《关于加快人工智能驱动创新创业生态建设的实施意见》，市经信委同步印发「沪十条」配套措施，明确把「超级个体」撑起的 <strong>OPC（初创微型企业）</strong>当作新形态来扶。</p>
    <p>和钱直接相关的是<strong>词元补贴</strong>：市区两级依托 OPC 社区发放，以「<strong>免申即享、即用即补</strong>」的方式在市级数智云端社区服务平台发放额度，<strong>每月最高 5000 元基础额度，每家 OPC 累计最高 5 万元</strong>；另有线上技能库对智能体与工具组件给一定调用额度、社区启动资金与研发支出补贴、贷款贴息等。</p>
    <p><strong>门槛写清楚</strong>：这是给<strong>上海注册的 OPC 与所在社区</strong>的政策，不是个人开发者随手可领；额度走社区与平台，具体入口、可用模型清单与结算规则还要看平台页。如果你的项目本来就在上海落地，这条值得去问所在社区怎么进名单。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/046/096.htm">IT之家</a> ｜ 核实于 12-23 12:17（读 IT之家正文引述的政策条款；<strong>未读市政府《实施意见》原文与平台页</strong>，额度与门槛以官方原文为准）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促复核 9 款：荒野大镖客2 ¥69.75、赛博朋克2077 ¥89.40 ｜ <span style="color:#1a7f37;">最低 2.5 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这一轮重读官方 <code>featuredcategories</code> 接口（<code>cc=cn</code>），拿到 9 款冬促价：<strong>红死救赎2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>赛博朋克2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）。</p>
    <p>九条的 <code>discount_expiration</code> 都是 <code>1799085600</code>，即 <strong>2027-01-04T18:00:00Z / 北京时间 2027-01-05 02:00</strong>。</p>
    <p><strong>建议只有一条</strong>：冬促还有近两周，不需要今天下单；先看自己会不会真的玩，再决定是否为「史低」囤库。价格是接口原文，结账时以购物车为准。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/app/1174180/?l=schinese">荒野大镖客2</a> ｜ <a href="https://store.steampowered.com/app/1091500/?l=schinese">赛博朋克2077</a> ｜ <a href="https://store.steampowered.com/app/1426210/?l=schinese">双人成行</a> ｜ 核实于 12-23 12:31（官方 API）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">OpenRouter 推出 Verified ZDR：可只把请求发给通过审计的供应商 ｜ <span style="color:#1a7f37;">首日覆盖 127 个模型</span> ｜ <span style="color:#6b7280;">合约之外再加技术审计</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>OpenRouter 12 月 21 日上线 <strong>Verified ZDR</strong>：在原有 ZDR（供应商合约承诺不留数据）之上，再加一层<strong>审计过的技术要求</strong>，并在每个端点标出它满足哪几项。开启后请求<strong>只发给通过审计的供应商</strong>，首日覆盖 <strong>127 个模型</strong>。</p>
    <p>它的理由写得很实在：一次请求要穿过负载均衡、网关、代理、推理引擎与监控，任何一层都可能留下副本——访问日志忘了关、调试模式、崩溃转储、永不过期的缓存、镜像功能。供应商可以善意地声明自己遵守 ZDR，仍然<strong>意外留存</strong>。这条对需要把用户数据送第三方模型的项目有直接价值：以前只能信合同，现在能看到端点级标记。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://openrouter.ai/blog/announcements/verified-zdr/">OpenRouter 官方公告</a> ｜ 核实于 12-23 12:10（读官方博客正文；<strong>未登录开通验证，也未读审计清单细则</strong>）</p>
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
    <p>它自带 agent 与工具，沙箱由同门的 <strong>NVIDIA OpenShell</strong> 提供；仓库是 Apache 2.0，附了白皮书预览 PDF、CLI 参考与示例。今天它仍在 GitHub trending 头部，star 增速很快。</p>
    <p><strong>适合谁</strong>：想做 computer-use 评测、审批链路与沙箱边界实验的团队。它不是开箱即用的产品，文档也明说是研究用途；要拿它干活，先读白皮书里的威胁模型。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/NVIDIA/NOCA">GitHub 仓库</a> ｜ 核实于 12-23 12:30（trending 条目 + README 摘要；<strong>未安装运行</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">无锡首个华为昇腾 950DT 算力集群上线 ｜ <span style="color:#1a7f37;">Atlas 650E / 单机 8 卡</span> ｜ <span style="color:#6b7280;">按 Token 计费</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12 月 21 日，无锡梁溪科技城数智经济产业园里，搭载<strong>昇腾 950DT</strong> 的智能算力集群正式上线，是无锡首个该芯片集群，作为公共算力服务平台的核心工程。部署的是华为 <strong>Atlas 650E</strong> 算力服务器，<strong>单机 8 颗昇腾 950DT</strong>，面向大模型微调训练、长上下文智能体与多模态生成。</p>
    <p>对开发者更实际的是计费方式：平台<strong>不再按整台服务器包年，而以 Token 为统一计量单位、按实际消耗结算</strong>，企业不用自建机房。适配方面已完成 <strong>DeepSeek、Kimi</strong> 等国产头部模型的验证，入驻后可直接调用。运营方称本次算力已提前锁定头部客户，百度智能云、软通动力、江苏云工场等作为生态伙伴签约。</p>
    <p><strong>判断</strong>：这条的价值不在「又多了一个集群」，而在<strong>国产算力开始按 token 零售</strong>——中小团队试推理与微调的门槛会往下走。具体单价、可用区与 SLA 没有公开页面，先记信息，不当成能立刻下单的报价。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/995.htm">IT之家</a> ｜ 核实于 12-23 00:13（读 IT之家正文；<strong>未见平台定价页与 SLA 原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">谷歌集中清退跨区 Google AI Pro 订阅 ｜ <span style="color:#c0392b;">原路退款 · 黑五 99 美元也中</span> ｜ <span style="color:#6b7280;">Antigravity 付费额度受影响</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12 月 22 日起，大量用户反馈 Google 开始<strong>集中取消部分 Google AI Pro 订阅并原路退款</strong>。客服给出的解释是：账号<strong>实际使用地区与付款资料所在地区不一致</strong>，可能触发风控。退款邮件本身没有写原因。受影响的不只低价区，美国、日本、土耳其账号都有反馈，个人订阅与家庭组订阅都在内；有人用黑五 <strong>99 美元</strong>年度价买的也被退。</p>
    <p><strong>最直接的后果</strong>是 Antigravity：订阅被取消后，部分用户的 Antigravity <strong>付费额度失效、掉回免费账户的基础额度</strong>。也有人称自己没用反代、没共享账号仍被退款，因此目前不能把所有情况归到单一原因。</p>
    <p><strong>你能做的</strong>：查邮箱有没有 Google 的退款/取消通知，查 Google One 订阅状态，再打开 Antigravity 看额度档位；如果你依赖它的付费额度跑长任务，先准备替代方案。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/997.htm">IT之家</a> ｜ 核实于 12-23 00:13（读 IT之家正文；<strong>未登录受影响账号实测，也未读 Google 官方政策原文</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">鸿蒙电脑 7.0.0.136 推送：支持侧载，本地 AI 模型增至 Qwen 3.5 ｜ <span style="color:#1a7f37;">MateBook 多系列已更</span> ｜ <span style="color:#6b7280;">安装前有安全检测</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>华为向 MateBook Pro、MateBook Fold 非凡大师、MateBook 14 鸿蒙版、MateBook Pro S 等推送 <strong>HarmonyOS 7.0.0.136SP7</strong>。这次最值得记的是<strong>开放侧载</strong>：允许来自非应用市场的应用本地安装，开关在「设置 → 隐私和安全 → 高级 → 允许来自非应用市场的应用」，安装前会做安全检测。</p>
    <p>本地 AI 模型管理里新增 <strong>Qwen 3.5 4B 与 9B</strong> 两个模型，可直接下载；另外优化了系统虚拟化能力、扩展屏竖屏显示与触控板卡顿。对开发者的意义是：鸿蒙电脑终于能装自己构建的工具链；但侧载也意味着<strong>安装源要自己负责</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/994.htm">IT之家</a> ｜ 核实于 12-23 00:18（读 IT之家正文中的官方升级说明；<strong>未在设备上升级实测</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">AI 账号黑市：200 美元年费卖 3 美元 ｜ <span style="color:#c0392b;">初创损失至少 4,100 万美元</span> ｜ <span style="color:#6b7280;">免费试用成重灾区</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>彭博社 12 月 22 日报道，咨询公司 Eight Arms Intelligence 的研究显示，仅 Plati.Market 与 GGSel 两个交易平台，AI 初创公司因<strong>账号与额度被倒卖</strong>遭受的损失就至少 <strong>4,100 万美元</strong>。一个追踪的 Telegram 频道有超过 <strong>12.6 万</strong>成员：官方约 200 美元的 Perplexity Pro 年费账号标 3 美元，官方 220 美元的 ElevenLabs 年费账号标 47.25 美元。</p>
    <p>攻击面有两类：<strong>偷凭证</strong>——Perplexity CEO 称有一个 AI 智能体连续两周尝试窃取访问 Amazon Bedrock 的凭证，最猛时 <strong>13 分钟发出约 4.8 万次请求</strong>；<strong>薅试用</strong>——用虚假或被盗信用卡批量注册，在支付信息暴露前把额度耗尽。n8n 说每个试用账号只给约 2 美元额度仍被大量欺诈，正考虑取消免费试用；Cursor 面向学生的免费一年计划也因欺诈被取消。</p>
    <p><strong>为什么值得记</strong>：Stripe 数据显示 2026 年上半年批量注册账号的行为增加 <strong>40%</strong>。对做产品的人，「发兑换码、开试用」的默认假设要改；对用 AI 的人，低价代充/共享账号的风险不只是封号，可能连支付方式一起被风控。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/045/990.htm">IT之家（转彭博社）</a> ｜ 核实于 12-23 00:15（读 IT之家正文；<strong>未读彭博社原文与 Eight Arms 报告</strong>）</p>
  </div>
</details>

## 观察、币圈与取数口径

<details>
<summary><strong>观察清单：27 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:34%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Forgejo 源码仓库被一名不满的贡献者破坏</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-22（指向 Codeberg 的社交帖）</span></td><td style="padding:8px 8px 8px 0;">自建 Git 的人该关心，但<strong>只读到 HN 转述的社交帖</strong>；我去翻 Forgejo 官方 news 页，最新仍是 11-02 的「移除 OpenID 2.0」条目，没有对应安全通告，社交帖本身出口失败打不开。先按住，等官方公告或 CVE。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Cloudflare 的 Responsible AI 页面删掉了「不用你的数据训练 LLM」表述</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-23</span></td><td style="padding:8px 8px 8px 0;">属于<strong>条款文本变更</strong>，最需要 Wayback 前后对照与官方说明；本轮只读到 HN 讨论页，没有官方口径，不引申成「开始拿你的内容训练」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Mistral Discovery（面向科研）与 Max 档 $1.8k 额度</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-22，两条合计 1,570 分</span></td><td style="padding:8px 8px 8px 0;">热度很高，但 <code>mistral.ai</code> 本轮 <code>SSL_ERROR_SYSCALL</code> 与出口 000，<strong>官方页一个字都没读到</strong>；定价与可用地区都不写，等下一轮能打开再核。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>W3C 遭黑客入侵，攻击者搜索被盗信息中的加密货币关键词</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">只有标题级信息，<strong>未见 W3C 官方声明与泄露范围</strong>；对普通开发者暂时没有可执行动作，只作供应链提醒。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>微软 Xbox 大规模宕机超 6 小时，连单人游戏都进不去</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;"><strong>未读 Xbox 官方状态页</strong>，无法确认影响范围与恢复时间；且这类故障对多数人是「等一等」，没有动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>三星 Galaxy 测试新 AI 技能：读聊天记录自动订餐厅</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;">是<strong>测试中</strong>的功能，机型、地区与隐私边界都没定；「读聊天记录」这类权限值得记一笔，但不构成今天能用的东西。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>哈佛学者指 Claude 生物学分析存在「低级硬伤」</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;"><strong>未读论文原文与 Anthropic 回应</strong>，只读到媒体概述；「AI 科研泡沫被戳破」这类结论不该由一个标题下。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Anthropic 被测出 AI 监控漏洞：861 次模拟攻击 0 人工预警</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;">如果属实是<strong>安全评估方法</strong>层面的重要结论，但本轮只有媒体转述，测试设计与复现条件都没读到；先跟，不写结论。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>谷歌 DeepMind 内置安全监督智能体，称减少约三分之二提示词注入</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;"><strong>未读论文与评测集</strong>，「减少三分之二」是自评数字；对做 agent 的人方向值得记，数值不当结论用。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阿里云 AI 编程年末活动：Token Plan 低至 19.5 元、Qoder CN 29.9 元</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21</span></td><td style="padding:8px 8px 8px 0;">价格诱人但<strong>只有促销转述</strong>：未打开阿里云结算页确认是首购价还是续费同价，也没写清适用模型与调用上限；真要用自己去结算页看最终价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>RackNerd 2026 圣诞活动：1Gbps VPS 年付 $21.99 起</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-23</span></td><td style="padding:8px 8px 8px 0;">单条线索里最像「有货」的 VPS 促销，但<strong>未见官网活动页与库存</strong>，也没核到机房与带宽细则；年付类还涉及续费价，不写成推荐。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美国一数学竞赛因涉嫌 AI 作弊宣布重赛</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;"><strong>未读主办方公告</strong>，作弊手法与判定过程都不清楚；只作「线上赛事的验证成本在上升」的旁证。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Opus 5.6 护栏误伤：族谱研究、自己网站的 XSS 审计、tokenizer 请求被挡</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-21–12-22 多个线程</span></td><td style="padding:8px 8px 8px 0;">都是用户自述（有人贴出复现 gist），<strong>未见 Anthropic 官方回应，也没有独立复测</strong>；护栏「宁可先严」是官方发布时就说过的取向，但具体误伤范围无法从这些帖子推断。先跟两天。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>ZKsync 批准 v0.34.2 紧急安全升级，引入后量子证明 Airbender Prime</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22（转 Matter Labs 治理论坛）</span></td><td style="padding:8px 8px 8px 0;">内容是「用基于哈希的 Airbender Prime 替代 Airbender、暂留 Boojum 双系统并行」，应对 BN254 潜在风险；<strong>只读到媒体转述，没读治理论坛原文</strong>，新验证器外部审计也未完成。普通用户无需操作，节点运营者自行跟进。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Aragon 推出后量子多签，已在以太坊、Base、Arbitrum、Monad、Polygon、Optimism 上线</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22（转 Aragon 的 X 帖）</span></td><td style="padding:8px 8px 8px 0;">思路是「不换原密钥、叠加后量子审批层」，Zama 为首个部署项目；<strong>只读到转述，未读技术文档与合约</strong>，也没核审计报告，不给「该不该迁」的判断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Kraken 上线实物原油代币 WTIC 现货交易</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">新品上线，但<strong>未核合约地址、托管方与地区限制</strong>；这类「实物资产代币」的关键在兑付条款，媒体一句话说明不了。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Jupiter 发起 ASR 投票，季度奖励拟减半至 2,500 万枚 JUP</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-22</span></td><td style="padding:8px 8px 8px 0;">治理投票，<strong>未读提案原文与当前票数</strong>；对不持有 JUP 的人没有可执行动作，只记「激励在收缩」这个方向。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CFTC 起诉加利福尼亚州，寻求阻止对 Kalshi 事件合约的禁令</strong><br><span style="color:#8a9099;font-size:12px;">PANews / The Block 12-22</span></td><td style="padding:8px 8px 8px 0;">联邦与州监管权限之争，<strong>未读诉状</strong>；对普通用户是背景信息，不构成任何交易建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>香港要求持牌加密经纪商加强安全，否则停止提现</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">若属实是<strong>直接影响资产可得性</strong>的监管动作，但本轮仍<strong>只读到标题</strong>，正文与监管原文都没取到；不据此写「提现要停」，继续跟。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美国司法部关闭 48 个涉加密庞氏骗局网站</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">只有标题级信息，<strong>未见起诉书或 DOJ 公告原文</strong>；具体名单无法核，只作「高收益站点突然消失」的形态提醒。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Strategy 再买 1,500 BTC 至 855,000 枚；Bitmine 达到以太坊供应 5%</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-21</span></td><td style="padding:8px 8px 8px 0;">机构持仓快照，<strong>对公司层面是决策、对个人没有可执行动作</strong>；数字只代表披露时点，不解读为买卖信号。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Google Antigravity 手机版发布</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-22</span></td><td style="padding:8px 8px 8px 0;"><strong>12-22 的稿里已经写过</strong>，今天没有新增信息；且「免费用户也能用」这句只在转述里，官方页没有逐字核到。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Idyoma 终身会员限免：原价 $99.99，12-21 至 12-22</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21</span></td><td style="padding:8px 8px 8px 0;"><strong>活动时间已过</strong>，且是<strong>内购限免</strong>——下载价看不出 IAP 是否为 0，只能算转述；列出来是提醒「别看到旧帖就去下」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>VMware Workstation / Fusion Pro 26H2 发布，个人使用免费</strong><br><span style="color:#8a9099;font-size:12px;">小众软件 12-21</span></td><td style="padding:8px 8px 8px 0;">「个人免费」的授权边界（商用、教育、企业）<strong>未回 Broadcom 官方许可页核对</strong>，下载入口也没实测；这类条款差一个字后果不同。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>SurferCloud 轻量云 $2.9/月、Just Hosting 年付 6 折、Friendhosting 指定 VDS 4 折</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-21–12-22</span></td><td style="padding:8px 8px 8px 0;">都只有促销转述，<strong>未见官网活动页与结算价</strong>，也没写清是否限新购、续费是否同价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>苹果在韩国官网发公告，承认 App Store 存在违法行为</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-22</span></td><td style="padding:8px 8px 8px 0;">标题很重，但<strong>未读苹果公告与韩国监管原文</strong>，不清楚具体条款与整改范围；只作背景，不引申到国区。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 10（Extreme Fear）；本月比特币交易者累计爆仓 56 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-23 读数；PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">情绪与爆仓都是<strong>状态描述，不是可执行信息</strong>；只记录快照，不给方向判断。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：后量子研究被官方放出，交易所公告仍然缺一类源</strong></summary>
<p><strong>后量子成了当天主线</strong>：Anthropic 在 GitHub 放出 <code>anthropics/crypto-notes</code> 研究笔记后，The Block 记录 <strong>Zcash 单日涨约 25%</strong>、比特币小幅走高——市场把「后量子迁移」当成叙事在交易。同期 ZKsync 的 v0.34.2 紧急升级把证明系统换成基于哈希的 Airbender Prime 并保留 Boojum 双系统并行，Aragon 给多签叠加后量子审批层，比特币核心开发者 Greg Maxwell 表态支持 Hashstone 软分叉、主张保留现有签名机制。这些是路线与技术讨论，<strong>不构成今天要动资产的理由</strong>。</p>
<p><strong>与「资产能不能取」直接相关的两条，但都只到转述</strong>：<strong>PlatON</strong> 称已修复 LAT 的未授权铸造漏洞，计划在安全检查后恢复主网（主网停着这件事本身就影响可得性，但公告原文没读到）；<strong>ApeChain</strong> 推出跨链资产迁移应用，并宣布 <strong>1 月 30 日起停止支持 LayerZero 旧版资产</strong>——如果你在那边有旧版资产，迁移窗口就是一个明确日期。两条都只读到 PANews 转述，所以没有升到「立刻处理」。</p>
<p><strong>安全面</strong>：Kamino 联合创始称协议连续遭 <strong>AI 智能体集群攻击 168 小时</strong>、拦截 7,400 万次请求；W3C 遭入侵，攻击者曾在被盗资料里搜加密货币关键词；DOJ 关掉 48 个涉庞氏网站；香港据 The Block 要求持牌经纪商加强安全、否则停止提现（只读到标题）。机构侧：Strategy 持仓升至 <strong>855,000 BTC</strong>，Bitmine 达到以太坊供应 <strong>5%</strong>，机构持有美国现货比特币 ETF 份额创新高、银行持仓首超对冲基金。</p>
<p><strong>行情快照</strong>：恐惧贪婪指数 <strong>10（Extreme Fear）</strong>；分析师称本月比特币交易者累计爆仓 <strong>56 亿美元</strong>，为 2021 年 6 月以来新高。只作快照，不追第二天价格。</p>
<p><strong>这一轮仍没有可核实的上币、下架或充提开关原文</strong>：<code>binance</code>、<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>、<code>exstatus</code>、<code>coindesk</code>、<code>ethblog</code>、<code>creleases</code> 八个源在本环境全部 <code>URLError</code>（出口 000），拿不到公告原文。按规则不写没核到的公告——这不是「没有消息」，是「没取到」。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价；行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度（25 源）与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 个来源，本环境出口代理是 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖脚本默认的 <code>7897</code>（该端口在本环境不通，首轮串行跑会挂在境外源上不动）。串行在本环境会超时，所以改成<strong>一个源一个进程并行、单源 120 秒硬超时</strong>，其余口径不变。本轮自动取回 <strong>159 条</strong>，13 源正常；<code>epic</code> 判空后手工读官方接口补 1 条，合计 <strong>160 条</strong>。</p>
<p><strong>② 验真</strong>：Epic 回 <code>freeGamesPromotions</code> 读促销起止与接档时间；Steam 回 <code>featuredcategories</code> 核 9 款价格与统一截止；OpenRouter 读官方博客；上海词元补贴、Claude 5.6 结构化输出、Xbox 宕机、三星 AI 订餐、W3C 入侵读 IT之家与 PANews 正文；Forgejo 那条去翻官方 news 页没找到对应条目，退回观察并写明。<strong>③ 分级</strong>：🔥 0 / ⭐ 12 / 👀 27。行情、情绪、用户自述与只有标题的条目一律不进「值得」。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS 直连；12-22 深夜到 12-23 上午</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>25</td><td>正常</td><td>Algolia front_page；头部是 Mistral Discovery、Starship Caught</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>21</td><td>正常</td><td>GitHub trending；头部 <code>NVIDIA/NOCA</code>、<code>google/GNM</code>、<code>deepseek-ai/3FS</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>hottest.json；<code>hyper</code> 的安全成本、AI 在 PL 理论中的位置</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文媒体 RSS；后量子、W3C、Kamino 攻击</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed；条目质量偏低，全部留观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>12</td><td>正常</td><td>RSS；正文页 JS 渲染，只拿到标题</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>VPS/域名优惠线索；RackNerd 圣诞、阿里云 Token Plan</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>官方 <code>featuredcategories</code>；9 款价格与统一截止</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>3</td><td>正常</td><td>关键词过滤后 3 条；均为转述，未回官方页核价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>feed 里只有两篇随笔，无 VPS 报价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>指数 10（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>1</td><td>正常</td><td>Atom；第 424 期「Awesome 仓库不再 awesome」</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补取</td><td><code>ERR source=epic empty</code>：按「原价 &gt; 0」判空；手工读接口确认《抓抓地牢》今夜截止</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口连接被关闭</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页出口失败，iOS 限免这一层本轮仍未取</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>Coinbase / Kraken 状态页出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>GitHub API 403（未认证限流），未取到发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>RSS 出口 000</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>159 条</strong>（13 源正常）、手工补 <strong>1 条</strong>，合计 <strong>160 条</strong>；<strong>12 源异常</strong>（11 个出口层失败 / 403，加 <code>epic</code> 判空）。异常集中在境外源，境内源（IT之家、美国主机侦探、小众软件、阮一峰、PANews）全绿，判断是出口策略而不是站点改版。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>daily/2026-12-23.md</code>（本环境临时真源，六段结构）；Pages 稿就是本文件 <code>_posts/2026-12-23-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-23/">/posts/info-radar-2026-12-23/</a>。今天凌晨已建过这一份，本轮按「一天一份」<strong>更新同一文件</strong>，没有新建第二篇。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin/main</code>，没有名为 GitHub 的 MCP 连接器可用。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为当天第二版（2026-12-23 12:05–12:35 补跑，首版 00:03–00:20）：模型 <code>DeepSeek-V4.1-Flash</code>；取数与验真约 30 分钟，按「一天一份」规则<strong>更新</strong> <code>_posts/2026-12-23-info-radar.md</code>。Token 用量为会话估算（两轮合计输入约 24 万 / 输出约 3.4 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 更新 Markdown → 推送 GitHub → Actions 构建 → IM 回执）。</p>
