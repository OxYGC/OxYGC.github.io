---
title: "资讯雷达 2026-12-29｜Ansible Galaxy 供应链事件、Epic《异形：隔离》倒计时、摩尔线程 MUSA 6"
author: OxYGC
date: 2026-12-29 12:35:00 +0800
permalink: /posts/info-radar-2026-12-29/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, Steam冬促, 供应链安全, AI动态, 摩尔线程, 币圈]
description: "2026-12-29 午间版（12:05–12:35 取数与复核）：25 个来源 14 个有回应、11 个 ERR，取回 142 条。Epic《异形：隔离》剩约 11.4 小时；Ansible Galaxy 从「宕机」升级为被利用零日入侵的供应链事件，12-07 起下载过 collection 的要核校验和；Anthropic 官方承认 iOS/Android 也含测试代码并给出版本号；摩尔线程发布 MTT S6000 与 MUSA 6；EZTV 种子被换成恶意 ZIP；Sand.ai 开源 MAGI-2。"
---

<p>这是 <strong>2026-12-29 的午间版</strong>（12:05–12:35 取数与复核）；当天凌晨那份稿子已就地更新成这一版，按「一天一份」规则不另开文件。25 个来源里 <strong>14 个有回应、11 个 ERR</strong>，取回 <strong>142 条</strong>（自动 139 + 手工补核 3）。跟凌晨那轮比，数量没变，<strong>构成变了</strong>：<code>theblock</code> 与 <code>panews</code> 两个币圈媒体源这一轮恢复了（20 条），<code>appstore</code>、<code>v2ex</code>、<code>hf</code>、交易所公告与行情接口仍然不通；<code>epic</code> 依旧被脚本判 <code>empty</code>（原价与折后价都是 0），本轮仍是回官方接口手工核的。</p>

<p>午间最该先看的是两件<strong>安全</strong>事，而且都是对凌晨稿的升级，不是新增噪音：<strong>① Ansible Galaxy 不是普通宕机，是被利用零日漏洞入侵的供应链事件</strong>——攻击者从 12-07 起就可能通过可信 collection 分发恶意更新，12-26 才被发现，站点至今离线；<strong>② Anthropic 在官方支持页承认 iOS / Android 版 Claude 也带过同类测试代码</strong>，给出了移除版本号，并说明测试窗口是 12-15 至 12-27、覆盖不到 10% 的个人套餐账号。开发侧另一条大新闻是<strong>摩尔线程 MDC 2026</strong>：MTT S6000 旗舰 GPU、MUSA 6（国内首个支持 Windows 与 WSL 的 GPU 计算套件）、C256 超节点与夸娥 3.0 十万卡集群一起发。限免还是那张倒计时牌：<strong>Epic《异形：隔离》只剩约 11.4 小时</strong>。分级结果 <strong>🔥 0 / ⭐ 14 / 👀 15</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-30 00:00<br><span style="font-weight:400;font-size:12px;">剩约 11.4 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《异形：隔离》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；同一时刻换成 Mystery Game 14</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">今天<br><span style="font-weight:400;font-size:12px;">供应链自查</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Ansible Galaxy 事件</strong></td>
<td style="padding:9px 8px 9px 0;">对 12-07 以来从 Galaxy（含镜像/CI 缓存）下载过的 collection 核 SHA-256；差异解释不了就轮换凭据</td>
<td style="padding:9px 8px 9px 0;">Lava 事件说明</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">随时<br><span style="font-weight:400;font-size:12px;">版本更新</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Claude Desktop / 手机端</strong></td>
<td style="padding:9px 8px 9px 0;">Desktop 升到 stable 20.3155.2 以上；手机端等推送，无需额外操作</td>
<td style="padding:9px 8px 9px 0;">Anthropic 支持页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">9 款在列，<strong>RDR2 ¥69.75、双人成行 ¥39.60</strong>；不必今天下单</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方 <code>freeGamesPromotions</code> 的 <code>endDate=2026-12-29T16:00:00Z</code>（12-29 12:10 回读）；Steam 截止来自 <code>discount_expiration=2027-01-04T18:00:00Z</code>；Ansible 与 Claude 两条没有「截止」，只有「尽快核/升级」，所以不标红。</p>
</div>

