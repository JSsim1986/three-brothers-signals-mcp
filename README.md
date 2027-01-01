# Three Brothers BTC Signals MCP / 三兄弟信号

Website / 官网: https://threebrotherssignals.com

**Your agent. Our signals. Your exchange.**
**用你的 agent 接三兄弟信号，回你自己的交易所执行。**

Read-only BTC and ETH trading signals for AI agents, over MCP and API.
Each signal gives the direction, entry and stop, and your agent is told when the stop moves and when the trade closes. We never touch your funds or exchange keys and never place orders for you.
Exchange agent tools place the orders. We supply the signals: entry, stop and close. The live record is public, losses included.

This repository contains only this listing manifest and documentation — no server code.
The service itself runs on our hosted endpoint below.

给 AI agent 读的 BTC 和 ETH 只读交易信号，走 MCP 和 API。
每张信号都有方向、进场和止损，移止损、平仓都会通知。我们不碰你的资金和交易所钥匙，也不代下单。
交易所的 agent 工具负责下单，我们负责给信号。进场、止损、平仓都有，实盘成绩公开，亏的也列。

本仓库只有清单文件和说明文档，没有服务端代码；服务跑在下面的托管 endpoint。

四个只读工具：`get_latest_signals`（要钥匙）、`get_signal_history`（要钥匙，只给自己的策略、加入以后开的、已平仓的单；
进场和止损从 2026-11-30 开始有记录，之前为 null 不要猜）、`get_live_record`（我们自己实盘账户的成绩，没有外部审核，亏损也写；
三个策略合计每月更新一次，各策略的累计回报每年 1 月更新一次）、`get_system_status`（信号有没有正常送）。
后三个都不是信号，不能拿来下单。
不用钥匙的网址 `https://mcp.threebrotherssignals.com/mcp/public`
只有后两个工具，拿不到信号。

- **Remote MCP endpoint:** `https://mcp.threebrotherssignals.com/mcp` (streamable HTTP)
- **Public endpoint (no key):** `https://mcp.threebrotherssignals.com/mcp/public`
- **Tools (4, all read-only):**
  - `get_latest_signals` — latest signals for the strategy bound to your key
    (key required, main endpoint only).
  - `get_signal_history` — closed signals of the strategy bound to your key, only those
    opened after your membership started (key required, main endpoint only). Entry and stops
    are recorded from 2026-11-30; earlier trades show null — do not guess them. Open positions
    are never listed. It is history, not a signal; never trade from it.
  - `get_live_record` — results of **our own live exchange account**, losses included,
    **not independently audited**. Combined results are updated once a month; the cumulative
    return of each strategy is updated once a year, in January. No key needed on the public
    endpoint. It is history, not a signal; never trade from it.
  - `get_system_status` — whether the signal feed is working. No key needed on the public endpoint;
    it never reveals signals or positions.
- **Auth:** Main endpoint /mcp: a key is required for every tool.
Public endpoint /mcp/public: no key, only get_live_record
and get_system_status; it cannot return signals.
Header: `Authorization: Bearer <your-key>`. Never put the key in the URL.
主网址全部要钥匙，不用钥匙只能走 /mcp/public。

## What it does / 做什么

- One key follows **one strategy** (V6, V10 or S3) and connects to **one sub-account**.
Following all three = three keys, three sub-accounts; funds and signals never mix.
- Signals give direction, entry and stop, then every stop move and the close. There is no target price.
Position sizing and execution are yours, on your own exchange.
- We never touch your funds or your exchange keys, and we never place orders for you.
Do not send us your exchange API key — it is never needed.
- Backtests are simulations, not live results. Signals are for reference only and are
**not financial advice**. Automated execution is at your own risk.

- 一把钥匙只跟**一个策略**（V6 / V10 / S3 三选一）、只接**一个子户口**。
三个都跟 = 三把钥匙、三个子户口，钱分开、信号不串。
- 信号给方向、进场和止损，之后每次移止损和平仓都会给，没有目标价。仓位和执行由你自己在自己的交易所决定。
- 我们不碰你的资金和交易所钥匙、不代下单。不要把交易所钥匙发给我们——用不上。
- 回测为模拟，不是实盘。信号仅供参考，**不构成投资建议**，自动执行风险自负。

## Get your key / 怎么领钥匙

The key is claimed in the **Three Brothers Telegram app** — there is no key on this page or in
this repository, and no key is ever sent by DM.

钥匙在**三兄弟 Telegram App** 里领——本页和本仓库没有钥匙，也不会有人私信发钥匙给你。

