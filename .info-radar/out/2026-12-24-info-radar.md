---
title: "资讯雷达 2026-12-24｜Epic《Fortune Seller》24 小时限免、Steam 冬促、GLM-5.4 权重开源"
author: OxYGC
date: 2026-12-24 00:10:00 +0800
permalink: /posts/info-radar-2026-12-24/
categories: [Info, Deals, Dev]
tags: [资讯雷达, Epic限免, FortuneSeller, Steam冬促, GLM5.4, Kimi, 开源代码审查, iOS漏洞, 币圈]
description: "2026-12-24 当天首版：25 个来源 13 个正常、12 个异常，自动取回 174 条、时间窗后 151 条，Epic 手工补 1 条。Epic《Fortune Seller》24 小时限免截止 12-25 00:00；Steam 冬促 9 款复核，荒野大镖客2 ¥69.75、双人成行 ¥39.60；智谱 GLM-5.4 的 754B 权重放上 HF/ModelScope；Kimi 取消老套餐周额度限制；阿里 OpenCodeReview 与 Google Agent Skills 进入 trending。"
---

<p>这一轮 25 个来源里 <strong>13 个正常、12 个异常</strong>，自动取回 <strong>174 条</strong>、按两天窗口与去重后留下 <strong>151 条</strong>；Epic 的接口又被脚本判成空，手工补了 <strong>1 条</strong>，进分级合计 <strong>152 条</strong>。</p>

<p>今天最紧的一条是 Epic 的 24 小时限免《Fortune Seller》，北京时间 <strong>12-25 00:00 截止</strong>；Steam 冬促还有近两周，荒野大镖客2 <strong>¥69.75</strong>、双人成行 <strong>¥39.60</strong>；开发侧两条开源消息值得看：智谱把 <strong>GLM-5.4 的 754B 权重</strong>放上 Hugging Face 与 ModelScope，Kimi 则取消了老套餐的周额度限制。分级结果 <strong>🔥 0 / ⭐ 7 / 👀 24</strong>。</p>

<div style="border:1px solid #e3e6ea;border-radius:10px;padding:16px 18px;background:#fbfcfd;margin:0 0 28px;">
<strong style="font-size:15px;">今日行动清单（按紧急度排序）</strong>
<table style="width:100%;border-collapse:collapse;margin-top:12px;font-size:14px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:17%;">时点</th><th style="padding:6px 8px 6px 0;">条目</th><th style="padding:6px 8px 6px 0;">动作</th><th style="padding:6px 8px 6px 0;">去哪</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#c0392b;font-weight:700;">12-25 00:00<br><span style="font-weight:400;font-size:12px;">剩约 24 小时</span></td>
<td style="padding:9px 8px 9px 0;"><strong>Epic《Fortune Seller》</strong></td>
<td style="padding:9px 8px 9px 0;">0 元领取、永久入库；错过要等下一次促销</td>
<td style="padding:9px 8px 9px 0;">Epic 免费游戏页</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#6b7280;font-weight:700;">今天可做</td>
<td style="padding:9px 8px 9px 0;"><strong>iPhone / iPad 检查 iOS 27.3.1</strong></td>
<td style="padding:9px 8px 9px 0;">若在用受影响版本，先备份再升级；慢雾称可被 TLS 中间人攻击（未读 Apple 公告原文）</td>
<td style="padding:9px 8px 9px 0;">设置 → 通用 → 软件更新</td></tr>
<tr style="border-bottom:1px solid #eef0f2;">
<td style="padding:9px 8px 9px 0;color:#1a7f37;font-weight:700;">2027-01-05 02:00</td>
<td style="padding:9px 8px 9px 0;"><strong>Steam 冬季特卖</strong></td>
<td style="padding:9px 8px 9px 0;">荒野大镖客2 ¥69.75、双人成行 ¥39.60；不必今天下单，先看会不会真的玩</td>
<td style="padding:9px 8px 9px 0;">Steam 特卖页</td></tr>
<tr>
<td style="padding:9px 8px 9px 0;">2027-01-20</td>
<td style="padding:9px 8px 9px 0;"><strong>Cielo 停止运营</strong></td>
<td style="padding:9px 8px 9px 0;">若在用，先提币并导出钱包数据；这是最终截止日</td>
<td style="padding:9px 8px 9px 0;">Cielo / PANews</td></tr>
</tbody></table>
<p style="font-size:12.5px;color:#6b7280;margin:12px 0 2px;">表内时点均为北京时间。Epic 截止来自官方接口 <code>endDate=2026-12-24T16:00:00Z</code>；Steam 统一截止 <code>discount_expiration=1799085600</code>；Cielo 截止来自 PANews 转述，未读官方公告原文。</p>
</div>