## 值得看（14）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《异形：隔离 / Alien: Isolation》 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-30 00:00 截止，剩约 11.4 小时</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-29 12:10 再读官方 <code>freeGamesPromotions</code>（<code>country=CN</code>）：免费位仍是 <strong>《异形：隔离》</strong>，窗口 <code>2026-12-28T16:00:00Z</code> → <code>2026-12-29T16:00:00Z</code>，折成北京时间即 <strong>12-29 00:00 → 12-30 00:00</strong>，全天只有 24 小时，现在只剩 <strong>约 11.4 小时</strong>。<code>urlSlug</code> 为 <code>holidaysale-mysterygame13-2026</code>。</p>
    <p>口径照旧：<strong>①</strong> 接口里 <code>originalPrice</code> 与 <code>discountPrice</code> 都是 <strong>0</strong>，Epic 在限免期把两个价格字段一起置 0，<strong>原价这一栏核不到</strong>；<strong>②</strong> 下一款在 <code>upcomingPromotionalOffers</code> 里，标题 <strong>Mystery Game 14 - Holiday Sale 2026</strong>，窗口 <code>2026-12-29T16:00:00Z</code> → <code>2026-12-30T16:00:00Z</code>，即 <strong>12-30 00:00 揭晓、12-31 00:00 收档</strong>；<strong>③</strong> 0 元可领、永久入库，本条不代领。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-29 12:10（官方接口，<code>endDate</code> 与 <code>upcomingPromotionalOffers</code> 均已回读；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬季特卖 9 款在列 ｜ <span style="color:#1a7f37;">RDR2 ¥69.75 / 双人成行 ¥39.60</span> ｜ <span style="color:#6b7280;">2027-01-05 02:00 收档</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-29 12:1x 再读官方促销接口，九款价格与凌晨一致，都带 <code>discount_expiration=2027-01-04T18:00:00Z</code>，即北京时间 <strong>2027-01-05 02:00</strong>。价格抄在这里：</p>
    <p><strong>Red Dead Redemption 2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>赛博朋克 2077</strong> ¥298 → <strong>¥89.40</strong>（-70%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门 3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）。</p>
    <p>这九款是库存里跟踪的固定清单，不是「冬促最值得」的排名。还有一周，<strong>不急</strong>。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/specials">Steam 特卖页</a> ｜ 核实于 12-29 12:12（Steam 官方促销接口，价格与 <code>discount_expiration</code> 来自接口字段，未逐款打开商品页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">摩尔线程 MDC 2026：MTT S6000 旗舰 GPU + MUSA 6 ｜ <span style="color:#6b7280;">S6000 算力为 S5000 的 3 倍，MUSA 6 国内首发支持 Windows / WSL</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>12-29 上午的 MUSA 开发者大会（MDC 2026）上，摩尔线程一次发了整套：<strong>MTT S6000</strong> 旗舰 GPU，原生 FP4 至 FP64 全精度，AI 算力达到上代 S5000 的 <strong>3 倍</strong>，主打万亿级大模型训练与高并发推理；<strong>MTT SGX6000H</strong> 服务器单机 16 颗芯片，同配置整机训练性能是 SGX5000 的 <strong>5 倍</strong>；<strong>MTT C256</strong> 超节点单层全互联 <strong>256 颗 GPU</strong>、液冷整机柜，可模块化扩到十万卡；<strong>夸娥 3.0</strong> 十万卡集群面向 10 万亿参数训练。</p>
    <p>软件侧更值得记一笔：<strong>MUSA 6</strong> 宣称是国内首个支持 <strong>Windows 与 WSL</strong> 的 GPU 计算套件，支持跨框架虚拟指令集 MTX、Triton / TileLang 等算子 DSL，覆盖预训练、后训练、强化学习与推理，支持超 <strong>1 万个模型</strong>。对做国产卡适配的人，Windows/WSL 这条比峰值算力更实用——本地开发机不必再单独备一张卡。</p>
    <p>边界：<strong>没有公布价格、上市时间与第三方实测</strong>，所以本条只记「发布了什么」，不写「值不值得买」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/908.htm">MTT S6000（IT之家）</a> ｜ <a href="https://www.ithome.com/1/048/967.htm">MUSA 6（IT之家）</a> ｜ 核实于 12-29 12:30（现场稿原文，未拿到官方规格页与报价）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Ansible Galaxy 是被零日入侵的供应链事件 ｜ <span style="color:#c0392b;">12-07 起可能已有恶意 collection</span> ｜ <span style="color:#6b7280;">站点仍离线</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>凌晨那条只写到「宕机超 24 小时、疑似安全事件」，午间拿到一手说明：Lava Security 称 <strong>12-26 发现攻击者利用一个零日漏洞攻陷了 Ansible Galaxy 的生产设施</strong>，攻击者从 <strong>12-07</strong> 起就可能借助可信 collection 分发恶意更新；当天已向 Red Hat 产品安全团队报告，<strong>12-28 Ansible 社区公开确认安全事件</strong>，调查期间站点保持离线。Lava 的判断是攻击节奏之快「不排除用了 AI 工具」，技术细节暂不公开。</p>
    <p>需要你做的只有一件，但很具体：<strong>核对 12-07 以来从 Galaxy 下载过的 collection</strong>，包括 CI/CD 自动拉的、内网制品库缓存的、第三方镜像转存的；用当初构建时留存的文件比对 <strong>SHA-256</strong>（重新下载只能看到「今天 Galaxy 给的东西」），签名过的再验 manifest。校验和对不上先别运行，解释不了差异就把跑过它的机器当成可能已沦陷、轮换自动化能碰到的凭据。只锁版本号<strong>不能</strong>保证拿到的是当初审过的代码。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava 事件说明</a> ｜ <a href="https://forum.ansible.com/t/galaxy-ansible-com-currently-down/47041">Ansible 社区公告</a> ｜ 核实于 12-29 12:28（两份原文均读过；漏洞细节与利用链未公开，本条不猜）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Anthropic 承认手机端也带过测试代码 ｜ <span style="color:#6b7280;">官方给出版本号与删除承诺</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>凌晨那条 HN 头条只有标题与 X 链接，午间补上了官方口径。Anthropic 支持页写明：反滥用测试跑在 <strong>12-15 至 12-27</strong>，覆盖不到 <strong>10%</strong> 的 Free / Pro / Max / Ultra 账号，未在 Team、Enterprise、API 与 Claude for Government 上运行；采集内容包括设备标识（机器 ID、硬件序列号、TPM 公钥，均在本地哈希）、硬件与磁盘型号、系统与安全设置、网络类型（是否走 VPN/代理）、时区语言、是否被远程管理、是否装了伪装设备的工具；<strong>未读取聊天与文档</strong>。数据正在删除，代码在 <strong>Desktop stable 20.3155.2</strong>（latest 通道 20.9373.0、staggered 通道 19.39161.8）起移除。</p>
    <p>新增的一点是<strong>移动端</strong>：官方 FAQ 承认 iOS 与 Android 版也包含「类似测试」的代码，现已关闭、不再收集，后续版本会移除，用户<strong>无需额外操作</strong>。IT之家同日报道了这条承认。文件 <code>Umber Finch</code> 的存在不等于检测跑过，官方明确说它只是向服务器申请权限时创建的空壳。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude">Anthropic 官方说明</a> ｜ <a href="https://www.ithome.com/1/048/978.htm">IT之家</a> ｜ 核实于 12-29 12:31（官方页全文读过，版本号与时间窗为原文；未验证本机是否在 10% 内）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">EZTV 种子被换成恶意 ZIP ｜ <span style="color:#c0392b;">抽查 500 条 498 条异常</span> ｜ <span style="color:#6b7280;">官方未发公告</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>小众软件转述 TorrentFreak 与 ShiftDelete 的抽查：老牌影视种子站 <strong>EZTV</strong> 遭入侵，磁力链接被批量替换。<strong>12-26 抽查 500 条下载记录，498 条指向 ZIP</strong>（99.6%），剩下两条几分钟后也变成 ZIP；<strong>12-27 复查 500 条仍有 354 条是 ZIP</strong>，文件大小统一约 <strong>118.6 MB</strong>。压缩包冒用剧集名，内含一个<strong>带数字签名的 Windows 程序</strong>和说明文件，会从远程服务器拉取并运行第二阶段载荷；早期样本在 VirusTotal 上 <strong>64 个引擎只有 6 个报毒</strong>。</p>
    <p>该做的：<strong>暂时停用 EZTV 及其镜像</strong>，用 Sonarr 之类自动追剧的先把 EZTV 索引器停掉；已经下到的异常 ZIP <strong>不要运行</strong>；万一运行过，立刻断网、用别的设备改重要账号密码并注销会话，必要时重装。截至 12-28，EZTV 运营方没有公开说明，状态页仍显示「所有系统正常」——所以别拿状态页当安全信号。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.appinn.com/eztv-hacked-malware/">小众软件（含 TorrentFreak / ShiftDelete 出处）</a> ｜ 核实于 12-29 12:33（二手转述，未直接打开 EZTV 站点；比例与文件大小为转述原文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Kimi K3.2 Flash API 定价 ｜ <span style="color:#1a7f37;">输入 ¥2 / 输出 ¥8（百万 token）</span> ｜ <span style="color:#6b7280;">缓存命中输入 ¥0.04</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>月之暗面 12-28 把 Kimi K3.2 Flash 放上开放平台，支持 <strong>5 档推理强度</strong>（low / medium / high / xhigh / max）。官方提醒 max 档为追求最高性能可能<strong>过度思考</strong>，默认建议 medium 或 high。</p>
    <p>价格（每百万 token）：<strong>输入 ¥2、输出 ¥8</strong>；<strong>命中缓存的输入 ¥0.04</strong>，比未命中省 98%。「喂长上下文 + 反复问同一份材料」的场景要看缓存命中价，别只盯输入 ¥2。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/778.htm">IT之家原文</a> ｜ 核实于 12-29 00:18（只核到 IT之家引用官方定价，未打开开放平台价目页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Sand.ai 开源 MAGI-2 视频模型 ｜ <span style="color:#6b7280;">540p/720p 有声、16 步采样</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>三呆科技（Sand.ai）12-29 开源 <strong>MAGI-2</strong>，基础模型支持文生视频、参考生成与首帧图生视频；全注意力机制、<strong>16 步采样</strong>，直接输出 <strong>540p 或 720p 有声视频</strong>（25 / 12.5 fps）。推理代码是<strong>纯 PyTorch + FlashAttention</strong>，明显是为跨硬件移植准备的：官方列的适配方包含 vLLM、SGLang、LightX2V，以及昇腾、沐曦、摩尔线程、海光等，措辞是「即将完成」。</p>
    <p>对自建推理的人是「多一个可移植的视频底座」；但权重能不能跑、显存门槛多少，本轮没下模型、没实测，不写「可用」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/891.htm">IT之家</a> ｜ <a href="https://github.com/SandAI-org/MAGI-2">GitHub 仓库</a> ｜ 核实于 12-29 12:34（发布稿与仓库地址，未下载权重、未跑推理）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Cacti 9.8 分漏洞：未认证访客可建管理员 ｜ <span style="color:#c0392b;">CVSS 9.8</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>官方 advisory（<code>GHSA-qpc4-4j9q-wc9g</code>）：Cacti 存在<strong>未认证访问者即可创建管理员账号</strong>的缺陷，CVSS <strong>9.8</strong>。Cacti 常年挂在监控内网、还常带 SNMP 凭据，分数低只是因为发得晚。</p>
    <p>能做的：<strong>升级到 advisory 给的修复版本</strong>；升不了就把 Web 界面收到内网或白名单后面。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/Cacti/cacti/security/advisories/GHSA-qpc4-4j9q-wc9g">官方 advisory</a> ｜ 核实于 12-29 00:16（链接与分数取自 HN 指向的 advisory 地址）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">腾讯混元发布物理世界智能体 Hypa ｜ <span style="color:#6b7280;">让通用 Agent 操控机器人</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>方向是「<strong>通用 AI 智能体也能操控机器人</strong>」——把机器人当作智能体的一类执行端，而不是单独训一套机器人策略。对做 Agent 编排的人，信号是<strong>工具调用层正从「调 API」扩到「调物理设备」</strong>。</p>
    <p>没有发布时间线、没有开放接口、没有硬件清单，只当方向看。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/787.htm">IT之家原文</a> ｜ 核实于 12-29 00:19（只到标题与导语，未核混元官方博客）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">英伟达在研 2 万亿参数 Nemotron 旗舰 ｜ <span style="color:#6b7280;">研究员口述，预计 2027 年</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>英伟达研究员对外提到正在研发 <strong>2 万亿参数</strong>的 Nemotron 旗舰，预计 <strong>2027 年</strong>发布。Nemotron 一直是「开放权重 + 可商用」那条线，2T 若真按开放权重发，对自建推理的人是变量——但现在是<strong>研究员口述</strong>，无 model card、无许可、无时间表。PANews 当日也转了一条同样口径。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/780.htm">IT之家原文</a> ｜ 核实于 12-29 00:19（未核英伟达官方发布）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">OpenSSH 10.7 发布 ｜ <span style="color:#6b7280;">运维侧常规升级窗口</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>HN 235 分、lobsters 也有条目：<strong>OpenSSH 10.7</strong> 出了。自管机器的人排一次升级窗口，先在一台验，再推其余；跳版本前把 <code>sshd_config</code> 里已废弃的指令清掉。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.openssh.org/releasenotes.html">官方 release notes</a> ｜ 核实于 12-29 00:17（发布与分数取自 HN / lobsters，未逐条读破坏性变更）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">FastAPI 原生支持 MCP（由 FastMCP 驱动） ｜ <span style="color:#6b7280;">78 分，后端接 Agent 的最短路径</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>FastAPI 文档新增 <strong>MCP 支持</strong>一节，底层是 FastMCP。已经在写 FastAPI 的人，可以把现有路由直接暴露成 MCP 工具，不用再手搓协议层。OSS 项目把 MCP 收进官方文档，说明这条协议正从「框架之外」变成「框架之内」。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://fastapi.tiangolo.com/tutorial/mcp/">FastAPI 文档</a> ｜ 核实于 12-29 00:17（取自 HN 条目链接，未实测接入）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">蚂蚁灵波完成 60 亿元 A 轮 ｜ <span style="color:#6b7280;">具身原生基础模型</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>IT之家 11:22 与 PANews 11:29 同日报道：具身智能公司<strong>蚂蚁灵波</strong>完成 <strong>60 亿元 A 轮融资</strong>，资金用于「具身原生基础模型」研发与商业化落地。对关心 Agent 落地的人，这是「具身」赛道继续吸金的又一个数字。</p>
    <p>两家都是短讯转述，<strong>投资方名单、估值与交割条件都没披露</strong>，所以只记金额与方向，不延伸解读。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/048/937.htm">IT之家</a> ｜ <a href="https://www.panewslab.com/zh/articles/01a2bfd8-4d67-702d-8be9-668f54b5759c">PANews</a> ｜ 核实于 12-29 12:29（两源同源短讯，未拿到官方新闻稿）</p>
  </div>
