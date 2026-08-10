# OmegaTrader roadmap

> **ON HOLD (2026-08-09).** Direction changed: no separate trader app for
> now, and we will **run Nautilus as a background engine** (driven by the
> existing Omega app) rather than reimplement or harvest it into our own
> crates. Trading lives inside Omega. See the private `money` repo
> `2026-08-09-nautilus-as-engine.md`. This repo is parked, not deleted;
> the content below is superseded.


- Priority: **a live Hyperliquid integration in a native GPUI UI, as fast
  as possible.** Everything below is ordered to reach a usable Hyperliquid
  trading surface first; the agent/mandate layer that differentiates
  OmegaTrader comes after the venue works.
- Strategy: this repo is GPL-3.0, so we **harvest** rather than rebuild.
  The single biggest accelerant is that Nautilus already ships a complete,
  proven Rust **Hyperliquid adapter** (~42k LOC: EIP-712/msgpack signing
  with pinned test hashes, info API, WebSocket incl. order entry, nonce
  policy, rate-limit ledger, reconciliation, outcome markets) under LGPL —
  which we may incorporate into a GPL work. We stand on it.
- Date: 2026-08-09.

## The harvest map (what comes from where)

| Need | Harvest from | License | Note |
|---|---|---|---|
| Hyperliquid connectivity (sign, info, WS, orders) | Nautilus `crates/adapters/hyperliquid` | LGPL-3.0 | The centerpiece. Port with provenance headers. |
| Value/instrument/order types the adapter needs | Nautilus `crates/model` (Price/Quantity/Money, instruments, order FSM) | LGPL-3.0 | Trim to what HL needs; do not vendor all 20 instrument types. |
| Reconciliation, fill/latency models (later) | Nautilus `execution` | LGPL-3.0 | Phase 4+. |
| App shell, docks, panels, palette, lists, inputs, virtualized scroll | Zed `crates/ui` + GPUI | GPL-3.0 / Apache-2.0 | GPL is fine here — Zed's `ui` primitives are on the table. |
| Tables, charts scaffolding, form inputs | gpui-component | Apache-2.0 | Where it fits; bespoke where trading demands. |
| Book ladder, candles, ticker, order ticket | bespoke (canvas) | ours | Specs: omega `docs/omega/2026-08-09-market-ui-component-inventory.md`; lessons from that repo's viz work (reimplement, don't copy the GPL files unless attributing). |
| Indicators (later) | Nautilus `crates/indicators` | LGPL-3.0 | Phase 5. |

**Substrate decision to make in M0:** depend on GPUI directly (Apache) and
harvest Zed `ui` primitives crate-by-crate as needed, versus depending on
the Zed-fork `gpui`/`ui` wholesale. Recommendation: start with plain
`gpui` + selectively ported `ui` primitives so the app stays a clean
standalone workspace, not a Zed fork. Revisit if primitive breadth
demands the fork.

## Milestones (in order)

### M0 — Foundation (day 1)
- Workspace skeleton: `crates/app` (binary), `crates/trader_ui`
  (components), `crates/hyperliquid` (connectivity). `[lib] path`, no
  `mod.rs`.
- `cargo deny` + clippy + a CI workflow green on an empty build.
- GPUI app shell: a window opens, a theme system with the financial token
  set (colorblind-safe up/down/neutral, tabular numerals), and a docked
  empty layout. Exit criterion: `cargo run` opens a 60fps empty shell.

### M1 — Hyperliquid connectivity (the core harvest)
- Port Nautilus's `adapters/hyperliquid` into `crates/hyperliquid`: the
  HTTP info client, the signer (bring the pinned signing-hash tests with
  it — they are the correctness proof), the nonce policy, and the
  WebSocket market-data client. Provenance headers + `ATTRIBUTIONS.md`
  entry per file.
- Port the minimal `model` types the adapter requires.
- Exit criterion: a headless example (`examples/hl_smoke.rs`) connects to
  **Hyperliquid testnet**, pulls meta + candles + l2 book + a WS bbo
  stream, and the ported signing tests pass offline.

### M2 — Market-data UI (the first visible win)
- A Hyperliquid market panel on the shell: instrument selector, a
  live ticker/stats strip (mark/index/oracle, funding + countdown,
  spread), a **candlestick chart** (bespoke canvas), and an **order-book
  ladder** — all fed live from the M1 WS client on testnet.
- Exit criterion: open the app, pick BTC, watch the book and candles
  update live from testnet. This is the first screenshot-worthy moment.

### M3 — Account + order entry (trading works)
- Agent-wallet credential flow (generate a local agent key, approve it
  from the master key — the Nautilus adapter has the signing; add the UI
  and the OS-keychain storage). Testnet only, mainnet gated.
- Account panel (balances mode-aware — Hyperliquid unified accounts
  margin perps from spot USDC), positions with liquidation distance, open
  orders, and an **order ticket** with live margin + liquidation-price
  preview and a confirm step.
- Exit criterion: place and cancel a real testnet order from the UI; it
  appears in the book ladder and the positions/orders panels.

### M4 — Portfolio + reconciliation
- A double-entry ledger of fills/fees/funding (our concept; harvest
  Nautilus's reconciliation-as-pure-functions pattern to keep the local
  book exactly matching venue state), an equity/PnL header, and a receipt
  view. Reconciliation status must read zero.

### M5 — The differentiator: mandates + agent loop
- The mandate object (durable, user-approved, widening-requires-consent)
  enforced before any order; the agent loop (client to the openagents
  Responses proxy) that proposes under the mandate and asks before acting;
  a command center (portfolio, agent activity, approvals, predictions).
  This is where OmegaTrader stops being a terminal and becomes the desk —
  but it only earns attention after M1–M3 make the venue real.
- Harvest Nautilus's indicators and analysis statistics for the
  analytics surface; adopt the nautilus_agents observation/receipt
  rigor (content-addressed observations, uncertainty as first-class
  states) for our agent boundary.

## Non-goals until the venue works
No second venue, no marketplace, no drawing tools, no web target, no
distributed backtesting until M1–M3 land. The whole point of the ordering
is: Hyperliquid live and tradable in a native UI first, everything else
after.