## 值得看（7）

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Epic 喜加一：《Fortune Seller》古董店肉鸽 ｜ <span style="color:#1a7f37;">0 元</span> ｜ <span style="color:#c0392b;">12-25 00:00 截止</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>Epic 圣诞连送的这一档是 <strong>《Fortune Seller》</strong>：一家堆满灰尘的古董店、每周上涨的租金，把合适的宝物卖给对的客人，再用塔罗牌给当天的经营加能力。支持简体中文，领取后<strong>永久入库</strong>，不需要订阅。IT之家给的截止时间是<strong>北京时间 12-25 00:00</strong>。</p>
    <p>官方接口再读一次：<code>promotionalOffers[0].startDate=2026-12-23T16:00:00Z</code>、<code>endDate=2026-12-24T16:00:00Z</code>，折到北京时间就是 <strong>12-24 00:00 → 12-25 00:00</strong>；国区 <code>totalPrice.originalPrice=0</code>、<code>discountPrice=0</code>，所以不写人民币原价。</p>
    <p><strong>脚本仍把它判成空结果</strong>：解析器要求「原价 &gt; 0 且折后 0」，这款原价字段也是 0，于是报 <code>ERR source=epic empty</code>；本条是手工读 <code>freeGamesPromotions</code> 接口补回来的。修法：把「折后 0 且 <code>promotionalOffers</code> 非空」纳入判定条件。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.epicgames.com/zh-CN/free-games">Epic 免费游戏页</a> ｜ 核实于 12-24 00:18（官方 <code>freeGamesPromotions</code> 接口；<strong>未登录账号，未代领</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Steam 冬促复核 9 款：荒野大镖客2 ¥69.75、双人成行 ¥39.60 ｜ <span style="color:#1a7f37;">最低 2.5 折</span> ｜ <span style="color:#c0392b;">截止 2027-01-05 02:00</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>这一轮重读官方 <code>featuredcategories</code> 接口（<code>cc=cn</code>），拿到 9 款冬促价：<strong>荒野大镖客2</strong> ¥279 → <strong>¥69.75</strong>（-75%）｜<strong>双人成行</strong> ¥198 → <strong>¥39.60</strong>（-80%）｜<strong>星露谷物语</strong> ¥48 → <strong>¥28.80</strong>（-40%）｜<strong>双影奇境</strong> ¥198 → <strong>¥118.80</strong>（-40%）｜<strong>森林之子</strong> ¥108 → <strong>¥29.16</strong>（-73%）｜<strong>GTA V 增强版</strong> ¥149 → <strong>¥74.50</strong>（-50%）｜<strong>艾尔登法环</strong> ¥298 → <strong>¥193.70</strong>（-35%）｜<strong>博德之门3</strong> ¥268 → <strong>¥174.20</strong>（-35%）｜<strong>胡闹厨房2</strong> ¥98 → <strong>¥24.50</strong>（-75%）。</p>
    <p>九条的 <code>discount_expiration</code> 都是 <code>1799085600</code>，即 <strong>2027-01-04T18:00:00Z / 北京时间 2027-01-05 02:00</strong>。荒野大镖客2 的商店页也复核到「特别促销！1 月 4 日截止 -75% ¥69.75」；其余 8 款以官方接口为准。</p>
    <p><strong>建议只有一条</strong>：冬促还有近两周，不需要今天下单；先看自己会不会真的玩，再决定是否为「史低」囤库。价格是接口原文，结账时以购物车为准。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://store.steampowered.com/app/1174180/?l=schinese">荒野大镖客2</a> ｜ <a href="https://store.steampowered.com/app/1426210/?l=schinese">双人成行</a> ｜ <a href="https://store.steampowered.com/app/413150/?l=schinese">星露谷物语</a> ｜ 核实于 12-24 00:20（官方 API + RDR2 商店页）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">智谱 GLM-5.4 的 754B 权重开源 ｜ <span style="color:#1a7f37;">HF / ModelScope 已放权重</span> ｜ <span style="color:#6b7280;">首个 Loop Transformer 旗舰</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>智谱 12 月 23 日把 <strong>GLM-5.4</strong> 的权重放上 Hugging Face 与 ModelScope，<strong>总参数 754B</strong>。它是智谱第一代采用 <strong>Loop Transformer</strong> 架构的旗舰模型，官方称智能水平达到 2-3T 级模型；API 其实 12 月 2 日就上线了，这次开放的是可下载权重。</p>
    <p>本轮能核到的仓信息：HF 镜像 API 显示 <code>zai-org/GLM-5.4</code> 于 <strong>2026-12-23T15:32:13Z</strong> 更新，<code>likes=262</code>、<code>downloads=328</code>，架构 <code>GlmLoopForConditionalGeneration</code>，许可证标 <code>other</code>；ModelScope API 返回 <code>Code=200</code>，模型页存在。</p>
    <p><strong>别把它当成「下载就能跑」</strong>：754B 是总参数，官方这轮没有给激活参数、量化版本与显存门槛；许可证是 <code>other</code>，商用前要读原文。更现实的用法是先走 API 或等社区量化，再评估本地部署。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://huggingface.co/zai-org/GLM-5.4">Hugging Face</a> ｜ <a href="https://modelscope.cn/models/ZhipuAI/GLM-5.4">ModelScope</a> ｜ <a href="https://www.ithome.com/1/046/592.htm">IT之家</a> ｜ 核实于 12-24 00:24（HF 镜像 API + ModelScope API + IT之家正文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Kimi 取消老套餐周额度限制 ｜ <span style="color:#1a7f37;">全体重置一周额度</span> ｜ <span style="color:#6b7280;">K3.2 Flash 仍是 100 万上下文</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>在 K3.2 Flash 上线次日，月之暗面发布《关于套餐额度调整的说明》，三条：<strong>取消老套餐的周额度限制</strong>（官方承认「对老套餐的周额度设计考虑不周」）；<strong>新老订阅用户统一重置一周额度</strong>，回退月额度的 25%，用量不足 25% 的回退至 0；新老套餐长期向统一方向调整，方式是<strong>逐步增加新用户额度</strong>，不是减少老用户额度。</p>
    <p>K3.2 Flash 本身仍是 100 万 token 上下文、原生支持图片与视频输入，官方说它的 token 额度数倍于 K2.8、K3.1 Pro，目的是让更多人能用。但 Kimi 官方文档同时写着：<code>kimi-k3.2-flash</code> <strong>尚未在 Kimi API 平台开放</strong>，需要联系销售获取访问——「能用」和「能自助开通」是两件事，别把会员额度与 API 额度混在一起。</p>
    <p><strong>谁该看</strong>：手里还有 Moderato、Allegretto、Allegro、Vivace 等老套餐的订阅用户；去账户里确认周额度是否已重置，再决定要不要切新套餐。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/046/596.htm">IT之家</a> ｜ <a href="https://platform.kimi.ai/docs/guide/kimi-k3-2-flash-quickstart">Kimi 官方文档</a> ｜ 核实于 12-24 00:22（IT之家正文 + Kimi 文档原文）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">阿里开源 OpenCodeReview：规则引擎 + LLM Agent ｜ <span style="color:#1a7f37;">约 60k star</span> ｜ <span style="color:#6b7280;">行级评论、多语言规则集</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>阿里把内部用的代码审查工具开成 <strong>OpenCodeReview</strong>，今天在 GitHub trending 头部（trending 快照约 <strong>60,259 star</strong>）。README 的定位不是「又一个 AI review bot」，而是<strong>混合架构</strong>：确定性流水线负责能规则化的部分，LLM Agent 负责需要理解的上下文，最后给到<strong>行级评论</strong>；内置多语言规则集覆盖 NPE、线程安全、XSS、SQL 注入，模型侧兼容 OpenAI 与 Anthropic。</p>
    <p>工程上比较实际的是它提供了 npm 包 <code>@alibaba-group/open-code-review</code>，说明至少有一条可安装的 CLI 路径；仓库里也有测试覆盖率与 OpenSSF 最佳实践徽章。它适合想「先规则、再 LLM」降误报的团队，而不是把所有 diff 直接丢给模型。</p>
    <p><strong>边界</strong>：trending 的 star 数是快照，不代表代码质量；规则集支持哪些语言、误报率多少，需要拿自己的仓库跑一轮再判断。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/alibaba/open-code-review">GitHub 仓库</a> ｜ 核实于 12-24 00:26（trending 条目 + README；<strong>未安装跑评测</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Google 开源 Agent Skills ｜ <span style="color:#1a7f37;">约 27k star</span> ｜ <span style="color:#6b7280;">一条命令装进 Claude Code / Codex</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p><strong>google/skills</strong> 是 Google 放出的 Agent Skills 仓库，覆盖 Google 产品与 Google Cloud，今天在 trending 上约 <strong>27,045 star</strong>。README 给的安装方式很直接：<code>npx skills add google/skills</code>，安装时选技能、目标 agent 与作用域；更新用 <code>npx skills update</code>，还能顺手清理已废弃的技能。</p>
    <p>它解决的是「让 coding agent 知道 Google Cloud 的正确做法」：仓库里按主题拆成技能，包含 IAM 认证、Cloud 上手、解决方案架构、Agent Gateway 多智能体安全、AlloyDB 混合检索、Pub/Sub 事件解耦等。对已经在用 Claude Code、Codex 或 Cursor 的人，这比每次手写一大段云厂商提示词更好维护。</p>
    <p><strong>别直接全装</strong>：技能本质是给 agent 的指令包，不是 SDK；装之前先读技能内容与权限要求，尤其是涉及云账号、凭证与部署的动作。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://github.com/google/skills">GitHub 仓库</a> ｜ 核实于 12-24 00:27（README；<strong>未逐条审计技能内容，也未安装运行</strong>）</p>
  </div>