</details>

## 观察（15）、币圈那一轮与方法

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">👀 观察（15 条，逐条写存疑原因）</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;width:30%;">条目</th><th style="padding:6px 8px 6px 0;">存疑原因</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HN 头条：<strong>Anthropic is stealing researchers' work and banning their accounts?</strong>（1900 分 / 553 评）</td><td>只有 X 原帖链接，<strong>本轮打不开 X</strong>，无 Anthropic 正式回应；标题带问号，属于指控不是结论</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HN 第二：<strong>Time to DeClaude</strong>（1397 分 / 309 评）、<strong>Fraude – Anthropic Wall of Shame</strong>（457 分）</td><td>情绪型聚合站，内容未经独立核实；只反映社区情绪，不作为事实</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;"><strong>Linux man-pages 因缺资金停止维护</strong>（HN 685 分 / 332 评）</td><td>LWN 邮件列表页本轮被反爬拦住（要求登录），只核到 HN 标题与讨论；<strong>未核 maintainer 原文</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;"><strong>Springer Nature 网站遭网络攻击离线数天</strong>（49 分）</td><td>只有 Science 报道一条，未见出版社正式声明与恢复时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">两条 HN 长文：<strong>The Mind of a DeepSeek Engineer</strong>（364 分）、<strong>Morris Worm 源码 38 年后找回</strong>（146 分）</td><td>个人博客与安全团队复盘，属阅读材料，不影响今天的操作</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">GitHub trending 11 条：Horizon、agent-wechat、NVIDIA/warp、or-tools、MinerU 等</td><td>未读 README 判断是否真解决自己关心的事，按名字不吹</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Product Hunt 15 条：AIWriteBook、Claude Cross-Project Messaging、T3 Code v0.1.18 等</td><td>只到标题与时间，未逐个核价、可用性与地区限制</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">六六云七周年：常规 VPS 循环 8 折（首购+续费），截至 2027-01-03 23:59；HawkHost 双旦最高 80%、Starter $1.72/月，截至 2027-01-01 23:59 EST</td><td><code>666clouds.com</code> 与 HawkHost 官网均 <strong>Cloudflare 403</strong>，只有主机侦探转述；HawkHost 还是一次性折扣、非循环，续费回原价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">HostDare：2027-03-01 起洛杉矶中国优化线路取消优惠码与多期折扣；VMRack「补货 $8.5/月起」</td><td>官网 403 未核；VMRack 与官网定价页<strong>不符</strong>（当前展示 $13.99 / $19.99 / $49.99 且 Sold Out）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Apple Watch Series 12：京东自营 42mm 国补后 <strong>2238 元</strong>、46mm 2578 元</td><td>是<strong>国补 + 350 元券叠加</strong>后的到手价，未打开京东页面核；补贴随地区与资格变</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">BTC <strong>49,237 USDT</strong>（24h <strong>+1.90%</strong>）、恐惧贪婪指数 <strong>12</strong>（Extreme Fear）</td><td>12-29 12:2x 的快照，只当语境；<strong>不给方向、不给目标价</strong></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">韩国国情院估计朝鲜今年窃取加密货币约 <strong>70 亿美元</strong>（PANews 11:59）</td><td>单一媒体转述情报机构口径，未见报告原文与统计方法</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">Swerve Finance 因 Curve 旧合约漏洞被攻击损失约 <strong>30.12 万美元</strong>；火币 HTX 支持 TRONt 美股代币统一交易</td><td>均为 PANews 快讯；安全事件<strong>只认项目方 advisory / 交易所公告 / 一方博客</strong>，媒体单独出现降为观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:7px 8px 7px 0;">iOS 限免（本轮整块缺失）</td><td><code>appstore</code> 源 <code>URLError</code>（<code>t.me/s/TossTF</code> 直连与代理都 <code>000</code>），取不到播报就无法回 iTunes 核价，<strong>不拿旧数据冒充</strong></td></tr>
<tr><td style="padding:7px 8px 7px 0;">OpenAI「被曝计划明年对外销售自研芯片」</td><td>「被曝」口径，无采购方与产能信息，只有媒体转述</td></tr>
</tbody></table>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">币圈这一轮：媒体源回来了，交易所公告与行情仍断</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>四轴里这一轮的进展是<strong>媒体转述恢复</strong>：<code>theblock</code> 8 条、<code>panews</code> 12 条。内容与凌晨基本同批——<strong>Mt. Gox 停手六个月后转出约 16.6 亿美元 BTC</strong>、<strong>野村把 Laser Digital 卖给英国公司</strong>、<strong>韩国公布金融与加密业后量子密码计划</strong>、<strong>Strategy 暂停买币、花 2.43 亿美元回购 STRC</strong>、<strong>2026 年比特币挖矿难度首次年度下降（-5.9%）</strong>；PANews 侧新增韩国国情院「朝鲜今年窃取约 70 亿美元」与 Swerve Finance 被攻击损失约 30.12 万美元两条快讯。</p>
    <p><strong>交易所公告</strong>（<code>binance</code>）、<strong>服务状态</strong>（<code>exstatus</code>）、<strong>行情榜单</strong>（<code>coingecko</code>、<code>cgmarkets</code>、<code>cmc</code>）、<strong>项目方一手</strong>（<code>ethblog</code>）、<code>coindesk</code>、<code>creleases</code> 仍是 <code>URLError</code>。行情用 <code>data-api.binance.vision</code> 手工取到快照：BTC/USDT <strong>49,237</strong>（24 小时 <strong>+1.90%</strong>），情绪指数 <strong>12 / Extreme Fear</strong>（较凌晨的 13 再降一格）。</p>
    <p>所以这一段仍然<strong>没有「今天该买该卖」的解读</strong>：只有快照与转述，没有交易所公告原文，就不写「某某币要上/要下」。行情、热搜、情绪指数默认只落在 👀。</p>
    <p>边界照旧：只收集、验证、报告——不连钱包、不签名、不导私钥、不代充代提，不给买卖建议与目标价，产物里不出现钱包地址与带 <code>?ref=</code> 的返利链接。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">来源健康度：25 个源，14 个有回应、11 个 ERR</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