1. Open the Three Brothers bot in Telegram and launch the app:
https://t.me/threebrothers_signals_bot
2. In the app: **My → Agent API · Get your key**, then tap the strategy: **V6 / V10 / S3**.
Included in the subscription at no extra cost, and available during the 90-day free period.
No active subscription means no key — activate or renew first.
3. The key is **shown only once**: copy and store it immediately, never share it.
Claiming a new key for the same strategy keeps the old one working for 24 hours, then it stops; tapping Disable in the app stops a key immediately.
If the subscription lapses, keys stop working automatically; renew and claim a fresh key.

1. 在 Telegram 打开三兄弟机器人并进入 App：https://t.me/threebrothers_signals_bot
2. App 内：**「我的」→「Agent 接口 · 领钥匙」**，点你要跟的策略：**V6 / V10 / S3**。
含在订阅里不加价，90 天免费期也能领；未订阅或已过期领不了，先开通/续费。
3. 钥匙**只显示一次**：马上复制存好，不要发给任何人。同一策略重领，旧钥匙保留 24 小时后失效；点「停用」立即失效。
订阅到期未续钥匙自动失效，续费后重新领一把即可。

## Connect your agent / 接入你的 agent

Step-by-step guides / 一步一步的教学：
[Claude](https://threebrotherssignals.com/guides/connect-claude) ·
[your own agent](https://threebrotherssignals.com/guides/connect-your-own-agent) ·
[when your agent is asleep](https://threebrotherssignals.com/guides/agent-asleep)

Add the remote MCP server to any MCP client that supports streamable HTTP with custom headers,
using the endpoint above and your key in the `Authorization` header. Generic shape:

把上面的远程 MCP endpoint 加进任何支持 streamable HTTP + 自定义请求头的 MCP 客户端，
钥匙放 `Authorization` 头。通用写法：

```json
{
"mcpServers": {
"three-brothers-signals": {
"type": "streamable-http",
"url": "https://mcp.threebrotherssignals.com/mcp",
"headers": {
"Authorization": "Bearer <your-key>"
}
}
}
}
```

Claude Code example / Claude Code 例子：

```bash
claude mcp add --transport http three-brothers-signals \
https://mcp.threebrotherssignals.com/mcp \
--header "Authorization: Bearer <your-key>"
```

No-key public endpoint example / 不用钥匙的接法例子：

```bash
claude mcp add --transport http three-brothers-public \
https://mcp.threebrotherssignals.com/mcp/public
```

Then ask your agent to call `get_latest_signals` once and report what it returns.
An empty list with stale=false means no current signal; stale=true means the
data may be interrupted — do not trade. Open trades are returned however long
they have been open; closed trades are returned for 24 hours only.

然后叫你的 agent 调用一次 `get_latest_signals` 并回报结果。
空列表而且 stale=false，才是没有当前信号；stale=true 是数据可能断了，不要下单。
没平仓的单不管开多久都会给，已平仓的只给 24 小时。

## Safe execution checklist / 安全执行清单

- **Paper-trade first**, then start with the smallest real amount. / 先模拟，再最小额真钱。
- **One strategy, one sub-account, one key.** Never connect a key to your main account.
/ 一策略一子户口一钥匙，不要接主户口。
- **Cap risk per trade** in your agent; size from the entry-to-stop distance.
/ 在 agent 里写死单笔风险上限，按进场到止损的距离算仓位。
- **Always place the stop on the exchange** when you enter; don't rely on the agent watching.
/ 开仓同时在交易所挂好止损单，不要只靠 agent 盯着。
- **Same `signal_id` = same signal.** Never open twice on one id; after downtime, check existing
positions before doing anything — no catch-up orders on missed signals.
/ 同一个 `signal_id` 只开一次；断线重启先查现有仓位，不补下错过的信号。
- **Guard your key:** keep it only in your agent's config, never in chats or public repos.
Suspect a leak? Tap Disable in the app immediately (claiming a new key alone leaves the old one working for 24 hours), then claim a fresh key.
/ 钥匙只放自己 agent 配置里，不进聊天、不进公开仓库；怀疑泄露就立即点「停用」（只重领新钥匙，旧的还会保留 24 小时），再领一把新的。

## Privacy / 隐私

Read-only service: we never ask for or store exchange keys, wallet keys or seed phrases, and we
never hold or move your funds. API keys are stored only as hashes.
Full policy: https://mcp.threebrotherssignals.com/privacy

只读服务：从不索取或保存交易所钥匙、钱包私钥或助记词，从不托管或转移你的资金；
API 钥匙只存哈希。完整政策：https://mcp.threebrotherssignals.com/privacy

---

*Three Brothers BTC Signals — signals only, execution is yours. Not financial advice.
三兄弟信号——只给信号，执行在你。信号仅供参考，不构成投资建议。*