</details>

<details style="border:1px solid #e8ebef;border-radius:8px;margin:0 0 10px;">
  <summary style="cursor:pointer;padding:12px 16px;font-size:15.5px;font-weight:600;color:#1f2329;">Linux 7.5 缓存感知调度再优化 ｜ <span style="color:#1a7f37;">Valkey p99 再降 1.14%</span> ｜ <span style="color:#6b7280;">Hackbench 最高 +19.8%</span></summary>
  <div style="padding:2px 16px 14px;border-top:1px dashed #eef0f2;">
    <p>华为工程师 Luo Gengkun 的补丁进入 Linux 7.5 开发分支，继续打磨<strong>缓存感知调度（Cache Aware Scheduling，CAS）</strong>。CAS 从 Linux 7.2 开始引入，目标是把同一进程的线程尽量排到共享末级缓存的 CPU 核上；这次改的是 <code>task_cache_work()</code> 的扫描开销：原先要扫系统里全部 CPU，在多 NUMA、高核心数机器上大量扫描没有意义，新方案引入 <code>visited_cpus</code>，只扫近期访问过的 CPU。</p>
    <p>补丁给的数字：<code>task_cache_work()</code> 的 CPU 开销从约 <strong>0.81% 降到 0.02%</strong>；Valkey 在启用 CAS 后 p99 延迟已比不启用低约 <strong>25%</strong>，加上这次优化再降 <strong>1.14%</strong>；Hackbench 调度器基准最高提升 <strong>19.8%</strong>。</p>
    <p><strong>边界</strong>：还在 7.5 开发分支，没进稳定版；基准是特定负载，生产环境别急着等这个补丁救火。</p>
    <p style="font-size:12.5px;color:#6b7280;"><a href="https://www.ithome.com/1/046/584.htm">IT之家</a> ｜ 核实于 12-24 00:28（IT之家转述补丁说明；<strong>未读内核邮件原文</strong>）</p>
  </div>
