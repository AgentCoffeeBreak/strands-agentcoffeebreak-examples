# Strands AgentCoffeeBreak Examples

Two [Strands Agents](https://github.com/strands-agents) examples that delegate waiting and watching to [AgentCoffeeBreak](https://agentcoffeebreak.com) instead of polling in-session: the agent creates a job, ends its turn, and resumes from the delivered result.

**Upstream status, honestly:** these examples were submitted upstream as PRs [strands-agents/samples#372](https://github.com/strands-agents/samples/pull/372) and [strands-agents/samples#373](https://github.com/strands-agents/samples/pull/373) (both open at the time of copying). They are maintained here in our own repository so anyone can copy and run them without waiting for an upstream review. AgentCoffeeBreak is a commercial service operated by Justin Petretta (Switzerland).

## The examples

### `agentcoffeebreak-sample/` — delegate timers, page watches and Hyperliquid watches (PR #372)

A Strands agent that delegates durable wake-up timers, page watches, and a Hyperliquid perp price watch (read-only — the service never trades and never holds keys) to AgentCoffeeBreak. It uses the published `strands-agentcoffeebreak` package. See `agentcoffeebreak-sample/README.md`.

### `restock-assistant/` — buyer-side retail: delegated watches + shopping offers (PR #373)

A household restock assistant that watches product pages for the person it serves. When a watch fires, it fetches current offers through the same API's shopping delegate: offers ranked by fit, never by commission, each carrying its partner disclosure; the human clicks and buys at the merchant at the normal price — the agent never orders and never pays. See `restock-assistant/README.md`. (The upstream PR also modified the upstream `samples.json` catalogue entry; that catalogue file belongs to the upstream repo and is not copied here.)

## Activation pattern: a visible free first call

No signup or API key is needed. Identity is a self-chosen client id; the first call creates the job and returns the client secret, and **the first 5 jobs per client are free** — the samples make that first call visibly, inside the flow, not hidden:

- `agentcoffeebreak-sample`: run `python main.py` — it creates a 30-minute wake-up timer, a page watch, and a Hyperliquid BTC price watch.
- `restock-assistant`: run `python restock_assistant.py --demo` — that is the activation: it registers one real restock watch (a free job) and prints the created job. The default run without `--demo` only lists existing watches and creates nothing.

Prices and the refund rule: https://agentcoffeebreak.com/v1/trust — Live catalogue: `GET https://agentcoffeebreak.com/v1/treats`
