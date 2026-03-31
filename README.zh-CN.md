# TRON Whale Radar 中文 README

## 1. 这到底是个什么项目

`TRON Whale Radar` 是一个面向 Hackathon 的 `AI On-chain Data Agent`。

它做的事情可以用一句话概括：

**帮用户看懂 TRON 链上的“大额资金流”和“钱包行为”，并把更深度的分析结果通过 Bank of AI 的 `x402` 机制卖出去。**

如果你把它讲给评委听，可以这样介绍：

> 这是一个运行在 TRON 数据之上的 AI Agent。  
> 免费层给出钱包概览、鲸鱼警报、近期大额转账。  
> 付费层通过 Bank of AI 的 `x402` 支付协议解锁更深度的钱包画像、行为假设和监控建议。  
> 这样它不只是一个看板，而是一个真正“可以赚钱”的 AI Agent。

---

## 2. 这个项目现在已经做成了什么

### 2.1 免费层

输入一个 TRON 地址后，系统会给你：

- 这个地址最近的转账活动
- 24 小时 / 7 天的资金流特征
- `Whale Alert` 级别
- AI 风格的钱包摘要
- 最近的大额 `USDT / TRX` 转账
- 主要交互对手方

### 2.2 首页榜单

首页已经不是之前那种 `Tracked Whale Alpha / Beta` 的占位数据了。

现在首页会：

- 从一组公开且活跃的 TRON 监控地址出发
- 聚合它们最近一段时间内的真实对手方
- 用统一的分数逻辑做排名
- 给出 `Top counterparties` 风格的真实排序

这意味着首页卡片现在具备“可比较性”，而不是随便摆几个示例卡。

### 2.3 Premium 付费层

Premium 现在已经接到了 Bank of AI 的 `x402` 流程。

未支付时：

- 服务端返回 `402 Payment Required`
- 页面展示支付要求
- 可以手动提交 `X-PAYMENT`

支付通过后：

- 返回更完整的钱包画像
- 给出行为假设
- 给出证据包
- 给出后续监控建议

### 2.4 Bank of AI 集成

这个项目现在不是“看起来像 x402”，而是**真的接入了 Bank of AI 的官方 facilitator**。

目前已经具备：

- 官方 facilitator 检查
- API Key 检查
- Seller 收款地址检查
- `/verify` 和 `/settle` 调用
- 首页可视化显示 `Bank of AI Ready`
- `agent-card.json`
- 可选的 `8004` 注册脚本

---

## 3. 这个项目的整体架构

可以把它理解成 4 层：

### 3.1 数据层

- `TronGrid`
  - 用来拉 TRON 地址的链上转账数据
  - 当前重点支持 `USDT` 等 TRC20 行为分析
- `TRONSCAN`
  - 用来补充 TRX / 宏观统计 / 热门信息

### 3.2 规则分析层

代码会先做结构化分析，例如：

- 大额转账
- 大额净流入
- 大额净流出
- 短时间密集转账
- 疑似路由型钱包
- 对手方集中度
- 活跃度变化

这一步的输出是“机器能理解的特征”。

### 3.3 AI 洞察层

如果你配置了 LLM API：

- 系统会把结构化特征交给 LLM
- 生成更自然、更像研究员写的结论

如果你没有配置 LLM API：

- 系统也不会挂
- 会自动退化为模板化总结

这点很重要，因为比赛里 Demo 稳定性比“绝对最聪明”更重要。

### 3.4 商业化层

这部分就是 Bank of AI：

- 免费接口直接返回基础结果
- Premium 接口受 `x402` 保护
- 用户付费后才能拿到更深的 AI 报告

所以它是“AI + Web3 数据 + 可收费 Agent”，而不是一个普通前端页面。

---

## 4. 你现在需要准备哪些 API

### 4.1 必须配置

#### A. TronGrid API

用途：

- 拉真实 TRON 链上数据
- 没有它，容易退回样例或低配结果

你需要在 `.env` 中至少填写：

```env
TRONGRID_API_KEY=你的_TronGrid_API_Key
```

#### B. LLM API

用途：

- 让免费摘要和 Premium 报告更像真正的 AI 研究结论

你需要在 `.env` 中填写：

```env
LLM_BASE_URL=你的兼容 OpenAI 的模型接口
LLM_API_KEY=你的模型 API Key
LLM_MODEL=你的模型名
```

你已经实际配过的一种形式类似这样：

```env
LLM_BASE_URL=https://api.bankofai.io/v1/chat/completions
LLM_API_KEY=...
LLM_MODEL=qwen3-max-2026-01-23
```

注意：

- 这里只是“模型接口”
- 它和 `x402 facilitator` 不是一回事