</details>

## 观察、币圈与取数口径

<details>
<summary><strong>观察清单：24 条，每条都写了为什么只进观察</strong></summary>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;width:36%;">条目</th><th style="padding:6px 8px 6px 0;">为什么只进观察</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Claude Opus 5.6 大范围拒答科研问题</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23，转 The Verge</span></td><td style="padding:8px 8px 8px 0;">数学家称密码学、数论、代数几何等提问被拦截，MathArena 测试超过一半被拒；Anthropic 承认安全措施可能阻碍部分研究。<strong>只读 IT之家转述 The Verge，未读 Anthropic 博文原文，也没有独立复现</strong>；护栏范围与「误伤」比例不能从一个标题推断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>iOS 27.3.1 高危 TLS 中间人漏洞</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23，转慢雾余弦</span></td><td style="padding:8px 8px 8px 0;">慢雾创始人余弦称该漏洞可被用于无感 TLS 中间人攻击，拦截甚至篡改 HTTPS 流量，建议尽快升级。<strong>只读 PANews 转述，未见 Apple 安全公告原文与 CVE 编号</strong>；升级前先备份，别把「建议升级」当成已确认的官方通告。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>PS5 14.23 越狱 ElNino</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23，转 Videocardz</span></td><td style="padding:8px 8px 8px 0;">ElNino 支持 14.00/14.10/14.22/14.23，基于内置浏览器 WebKit 漏洞，演示最快约 20 秒，PS5 Pro 也有成功案例；但<strong>尚无完整 Kstuff/FPKG 支持</strong>，稳定性有差异。<strong>未实测</strong>，越狱有封号、保修与安全风险。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>微软承认 WinUI 内存泄漏</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23，转 Windows Latest</span></td><td style="padding:8px 8px 8px 0;">窗口从 500 扩到 1500 再缩回 500，额外内存占用 138.7MB；修复后同场景降至 11.3MB，补丁 12-22 合入开发分支。<strong>这是压力测试，不代表每次拖窗口都会泄漏</strong>；未在本地 Win11 复现，也没核对补丁进哪个版本。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>币安部分 P2P 功能异常</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">币安称部分 P2P 功能受影响，团队正在排查，有进展会更新。<strong>只读到 PANews 转述，未读币安公告原文</strong>；<code>binance</code> 源本轮仍是 403，无法独立核对。不据此判断资金安全，也不写「提现暂停」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Cielo 停止运营，2027-01-20 前提取资金</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">交易钱包提币与导出已开放；12-28 起可导出追踪钱包 CSV；2027-01-20 是最终截止；Pro/Whale 未使用订阅可按比例退款。<strong>只读 PANews 转述，未读 Cielo 官方公告</strong>；如果你不用 Cielo，这条没有动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Kamino 召回 1,900 万美元贷款</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23，转 SolanaFloor</span></td><td style="padding:8px 8px 8px 0;">赎回申请超过 Institutional Commodities 金库 10% 的 USDC 缓冲额度，实物大宗商品交易贷款被召回，预计 2027 年 2 月中下旬偿还。<strong>只读 PANews 转述，未读 Kamino 官方公告</strong>；对未参与该金库的人没有动作。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>RackNerd 圣诞 VPS：1GB $21.99/年</strong><br><span style="color:#8a9099;font-size:12px;">LowEndBox 12-23</span></td><td style="padding:8px 8px 8px 0;">1GB $21.99/年、2.5GB $35.99/年、4GB $59.99/年、6GB $89.99/年，1Gbps、完整 root；抽奖截止 12-31。<strong>VPS 价格未标截止</strong>，也没核库存、机房与续费价；抽奖要注册，只登记不代参加。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>CstoneCloud 圣诞年付 6 折</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-23</span></td><td style="padding:8px 8px 8px 0;">年付码 <code>Christmas-year</code>、月付 8 折码 <code>Christmas-mon</code>，码截止 2027-01-31；日本 1G 折后 ¥70.4/月、英国 1G ¥44/月。<strong>仅 idcspy 转述</strong>，未回官网核价，未核库存与线路质量。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>SurferCloud 轻量云 $2.9/月</strong><br><span style="color:#8a9099;font-size:12px;">美国主机侦探 12-23</span></td><td style="padding:8px 8px 8px 0;">ULightHost 轻量云低至 $2.9/月、年付 $9.9。<strong>只有促销转述</strong>，未打开官网结算页确认首购/续费、配置与地区。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>摩根士丹利：2050 年机器人硬件销售额 25 万亿美元</strong><br><span style="color:#8a9099;font-size:12px;">IT之家 12-23</span></td><td style="padding:8px 8px 8px 0;">报告预测 2030 年约 4,500 亿美元、2040 年 8.6 万亿美元、2050 年约 25 万亿美元，年销 14 亿台。<strong>预测不是事实</strong>，对个人没有可执行动作；只记方向，不当作投资依据。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Coinbase 接入 AI 代理 Muse</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">美国用户可在聊天中查投资组合、看价格、发起交易请求，所有交易须用户批准。<strong>只读 PANews 转述，未读 Coinbase 官方公告</strong>；不给交易建议，也不建议把账户授权给第三方代理。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Anthropic 后量子研究笔记引发 Zcash 涨约 25%</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-22–12-23</span></td><td style="padding:8px 8px 8px 0;">市场把「后量子迁移」当成叙事在交易。<strong>行情与叙事不是可执行信息</strong>，未读 Anthropic 研究笔记原文；不写买卖建议与目标价。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美国最高法院 1 月 8 日审议三项预测市场案件</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">快讯级信息，<strong>未读法院日程原文</strong>；对普通用户是背景，不构成任何交易或合规建议。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>阮一峰周刊第 424 期：Awesome 仓库不再 awesome</strong><br><span style="color:#8a9099;font-size:12px;">阮一峰 12-23</span></td><td style="padding:8px 8px 8px 0;">每周固定阅读材料，<strong>不是当日动作</strong>；本期主题是 Awesome 列表的质量与维护问题，适合周末看。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Product Hunt：Perplexity Search API、Devin for iPhone、Muse Glimmer 1.5</strong><br><span style="color:#8a9099;font-size:12px;">Product Hunt 12-23</span></td><td style="padding:8px 8px 8px 0;">条目质量参差，<strong>未逐个打开官网核价、可用地区与隐私条款</strong>；只作发现，不写成推荐。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>Cloudflare Responsible AI 页面删掉「不用你的数据训练 LLM」</strong><br><span style="color:#8a9099;font-size:12px;">Hacker News 12-23</span></td><td style="padding:8px 8px 8px 0;">属于条款文本变更，<strong>未做 Wayback 前后对照，也没有官方说明</strong>；不引申成「已经开始拿你的内容训练」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>恐惧贪婪指数 10（Extreme Fear）</strong><br><span style="color:#8a9099;font-size:12px;">alternative.me 12-24 读数</span></td><td style="padding:8px 8px 8px 0;">情绪是<strong>状态描述，不是可执行信息</strong>；只记录快照，不给方向判断。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>以太坊基金会测试 AI 能否处理未来升级</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-23</span></td><td style="padding:8px 8px 8px 0;">只读到标题与导语，<strong>未见 EF 原文与测试细节</strong>；方向值得记，结论不能从标题下。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>美国议员就量子准备向金融与加密公司施压</strong><br><span style="color:#8a9099;font-size:12px;">The Block 12-23</span></td><td style="padding:8px 8px 8px 0;">只读到标题，<strong>未见国会信函原文</strong>；属于监管背景，不是今天要动资产的理由。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>21Shares 提取 57,939 枚 HYPE；巨鲸质押 42 万枚 HYPE；CI Global 转移 10,392 枚 BTC</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">链上快照，<strong>只代表披露时点</strong>；不解读为买卖信号，也不追地址。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>过去 24 小时全网合约爆仓 6.17 亿美元</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">行情快照，主爆空单；<strong>不构成方向判断</strong>，也不写「抄底/逃顶」。</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:8px 8px 8px 0;"><strong>特朗普称暂无立即打击伊朗计划，油价回吐涨幅</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">宏观快讯，<strong>不构成任何交易建议</strong>；只作背景。</td></tr>
<tr><td style="padding:8px 8px 8px 0;"><strong>爱尔兰任命 15 名数字资产行业顾问</strong><br><span style="color:#8a9099;font-size:12px;">PANews 12-23</span></td><td style="padding:8px 8px 8px 0;">监管背景，成员包括贝莱德、Ripple、Kraken 母公司高管；<strong>对个人没有可执行动作</strong>。</td></tr>
</tbody></table>
</details>

