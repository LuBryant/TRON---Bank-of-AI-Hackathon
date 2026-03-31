# TRON Whale Radar 视频文案与展示清单

## 1. 这份文档是干什么的

这是一份可以直接拿去录 Hackathon 提交视频的脚本。

它解决 3 个问题：

1. 你到底要展示什么
2. 你每一段该怎么讲
3. 你上传视频时，简介里该写什么

这份脚本默认你录一个 **3 到 5 分钟** 的视频。

---

## 2. 录视频之前先准备好什么

开始录屏前，先确认下面这些都已经准备好了：

- 项目已经启动
- 首页可以正常打开
- `Bank of AI Readiness` 面板显示正常
- 至少准备 1 个稳定演示地址
- 你知道如何触发 Premium 的 `402 challenge`
- 如果你要演示真实支付，准备好有效的 `X-PAYMENT`

推荐你使用的演示地址：

```text
TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

另外建议你提前打开这几个页面或终端：

- 首页：`http://localhost:3000`
- 健康检查：`http://localhost:3000/api/health`
- 终端 1：项目服务运行中
- 终端 2：准备执行

```bash
node scripts/check-bankofai-ready.mjs
```

和

```bash
node scripts/submit-x-payment.mjs http://localhost:3000 TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

---

## 3. 视频里必须展示的内容

这几个内容建议你一定要出现，不然评委可能感知不到你的完整价值。

### 3.1 首页项目定位

必须让评委看到：

- 项目名 `TRON Whale Radar`
- 它是 `AI On-chain Data Agent on TRON`
- 它不是普通 dashboard，而是可收费的 AI Agent

### 3.2 Bank of AI 真实接入

必须让评委看到：

- `Bank of AI Readiness`
- `official facilitator`
- `seller ready`
- Premium endpoint

这是你证明“我真的用了 Bank of AI”的最关键镜头。

### 3.3 免费层分析

必须让评委看到：

- 输入一个 TRON 地址
- 返回免费概览
- 有 `Whale Alert`
- 有 AI 摘要
- 有近期链上转账

### 3.4 首页真实榜单

必须让评委看到：

- 排名不是样例
- 可以刷新
- 用的是同一套口径

### 3.5 Premium 付费层

必须让评委看到：

- Premium 按钮
- `402 Payment Required`
- 支付要求
- 解锁后的深度报告

### 3.6 最后的价值总结

最后一定要用一句话把项目价值说清楚：

> This is a TRON-native AI data agent that turns on-chain intelligence into a monetizable service through Bank of AI x402.

---

## 4. 推荐的视频结构

建议你按下面这个顺序录。

### 第一段：开场，15 到 25 秒

展示内容：

- 首页 Hero 区域
- 项目名
- `Why This Wins`

你可以说：

> 大家好，我们的项目叫 TRON Whale Radar。  
> 这是一个运行在 TRON 链上数据之上的 AI Agent。  
> 它可以分析鲸鱼级别的钱包行为、输出 AI 洞察，并通过 Bank of AI 的 x402 机制把高级分析能力变成一个可收费服务。

### 第二段：证明用了 Bank of AI，20 到 35 秒

展示内容：

- 首页的 `Bank of AI Readiness` 面板
- 如果可以，顺手打开 `/api/health`

你可以说：

> 这里我们先展示最关键的一点：这个项目不是“概念上支持 x402”，而是真正接入了 Bank of AI。  
> 页面会直接显示当前 seller 是否 ready、是不是官方 facilitator、收款地址是否配置完成，以及 Premium 接口地址。  
> 这意味着我们的 AI Agent 已经具备真实的链上经济能力。

### 第三段：免费层地址分析，45 到 70 秒

展示内容：

- 输入地址
- 点击 `Analyze Wallet`
- 展示 `headline`
- 展示 `Whale Alert`
- 展示最近转账

你可以说：

> 接下来我们输入一个公开且活跃的 TRON 地址。  
> 免费层会返回钱包概览、行为标签、Whale Alert、关键观察结论，以及最近的大额转账。  
> 这一步的重点不是展示原始数据，而是把链上活动转成用户真正能理解的结论。

### 第四段：首页真实榜单，25 到 40 秒

展示内容：

- `TRON Market Pulse & Live Counterparty Ranking`
- 点击刷新
- 说明它来自 tracked wallets 的真实对手方聚合

你可以说：

> 首页这里不是静态样例，而是基于一组真实公开监控地址聚合出来的对手方排行榜。  
> 我们使用统一指标来做排序，所以它是一个真正可比较的 live ranking，而不是随便摆几张卡片。

### 第五段：Premium 与 x402，45 到 70 秒

展示内容：

- 点击 `Unlock Premium Insight`
- 展示 `402 Payment Required`
- 展示 payment requirement
- 如果你能提交真实 `X-PAYMENT`，继续展示解锁结果

你可以说：

> 现在我们来触发高级报告。  
> 可以看到，Premium 接口不会直接返回结果，而是先返回一个 `402 Payment Required`。  
> 这一步使用的是 Bank of AI 的 x402 协议。  
> 也就是说，这个 AI Agent 的深度分析能力本身就是一个可以被购买的服务。

如果你能演示成功解锁，再继续说：

> 支付通过后，系统返回更完整的钱包画像、行为假设、证据包，以及下一步监控建议。  
> 这让它从一个信息面板，升级成了一个真正可付费的 Agent 产品。

### 第六段：结尾总结，20 到 30 秒

展示内容：

- 回到首页
- 停在 `Why This Wins` 或 `Bank of AI Readiness`

你可以说：

> 总结一下，TRON Whale Radar 结合了 TRON 链上实时数据、AI 驱动的钱包洞察，以及 Bank of AI 的 x402 支付基础设施。  
> 它证明了 AI Agent 不只是会分析数据，也可以把自己的能力作为链上服务出售。  
> 这正是我们认为 Web3 AI Agent 下一步会走向的方向。

---

## 5. 一版可直接照读的完整中文讲稿

下面这段你可以直接拿去录，不需要再自己拼。

> 大家好，我们的项目叫 TRON Whale Radar。  
> 这是一个运行在 TRON 链上数据之上的 AI On-chain Data Agent。  
> 它的核心目标，是把复杂的链上资金流和钱包行为，转化成普通用户和研究者都能快速理解的 AI 洞察。  
>  
> 首先，这里是我们的首页。  
> 可以看到，这个项目不是一个普通的数据看板。  
> 我们把它设计成了一个具备商业化能力的 AI Agent。  
> 左边是产品定位，右边可以看到它同时接入了 TRON 数据源和 Bank of AI 的支付基础设施。  
>  
> 接下来我们先展示最关键的一点，也就是 Bank of AI 的真实接入。  
> 在这个 `Bank of AI Readiness` 面板里，系统会直接显示 seller 是否 ready、是否连接到了官方 facilitator、Premium endpoint 在哪里，以及 agent card 的地址。  
> 这意味着我们的高级分析接口不是假装收费，而是真的可以通过 x402 协议进行付费访问。  
>  
> 下面我们输入一个公开且活跃的 TRON 地址，来看免费层分析。  
> 这里系统会返回钱包的 headline、行为标签、Whale Alert、AI summary、关键观察，以及最近的链上转账记录。  
> 我们的做法不是直接堆原始数据，而是先用规则提取大额转账、净流入净流出、短时高频行为等结构化特征，再交给 LLM 生成更自然的结论。  
> 这样既保证稳定性，也保证可解释性。  
>  
> 再看首页这个排行榜区域。  
> 这不是示例数据，而是从一组真实公开监控地址出发，聚合出来的 live counterparty ranking。  
> 我们用统一指标做排序，所以评委看到的是一个真正可比较、可刷新的榜单，而不是静态截图。  
>  
> 接下来我们点击 Premium Insight。  
> 可以看到，服务端并不会直接返回深度报告，而是先返回 `402 Payment Required`。  
> 这一步使用的是 Bank of AI 的 x402 协议。  
> 也就是说，AI Agent 的高级分析能力在这里已经变成了一个可购买的链上服务。  
>  
> 当支付完成后，系统会返回更完整的 Premium 报告，包括钱包画像、行为假设、证据包，以及后续监控建议。  
> 从产品视角看，这比一个普通 dashboard 更接近真正的 AI Agent 产品。  
>  
> 总结一下，TRON Whale Radar 结合了 TRON 实时链上数据、AI 驱动的洞察生成，以及 Bank of AI 的 x402 经济层。  
> 它证明了 AI Agent 不只是能读懂链上世界，也可以把自己的能力变成一个可收费、可发现、可扩展的服务。  
> 谢谢大家。

---

## 6. 如果你的视频时长只能有 2 到 3 分钟

那就只保留最有杀伤力的 4 个镜头：

1. 首页 + Why This Wins
2. Bank of AI Readiness
3. 免费层分析结果
4. Premium 的 402 challenge + 解锁

短视频版本千万不要花太多时间解释技术细节。

你的重点应该是：

- 这个东西解决什么问题
- 为什么它是 AI Agent
- 为什么它真的用了 Bank of AI
- 为什么它不是普通数据看板

---

## 7. 录视频时不要展示什么

这些内容建议不要出现在录屏里：

- `.env` 原文
- 任何 API Key
- 私钥
- 完整的敏感钱包信息
- 终端里带密钥的命令历史

如果要展示健康检查 JSON，尽量只展示：

- `ready`
- `officialFacilitator`
- `premiumEndpoint`
- `agentCardUrl`

---

## 8. 你上传视频时可以直接使用的简介文案

### 8.1 中文版

```text
TRON Whale Radar 是一个基于 TRON 链上数据的 AI On-chain Data Agent。