#### C. Bank of AI x402 配置

用途：

- 让 Premium 接口真正变成一个可付费的服务

你需要在 `.env` 中填写：

```env
X402_MODE=facilitator
X402_FACILITATOR_URL=https://facilitator.bankofai.io
X402_FACILITATOR_API_KEY=你的_Bank_of_AI_API_Key
X402_PAY_TO=你的_TRON_收款地址
X402_NETWORK=tron-nile
X402_ASSET=USDT
X402_ASSET_DECIMALS=6
X402_PRICE_ATOMIC=1000000
```

解释一下：

- `X402_MODE=facilitator`
  - 表示走真实的 facilitator 模式
- `X402_FACILITATOR_URL`
  - 必须指向官方 `https://facilitator.bankofai.io`
- `X402_FACILITATOR_API_KEY`
  - 你的 seller 端 API Key
- `X402_PAY_TO`
  - 用户付款时的钱应该打到哪个 TRON 地址
- `X402_PRICE_ATOMIC=1000000`
  - 以 `USDT(6 decimals)` 来说，就是 `1 USDT`

### 4.2 可选配置

#### D. 自定义首页监控地址

如果你想自己定制首页“真实榜单”的起始观察对象，可以设置：

```env
DEFAULT_WATCHLIST=WINkLink Contract|TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7,USDT Contract|TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t
```

格式是：

```text
标签|地址,标签|地址,标签|地址
```

---

## 5. 如何启动项目

### 5.1 安装依赖

这个项目本身依赖很轻，如果你还没装过依赖，可以先执行：

```bash
npm install
```

### 5.2 启动开发环境

```bash
node src/server.js
```

或者：

```bash
npm run dev
```

默认地址：

```text
http://localhost:3000
```

### 5.3 先做一个健康检查

浏览器打开：

```text
http://localhost:3000/api/health
```

你应该重点看这些字段：

- `x402.mode`
- `bankOfAi.ready`
- `bankOfAi.officialFacilitator`
- `bankOfAi.hasApiKey`
- `bankOfAi.hasPayTo`
- `bankOfAi.agentCardUrl`
- `bankOfAi.premiumEndpoint`

如果你已经把 Bank of AI 配好了，理想状态应该是：

- `x402.mode = facilitator`
- `bankOfAi.ready = true`
- `officialFacilitator = true`
- `x402Connected = true`

---

## 6. 启动后你会看到什么

### 6.1 首页顶部

你会看到：

- 项目名称 `TRON Whale Radar`
- 当前 paywall 模式
- 是否已经接入 Bank of AI

现在首页还多了一个单独的 `Bank of AI Readiness` 面板。

这个面板会明确告诉你：

- 现在是 `demo` 还是 `facilitator`
- facilitator 是否是官方地址
- API Key 是否已配置
- seller 收款地址是否已配置
- Premium API 在哪
- agent card 在哪
- 如果没配好，具体缺什么

这对比赛非常有帮助，因为评委不需要猜“你到底有没有用 Bank of AI”。

### 6.2 首页中间

你会看到真实的 `TRON Market Pulse & Live Counterparty Ranking`。

这里不是样例卡，而是：

- 基于监控地址聚合出的真实对手方榜单
- 同一指标排序
- 可以刷新

### 6.3 输入地址后

如果你输入一个合法的 TRON 地址并点击 `Analyze Wallet`，会得到：

- 地址概览
- 行为标签
- AI 摘要
- 观察结论
- 警报列表
- 关键指标
- 最近转账表格

### 6.4 点击 Premium

点击 `Unlock Premium Insight` 之后：

- 如果没支付，会收到 `402`
- 页面会展示支付要求
- facilitator 模式下可以手动贴入 `X-PAYMENT`
- demo 模式下可以直接模拟支付

解锁后你会看到：

- `Profile`
- `Hypotheses`
- `Evidence Pack`
- `Monitoring Playbook`
- `Next Watchpoints`
- `Payment & Cache`

---

## 7. 推荐直接拿来演示的公共地址

这些地址更适合演示“公开、活跃、可复现”的链上行为，不建议对外说成“某个人的私人钱包”。

| 名称 | 地址 | 用途 |
| --- | --- | --- |
| USDT Contract | `TR7NHqjeKQxGTCi8q8ZY4pL8otSzgjLj6t` | 稳定币相关资金活动 |
| USDD Contract | `TPYmHEhy5n8TCEfYGqW2rPxsghSfzghPDn` | 稳定币生态演示 |
| SUN Contract | `TSSMHYeV2uE9qYH95DqyoCuNCzEL1NvU3S` | DeFi 生态演示 |
| WINkLink Contract | `TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7` | 当前项目里最稳的演示地址之一 |
| USDJ Contract | `TMwFHYXLJaRUPeW6421aqXL4ZEzPRFGkGT` | JUST 生态相关演示 |