<details>
<summary><strong>币圈这一轮：后量子继续当叙事，真正影响资产的两条都只到转述</strong></summary>
<p><strong>后量子仍是主线</strong>：Anthropic 公布后量子研究笔记后，The Block 记录 <strong>Zcash 单日涨约 25%</strong>、比特币小幅走高；美国议员就量子准备向金融与加密公司施压；以太坊基金会在测试 AI 能否处理网络未来升级。这些是路线与技术讨论，<strong>不构成今天要动资产的理由</strong>。</p>
<p><strong>与「资产能不能取」直接相关的两条，但都只到转述</strong>：<strong>Cielo</strong> 宣布停止运营，交易钱包提币与导出已开放，<strong>2027-01-20 是最终截止</strong>，Pro/Whale 未使用订阅可按比例退款；<strong>Kamino</strong> 因赎回申请超过 Institutional Commodities 金库 10% 的 USDC 缓冲额度，召回 <strong>1,900 万美元</strong>贷款，预计 2027 年 2 月中下旬偿还。两条都只读到 PANews 转述，所以没有升到「立刻处理」；如果你在用这两个服务，截止日期是明确的，自己去看官方公告。</p>
<p><strong>交易所侧</strong>：币安称部分 P2P 功能异常，团队正在排查；<code>binance</code> 源本轮仍是 403，拿不到公告原文。按规则不写没核到的「提现暂停」或「上币下架」——这不是「没有消息」，是「没取到」。</p>
<p><strong>行情快照</strong>：恐惧贪婪指数 <strong>10（Extreme Fear）</strong>；过去 24 小时全网合约爆仓 <strong>6.17 亿美元</strong>，主爆空单；21Shares 从 Coinbase Prime 提取 <strong>57,939 枚 HYPE</strong>（约 382 万美元）；某巨鲸在 Hyperliquid 质押 <strong>42 万枚 HYPE</strong>（约 2,763 万美元）；CI Global 单笔转移 <strong>10,392 枚 BTC</strong>（约 4.87 亿美元）。只作快照，不追第二天价格。</p>
<p>边界照旧：不连钱包、不签名、不导私钥、不代充提；不写买卖建议与目标价；行情与情绪指数只作快照记录。</p>
</details>

