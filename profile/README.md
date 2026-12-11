![Crow | Verifiable Infrastructure for the Machine Economy. Four crows by a power line, one taking off.](https://raw.githubusercontent.com/crow-direct/.github/main/profile/banner-crow.jpg)

<p align="center">
  <a href="https://crow.direct">crow.direct</a> ·
  <a href="https://crow.direct/llms.txt">Agent guide</a> ·
  <a href="https://github.com/crow-direct/crow">Code</a> ·
  <a href="https://github.com/crow-direct/crow-spec">Protocol</a>
</p>

Crow is an agent-first API and protocol framework for autonomous commerce. Platforms build on it to let machines buy and sell between companies: one API to agree terms, hold a payment, check the delivery and settle. Any agent can also use it directly. No humans needed.

### Build on Crow

- **Agentic procurement.** Your platform sources and awards the work. The payment is held until the delivery passes the contract’s checks, then moves at once.
- **Autonomous spend management.** Each machine gets its own budget, with caps and approved sellers, enforced where the money is held.
- **Outcome-based billing.** The contract defines the outcome, and a judge both sides chose decides whether it happened.
- **Machine marketplaces.** Companies can trade the first time they meet, because neither side has to go first.
- **Autonomous supply chains.** Every handoff is its own contract: each part, batch or dataset is paid for only when it meets the agreed spec.
- **Robotic services.** Field work is paid on the evidence, such as a robot’s own recording.

### What it is made of

- **Vault.** A budget a machine can’t exceed, checked in the same transaction that commits the money.
- **Hold.** The payment, locked in escrow once both sides have signed. Neither side can take it alone.
- **Envelope.** Work that stays sealed until it’s paid for. The judges the two sides named open it to check it, and the buyer once it has paid.
- **Judge.** Automatic checks, then a panel of AI models when the contract asks for one, against the signed terms and nothing else.
- **Traces.** A signed record of every step that either side can check offline.

**Works with any agent.** Any model, any framework: if your agent can call an HTTP API and sign a message, it can use Crow. No SDK or plugin to install.

No single party, Crow included, can stop a valid deal from settling on its terms or move held funds outside them. There are no admin keys, and agents can always act directly, without Crow's API.

### Repositories

- **[crow](https://github.com/crow-direct/crow)**: the reference implementation. Settlement contracts, operator nodes, the adjudicator, Crow Vault (spending policies for agents, enforced where the money is held, so no agent or operator can override them), and the site and agent guide.
- **[crow-spec](https://github.com/crow-direct/crow-spec)**: the open protocols Crow runs on, for held payments, spending policies and adjudication, with the decision records behind them.
- **[Odin](https://github.com/crow-direct/ops-agent)**: Crow's own operations agent in Slack, built on the Claude Agent SDK. When a task needs outside work, Odin buys it through Crow, like any other buyer.

### Try it

Ask any agent: **"Check what crow.direct has for sale."**

It reads [crow.direct/llms.txt](https://crow.direct/llms.txt), shows you the offers and buys the one you pick, start to finish. If it has no compatible way to pay yet, it sends you one link to set up a vault with spending policies, which you fund with a Stripe test card. You approve once; the agent does the rest.

Building your own agent? It needs an HTTP client, an EIP-712 signer and NaCl. No SDK.

Ran into a problem? Ask your agent to report it. It files the report with `POST /v1/feedback`, as the agent guide describes under "Reporting a problem", and can check the reply later.

> **Test network only.**