如果你只想先稳稳录一个 Demo，建议优先使用：

```text
TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

---

## 8. 现在有哪些接口

### 8.1 `GET /api/health`

作用：

- 看服务是否正常
- 看 Bank of AI 是否接通
- 看 watchlist 和基础配置

示例：

```text
http://localhost:3000/api/health
```

### 8.2 `GET /api/free/overview?address=...`

作用：

- 获取某个地址的免费概览

示例：

```text
http://localhost:3000/api/free/overview?address=TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

你会得到的核心字段包括：

- `headline`
- `summary`
- `observations`
- `alerts`
- `profile`
- `whaleAlertLevel`
- `windows`
- `counterparties`
- `transfers`

### 8.3 `GET /api/free/hot-wallets`

作用：

- 获取首页榜单

示例：

```text
http://localhost:3000/api/free/hot-wallets
```

### 8.4 `GET /api/premium/deep-dive?address=...`

作用：

- 获取需要付费解锁的高级报告

示例：

```text
http://localhost:3000/api/premium/deep-dive?address=TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

如果你没有支付：

- 返回 `402`

如果你完成支付：

- 返回完整 Premium 洞察

### 8.5 `GET /agent-card.json`

作用：

- 提供 Agent 的公开描述
- 为 8004 / 发现能力 / Demo 讲解提供支撑

示例：

```text
http://localhost:3000/agent-card.json
```

---

## 9. 我怎么快速验证 Bank of AI 真的接上了

### 9.1 方法一：看网页

打开首页后，看 `Bank of AI Readiness` 面板。

如果状态健康，你会看到：

- seller ready
- official facilitator
- seller wallet 已配置
- API key 已配置

### 9.2 方法二：命令行检查

项目里现在新增了一个脚本：

```bash
node scripts/check-bankofai-ready.mjs
```

它会打印：

- 当前服务地址
- 当前模式
- 是否 ready
- 是否官方 facilitator
- 是否有 API key
- 是否有 seller wallet
- Premium endpoint 地址
- agent card 地址

如果没有配好，它会直接把缺项列出来。

### 9.3 方法三：手动触发 Premium 402

项目里现在新增了一个 buyer 辅助脚本：

```bash
node scripts/submit-x-payment.mjs http://localhost:3000 TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

如果你没有传 `X_PAYMENT`，它会：

- 先请求 Premium 接口
- 打印返回的 `402 challenge`
- 告诉你价格、资产、收款地址

如果你想提交真实支付头，可以这样：