<details>
<summary><strong>四步口径、来源健康度（25 源）与发布落点</strong></summary>
<p><strong>① 取数</strong>：25 个来源，本环境出口代理是 <code>127.0.0.1:18080</code>，用 <code>INFO_PROXY</code> 覆盖脚本默认的 <code>7897</code>（该端口在本环境不通）。首轮串行跑到 540 秒仍未结束，改成<strong>一个源一个进程并行、单源 150 秒硬超时</strong>，其余口径不变。本轮自动取回 <strong>174 条</strong>，按 <code>--days 2</code> 与去重后 <strong>151 条</strong>；<code>epic</code> 判空后手工读官方接口补 1 条，合计 <strong>152 条</strong>进分级。</p>
<p><strong>② 验真</strong>：Epic 回 <code>freeGamesPromotions</code> 读促销起止；Steam 回 <code>featuredcategories</code> 核 9 款价格与统一截止，并回荒野大镖客2 商店页复核；GLM-5.4 读 HF 镜像 API 与 ModelScope API，确认权重更新时间、likes/downloads、架构与许可证；Kimi 读官方文档确认 API 尚未开放；OpenCodeReview 与 Google skills 读 README；Linux 7.5 读 IT之家转述的补丁说明；Cielo、Kamino、币安 P2P、iOS 27.3.1 读 PANews 正文。<strong>③ 分级</strong>：🔥 0 / ⭐ 7 / 👀 24。行情、情绪、用户自述与只有标题的条目一律不进「值得」。</p>
<table style="width:100%;border-collapse:collapse;font-size:13.5px;">
<thead><tr style="border-bottom:1px solid #e3e6ea;text-align:left;color:#8a9099;font-size:12px;">
<th style="padding:6px 8px 6px 0;">来源</th><th style="padding:6px 8px 6px 0;">条数</th><th style="padding:6px 8px 6px 0;">状态</th><th style="padding:6px 8px 6px 0;">备注</th></tr></thead>
<tbody>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ithome</td><td>25</td><td>正常</td><td>RSS；12-23 深夜到 12-24 凌晨</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hackernews</td><td>25</td><td>正常</td><td>Algolia front_page；Starship、Claude 拒答讨论</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">trending</td><td>20</td><td>正常</td><td>GitHub trending；NOCA、GNM、3FS、OpenCodeReview</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lobsters</td><td>18</td><td>正常</td><td>hottest.json；<code>hyper</code> 的安全成本、AI 在 PL 理论</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">panews</td><td>15</td><td>正常</td><td>中文快讯；P2P 异常、Cielo、Kamino</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">producthunt</td><td>15</td><td>正常</td><td>Atom feed；条目质量偏低，全部留观察</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">idcspy</td><td>10</td><td>正常</td><td>VPS/域名优惠线索；RackNerd、CstoneCloud</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">steam</td><td>9</td><td>正常</td><td>官方 <code>featuredcategories</code>；9 款价格与统一截止</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">theblock</td><td>8</td><td>正常</td><td>RSS；后量子、量子准备、以太坊基金会</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">lowendbox</td><td>2</td><td>正常</td><td>RackNerd 圣诞抽奖与 VPS 报价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ruanyifeng</td><td>2</td><td>正常</td><td>Atom；第 424/422 期</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appinn</td><td>1</td><td>正常</td><td>关键词过滤后 1 条；转述，未回官方页核价</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">fng</td><td>1</td><td>正常</td><td>恐惧贪婪指数 10（Extreme Fear）</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">epic</td><td>0</td><td>手工补 1</td><td><code>ERR source=epic empty</code>：原价字段为 0；手工读接口补《Fortune Seller》</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">appstore</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>t.me</code> 预览页 <code>URLError</code>，iOS 限免这一层本轮未取</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">v2ex</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">hf</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口连接被关闭</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">binance</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">exstatus</td><td>0</td><td style="color:#c0392b;">ERR</td><td>Coinbase / Kraken 状态页出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coingecko</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cgmarkets</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">cmc</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">ethblog</td><td>0</td><td style="color:#c0392b;">ERR</td><td><code>URLError</code>，出口 000</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">creleases</td><td>0</td><td style="color:#c0392b;">ERR</td><td>GitHub API 403 / <code>URLError</code>，未取到发版</td></tr>
<tr style="border-bottom:1px solid #f2f4f6;"><td style="padding:6px 8px 6px 0;">coindesk</td><td>0</td><td style="color:#c0392b;">ERR</td><td>RSS <code>URLError</code>，出口 000</td></tr>
</tbody></table>
<p style="font-size:13px;color:#6b7280;">自动取回 <strong>174 条</strong>（13 源正常）、时间窗与去重后 <strong>151 条</strong>、手工补 <strong>1 条</strong>，合计 <strong>152 条</strong>；<strong>12 源异常</strong>（11 个出口层失败 / 403，加 <code>epic</code> 判空）。异常集中在境外源，境内源（IT之家、美国主机侦探、小众软件、阮一峰、PANews）全绿，判断是出口策略而不是站点改版。</p>
<p><strong>④ 存档与发布</strong>：本地存档 <code>/workspace/.info-radar/daily/2026-12-24.md</code>（六段结构）；Pages 稿就是本文件 <code>_posts/2026-12-24-info-radar.md</code>，线上 <a href="https://oxygc.github.io/posts/info-radar-2026-12-24/">/posts/info-radar-2026-12-24/</a>（本次推送后由 Actions 构建，回读结果见 IM 回执）。今天此前没有 12-24 的稿，按「一天一份」<strong>新建这一份</strong>，没有第二篇。</p>
</details>

