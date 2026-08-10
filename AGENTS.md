# AGENTS.md — OmegaTrader

Open-source (GPL-3.0-or-later) AI-native trading application in Rust on
GPUI. This repo is **built to harvest** from the best open trading
infrastructure. The rules below are binding; the licensing ones are legal.

## Licensing (GPL-3.0, and what it lets us harvest)

Because this project is **GPL-3.0-or-later**, we MAY copy, port, and derive
from:

- **NautilusTrader** and **nautilus_agents** (LGPL-3.0-or-later) — engine,
  order state machine, clock/msgbus/cache, fill/fee/latency models,
  backtest matching, reconciliation, **venue adapters (incl. Hyperliquid)**,
  indicators, the agents protocol. LGPL combines cleanly into GPL-3.0.
- **Zed** GPL crates (`crates/ui`, `editor`, `workspace`, `project`, …) —
  UI primitives, application shell, editor patterns. GPL-3.0 → GPL-3.0.
- **GPUI** (Apache-2.0), **gpui-ce** (Apache-2.0), **gpui-component**
  (Apache-2.0), and any MIT/BSD/ISC/Apache/MPL/LGPL crate.

We must NOT incorporate AGPL code (default: no) or anything unlicensed.
`deny.toml` encodes the allowlist; `cargo deny check` runs before push.

## Harvest discipline (attribution is a legal obligation)

1. **Provenance header on every harvested/ported file:**
   `// Portions derived from <project> (<license>), <path/url>. Modified for OmegaTrader.`
   Keep existing copyright notices.
2. **Log every harvest in `ATTRIBUTIONS.md`** in the same commit — source,
   license, what was taken, target files.
3. **Preserve required notices** under `licenses/` where a component needs
   them.
4. **Port with intent.** Adapt Nautilus designs to our mandate / ledger /
   agent-governance concepts (which Nautilus lacks); copy verbatim only
   where that is genuinely faster, and attribute honestly.

## Substrate

- UI framework: **GPUI**. Because this repo is GPL, Zed's `crates/ui`
  primitives (pickers, lists, virtualized scroll, docks, inputs) are ON
  the table — a major accelerant. Prefer harvesting proven primitives over
  rebuilding; build bespoke only where trading demands it (charts, book
  ladder, order ticket).
- Connectivity/engine: harvest Nautilus's `model`/`execution`/adapters,
  adapted to our concepts. The Nautilus **Hyperliquid adapter** is the
  fastest path to a live venue (see ROADMAP.md).
- Rendering laws for bespoke visuals: canvas + PathBuilder, no SVG; render
  only visible; throttle notify on high-frequency surfaces; explicit
  flattening for dashed curves.

## Code conventions

- Rust edition 2024. No `mod.rs` — `src/<module>.rs`; crates declare
  `[lib] path`. No `unwrap()`/panicking indexing in library code
  (workspace lint denies it); propagate with `?`; no `let _ =` on fallible
  ops. Full-word names. Comments only for non-obvious "why" (plus required
  provenance headers).
- Financial display: colorblind-safe up/down/neutral tokens, tabular
  numerals, asset/decimal-aware formatting via one shared kit.
- `cargo test`, `cargo clippy --all-targets -- -D warnings`, and
  `cargo deny check` green before push. Work on `main`; imperative commit
  messages ending with the session Co-Authored-By line.

## Canonical references

- Build order & priority: `ROADMAP.md` (Hyperliquid integration first).
- Component specs: the public omega repo,
  `docs/omega/2026-08-09-market-ui-component-inventory.md`.
- Strategy/positioning: the private `money` repo
  (`2026-08-09-nautilus-learnings.md`, `2026-08-09-omega-market.md`).
- Reference clones: `~/work/projects/repos/nautilus/`,
  `~/work/projects/repos/gpui-ce/`, `~/work/omega` (Zed fork).