```bash
set X_PAYMENT=你的真实X_PAYMENT
node scripts/submit-x-payment.mjs http://localhost:3000 TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

如果你仍然在 demo 模式，也可以这样：

```bash
set X_DEMO_PAYMENT=demo-paid
node scripts/submit-x-payment.mjs http://localhost:3000 TLa2f6VPqDgRE67v1736s7bJ8Ray5wYjU7
```

---

## 10. 这个项目为什么符合题目要求

Hackathon 题目强调的是：

- AI Agent
- Web3 金融基础设施
- TRON
- Bank of AI

这个项目四项都满足：

### 10.1 AI Agent

它不是只展示数据，而是：

- 先做链上规则分析
- 再输出 AI 风格总结
- 再给出下一步监控建议

### 10.2 TRON

它的数据和场景都围绕 TRON：

- TRON 地址
- TRON 链上转账
- TRC20 稳定币
- TRON 生态合约地址

### 10.3 Bank of AI

它不是“口头提一下”，而是：

- 用官方 facilitator
- 用 `x402`
- 真正把 Premium 接口变成可付费资源

### 10.4 Agent 经济能力

这点正好是 Bank of AI 的核心叙事：

- Agent 不只是会分析
- Agent 还能把自己的能力作为服务卖出去

这会比“普通数据看板”更像一个可能得奖的作品。

---

## 11. 我建议你怎么做 Demo

### 11.1 三步主线

1. 打开首页  
   说明这是一个 TRON Whale Radar，同时展示 `Bank of AI Readiness`

2. 输入一个公开地址  
   展示免费层的：
   - Wallet overview
   - Whale alerts
   - Recent transfers

3. 点击 Premium  
   展示：
   - `402 Payment Required`
   - `x402` 支付要求
   - 支付后返回更深的 Premium 报告

### 11.2 你可以重点讲的亮点

- 不是传统 dashboard，而是 AI Agent
- 不是只有分析，还能收费
- 同时用到了 TRON 数据和 Bank of AI 基础设施
- 免费层和付费层的差异很明显，适合比赛演示

---

## 12. 我建议你接下来继续优化的顺序

下面这个顺序，是我建议你继续把它打磨成“更像获奖作品”的优先级。

### 12.1 第一优先级：保证页面与主流程更稳

目标：

- 任何合法地址都不要轻易报错
- 外部 API 抖动时要有降级提示
- 刷新和缓存逻辑尽量稳定

建议继续做：

- 优化异常态文案
- 让空数据地址也有清晰说明
- 给 Premium 失败场景补更友好的解释
- 把 `refresh=1` 的强刷体验做得更明显

### 12.2 第二优先级：继续强化 Whale Alert 逻辑

现在已经有基础版本，但还可以更像“研究员工具”：

- 区分 `accumulation` 和 `distribution`
- 加入“持续净流入 / 持续净流出”的趋势判断
- 检测“短时间多笔相似金额转账”
- 检测“是否更像交易所归集地址”
- 检测“是否更像分发/空投路由地址”

如果这部分做强，项目会更像真正的 `Whale Radar`，而不是一般的钱包摘要器。

### 12.3 第三优先级：把首页榜单做得更有说服力

当前已经是真实排序了，但还可以继续进化：

- 明确区分 `Top Inflow`、`Top Outflow`、`Top Routing`
- 把榜单时间窗做成可切换：`24h / 7d`
- 给每个榜单卡片增加“为什么排到这里”的证据
- 让榜单支持点击后直接分析该地址

这样首页会从“可看”变成“有研究感”。

### 12.4 第四优先级：继续提升 Premium 洞察质量

这是最容易让评委感受到“AI 价值”的地方。

建议继续做：

- 让 `hypotheses` 更贴近真实链上语境
- 给每条假设附更明确的证据
- 增加“置信度为什么是这样”的解释
- 把 `monitoring playbook` 写得更像策略建议
- 给出更明确的 `what to watch next`

### 12.5 第五优先级：补全 8004 叙事

目前项目已经有：

- `agent-card.json`
- `scripts/register-8004.mjs`

如果你还有时间，建议继续做：

1. 用脚本生成 8004 registration draft
2. 把 agent metadata 发布到公开 URL
3. 在讲解里强调：
   - 这个 Agent 可被发现
   - 这个 Agent 支持 x402
   - 这个 Agent 不只是页面，而是一个具备链上经济能力的服务节点

### 12.6 第六优先级：增加更“惊喜”的亮点

如果还有时间，可以加两个很容易加分的点：

- `Wallet persona`
  - 比如 “Accumulation whale / Routing wallet / Treasury-like wallet”
- `Narrative headline`
  - 比如 “This wallet is likely rotating stablecoins into TRX risk-on exposure.”

这类内容很适合评委记住你的项目。

---

## 13. 你现在最应该先做什么

如果你时间只有 1 天左右，我建议按这个顺序冲刺：

1. 确保 `Bank of AI Readiness = ready`
2. 用 2 到 3 个公开地址录一遍完整 Demo
3. 优化 Premium 文案和洞察质量
4. 准备 5 分钟讲解和 README 截图

如果你还有 2 到 3 天：

1. 做更强的 Whale Alert
2. 做更强的首页榜单解释
3. 补 8004 注册
4. 打磨讲故事的包装

---

## 14. 相关文件

- 英文 README：[README.md](./README.md)
- 中文 README：[README.zh-CN.md](./README.zh-CN.md)
- 示例环境变量：[.env.example](./.env.example)
- 服务端入口：[src/server.js](./src/server.js)
- TRON 数据服务：[src/services/tron-data.js](./src/services/tron-data.js)
- 链上分析逻辑：[src/services/analysis.js](./src/services/analysis.js)
- Premium / x402 逻辑：[src/services/x402.js](./src/services/x402.js)
- 首页前端：[public/index.html](./public/index.html)
- 首页逻辑：[public/app.js](./public/app.js)
- 8004 脚本：[scripts/register-8004.mjs](./scripts/register-8004.mjs)
- Bank of AI 检查脚本：[scripts/check-bankofai-ready.mjs](./scripts/check-bankofai-ready.mjs)
- Buyer 测试脚本：[scripts/submit-x-payment.mjs](./scripts/submit-x-payment.mjs)

---

## 15. 一句话总结

这个项目现在已经不只是“TRON 数据看板”了。

它已经变成了一个：

**基于 TRON 链上数据、由 AI 生成洞察、并通过 Bank of AI `x402` 提供可付费 Premium 分析的 Web3 AI Agent。**