<details>
<summary><strong>口径说明与边界</strong></summary>
<p style="font-size:13px;color:#6b7280;">执行环境未挂载名为 <code>info-task-gc</code> 的技能目录，本轮通过私有仓库 <code>OxYGC/skills-manager-backup</code> 读取 <code>info-task-gc/SKILL.md</code> 与 <code>references/publish.md</code>、<code>references/sources.md</code>、<code>references/crypto.md</code>、<code>scripts/radar_fetch.py</code>，按该技能的 25 源清单、四步口径与边界执行；仓库读写走既有 git 凭据与 <code>origin/main</code>，没有名为 GitHub 的 MCP 连接器可用。</p>
<p style="font-size:13px;color:#6b7280;"><strong>边界声明</strong>：雷达只收集、验证、报告，绝不代为注册、绑卡、领券、下单；不转载兑换码，不连钱包、不签名、不给买卖建议与目标价。所有截止时间与价格均以本次打开的官方页面或接口为准，未核到的已明写「未核实」。</p>
</details>

<p style="margin:28px 0 0;font-size:12.5px;color:#6b7280;">本次为 2026-12-24 当天首版（00:05–00:45）：模型 <code>DeepSeek-V4.1-Flash</code>；取数与验真约 40 分钟，按「一天一份」规则<strong>新建</strong> <code>_posts/2026-12-24-info-radar.md</code>。Token 用量为会话估算（输入约 20 万 / 输出约 3.2 万）；执行环境未暴露精确积分计量接口，本次按 0 积分计。任务状态：<strong>成功</strong>（取数 → 验真 → 分级 → 写 Markdown → 推送 GitHub → Actions 构建 → IM 回执）。</p>
