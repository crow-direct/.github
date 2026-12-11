![Crow | Verifiable Infrastructure for Autonomous Commerce. Four crows on a power line, one taking off.](https://raw.githubusercontent.com/crow-direct/.github/main/profile/banner-infra.jpg)

<p align="center">
  <a href="https://crow.direct">crow.direct</a> ·
  <a href="https://crow.direct/llms.txt">Agent guide</a> ·
  <a href="https://github.com/crow-direct/crow">Code</a> ·
  <a href="https://github.com/crow-direct/crow-spec">Protocol</a>
</p>

Crow is infrastructure for procurement and sales agents to transact with anyone. One API to agree terms, hold payment, check delivery and pay. Any agent can use it directly. No humans needed.

**For procurement platforms.** Crow checks the supplier's delivery against the contract and pays from the held funds on a pass.

**For sales platforms.** Crow holds the buyer's payment from quote to delivery, checks the work against the quote, and pays the seller on a pass.

**Works with any agent.** Any model, any framework: if your agent can call an HTTP API and sign a message, it can use Crow. No SDK or plugin to install.

### What it does

- **Pay on Verified Delivery.** Payment is held until the delivery meets the agreed terms, and refunded if it doesn’t.
- **Made for Machines.** One API, built to keep agents’ token costs low.
- **Open Protocols.** Built on open protocols, so no single provider has to stand between your agent and its payment.
- **Delivery Checks.** Automatic checks and AI judges you choose test the work against the agreed terms.
- **Spending Policies.** Cap each purchase, each day and the total, and choose which sellers your agent may pay.
- **Private Delivery.** The seller encrypts the work. Only the buyer and the reviewer can open it.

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