它能够分析钱包活动、识别 Whale 级别的资金流动、生成 AI 洞察，并通过 Bank of AI 的 x402 协议将高级分析能力作为可付费服务提供给用户。

本项目结合了：
1. TRON 实时链上数据分析
2. AI 驱动的钱包画像与行为解释
3. Bank of AI x402 支付基础设施
4. 面向高级洞察服务的 Premium 解锁流程

这不仅是一个 dashboard，更是一个具备真实链上经济能力的 AI Agent。
```

### 8.2 英文版

```text
TRON Whale Radar is an AI on-chain data agent built on top of TRON live wallet activity.

It detects whale-sized fund movements, generates AI-powered wallet narratives, and monetizes premium intelligence through Bank of AI x402.

The project combines:
1. Live TRON data analysis
2. AI-generated wallet profiling and behavior interpretation
3. Bank of AI x402 payment infrastructure
4. A premium unlock flow for high-value on-chain intelligence

This is not just a dashboard. It is a monetizable Web3 AI agent.
```

---

## 9. 你在提交页面里最值得强调的 3 句话

如果提交表单字数有限，就优先写这三句：

1. `TRON Whale Radar turns raw TRON wallet activity into readable AI intelligence.`
2. `Premium insights are monetized through Bank of AI x402, giving the agent a real economic layer.`
3. `This is not a static dashboard, but a TRON-native AI agent with live analysis, premium access, and future 8004 discoverability.`

---

## 10. 最后给你的建议

录视频时，不要试图展示“我写了很多代码”。

你真正要展示的是：

- 产品价值
- 链上真实数据
- AI 洞察
- Bank of AI 商业化

评委最容易记住的不是实现细节，而是这句话：

> 这是一个能读懂 TRON 链上行为、还能通过 Bank of AI 把洞察卖出去的 AI Agent。