<table style="width:100%;border-collapse:collapse;font-size:12.5px;">
<thead><tr style="border-bottom:1px solid #eef0f2;text-align:left;color:#8a9099;font-size:11.5px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hn</td><td>25</td><td>正常</td><td>Ansible 入侵、man-pages、Springer Nature、Claude 说明</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>摩尔线程 MDC 2026、Anthropic 移动端、MAGI-2、蚂蚁灵波</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>20</td><td>正常</td><td>man-pages、OpenSSH 10.7、Morris Worm</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>只到标题与时间</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>12</td><td>恢复</td><td>朝鲜 70 亿美元、Swerve 被攻击、HTX TRONt</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>11</td><td>正常</td><td>Horizon、agent-wechat、NVIDIA/warp、MinerU</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>冬促 9 款，截止 2027-01-05 02:00</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>9</td><td>正常</td><td>六六云、HostDare、HawkHost、VMRack、FlyWP</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>8</td><td>恢复</td><td>Mt.Gox、野村、韩国 PQC、Strategy、挖矿难度</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>3</td><td>正常</td><td>周刊 425「数学末日」、424、423</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>Synology 安全清单、raindog308 访谈，均非优惠</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>1</td><td>手工补核</td><td>脚本判 <code>empty</code>（两价字段都是 0），回官方接口核</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>手工补核</td><td>情绪指数 12</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>0</td><td>正常空</td><td>今日无限免帖；EZTV 一条按资讯取用</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（公告 bapi 不通；行情改读 vision 取到快照）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>api.github.com</code> 匿名 403）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>curl</code> 直连 <code>000</code>）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>t.me/s/TossTF</code> 代理与直连都 <code>000</code>，iOS 限免整块缺失</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;color:#c0392b;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code></td></tr>
<tr><td style="padding:6px 8px 6px 0;color:#c0392b;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td style="color:#c0392b;"><code>URLError</code>（<code>hf-mirror</code> 可通，本轮未改脚本）</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">11 个 ERR 里 7 个是币圈接口、2 个是社区/镜像、1 个是 iOS 播报通道、1 个是交易所公告；<strong>境内源与两个币圈媒体源全绿</strong>。连续四天同形的 <code>binance</code> 公告与 <code>panews</code>（本轮已恢复）建议下一轮改成组内独立超时，避免一个源把整轮拖死。</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">执行环境、四步口径与边界</summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>① 取数</strong>：本机未挂载 <code>info-task-gc</code> 技能目录，按 <code>OxYGC/skills-manager-backup</code> 私有仓库里的 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code> 执行。<strong>② 编排偏离</strong>：脚本默认代理端口 <code>7897</code> 在本环境不可用，已用 <code>INFO_PROXY</code> 覆盖为实际出口 <code>127.0.0.1:18080</code>；<code>binance</code> 公告接口单源耗时过长会把整轮拖住，本轮先用「分源并发 + 单源超时」跑到第 10 个源，再对 <code>theblock</code> / <code>panews</code> / <code>creleases</code> 单独补跑，最后手核 <code>epic</code>、<code>fng</code> 与 BTC 快照。这属于环境补救，不是 skill 的标准路径。<strong>③ 验真</strong>：优惠/限免以本轮实际回读的官方接口为准；安全类以官方页 / 一方博客 / 项目公告为准，只有媒体转述的降观察；<strong>④ 分级</strong>：🔥0 / ⭐14 / 👀15，宁严勿松。</p>
    <p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
  </div>
</details>
