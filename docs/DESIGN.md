# BackTester, a universal strategy tester: design and development plan

Status: **design draft, 2026-11-30, nothing is built.** This file is written to be moved, as it stands, into the
open-source repository of the project, <https://github.com/lotgon/BackTester> (public, empty at the time of
writing, default branch `main`), where it becomes `docs/DESIGN.md`. Development starts with the repository
skeleton (section 19, package WP0). The document contains methodology only: no trading result, no statement about
whether any trading idea works.

Names: the project is **BackTester**; the Python package is `backtester` (`import backtester as bt`); the Rust
crates are `backtester-engine` (the library) and `backtester-py` (the extension module `backtester._engine`); the
benchmark program is `btbench`.

It is the contract for the developer agents: build from it, and where it is silent, use the default in section 18
"Open points" or ask the lead.

Naming note. Bar periods are written `1min`, `15min`, `1h`, `1d`; scenarios and options have full names
(`SwapNone`, `limit_price`). Short codes of the kind "one letter and one digit" (`M1`, `D1`, `S1`, `T2`, ...) are not
used for anything: they collide with identifiers of downstream projects whose reports rewrite such tokens.

## 1. Purpose and scope

The owner's request: "a universal strategy tester, so that any strategy can be written". Decision of the owner
(2026-11-30): **the engine is written in Rust, strategies are written in Python.**

The tester answers one question: **given a strategy (user code that receives market events and sends orders) and
recorded quotes (best bid and best ask), what orders would have been filled, at which quotes, and what would the
account have paid and received, with swap and commission?**

- A **strategy** is user code. It receives events (start, bar close, timer, its own fills and order events,
  optionally every tick, end) and sends orders. It may read anything it wants on its own side (files of signals,
  tables, models): the engine does not know where a decision comes from.
- The **engine** owns time, quotes, order matching, positions and the account. It replays recorded quotes; it never
  generates prices.

In scope of phase 1 (section 17): one symbol on ticks (or on bar opens); market, limit, stop and stop-limit
orders; stop loss and take profit per position; modify, cancel, expiry; latency; an account with separate
positions per order (the Gross account type of TickTrader), swap per rollover from a table, commission per side,
margin with leverage, optional stop-out; the Python API with bar, timer, fill, order and tick callbacks; a Rust
strategy trait; outputs (ledger of closed trades, order log, account over time); acceptance checks (a), (c), (e)
of section 15.

Later phases: parameter sweeps, trailing stop, partial close, several symbols, account currency conversion,
netting, bar mode with a path inside the bar.

Not in scope at all: level 2 (the recorded history has only the top of the book), market impact, queue position,
requotes, synthetic prices, live trading.

## 2. Relation to the closed research repository

The tester was first asked for inside a closed research project that already has a **trade-list simulator**: a
verified Python package that replays fixed lists of trades (two fills per trade) on recorded bid and ask with swap
and commission. The tester is a separate, standalone, open project. It imports nothing from the closed repository
and the closed repository's code is not published.

| | Where it lives |
|---|---|
| Engine, Python API, store reader and builder, rollover calendar, swap table format, reference implementation, synthetic test data | the open repository (this project) |
| The source of trading signals (the research, its tables, the adapter that writes signal files and trade lists) | the closed repository. For the tester it is "an external signal source": a file of times and sides |
| The swap model (sizes for the nights the broker's history does not cover) | the closed repository. The tester takes a table of swap sizes per rollover that the user supplies (5.7) |
| Experiment scripts, experiment archive, journal | the closed repository. They use the tester as an installed package |
| Real quotes (tick files, built stores) | never committed anywhere; they stay on the user's disk |

**Compatibility that must hold.** The tick store and bar store built by the closed repository's simulator are
readable by the tester unchanged: the on-disk layout is documented here (5.2 – 5.4) and has `format_version` 1 in
both. The fill convention (a buy fills at the ask, a sell at the bid, on the first eligible quote at or after the
order time), the rollover rule (5.6) and the result formulas (section 9) are the same, so that the tester can be
checked against that simulator (section 15, check (b)).

**A decision for the owner, not a fact:** the generic parts of the closed simulator (the store builder and reader,
the bar store, the rollover calendar, the fill and settlement formulas, the independent verifier) contain nothing
of the research and could be donated to the open project. If he decides so, package WP2 of section 19 becomes a
port of that code; otherwise WP2 writes its own modules from this document. The default of this plan is "not
donated": nothing is copied without his word.

## 3. The open repository

### 3.1 Layout

```
BackTester/                                    (github.com/lotgon/BackTester, branch main)
  README.md  LICENSE  CHANGELOG.md  .gitignore
  Cargo.toml            workspace: members crates/engine, crates/pyext; release profile
  Cargo.lock            committed: pins every crate version
  rust-toolchain.toml   the Rust version the lock file was made with
  pyproject.toml        build backend maturin; package metadata; dependencies numpy, pandas
  crates/
    engine/             Rust library crate `backtester-engine`: no Python in it
      src/              lib.rs types.rs store.rs sched.rs bars.rs book.rs account.rs engine.rs output.rs
                        strategy.rs rng.rs strategies/ bin/btbench.rs
      tests/            hand_cases.rs determinism.rs
    pyext/              Rust crate `backtester-py` (cdylib, PyO3): the module `backtester._engine`
      src/lib.rs
  python/backtester/   the Python package
      __init__.py api.py config.py result.py stats.py store.py barstore.py calendar.py swap.py symbols.py
      synthetic.py selftest.py bench.py cli.py __main__.py _engine.pyi
  reference/            the independent reference implementation and the verifier (section 15, check (c));
                        imports nothing from python/backtester and reads none of its code or the Rust code
      reference_engine.py random_strategies.py hand_cases.py verify.py
  examples/             replay_trade_list.py signals_with_swap_filter.py day_range_breakout.py + tiny input files
  tests/data/           a small synthetic data set: seeded generator output as CSV text (under 200 KB)
  docs/                 DESIGN.md (this file), STORE_FORMAT.md, FILL_RULES.md (extracts kept in step)
  .github/workflows/ci.yml
```

Why two Rust crates: a `cdylib` built with PyO3's `extension-module` feature does not link as a test executable,
so `cargo test` on such a crate fails or needs a Python library at link time. The engine crate has no PyO3
dependency: `cargo test` and the benchmark binary need no Python at all, and the binding crate stays thin.

### 3.2 Test data

Real quotes are never committed. The tests use (a) hand-written quote arrays inside the test code and (b) a
**synthetic data set**: `backtester.synthetic.make(seed, start_ms, n, ...)` produces a seeded random walk of
bid and ask with every quirk of real files on purpose (duplicate timestamps, crossed and locked quotes, volumes
≤ 0, weekend gaps, a gap of several hours, a jump over the weekend). A small sample is committed as CSV text for
the test of the store builder; everything else is generated at test time into a temporary folder.

### 3.3 Continuous integration

One workflow, on Windows and Linux, Python 3.12, the pinned Rust version:

1. `cargo fmt --check`, `cargo clippy --workspace -- -D warnings`;
2. `cargo test -p backtester-engine --release` (hand-computed cases, determinism);
3. `maturin develop --release` into a fresh virtual environment, then `python -m backtester selftest`;
4. `python reference/verify.py --quick` (check (c) on a few seeded windows of synthetic data);
5. the examples run on the synthetic data set and their outputs are compared byte for byte with a second run.

### 3.4 README outline

1. What it is, in five lines; what it is not (no level 2, no live trading, no price generation).
2. Install (from a wheel; from source with Rust and maturin).
3. Ten-minute example: build a store from CSV, write a strategy of fifteen lines, run it, read the ledger.
4. The fill rules in one table, with a link to the full rules.
5. Data: the CSV format accepted, the store layout, how to supply swap sizes.
6. Outputs and reproducibility.
7. How the tester is verified (hand cases, reference implementation, determinism).
8. Known limits. 9. Speed. 10. Licence, contributing, status and roadmap (the phases).

### 3.5 Licence

Open point 2 of section 18: the owner chooses. Default: dual `MIT OR Apache-2.0` (the usual choice of Rust
projects; either alone is also fine).

## 4. Architecture

```
            Python                                   Rust
  user strategy (callbacks)
        |      ^
        v      |  events one by one (an integer code), payload read on demand
  backtester.api  ------ PyO3 ------>  pyext::Core  ---->  engine::Engine  <---- engine::strategy::Strategy
  (Context, run, Result)   commands, reads                       |    (native strategies, same interface)
        |                                                        v
  store.py / swap.py / calendar.py                    store.rs: memory maps of the column files (read-only)
  (build stores, swap table, rollovers as arrays)     sched.rs bars.rs book.rs account.rs output.rs
```

**The engine is a pull-based event iterator.** `Engine::next_event()` runs the hot loop over the quotes in Rust
and returns only when an event the strategy subscribed to is due. Between two events the engine advances on its
own: it matches orders, charges swap, builds bars, samples the account. Both drivers sit on this one function:

- the **native driver** (`strategy::run`), generic over the strategy type, so that a Rust strategy's `on_tick` is
  inlined into the loop;
- the **Python driver** (`api.run`): a Python loop `code = core.next_event()`, then one call of the strategy's
  callback. While `next_event` runs, the GIL is released.

Why pull and not "Rust calls back into Python": no re-entrancy (when a callback calls `ctx.buy`, the engine is not
inside its loop), Python exceptions and Ctrl+C behave normally, a debugger steps through a strategy like through
any Python code, and the cost per event is the same one boundary crossing.

### 4.1 Rust modules (crate `backtester-engine`)

| Module | Content |
|---|---|
| `types` | ids, `Side`, `OrderKind`, `Quote`, `Bar`, `OrderSpec`, `Order`, `Position`, `Fill`, `OrderEvent`, `Event`, `Config`, `SymbolSpec`, `AccountConfig`, `SwapSchedule`, errors (19.2). Frozen by WP0 |
| `store` | opens a tick store or bar store folder: validates the manifest, maps the column files read-only, gives `Quotes` (four slices); lookup of the first row at or after a time |
| `sched` | the scheduled instants: rollovers, expiries, bar closes, timers, account samples, the request queue |
| `bars` | bar aggregation from quotes for any subscribed period; a ring of finished bars |
| `book` | working orders and protective levels; the fill rules of section 7 as pure functions; the wake-up bounds |
| `account` | balance, equity, margin, stop-out, swap and commission arithmetic of sections 8 and 9 as pure functions |
| `engine` | `Engine`: the step loop of section 6, the commands, the reads |
| `output` | the result tables as typed columns |
| `strategy` | the trait `Strategy`, the native driver, the registry of native strategies; `strategies/` |
| `rng` | SplitMix64, for native test strategies (no external crate) |
| `bin/btbench` | the benchmarks of section 13; prints timings and counts only |

Dependencies of the engine crate: `memmap2`, `serde`, `serde_json`. Of the binding crate: `pyo3` and the engine.
No `numpy` crate: arrays cross the boundary through the buffer protocol (inputs) and as `bytes` per column
(outputs, wrapped by `numpy.frombuffer`), which removes a pair of versions that would have to match.

### 4.2 Python package `backtester`

| Module | Content |
|---|---|
| `api` | `Strategy` (base class with empty callbacks), `Context`, `run`, the value classes `Quote`, `Bar`, `Order`, `Position`, `Fill` |
| `config` | `Account`, run options, validation, the JSON form of a run configuration |
| `store`, `barstore` | build a tick store from CSV files, write one from arrays, open, check; the same for bars (5.2 – 5.4, 5.8) |
| `calendar` | the rollover calendar (5.6) |
| `swap` | `SwapTable` (5.7) |
| `symbols` | `SymbolSpec` and its JSON file |
| `result`, `stats` | `Result` (tables as DataFrames, `save`), run statistics as a pure function of the tables |
| `synthetic` | the seeded synthetic quotes (3.2) |
| `selftest`, `bench`, `cli` | `python -m backtester selftest | bench | build-ticks | build-bars | check-store | run` |
| `_engine` | the compiled module; `_engine.pyi` is its typed interface (19.3) |

### 4.3 How the boundary is kept cheap

- One crossing per delivered event. `next_event()` returns one Python `int` (event code in the low 8 bits, an
  argument above). No object is built for an event the strategy does not ask about.
- Payload on demand: `core.bar(sub)`, `core.fill(seq)`, `core.quote()` return a flat tuple of numbers only when the
  Python layer needs it (the callback has the parameter).
- No allocation per tick inside the engine. Orders, positions, timers and tables grow in vectors that are
  allocated when an order is sent, never while quotes are scanned.
- `ctx.positions` and `ctx.orders` are rebuilt only when `core.state_version()` changed since the last read.
- Bar history is copied on request (`ctx.bars("15min", 100)`: a few kilobytes), not kept in sync per bar.
- Strings never enter the engine: a text `tag` of an order is mapped to a number in the Python layer.
- The stores are mapped, not read: a run touches only the pages of its time window, and the operating system
  shares them between processes.

## 5. Data inputs

### 5.1 Units

Time: Unix epoch **milliseconds, UTC**, int64. Price: **points**, integers, `price_pt = round(price × 10^precision)`
(precision 5: 1 point = 0.00001). Size: units of the base currency, float64 (100,000 = one lot of a contract size
of 100,000). Swap size: points per night per unit of the base currency, positive = credited. Commission: bp of the
notional per side. `scale = 10^precision` as a float64 (exact). Every price in the API is in points.

### 5.2 Tick store: one folder per symbol

Raw little-endian fixed-width column files without any header, one file per column, all of the same row count,
plus `manifest.json`. Every row of the source is stored, in source order; nothing is dropped.

| File | dtype | Unit | Content |
|---|---|---|---|
| `time_ms.i8` | `<i8` | ms since epoch, UTC | tick time; non-decreasing |
| `bid.i4` | `<i4` | points | best bid |
| `ask.i4` | `<i4` | points | best ask |
| `bid_vol.f4`, `ask_vol.f4` | `<f4` | units of the base currency | volume at the best bid, at the best ask (not mapped by the engine in phase 1) |
| `flags.u1` | `u1` | bit mask | quality flags of the row (5.4) |
| `hour_index.i8` | `<i8` | row index | `hour_index[h]` = number of rows with `time_ms < hour0_ms + h × 3,600,000`, h = 0 .. n_hours; optional for the reader |
| `manifest.json` | | | see below |

`manifest.json`, required keys: `format_version` (1), `kind` (`"ticks"`), `symbol`, `precision`, `n_rows`,
`columns` (name → `file`, `dtype`, `unit`). Read when present: `first_ms`, `last_ms`, `hour0_ms`, `n_hours`,
`default_skip`, `flag_bits`. Written by the builder for audit and ignored by the reader: `cleaning_rules_version`,
`built_utc`, `build_seconds`, `source_dir`, per source file `bytes`, `sha256`, `rows`, `row_start` and the counts
of 5.4, `totals`, the list of gaps longer than one hour.

The engine maps `time_ms`, `bid`, `ask`, `flags` (17 bytes per row). A file whose size is not
`n_rows × itemsize` is refused. The engine opens every file read-only and never writes into a store folder.

### 5.3 Bar store: one folder per symbol and period

Bid bars and ask bars joined on the bar open time (bars present on one side only are left out and counted).

| File | dtype | Content |
|---|---|---|
| `time_ms.i8` | `<i8` | bar open time; strictly increasing |
| `bid_o.i4`, `bid_h.i4`, `bid_l.i4`, `bid_c.i4`, `ask_o.i4`, `ask_h.i4`, `ask_l.i4`, `ask_c.i4` | `<i4` | open, high, low, close in points |
| `flags.u1` | `u1` | the bits 2, 4, 32, 64 of 5.4, computed on the opens |
| `manifest.json` | | `format_version` (1), `kind` (`"bars"`), `symbol`, `precision`, `n_rows`, `period_ms`, `level` (`"ohlc"` or `"open_only"`), `columns`; optional `first_differing_ms` (first bar whose ask open differs from its bid open) |

### 5.4 Flags and eligible quotes

The store keeps every raw row; cleaning is a flag, and the engine passes over flagged rows.

| Bit | Name | Condition | For a fill |
|---|---|---|---|
| 1 | `FLAG_DUP_TIME` | same `time_ms` as the previous row | eligible; source order decides |
| 2 | `FLAG_CROSSED` | ask < bid | **not eligible** |
| 4 | `FLAG_LOCKED` | ask = bid | **not eligible** |
| 8 | `FLAG_BID_VOL_NONPOS` | bid volume ≤ 0 | eligible; counted |
| 16 | `FLAG_ASK_VOL_NONPOS` | ask volume ≤ 0 | eligible; counted |
| 32 | `FLAG_OFF_GRID` | price × 10^precision further than 1e-6 from an integer | eligible; rounded to the nearest point |
| 64 | `FLAG_BAD_PRICE` | bid or ask ≤ 0 or not a number | **not eligible**; stored as 0 |

`DEFAULT_SKIP = 2 | 4 | 64 = 70`. An **eligible quote** is a row with `flags & skip == 0`. A row that is not
eligible triggers nothing, fills nothing, does not move a trailing stop, is not used to value the account and is
not delivered as a tick. It does enter the bars unless it has `FLAG_BAD_PRICE` (`bar_skip = 64`): the bars of the
engine are then the bars a data vendor publishes from the same ticks (check (d)).

Builder rules: a row whose time is earlier than the previous row stops the build with file and line (no silent
sort); no row is invented in a gap; every count (rows, duplicate time, exact duplicates, crossed, locked, volumes
≤ 0, off grid, bad price, gaps over one hour) is written to the manifest per source file and in total.

### 5.5 Symbol specification

`SymbolSpec(name, precision, contract_size=100000, base_currency, profit_currency, margin_factor=1.0,
min_size=None, size_step=None, swap_type="points")`. `name` and `precision` come from the store manifest; the rest
is given by the user or read from a JSON file with these keys. The field names follow the symbol record of
TickTrader (`Precision`, `ContractSize`, `MarginCurrency`, `ProfitCurrency`, `MarginFactor`, `MinTradeAmount`,
`TradeAmountStep`, `SwapType`); `symbols.from_ticktrader(record)` maps such a record. `min_size` and `size_step`
are enforced only when given (an order that breaks them is rejected with `bad_size`). Phase 1 supports
`swap_type = "points"` only.

### 5.6 Rollover calendar

A rollover is the instant at which swap is charged. The engine takes rollovers as arrays (5.7) and has no calendar
of its own. `backtester.calendar` provides the usual one:

- **17:00 New York time on every Monday to Friday**: 21:00 UTC while the United States are on daylight saving
  time, 22:00 UTC otherwise. Rule on the New York calendar date `d` of the rollover: 21:00 UTC if `d` is after the
  second Sunday of March and before the first Sunday of November of its year, else 22:00 UTC (the rule in force
  since 2007; the switch days are Sundays and have no rollover).
- Multiplier 3 on the triple day (`triple_weekday`, ISO weekday, default 3 = Wednesday), 1 on the other four
  weekdays; no rollover on Saturday and Sunday. A week has seven nights.
- Holidays are not modelled.
- Implemented with integer arithmetic on day numbers; the self-test compares it with
  `zoneinfo("America/New_York")` for every weekday of 2007 – 2035.

`calendar.rollovers(date_from, date_to, triple_weekday=3) -> (r_ms int64[], mult int8[])`, both ends included,
sorted. A broker with another rollover hour is served by passing other arrays.

### 5.7 Swap table: the input format for swap sizes

The engine receives, per symbol, a **swap schedule**: five arrays of equal length, one entry per rollover.

| Array | dtype | Meaning |
|---|---|---|
| `r_ms` | int64 | rollover instant, strictly increasing |
| `mult` | int32 | nights charged at this rollover (1 or 3) |
| `long_pt` | float64 | swap size of a long position, points per night, before the multiplier; positive = credited; NaN = unknown |
| `short_pt` | float64 | the same for a short position |
| `source` | uint8 | a code the user may give to each rollover (0 by default), with `source_names` (code → text); the ledger counts the nights per source |

The schedule must cover the run: a run whose window contains a time outside `[r_ms[0] − 1 day, r_ms[-1] + 1 day]`
is refused. Where the sizes come from is the user's business. `backtester.swap.SwapTable`:

| Constructor | Result |
|---|---|
| `SwapTable.none(date_from, date_to, triple_weekday=3)` | sizes 0 at every rollover of the calendar (nights are still counted). The default of `run` |
| `SwapTable.constant(long_pt, short_pt, date_from, date_to, triple_weekday=3)` | the same sizes at every rollover |
| `SwapTable.from_records(time_ms, long_pt, short_pt, date_from, date_to, before_first=nan, triple_weekday=3)` | a history of size changes read as a step function: at a rollover R the record in force is the last one with time ≤ R; before the first record `before_first` |
| `SwapTable.from_arrays(r_ms, mult, long_pt, short_pt, source=None, source_names=None, name="")` | arrays computed elsewhere (another calendar, a model of the user) |
| `SwapTable.from_csv(path)` / `.to_csv(path)` | one row per rollover: `r_ms, mult, long_pt, short_pt, source` |

Attributes: `name`, the five arrays, `source_names`, `sha256()` (of the arrays, for the run record).

### 5.8 Building stores

`store.build(symbol, files, out_dir, precision, delimiter=";", workers=4)` reads text files with the header
`date_time;bid_price;bid_volume;ask_price;ask_volume` (time `YYYY-MM-DD HH:MM:SS.fff`, UTC, sorted), plain, `.gz`,
or `.zst` (through a `zstd` executable on the PATH), applies 5.4 and writes the folder of 5.2 (built next to the
target and renamed at the end). `store.write_store(out_dir, symbol, precision, time_ms, bid_pt, ask_pt,
bid_vol=None, ask_vol=None)` writes a store from arrays (flags and hour index computed here): used by the tests
and by anyone whose quotes come in another format. `store.open_ticks(path) -> TickStore` (read-only memmaps
`time_ms`, `bid`, `ask`, `flags`, the manifest). `store.check(path, files=None, sample=1000, seed=0)`: row count,
time order, flags recomputed, sampled rows against the source text. `barstore.write_bars`, `barstore.build`
(from two CSV files of bid bars and ask bars, or by aggregating a tick store), `barstore.open_bars(path)`.

## 6. The event model

### 6.1 Steps

The engine advances in **steps**. A step is either a **scheduled instant** (a time at which at least one of:
rollover, order expiry, bar close, timer, account sample is due) or a **quote row** (one row of the store). Steps
are processed in time order. **At equal time the scheduled instant comes first, then the rows with that time in
store order.** With several symbols (phase 3) rows of equal time are taken in the order the symbols were declared.

The clock (`ctx.now`) is the time of the current step. The run covers `start_ms ≤ time < end_ms`; defaults: the
first row and the last row + 1. `start_ms` may lie before the first row.

### 6.2 Requests and latency

Everything a strategy asks for (new order, modify, cancel, close) is a **request**. A request sent at clock `t`
becomes effective at `E = t + latency_ms` (one run parameter, whole ms, default 0). **At the start of every step
the requests with `E ≤ step time` are applied, in the order they were sent.** A request is therefore never applied
inside the step in which it was sent. Consequences, which are the rules:

- An order sent in a callback of a scheduled instant T (a timer, a bar close) with latency 0 is first matched
  against **the first row with time ≥ T**. This is the convention "the order fills on the first eligible quote at
  or after the order time".
- An order sent in a callback of a quote row (`on_tick`, `on_fill`) is first matched against **the next row**, even
  one with the same millisecond. An order never fills on a quote the strategy had already seen when it sent it.
- A stop loss or take profit attached to an order starts working on the row after the fill row.
- A cancel that becomes effective after the order was filled is rejected (`too_late`); the fill stands.

Malformed requests (size ≤ 0, a non-integer price, an unknown id, both `sl` and `sl_dist`) raise at once in the
strategy's code. Rejections that depend on the market or the account (`no_margin`, `bad_size`) come later as an
order event.

### 6.3 Inside a scheduled instant T

In this fixed order:

1. requests effective at or before T are applied;
2. **rollover** at T: swap is charged on every position open at this moment (section 9);
3. **expiry**: every working order with `expire_ms = T` is cancelled with status `expired`;
4. **bar closes**: for every subscription whose open bar ends at T, in ascending period, the bar is finished and
   delivered;
5. **timers** due at T, in the order they were created;
6. **account sample** if T is a sample instant.

A row with time T is processed after all of this. So a position filled on a row at time R is opened after the
rollover R and does not pay it; a position closed on a row at time R was open during it and pays it: a rollover R
is charged when `t_entry < R ≤ t_exit`. An order that expires at T is not filled by a row at T.

### 6.4 Inside a quote row

1. requests effective at or before the row's time are applied;
2. the bars are updated with the row (unless `flags & bar_skip`);
3. if the row is **not eligible**: every working market order and close request counts one skipped row; the step
   ends here;
4. the row becomes the current quote of the symbol;
5. **exits**: open positions in ascending position id; for each: a close request, then its stop loss, then its
   take profit (7.2);
6. **entries**: working orders in ascending order id (7.2), each with the margin check of 8.3; a position opened
   here is not examined in point 5 of this row;
7. trailing stops move (phase 2);
8. **stop-out** check (8.4);
9. callbacks: fills in the order they happened (`on_fill`), order events (`on_order`), then `on_tick`.

### 6.5 Bars built by the engine

For a subscription (symbol, `period_ms`): a bar is the bucket `floor(time_ms / period_ms) × period_ms` (aligned to
the UTC epoch; a period must divide 86,400,000). It holds open, high, low, close of the bid and of the ask
separately and the number of rows. A bar exists only if at least one row fell into it; no bar and no event for an
empty bucket (a weekend). The bar `[open, open + period)` is delivered at the scheduled instant `open + period`,
before a row with exactly that time. A bar still open at the end of the run is not delivered. Period names:
`1s`, `10s`, `1min`, `5min`, `15min`, `30min`, `1h`, `4h`, `1d`, or a number of milliseconds. The engine keeps
the last `bar_history` finished bars per subscription (default 1,024).

### 6.6 Timers, start, end, the weekend

- `ctx.at(time_ms, key)`: one-shot, `time_ms ≥ ctx.now` (a timer set for the current instant from inside that
  instant fires in it, after the timers already due). `ctx.every(period, key, offset_ms=0)`: at every
  `k × period + offset`.
- `on_start` is called once at clock `start_ms` before the first step; `on_end` once at clock `end_ms` after the
  last; requests sent in `on_end` are refused.
- **The weekend and any gap:** there are simply no rows. Scheduled instants still happen (timers fire, the Friday
  rollover is charged, an order expires). Nothing fills until the first eligible row after the gap.
- **An order sent while the market is closed** is accepted and waits; it is matched against the first row after
  the gap like any other order. The wait is in the order log; a market order or close that waited longer than
  `max_wait_ms` (default 900,000) gets the flag `LATE`. No session calendar exists, so nothing is rejected for
  "market closed".
- At the end of the run, positions still open stay open (ledger status `open_at_end`, valued at the last eligible
  quote in the account table) and orders still working get the status `working_at_end`. With
  `close_at_end=True` the open positions are closed at the last eligible quote with exit reason `end`.

## 7. Orders and fill rules

### 7.1 Order types

| Kind | Parameters | Meaning |
|---|---|---|
| market | side, size | trade at once at the available price |
| limit | side, size, `limit` | buy at `limit` or lower, sell at `limit` or higher |
| stop | side, size, `stop` | becomes a market order when the price reaches `stop` |
| stop-limit | side, size, `stop`, `limit` | becomes a limit order at `limit` when the price reaches `stop` |
| close | position | close an open position at the available price |

Every opening order may carry a **stop loss** and a **take profit** for the position it opens, each either as an
absolute level (`sl`, `tp`) or as a distance in points from the fill price (`sl_dist`, `tp_dist`: for a buy
`sl = fill − sl_dist`, `tp = fill + tp_dist`; mirrored for a sell); an **expiry** time; a `tag`. Pending orders
and the levels of a position can be modified; pending orders can be cancelled. In the Gross account an opening
order always opens a new position; a position is closed only by a close request, its stop loss, its take profit,
a stop-out or the end of the run.

### 7.2 Which quote triggers and fills what

`b`, `a` = bid and ask of an eligible row the order is matched against. A long is opened at the ask and closed at
the bid; a short is opened at the bid and closed at the ask.

| What | Triggers when | Fill price |
|---|---|---|
| market buy | always (the first eligible row it is matched against) | `a` |
| market sell | always | `b` |
| close of a long / of a short | always | `b` / `a` |
| buy limit `L` | `a ≤ L` | on the **first** row it is matched against: `a` (the order arrives marketable and takes the quote); on any later row: `L` |
| sell limit `L` | `b ≥ L` | first row: `b`; later: `L` |
| buy stop `P` | `a ≥ P` | `a` |
| sell stop `P` | `b ≤ P` | `b` |
| buy stop-limit `P`, `L` | `a ≥ P`: the order turns into a buy limit `L` that is first matched against the next row | as a buy limit |
| sell stop-limit `P`, `L` | `b ≤ P`: turns into a sell limit `L`, next row | as a sell limit |
| stop loss `X` of a long | `b ≤ X` | `b` |
| stop loss `X` of a short | `a ≥ X` | `a` |
| take profit `Y` of a long | `b ≥ Y` | first row after it was set or changed: `b`; later: `Y` |
| take profit `Y` of a short | `a ≤ Y` | first row: `a`; later: `Y` |

**A gap over a level** (a jump inside the session, the weekend, a run of not eligible rows):

- **Stop-type levels** (stop orders, stop loss): the fill is at the first eligible quote at or beyond the level,
  **at the quote, not at the level**. The slippage is whatever the gap was.
- **Limit-type levels** (limit orders, take profit) that were resting: the fill is **at the level**, at the first
  eligible quote at or beyond it. No price improvement is given on a gap (option `limit_fill = "limit_price"`, the
  default). With `limit_fill = "quote_price"` every limit-type fill is at the quote (`a` or `b`), which gives the
  improvement a dealing desk would give; the option is recorded in the run configuration.
- A level that is already reached when it starts working triggers on its first row: a buy stop below the ask
  fills at once at the ask; a stop loss on the wrong side closes the position at once. Nothing is rejected for
  "invalid stops".

**Several triggers on one row:** exits before entries; exits by position id; entries by order id (6.4). For one
position the close request is checked before the stop loss, the stop loss before the take profit. Linked orders
("one cancels the other") are done by the strategy in `on_fill`: with latency 0 the cancel is applied before the
next row.

**Modify.** A modify takes effect like any request (6.2). A limit price or a take profit that was changed counts
as newly arrived (the "first row" rule applies again).

**Expiry.** An order is working for rows with `E ≤ time < expire_ms`.

**Trailing stop (phase 2), the rule fixed now.** A position may have a trailing distance `d` in points. For a long
the stop loss is `X = max(X, b − d)`, for a short `X = min(X, a + d)`, updated after the matching of every eligible
row (6.4, point 7), so a row never triggers a level it has just moved. It triggers and fills as a stop loss; the
exit reason is `trailing_stop`.

### 7.3 Size

There is no level 2 in the recorded history. **Assumption: the whole size of an order is filled at the best
price**, whatever its size; there are no partial fills, requotes or rejections for liquidity. Phase 2 adds the
option `volume_check = "flag"`: a fill whose size is above the recorded volume at the best price of its side (ask
volume for a buy, bid volume for a sell) gets the flag `SIZE_ABOVE_BOOK` in the order log; `"reject"` rejects it.
A cap that fills part of the size is not planned: without depth the price of the rest is unknown.

## 8. The account

### 8.1 Positions

Default and phase 1: **Gross** (the name of the TickTrader account type): every filled opening order is its own
position with its own entry price, stop loss, take profit, swap and ledger row; a long and a short of the same
symbol can be open together. Netting (one position per symbol, an opposite order reduces it) is phase 4.

### 8.2 Balance, equity, margin: formulas

For a position: `s` = +1 long, −1 short; `size`; `p_e` = entry fill price; `D` = the **ask** at the entry fill
(the reference price of the position); `N = size × D / scale` its reference notional in the profit currency. In
phase 1 the account currency is the profit currency of the symbol. `q` = the last eligible bid (long) or ask
(short).

| Quantity | Formula |
|---|---|
| unrealized profit of a position | `u = size × (s × (q − p_e)) / scale` |
| realized price profit at the close, exit fill price `p_x` | `size × (s × (p_x − p_e)) / scale` |
| commission of one side | `fee = N × (c × 10^−4)`, `c` = commission in bp per side; charged at the entry fill and at the exit fill |
| swap of one rollover R | `size × (mult(R) × size_s(R)) / scale`, `size_s` = `long_pt` or `short_pt` |
| **balance** | initial balance + realized price profits + swap charged − commissions. Changes only at fills and rollovers |
| **equity** | balance + sum of `u` over the open positions in ascending position id |
| margin of a position | `m = N × margin_factor / leverage`, fixed when the position opens |
| **used margin** | sum of `m` over the open positions in ascending id |
| **free margin** | equity − used margin |
| margin level | equity / used margin (not defined without positions) |

The differences in brackets are integer arithmetic; they are converted to float64 once, and the products and
quotients are evaluated left to right as written. This order of operations is part of the contract: it is what
lets two implementations agree to the last bit (check (c)). Money is not rounded to the currency's decimals.

### 8.3 Margin check

With `margin_check=True` (default), when an opening order is about to fill on a row with ask `a`: the fill is
allowed if `equity − used margin − size × a / scale × margin_factor / leverage ≥ 0`, equity taken at this row
after the exits of the row. Otherwise the order is rejected with `no_margin` (it is not kept waiting).

### 8.4 Stop-out

Optional, off by default (`stop_out=None`). With `stop_out = L` (a fraction, e.g. 0.5): after the fills of an
eligible row, while used margin > 0 and `equity < L × used margin`, the open position with the smallest
unrealized profit (ties: the lowest id) is closed at this row (long at the bid, short at the ask) with exit
reason `stop_out`; equity and used margin are recomputed and the test is repeated. Pending orders are left alone.
The balance can become negative; this is reported, not prevented.

### 8.5 Account currency conversion (designed now, built in phase 3)

When the account currency differs from the profit currency of a symbol, every amount in the profit currency
(price profit, swap, commission, unrealized profit) is converted at the moment it is booked or valued, through a
**conversion symbol** with its own store, merged into the run as one more quote stream: for profit currency `P` and
account currency `A`, symbol `PA` (multiply by its bid for a positive amount, by its ask for a negative one) or
`AP` (divide by its ask for a positive amount, by its bid for a negative one). The quote used is the last eligible
quote of the conversion symbol at or before the step. When the account currency is the base currency of the
traded symbol, the symbol converts itself. Margin is computed in the base currency (`size × margin_factor /
leverage`) and converted the same way. A run that needs a conversion symbol whose store is not given is refused.

## 9. Swap, commission and the result of a trade

Swap: at every rollover R of the schedule (6.3), for every open position in ascending id: `swap_pt += mult(R) ×
size_s(R)`, `nights += mult(R)`, `rollovers += 1`, the nights of the rollover's `source` code `+= mult(R)`, and the
balance receives the amount of 8.2. A size that is NaN (unknown): the position is marked `swap_known = False`, the
balance receives 0 for that night, and the run counts it (`unknown_swap_nights`).

Commission: one parameter `commission_bp_per_side = c`; the amount of 8.2 at the entry and at the exit.

One run has one swap table, one commission and one latency. Scenarios are separate runs: the account, and with
margin the fills, can depend on them.

**The result of a closed trade in bp.** All bp are relative to one denominator, `D`, the ask at the entry fill.
With the quotes at the fills `b_e`, `a_e` (entry), `b_x`, `a_x` (exit), fill prices `p_e`, `p_x`, and
`k = 10^4 / D`:

| Column | Formula | Meaning |
|---|---|---|
| `gross_bp` | `k × s × (a_x − a_e)` | ask to ask at the two fills, to the side: the outcome before any cost |
| `spread_cost_bp` | `k × (s × (p_e − a_e) + s × (a_x − p_x))` | what the execution cost against the ask reference, ≥ 0 for market fills: for a long the spread at the exit, for a short the spread at the entry; for a limit-type fill also the distance between the level and the quote |
| `price_bp` | `k × s × (p_x − p_e)` | identity: `price_bp = gross_bp − spread_cost_bp` |
| `swap_bp` | `k × swap_pt` | + received, − paid; NaN when `swap_known` is False |
| `commission_bp` | `c + c` | ≥ 0 |
| `net_bp` | `gross_bp − spread_cost_bp + swap_bp − commission_bp` | |
| `entry_spread_bp`, `exit_spread_bp` | `k × (a_e − b_e)`, `k × (a_x − b_x)` | information |

Identity with the account: `N × net_bp / 10^4` = price profit + swap − commissions of the trade, up to float
rounding. Gross and net are separate columns everywhere and are never added into one number without its name.

## 10. Outputs

`run` returns a `Result`; `Result.save(folder)` writes the same as files. Every table is a pandas DataFrame with a
fixed column order.

**`trades`: the ledger, one row per position.**

| Column | Unit | Meaning |
|---|---|---|
| `position_id`, `order_id`, `symbol`, `side`, `size`, `tag` | | identification; `order_id` = the opening order |
| `status` | | `closed`, `open_at_end` (result columns NaN) |
| `exit_reason` | | `close`, `stop_loss`, `take_profit`, `trailing_stop`, `stop_out`, `end` |
| `flags` | bit mask | 1 `ENTRY_LATE`, 2 `EXIT_LATE` (a market order or close waited longer than `max_wait_ms`), 4 `ENTRY_SKIPPED`, 8 `EXIT_SKIPPED` (at least one not eligible row passed over), 64 `SIZE_ABOVE_BOOK` (phase 2), 128 `INTRABAR_AMBIGUOUS` (phase 4); bits 16 and 32 are never set by the tester and are left to downstream projects |
| `entry_order_ms`, `exit_order_ms` | ms UTC | when the order became effective (send time + latency); for a stop loss or take profit exit: when the level was set |
| `entry_fill_ms`, `exit_fill_ms` | ms UTC | times of the quotes that filled |
| `entry_wait_ms`, `exit_wait_ms` | ms | fill time − order time, for market orders and closes |
| `entry_bid_pt`, `entry_ask_pt`, `exit_bid_pt`, `exit_ask_pt` | points | the quotes at the fills |
| `entry_px_pt`, `exit_px_pt` | points | fill prices |
| `hold_days` | days | `(exit_fill_ms − entry_fill_ms) / 86,400,000` |
| `gross_bp`, `entry_spread_bp`, `exit_spread_bp`, `spread_cost_bp`, `price_bp` | bp | section 9 |
| `rollovers`, `nights`, `nights_<source name>` | count | rollovers crossed; nights charged; nights per source of the swap table |
| `swap_known`, `swap_pt`, `swap_bp` | bool, points, bp | + received, − paid |
| `commission_bp`, `net_bp` | bp | section 9 |
| `pnl_price`, `pnl_swap`, `pnl_commission`, `pnl_net` | account currency | the same in money; `pnl_net = pnl_price + pnl_swap + pnl_commission` |
| `swap_scenario`, `commission_scenario`, `latency_ms` | | the labels of the run, repeated on every row so that ledgers of several runs can be stacked |

**`orders`: the order log, one row per order.** `order_id`, `kind`, `side`, `size`, `limit_pt`, `stop_pt`, `sl_pt`,
`tp_pt`, `sl_dist_pt`, `tp_dist_pt`, `expire_ms`, `tag`, `sent_ms`, `effective_ms`, `status` (`filled`,
`cancelled`, `expired`, `rejected`, `working_at_end`), `reason` (of a rejection), `fill_ms`, `fill_px_pt`,
`fill_bid_pt`, `fill_ask_pt`, `wait_ms`, `skipped` (not eligible rows passed over), `position_id`, `flags`.
Exits by stop loss, take profit and stop-out appear as rows of kind `close` with the reason in `tag`.

**`order_events`: every change, in the order it happened.** `seq`, `time_ms`, `order_id`, `position_id`, `what`
(`sent`, `working`, `modified`, `triggered`, `filled`, `cancelled`, `expired`, `rejected`), `px_pt`, `bid_pt`,
`ask_pt`, `reason`.

**`swaps`: one row per position and rollover.** `r_ms`, `position_id`, `mult`, `size_pt`, `amount`, `source`.

**`equity`: the account over time**, one row per sample instant (`sample`, default `1h`; plus one at the end):
`time_ms`, `balance`, `equity`, `used_margin`, `free_margin`, `n_positions`, `n_working_orders`. Equity is valued
at the last eligible quote before the instant.

**`stats`: run statistics**, a pure function of the tables above (computed in Python, `stats.py`): counts (trades,
long, short, by exit reason), sums and means of `gross_bp`, `spread_cost_bp`, `swap_bp`, `commission_bp`, `net_bp`
(separately, never mixed), mean nights and holding time, final balance and equity, the largest fall of the
sampled equity from its running maximum (at the resolution of the samples), the lowest margin level sampled.
Statistics describe a run; they are not a verdict.

**`counters`**: rows processed, rows not eligible, fills that passed over not eligible rows, late fills, rejected
orders by reason, unknown swap nights, events delivered by kind.

**Reproducibility.** `run.json` holds everything needed to repeat the run: the configuration with all options and
the seed; the package version, the git commit of the build and the Rust and PyO3 versions; for every store the
sha256 of its `manifest.json`, `n_rows`, first and last time and the byte sizes of the mapped files (the manifest
itself pins the sha256 of every source file); the sha256 of the swap table; the strategy's class name and the
sha256 of its source file. Files: `trades.csv.gz`, `orders.csv.gz`, `order_events.csv.gz`, `swaps.csv.gz`,
`equity.csv.gz` (gzip with a zero timestamp, floats written with the shortest text that reads back to the same
bits), `run.json`, and `timing.json` (wall times; the only file allowed to differ between two runs). The tables
are plain DataFrames and plain files, so an experiment archive of a downstream project can store them and their
hashes as it stores any other table.

## 11. The Python API

```python
import backtester as bt

result = bt.run(strategy, data, *, start=None, end=None, account=None, swap=None,
                commission_bp_per_side=0.0, latency_ms=0, sample="1h", seed=0,
                symbol=None, labels=None, options=None)
```

`strategy`: any object with some of the callbacks below (`bt.Strategy` is a base class with empty ones; it is not
required). `data`: `bt.open_ticks(path)` or `bt.bar_opens(bt.open_bars(path))` (one quote per bar: its bid open
and ask open at the bar open time). `start`, `end`: ms or `"YYYY-MM-DD[ HH:MM:SS]"` UTC. `account`:
`bt.Account(balance=100_000.0, leverage=100.0, margin_check=True, stop_out=None)`. `swap`: a `SwapTable`
(default `SwapTable.none` over the run). `labels`: `{"swap_scenario": ..., "commission_scenario": ...}` copied into
the ledger. `options`: `limit_fill`, `skip`, `bar_skip`, `max_wait_ms`, `bar_history`, `close_at_end`,
`record_swaps`.

**Callbacks** (all optional):

| Callback | Called |
|---|---|
| `on_start(ctx)` | once, before the first step: subscribe, set timers |
| `on_bar(ctx, bar)` | at the close of every bar of a subscribed period (`bar.period`, `bar.open_ms`, `bar.bid_open/high/low/close`, `bar.ask_open/high/low/close`, `bar.ticks`) |
| `on_timer(ctx, key)` | when a timer is due; `key` is whatever was given |
| `on_fill(ctx, fill)` | for every fill of the strategy's orders and every close of its positions (`fill.order_id`, `position_id`, `time_ms`, `price`, `bid`, `ask`, `side`, `size`, `opens`, `reason`, `tag`) |
| `on_order(ctx, order, what)` | for other order events (`working`, `rejected`, `cancelled`, `expired`, `triggered`, `modified`), after `ctx.subscribe_orders()` |
| `on_tick(ctx)` | on every eligible tick, after `ctx.subscribe_ticks()`: **the slow path** (section 13) |
| `on_end(ctx)` | once, after the last step |

**Context.**

| Member | Meaning |
|---|---|
| `ctx.now` | the clock, ms |
| `ctx.quote` | the last eligible quote: `.time_ms`, `.bid`, `.ask` (points); `None` before the first |
| `ctx.symbol` | the `SymbolSpec`; `.to_points(1.0850)`, `.to_price(108500)` |
| `ctx.subscribe_bars(period)`, `ctx.subscribe_ticks()`, `ctx.subscribe_orders()` | subscriptions (in `on_start` or later) |
| `ctx.at(time_ms, key=None)`, `ctx.every(period, key=None, offset_ms=0)`, `ctx.cancel_timer(id)` | timers; return a timer id |
| `ctx.market(side, size, **kw)`, `ctx.buy(size, **kw)`, `ctx.sell(size, **kw)` | market order; returns the order id |
| `ctx.buy_limit(size, limit, **kw)`, `ctx.sell_limit(...)`, `ctx.buy_stop(size, stop, **kw)`, `ctx.sell_stop(...)`, `ctx.buy_stop_limit(size, stop, limit, **kw)`, `ctx.sell_stop_limit(...)` | pending orders; `**kw`: `sl`, `tp`, `sl_dist`, `tp_dist`, `expire`, `tag` |
| `ctx.close(position_id)`, `ctx.close_all()` | close requests |
| `ctx.modify(order_id, limit=None, stop=None, sl=None, tp=None, expire=None)`, `ctx.modify_position(position_id, sl=None, tp=None)` | `0` removes a level |
| `ctx.cancel(order_id)`, `ctx.cancel_all()` | cancel pending orders |
| `ctx.positions`, `ctx.orders` | open positions; orders sent or working (snapshots, ascending id) |
| `ctx.order(id)`, `ctx.position(id)` | one snapshot |
| `ctx.balance`, `ctx.equity`, `ctx.used_margin`, `ctx.free_margin` | the account at the current quote |
| `ctx.bars(period, n)` | the last `n` finished bars as numpy arrays (`.open_ms`, `.bid_open`, ..., `.ask_close`) |
| `ctx.swap_size(side)` | the swap size of the side in points per night at the last rollover at or before now (NaN = unknown) |
| `ctx.rng` | `random.Random(seed)` of the run |
| `ctx.stop()` | end the run after this step |

### Example 1: a fixed trade list replayed

```python
import pandas as pd
import backtester as bt

class ReplayTradeList(bt.Strategy):
    """Opens every trade of a list at its decision time and closes it at its planned exit time
    (for example a fixed number of bars later, computed by whoever made the list)."""

    def __init__(self, trades):                 # columns: trade_id, decision_time_ms, side, exit_time_ms, size
        self.trades = trades.set_index("trade_id")
        self.entry_order = {}                   # trade_id -> entry order id
        self.position = {}                      # entry order id -> position id

    def on_start(self, ctx):
        for trade_id, row in self.trades.iterrows():
            ctx.at(int(row.decision_time_ms), key=("open", trade_id))
            ctx.at(int(row.exit_time_ms), key=("close", trade_id))

    def on_timer(self, ctx, key):
        what, trade_id = key
        if what == "open":
            row = self.trades.loc[trade_id]
            self.entry_order[trade_id] = ctx.market(int(row.side), float(row["size"]), tag=str(trade_id))
        else:
            order_id = self.entry_order[trade_id]
            if order_id in self.position:
                ctx.close(self.position[order_id])
            else:                               # the entry has not been filled yet (both times in one gap)
                ctx.cancel(order_id)

    def on_fill(self, ctx, fill):
        if fill.opens:
            self.position[fill.order_id] = fill.position_id

trades = pd.read_csv("examples/trade_list.csv")
result = bt.run(ReplayTradeList(trades), bt.open_ticks("data/ticks/EURCHF"),
                swap=bt.SwapTable.from_csv("examples/swap_table.csv"),
                commission_bp_per_side=0.35, account=bt.Account(margin_check=False))
result.save("out/replay")
print(result.trades[["tag", "entry_px_pt", "exit_px_pt", "nights"]])
```

### Example 2: external signals, only the side whose swap size is above a threshold

```python
class SignalsWithSwapFilter(bt.Strategy):
    """Reads a file of external signals (time, side, exit time). Opens a signal only when the swap size
    of its side is above a threshold, and holds one position at a time."""

    def __init__(self, signals, min_swap_pt=0.0, size=100_000.0):
        self.signals = signals                  # columns: time_ms, side (+1 / -1), exit_time_ms
        self.min_swap_pt = min_swap_pt
        self.size = size

    def on_start(self, ctx):
        for k, t in enumerate(self.signals.time_ms):
            ctx.at(int(t), key=k)

    def on_timer(self, ctx, key):
        if key == "exit":
            ctx.cancel_all()
            ctx.close_all()
            return
        if ctx.positions or ctx.orders:         # one position at a time; a signal at the very instant of
            return                              # an exit is skipped, the position is still open then
        signal = self.signals.iloc[key]
        side = int(signal.side)
        if not ctx.swap_size(side) > self.min_swap_pt:      # an unknown size (NaN) opens nothing
            return
        ctx.market(side, self.size, tag=f"signal {key}")
        ctx.at(int(signal.exit_time_ms), key="exit")

signals = pd.read_csv("examples/signals.csv")
result = bt.run(SignalsWithSwapFilter(signals, min_swap_pt=0.0), bt.open_ticks("data/ticks/EURCHF"),
                swap=bt.SwapTable.from_csv("examples/swap_table.csv"))
```

### Example 3: breakout of the previous day's range with stop orders, stop loss and take profit

```python
class DayRangeBreakout(bt.Strategy):
    """At the close of every UTC day: a buy stop above the day's high and a sell stop below its low,
    each with a stop loss and a take profit, valid for one day. The first fill cancels the other order."""

    def __init__(self, size=100_000.0, buffer_pt=20, sl_pt=300, tp_pt=600):
        self.size, self.buffer_pt, self.sl_pt, self.tp_pt = size, buffer_pt, sl_pt, tp_pt

    def on_start(self, ctx):
        ctx.subscribe_bars("1d")

    def on_bar(self, ctx, bar):
        ctx.cancel_all()                        # what is left of yesterday's orders
        if ctx.positions:
            return
        expire = ctx.now + 86_400_000
        levels = dict(sl_dist=self.sl_pt, tp_dist=self.tp_pt, expire=expire)
        ctx.buy_stop(self.size, stop=bar.ask_high + self.buffer_pt, tag="up", **levels)
        ctx.sell_stop(self.size, stop=bar.bid_low - self.buffer_pt, tag="down", **levels)

    def on_fill(self, ctx, fill):
        if fill.opens:
            ctx.cancel_all()

result = bt.run(DayRangeBreakout(), bt.open_ticks("data/ticks/EURCHF"),
                start="2021-01-01", end="2022-01-01",
                account=bt.Account(balance=100_000.0, leverage=100.0, stop_out=0.5), sample="1d")
print(result.stats)
```

## 12. The Rust strategy interface

A strategy in Rust implements the same callbacks and is compiled into the engine crate (folder `strategies/`),
registered under a name, and can be started from Python (`bt.run_native("ReplayTradeList", params, data, ...)`) or
from Rust. Its `on_tick` is inlined into the loop: this is the full-speed path for a strategy that must see every
tick.

```rust
pub trait Strategy {
    fn on_start(&mut self, _e: &mut Engine) {}
    fn on_bar(&mut self, _e: &mut Engine, _sub: BarSub, _bar: &Bar) {}
    fn on_timer(&mut self, _e: &mut Engine, _timer: TimerId) {}
    fn on_fill(&mut self, _e: &mut Engine, _fill: &Fill) {}
    fn on_order(&mut self, _e: &mut Engine, _ev: &OrderEvent) {}
    fn on_tick(&mut self, _e: &mut Engine, _q: Quote) {}
    fn on_end(&mut self, _e: &mut Engine) {}
}

pub fn run<S: Strategy>(engine: &mut Engine, strategy: &mut S);      // the native driver
```

The driver is the loop `match engine.next_event() { Event::Tick => strategy.on_tick(engine, q), ... }`; the
commands and reads of `Engine` (19.2) are what `Context` exposes in Python. The Python driver is the same loop
written in Python. One engine, one set of rules, two languages for the strategy.

## 13. Performance design and targets

Design:

1. **One pass, sequential, over mapped columns.** Per row the loop reads 17 bytes (time, bid, ask, flags). For
   the reference store of the first user (one symbol, 234.7 million ticks, 2020-08 .. 2026-11) a full pass touches
   4.0 GB; a run over a window touches only its window (the start row is found through the hour index).
2. **A row is cheap unless something can happen.** The engine keeps four **wake-up bounds** over all working
   orders and protective levels (the highest level triggered by `bid ≤`, the lowest triggered by `bid ≥`, the same
   two for the ask) and the time of the next scheduled instant. A row inside the bounds and before that time costs
   four comparisons, the bar updates of the subscribed periods and nothing else. The bounds are recomputed when
   an order or level changes, not per row.
3. **No allocation while scanning** (4.3). Equity is computed at samples, at fills and, when stop-out is on and a
   position is open, per eligible row.
4. **Python is entered only for delivered events** (4.3), with the GIL released in between.
5. **Parallel runs share the maps.** Sweeps of Python strategies run in processes (each process maps the same
   files; the operating system keeps one copy of the pages), sweeps of native strategies in threads.
6. Not in phase 1, kept as an option (phase 4): a block index per minute (minimum and maximum of bid and ask, first
   row) cached outside the store, so that minutes in which no bound is touched are skipped whole. It is added only
   if a sweep needs it, and must give byte-identical outputs.

Targets, on a desktop with 24 logical cores, 32 GB RAM and an SSD, the release build of section 14, on the
reference store (234.7 million ticks). Basis of the numbers: 4.0 GB read sequentially from the page cache and
about 15 predictable simple operations per row, 3 to 6 ns per row on one core.

| What | Target | Measured by |
|---|---|---|
| Opening a store | ≤ 50 ms | `timing.json` of any run |
| Full pass, **native** strategy called on every eligible tick (it reads the quote and keeps a running sum), `15min` bars built, no orders | ≤ 3.0 s wall, warm page cache (≥ 78 million ticks per second, one thread); must be explained above 3 s; hard limit 8 s | `btbench full-pass`: median of 5 passes after one warm-up pass, `Instant::now` around the driver; prints rows, seconds, rows per second |
| The same with a seeded native strategy that always keeps a position with stop loss and take profit and a pending order (the matching path is exercised on every wake-up) | ≤ 5.0 s | `btbench full-pass --orders` |
| Full pass, **Python** strategy called on `15min` bar closes (about 157,000 callbacks, each reads the last 100 bars and the positions) | ≤ 5.0 s wall, warm: at most 2 s above the native pass, i.e. ≤ 12 µs per callback all included | `python -m backtester bench bars`: `time.perf_counter` around `run`, median of 5 |
| **Python strategy called on every tick** | no target; the throughput is stated. Estimate before the build: 1.5 to 4 million ticks per second for a callback that reads bid and ask (one to three minutes for the full pass) | `bench ticks` on a window of 10 million ticks |
| **Sweep**: 96 runs of the Python `15min` strategy over the full store, 12 worker processes | ≤ 60 s wall, warm (at least 8 times the throughput of one process); private memory per worker ≤ 300 MB | `bench sweep` (phase 2) |
| Sweep of 96 native runs in 12 threads | ≤ 30 s wall, warm | `btbench sweep` (phase 2) |
| First pass after a reboot (cold cache) | reported, not a target: bounded by the disk reading 4.0 GB | `bench` with `--cold` noted by hand |

Benchmarks print timings and counts only, never a result of a trade; their strategies trade on seeded random
decisions or not at all. If a target is missed the developer reports the measured profile; the design is not
changed silently. A machine with less free memory than the mapped columns will read from disk on every pass;
`timing.json` records the pass time so that this is visible.

## 14. Build and packaging

**Choice: maturin**, with a `pyproject.toml` at the root (`[tool.maturin] manifest-path =
"crates/pyext/Cargo.toml"`, `python-source = "python"`, `module-name = "backtester._engine"`,
`features = ["pyo3/extension-module"]`). Reasons: an open Python package must install with pip and build wheels
on three systems; maturin sets the link arguments an extension module needs, names the binary with the right
interpreter tag and writes the metadata; `maturin develop` gives the edit-build-run loop. A plain
`cargo build` plus copying the library is kept as a documented fallback for a machine without maturin, not as the
normal way: it leaves the file name, the link arguments and the package metadata to hand work.

Commands (run at the repository root; if `cargo` is not on the PATH, put the folder of the Rust toolchain's
`cargo` on the PATH for the command, e.g. `%USERPROFILE%\.cargo\bin` on Windows):

```
python -m venv .venv
.venv/Scripts/python -m pip install maturin numpy pandas        # Linux: .venv/bin/python
.venv/Scripts/python -m maturin develop --release               # builds crates/pyext, installs the package
                                                                # into this .venv in editable mode
cargo test -p backtester-engine --release                  # engine self-tests, no Python needed
.venv/Scripts/python -m backtester selftest                # Python self-test through the compiled module
.venv/Scripts/python reference/verify.py --quick                # check (c), short form
cargo run -p backtester-engine --release --bin btbench -- full-pass --store <path>
```

For use from another project (for example the closed research repository), build a wheel and install it into that
project's environment; the wheel's version and the git commit inside it go into every `run.json`:

```
.venv/Scripts/python -m maturin build --release                 # -> target/wheels/backtester-<ver>-...whl
<other project>/.venv/Scripts/python -m pip install target/wheels/backtester-<ver>-<tags>.whl
```

Fallback without maturin: `cargo build -p backtester-py --release --features pyo3/extension-module` with
`PYO3_PYTHON` set to the interpreter, then copy `target/release/backtester_py.dll` to
`python/backtester/_engine.pyd` (Linux: `libbacktester_py.so` to `_engine.so`) and put `python/` on the
path.

**Crates** (direct dependencies; the exact versions are whatever the first resolution writes into `Cargo.lock`,
which is committed and is the pin):

| Crate | Used by | Requirement in `Cargo.toml` | For |
|---|---|---|---|
| `pyo3` | pyext | the newest release at the day of WP0, as a caret requirement; not older than 0.23 (the `Bound` API) | the extension module |
| `memmap2` | engine | `0.9` | read-only maps of the column files |
| `serde` (feature `derive`), `serde_json` | engine | `1` | manifests, the run configuration |

No other direct dependency in phase 1 (no `numpy` crate, no `rand`, no `rayon`: threads from `std::thread::scope`).
Python side: `numpy`, `pandas`; build tool `maturin`. Python 3.11 or newer.

Release profile: `opt-level = 3`, `lto = "fat"`, `codegen-units = 1`, `overflow-checks = true`, `debug = 1`,
`panic = "unwind"` (a Rust panic becomes a Python exception). No `target-cpu=native` in the default build: the
binary must give the same outputs on every machine. The targets of section 13 are with this profile.

**Where build output goes and what is ignored.** Cargo writes to `target/` (also the wheels); `maturin develop`
writes the compiled module next to the Python sources. The `.gitignore` of the open repository: `target/`,
`.venv/`, `__pycache__/`, `*.pyd`, `*.so`, `*.dll`, `dist/`, `out/`, `data/`, `.cache/` (the last two: where a user
keeps real quotes and stores). A project that only installs the wheel into its virtual environment needs no new
ignore rule.

**What is committed:** all Rust and Python sources, `Cargo.toml`, `Cargo.lock`, `rust-toolchain.toml`,
`pyproject.toml`, the documents, the examples with their tiny input files, the synthetic CSV sample. Never: build
output, compiled modules, wheels, stores, real quotes, credentials.

## 15. Acceptance checks

None of them depends on whether any trade wins or loses.

| Check | Where it runs | Blocking? |
|---|---|---|
| (a) hand-computed synthetic cases | open repository: `cargo test`, `python -m backtester selftest`, and the same cases on the reference implementation | **blocking** |
| (b) the tester reproduces a verified trade-list simulator | the closed repository, against the tester installed as a wheel | **blocking there** before the tester is used for any experiment; not part of the open repository's checks |
| (c) independent reference implementation | open repository: `reference/verify.py` | **blocking** |
| (d) the engine's bars against bars from another source | synthetic part in (a) and (c): blocking. On real data: must-explain | see below |
| (e) determinism | open repository | **blocking** |

A blocking check that fails stops the release of a phase; a must-explain deviation is written down with its cause
shown from the data before the tester is used on that data.

### (a) Hand-computed cases

Synthetic quotes written out in the test, precision 5 (`scale` = 100,000), size 100,000, so that one point is
exactly 0.1 bp at `D` = 100,000 and one point of price is 1.0 unit of money. Swap sizes long +3.0, short −14.0
points per night, `triple_weekday` = 3. Expected values to 1e-9, integers exactly.

| Case | Setup | Expected |
|---|---|---|
| market long | timer at T; rows T + 500 ms: 99,990 / 100,000, later 100,100 / 100,112; close by timer before the second row | entry 100,000, wait 500 ms; exit 100,100; gross +11.2 bp, spread cost 1.2, price +10.0; `pnl_price` +100.0 |
| market short | the same rows | entry 99,990, exit 100,112; gross −11.2, spread cost 1.0, price −12.2; `pnl_price` −122.0 |
| order sent on a row | a market order sent in `on_tick` of row r | fills on row r + 1, also when r + 1 has the same millisecond |
| same millisecond | two rows with one time, order by timer at that time | the first in store order fills |
| not eligible row | first row at or after the order has ask < bid (second case: ask = bid) | fill on the next eligible row; `skipped` = 1; flag `ENTRY_SKIPPED`; a stop whose level only a crossed row reaches is not triggered by it |
| limit, resting | buy limit 100,020; asks 100,050, 100,030, 100,018 | no fill on rows 1 and 2; fill on row 3 at 100,020 |
| limit, marketable on arrival | buy limit 100,020; first row ask 100,010 | fill at 100,010 |
| limit, gap | buy limit 100,020 resting; Friday ask 100,050; first row after the weekend ask 99,900 | fill at 100,020 (`limit_price`); at 99,900 with `quote_price` |
| stop | buy stop 100,050; asks 100,040, 100,049, 100,050 | fill on row 3 at 100,050 |
| stop, gap | buy stop 100,050; asks 100,040, 100,200 | fill at 100,200 |
| sell stop, sell limit | mirrored on the bid | mirrored |
| stop-limit | buy stop-limit 100,050 / 100,060; asks 100,040, 100,055, 100,058 | triggered on row 2; fill on row 3 at 100,058 (first row as a limit: the quote) |
| stop loss | long from 100,000, stop loss 99,900; bids 99,950, 99,901, 99,900 | closed on row 3 at 99,900; second case bids 99,950, 99,700: closed at 99,700 |
| take profit | long, take profit 100,200; bids 100,150, 100,200 | closed at 100,200; second case bids 100,150, 100,300: closed at 100,200 (`limit_price`) |
| `sl_dist`, `tp_dist` | buy stop that fills with a gap at 100,200, `sl_dist` 300, `tp_dist` 600 | levels 99,900 and 100,800 |
| level on the entry row | the entry row itself is beyond the stop loss | not closed on that row; closed on the next eligible row that still triggers |
| several triggers on one row | a position's stop loss and two entry orders trigger on one row | exit first, then the entries by order id; `order_events.seq` shows this order |
| expiry | order expires at T; a row at T would trigger it | `expired`, not filled |
| latency | latency 1,000 ms; order by timer at T; rows at T + 500 and T + 1,500 | fill at T + 1,500, wait 500 ms; a cancel sent at t for an order that fills at t + 500: `too_late` |
| weekend | a market order sent on Saturday; a sell stop resting over the weekend with a gap below it | both fill on the first eligible row on Sunday; the market order has the flag `ENTRY_LATE`; the stop fills at the quote |
| one night | fills Tuesday 2024-01-09 12:00 and Wednesday 2024-01-10 12:00 UTC | 1 rollover, 1 night; long swap +3 points = +0.3 bp, +3.0 money; short −14 points = −1.4 bp |
| triple night | fills Wednesday 2024-01-10 12:00 and Thursday 2024-01-11 12:00 | 1 rollover, 3 nights; long +0.9 bp; short −4.2 bp |
| weekend night | fills Friday 2024-01-12 12:00 and Monday 2024-01-15 12:00 | 1 rollover (Friday 22:00), 1 night |
| full week, all costs | fills Monday 2024-01-08 12:00 and Monday 2024-01-15 12:00, the quotes of the first case, `c` = 0.35 | 5 rollovers, 7 nights; long: swap +2.1 bp, commission 0.7 bp, net +11.4 bp, `pnl_net` +114.0 (fee 3.5 per side); short: swap −9.8 bp, net −22.7 bp, `pnl_net` −227.0 |
| daylight saving, March | 2024-03-07 (Thursday): fills 20:30 and 21:30 UTC → 0 nights; 21:30 and 22:30 → 1 night. 2024-03-11 (Monday): 20:30 and 21:30 → 1 night; 21:30 and 22:30 → 0 | as stated |
| daylight saving, November | 2024-11-01 (Friday): fills 20:30 and 21:30 → 1 night. 2024-11-04 (Monday): 20:30 and 21:30 → 0; 21:30 and 22:30 → 1 | as stated |
| fill exactly at a rollover | entry fill time = R → not charged; exit fill time = R → charged | as stated |
| unknown swap | a NaN size at one rollover of an open position | `swap_known` False, `swap_bp` and `net_bp` NaN, balance unchanged that night, counter 1 |
| margin | balance 1,500, leverage 100; buy on 99,990 / 100,000; a second buy on the next row with the same quote | first: margin 1,000, equity 1,490; second: rejected `no_margin` (1,490 − 1,000 − 1,000 < 0) |
| stop-out | the same position, `stop_out` 0.5; bids 99,001 then 98,999 | equity 501: nothing; equity 499: closed at 98,999 with `stop_out`, balance 499.0 |
| bars | rows across three `15min` buckets, one empty bucket, one crossed row, one bad-price row, a row exactly on a boundary | open, high, low, close of both sides by hand; the crossed row is in the bar, the bad-price row is not; no bar for the empty bucket; the close event precedes the boundary row |
| order inside an instant | a rollover, an expiry, a bar close, a timer and a sample at one time, and a row with that time | the order of 6.3, then the row |
| equity sample | one long open, samples before and after a quote change and a rollover | balance, equity, used and free margin by hand |
| end of the run | a position and a pending order at the end; and with `close_at_end` | `open_at_end`, `working_at_end`; closed at the last eligible quote with reason `end` |
| identities | seeded random strategy on synthetic quotes | in every ledger row `price_bp = gross_bp − spread_cost_bp` and `net_bp = gross − spread + swap − commission` to 1e-9; `pnl_net = N × net_bp / 10^4` to 1e-6; final balance = initial balance + sum of `pnl_net` of the closed trades + the swap charged on the positions still open − their entry fees |
| calendar | every weekday of 2007 – 2035 | the UTC hour of `calendar` = 17:00 in `zoneinfo("America/New_York")` |
| store | synthetic CSV with every flag bit, duplicate times, dropped trailing zeros, a time going backwards | flags, counts, hour index against a brute-force count; the build stops on the backward time |

### (b) The tester reproduces a verified trade-list simulator (run in the closed repository)

The closed project has a ledger made by its verified simulator: fixed trade lists (decision time, side, planned
exit time), filled at the first eligible quote at or after each order time, on ticks and on bar opens, for several
swap tables, commissions and latencies. The check: **example 1 of section 11**, run by the tester (installed as a
wheel) on the same trade lists, the same stores and the same swap arrays (passed with `SwapTable.from_arrays`),
once per scenario and per quote source (`open_ticks` for the trades the simulator filled on ticks,
`bar_opens` for those it filled on bar opens), with `margin_check=False`, gives that ledger: fill times, the four
quotes and the two fill prices equal exactly; `rollovers`, `nights` and the nights per source equal exactly; every
bp column within 1e-9 bp; flags equal. Expected exceptions, to be listed one by one if they occur: a trade whose
two orders fall into one gap (the simulator fills both on one quote; example 1 cancels the entry). Any other
difference fails the check. The script and its report belong to the closed repository (section 19, WP8).

### (c) Independent reference implementation

A separate agent writes `reference/` **from this document only**: it does not read the Rust code or the Python
package, and imports neither. `reference_engine.py` is a plain, slow, obviously correct Python loop: one step at a
time over the rows read with `numpy.memmap` from the layout of 5.2, its own request queue, its own matching by the
tables of sections 6 – 9, its own calendar from `zoneinfo`, its own account. It offers the same `run(...)` and the
same `Context` members, so that one strategy object runs on both.

`random_strategies.py`: seeded strategies that use everything: market, limit, stop and stop-limit orders on both
sides, levels as absolute values and as distances, modify, cancel, expiry, close, timers, bar subscriptions of two
periods and tick subscription, sizes that make margin rejections and stop-outs happen, latency 0 and above 0.

`verify.py`: for N seeded windows (synthetic stores in the open repository; any real store on the user's disk with
`--store`) of bounded length (a day to a month), run each random strategy on both engines and compare. **The Rust
engine must agree with the reference on every row of `order_events` (order, time, price, quotes), of `swaps`
(every night), of `trades` and of `equity` (every sample): integers exactly, floats to the last bit** (the order of
operations is fixed in 8.2 and 9 for this purpose). The verdict is printed per window and table with the first
difference. A disagreement about the meaning of this document is reported to the lead, not settled between the
agents; the ruling is added to the document.

### (d) The engine's bars

Synthetic: the bars of the engine equal a brute-force aggregation by the reference (part of (c)), and the hand
case of (a). Real data: for a store whose vendor also publishes bars, the opens of the engine's `15min` bars equal
the vendor's opens on both sides; every bar that differs is listed with its cause (a bucket without a tick, a
period in which the vendor's ticks and bars are known to disagree). Must-explain; on the reference store this is
run in the closed repository.

### (e) Determinism

Two runs of the same configuration give byte-identical `trades`, `orders`, `order_events`, `swaps`, `equity` files
and `run.json`: in one process, in two processes, with the GIL-released path, and (phase 2) inside a sweep with
any number of workers. `timing.json` is the only file that may differ. Tested in `cargo test` (native strategy)
and in the Python self-test.

## 16. Known limits

- **Top of the book only**: the whole size is assumed available at the best price; no partial fills, no market
  impact, no queue position for limit orders (a resting limit is filled when the opposite quote reaches it).
- **No slippage model beyond latency and gaps**; no requotes, no rejections for price, no last look.
- **Limit fills are a convention** (at the level when resting, at the quote when marketable on arrival); the
  option `quote_price` shows the other convention. Neither is a measurement of a real venue.
- **Latency is one constant**; latency 0 is an idealisation.
- **Swap sizes are an input.** Where the user's table is a model, the result is a model. The rollover hour and
  the triple day of the built-in calendar are conventions of spot FX, not statements of a particular broker;
  holidays are not modelled.
- **Commission, margin factor, leverage and stop-out level are parameters**, not facts about a real account.
  Margin is fixed at the open; hedged positions are margined in full; money is not rounded.
- **Bars are built from every row with a valid price**, including crossed and locked quotes, to equal a vendor's
  bars; a bar's high or low can therefore be a price no order could be filled at.
- **Bar-open quotes** (running on a bar store) see one quote per bar: levels are examined at bar opens only.
- **No session calendar**: an order sent in a closed market waits for the next quote.
- The quotes are those of one recorded source. Another broker has other spreads and swaps.
- The tester measures what a strategy's orders would have received on recorded quotes. It says nothing about
  whether the strategy's decisions were free of hindsight.

## 17. Phases

| Phase | Content | Why here |
|---|---|---|
| **1** | one symbol on ticks; market, limit, stop orders; stop loss, take profit; modify, cancel, expiry; latency; Gross account with swap, commission, margin, optional stop-out; Python API with start, bar, timer, fill, order, end callbacks; the Rust trait and one native strategy; outputs; checks (a), (c), (e); benchmarks of the full pass | the universal tester the owner asked for |
| 1, nearly free | **stop-limit orders** (a stop that becomes a limit: a state change in `book`); **tick callbacks into Python** (one more subscription on the same event path; it is also what lets the random strategies of check (c) act on every row); **bar-open quotes** (a bar store gives the same four slices as a tick store, so the engine is unchanged; needed for the bar part of check (b)) | each is a few lines on paths that exist anyway |
| **2** | parameter sweeps (`bt.sweep`: processes for Python strategies, threads for native); trailing stop; partial close; tick history views (`ctx.ticks(n)`: read-only views of the mapped rows up to the current one); `volume_check` | sweeps need nothing new in the engine but are accepted only on an accepted engine; the trailing stop adds a per-row update to the wake-up bounds; partial close splits ledger rows; none is needed to write a first strategy |
| **3** | several symbols at once (streams merged by time, 6.1); account currency conversion (8.5); margin across symbols | they come together: conversion is a second stream; both change the account |
| **4** | netting account; bar mode with a path inside the bar; the block index of section 13; other swap types; a session and holiday calendar | each is a separate decision of the owner |

**Bar mode with a path inside the bar (phase 4), the rule fixed now.** A bar of level `ohlc` becomes four quotes:
open, then high and low in one of two orders, then close (bid and ask extremes are assumed to occur together).
Between two consecutive quotes of one bar the price is taken as continuous: a stop-type level inside the segment
fills at the level, a level beyond the bar's open fills at the open (the gap rule). The order of high and low
inside a bar is unknown, so the strategy is run twice, `intrabar = "high_first"` and `"low_first"`, and both
results are reported side by side; a trade for which one bar holds two triggers (entry and exit, or stop loss and
take profit) carries the flag `INTRABAR_AMBIGUOUS` and is counted. Nothing is invented where ticks exist.

## 18. Open points

Each with the default the developers use until the owner or the lead decides otherwise.

| # | Open point | Default |
|---|---|---|
| 1 | Names of the Python package and the crates (the project and its repository are BackTester, decided by the owner) | `backtester`, `backtester-engine`, `backtester-py`. Whether these names are free on the package registries is not checked; nothing is published to a registry until the owner says so, and a registry name may then differ from the import name |
| 2 | Licence | dual `MIT OR Apache-2.0`; the owner chooses |
| 3 | Are the generic parts of the closed simulator donated? | no; WP2 writes its own modules from this document. The stores stay compatible either way |
| 4 | Fill price of a limit-type level | at the level when resting, at the quote on the first row it is matched against; `quote_price` as an option |
| 5 | An order sent while a row is processed | first matched against the next row (never against a quote already seen) |
| 6 | Which rows enter the bars | all but bad prices (`bar_skip` = 64), so that the bars equal a vendor's |
| 7 | Bar alignment | the UTC epoch; a `1d` bar is a UTC day. Bars of a trading day (rollover to rollover) later, on request |
| 8 | Margin | fixed at the open on the entry ask; hedged positions margined in full; stop-out off by default; stop-out closes the largest loss first |
| 9 | Account currency in phase 1 | the profit currency of the symbol; no rounding of money |
| 10 | Commission base | `c` bp of the position's reference notional (size × entry ask) on each side |
| 11 | Unknown swap size (NaN) | 0 to the balance, the trade marked `swap_known = False`, counted |
| 12 | Rollover hour, triple day, holidays of the built-in calendar | 17:00 New York, Wednesday, none; other calendars through `from_arrays` |
| 13 | Latency | one constant for every request; triggers of resting orders and levels have none |
| 14 | `min_size`, `size_step` | enforced only when given in the symbol specification |
| 15 | Positions and orders at the end of the run | left open (`open_at_end`, `working_at_end`); `close_at_end` as an option |
| 16 | Float agreement in check (c) | bit-identical. If a platform's arithmetic makes this impossible for one column, the lead rules on a tolerance for that column; integers are always exact |
| 17 | Exact crate versions; Rust version; `abi3` wheels | the newest at the day of WP0, pinned by `Cargo.lock` and `rust-toolchain.toml`; no `abi3` in phase 1 (one wheel per Python version) |
| 18 | Systems in the continuous integration | Windows and Linux, Python 3.12 |
| 19 | Default sample period of the account table | `1h` |
| 20 | Per-tick callbacks into Python and stop-limit orders in phase 1 | yes (nearly free); the lead may move them to phase 2 |
| 21 | Physical cores of the benchmark machine (the sweep target assumes 12 workers) | 12 workers; the target is restated if the machine has fewer physical cores |

## 19. Development plan

### 19.1 Rules for every developer agent

- Development starts with WP0 (the repository exists and is empty). Work only in the BackTester repository; write
  only the files your package owns. Never copy code, tables, names or numbers from any closed repository into it.
- No real quotes, stores, credentials or machine paths in commits, tests, examples or documents. Tests run on
  synthetic data.
- No new dependency beyond section 14 without the lead's word.
- Everything in English. Benchmarks and tests print timings, counts and comparisons, never a statement about a
  trading result.
- Report back: files written, how each done-criterion was checked (command and output), measured timings, every
  deviation from this document and every new open point. A disagreement about the meaning of the document goes to
  the lead.

### 19.2 Contract: Rust types and signatures (frozen by WP0 in `types.rs`, `lib.rs`)

```rust
pub type Ms = i64;            // Unix epoch milliseconds, UTC
pub type Pt = i64;            // price in points (store columns are i32)
pub type OrderId = u64;       // from 1, in the order requests are sent
pub type PositionId = u64;    // from 1, in the order positions open
pub type TimerId = u64;
pub type BarSub = u32;

#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum Side { Buy, Sell }            // sign(): +1 / -1
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum OrderKind { Market, Limit, Stop, StopLimit, Close }
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum OrderStatus { Sent, Working, Filled, Cancelled, Expired, Rejected }
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum Reason { None, NoMargin, BadSize, TooLate, UnknownId }
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum ExitReason { Close, StopLoss, TakeProfit, TrailingStop, StopOut, End }
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum LimitFill { LimitPrice, QuotePrice }
#[derive(Copy, Clone, PartialEq, Eq, Debug)] pub enum Level { None, At(Pt), Dist(Pt) }

#[derive(Copy, Clone, Debug)] pub struct Quote { pub time_ms: Ms, pub bid: Pt, pub ask: Pt }
#[derive(Copy, Clone, Debug)] pub struct Bar { pub open_ms: Ms, pub period_ms: Ms, pub bid: [Pt; 4], pub ask: [Pt; 4], pub ticks: u32 } // o, h, l, c

pub struct Quotes<'a> { pub time_ms: &'a [i64], pub bid: &'a [i32], pub ask: &'a [i32], pub flags: &'a [u8] }

pub struct OrderSpec { pub kind: OrderKind, pub side: Side, pub size: f64, pub limit: Option<Pt>, pub stop: Option<Pt>,
                       pub sl: Level, pub tp: Level, pub expire_ms: Option<Ms>, pub position: Option<PositionId>, pub tag: u64 }
pub struct OrderChange { pub limit: Option<Pt>, pub stop: Option<Pt>, pub sl: Option<Level>, pub tp: Option<Level>, pub expire_ms: Option<Option<Ms>> }

pub struct SymbolSpec { pub name: String, pub precision: u32, pub margin_factor: f64, pub min_size: Option<f64>, pub size_step: Option<f64> }
pub struct AccountConfig { pub balance: f64, pub leverage: f64, pub margin_check: bool, pub stop_out: Option<f64> }
pub struct SwapSchedule { pub r_ms: Vec<Ms>, pub mult: Vec<i32>, pub long_pt: Vec<f64>, pub short_pt: Vec<f64>, pub source: Vec<u8> }
pub struct Config { pub start_ms: Ms, pub end_ms: Ms, pub latency_ms: Ms, pub commission_bp_per_side: f64, pub sample_ms: Ms,
                    pub skip: u8, pub bar_skip: u8, pub max_wait_ms: Ms, pub bar_history: usize, pub limit_fill: LimitFill,
                    pub close_at_end: bool, pub record_swaps: bool, pub symbol: SymbolSpec, pub account: AccountConfig }

#[derive(Copy, Clone, PartialEq, Eq, Debug)]
pub enum Event { Start, Bar(BarSub), Timer(TimerId), Fill(u64), Order(u64), Tick, End }   // u64 = seq in order_events

// store.rs
pub struct TickStore { /* maps */ }   pub struct BarStore { /* maps */ }
impl TickStore { pub fn open(dir: &Path) -> Result<TickStore, StoreError>;  pub fn quotes(&self) -> Quotes<'_>;
                 pub fn precision(&self) -> u32;  pub fn symbol(&self) -> &str;  pub fn manifest_sha256(&self) -> String; }
impl BarStore  { pub fn open(dir: &Path) -> Result<BarStore, StoreError>;   pub fn open_quotes(&self) -> Quotes<'_>;   // bid_o, ask_o
                 pub fn period_ms(&self) -> Ms; }
pub fn first_at_or_after(time_ms: &[i64], t: Ms) -> usize;                    // first row with time >= t; len if none

// book.rs: the tables of 7.2 as pure functions
pub fn entry_fill(kind: OrderKind, side: Side, limit: Pt, stop: Pt, first_row: bool, q: Quote, lf: LimitFill) -> Option<Pt>;
pub fn exit_fill(side: Side, close: bool, sl: Option<Pt>, tp: Option<Pt>, tp_first_row: bool, q: Quote, lf: LimitFill) -> Option<(ExitReason, Pt)>;
pub struct Bounds { pub bid_le: Pt, pub bid_ge: Pt, pub ask_le: Pt, pub ask_ge: Pt }    // a row wakes the matcher when
impl Bounds { pub fn wakes(&self, q: Quote) -> bool; }                                // bid <= bid_le || bid >= bid_ge || ...

// account.rs: the formulas of 8.2 and 9 as pure functions, evaluated exactly as written there
pub fn notional(size: f64, d: Pt, scale: f64) -> f64;                                   // size * d / scale
pub fn pnl(side: Side, size: f64, entry_px: Pt, px: Pt, scale: f64) -> f64;             // size * (s * (px - entry)) / scale
pub fn fee(size: f64, d: Pt, scale: f64, c_bp: f64) -> f64;                             // notional * (c_bp * 1e-4)
pub fn margin(size: f64, d: Pt, scale: f64, margin_factor: f64, leverage: f64) -> f64;  // notional * margin_factor / leverage
pub fn swap_amount(size: f64, mult: i32, size_pt: f64, scale: f64) -> f64;              // size * (mult * size_pt) / scale
pub struct TradeBp { pub gross: f64, pub entry_spread: f64, pub exit_spread: f64, pub spread_cost: f64, pub price: f64,
                     pub swap: f64, pub commission: f64, pub net: f64 }
pub fn trade_bp(side: Side, entry: (Pt, Pt, Pt), exit: (Pt, Pt, Pt), swap_pt: f64, c_bp: f64) -> TradeBp;   // (bid, ask, fill price)

// bars.rs
pub struct BarBuilder { /* one subscription */ }
impl BarBuilder { pub fn new(period_ms: Ms, history: usize) -> Self;  pub fn update(&mut self, t: Ms, bid: Pt, ask: Pt);
                  pub fn close_due(&self) -> Option<Ms>;  pub fn close(&mut self) -> Bar;
                  pub fn last(&self, n: usize) -> (&[Bar], &[Bar]); }                   // the two parts of the ring, oldest first

// engine.rs
impl<'a> Engine<'a> {
    pub fn new(cfg: Config, quotes: Quotes<'a>, swap: SwapSchedule) -> Result<Engine<'a>, ConfigError>;
    pub fn next_event(&mut self) -> Event;            // advances to the next subscribed event; after End: End
    pub fn subscribe_bars(&mut self, period_ms: Ms) -> Result<BarSub, CmdError>;
    pub fn subscribe_ticks(&mut self, on: bool);      pub fn subscribe_orders(&mut self, on: bool);
    pub fn timer_at(&mut self, time_ms: Ms) -> Result<TimerId, CmdError>;
    pub fn timer_every(&mut self, period_ms: Ms, offset_ms: Ms) -> Result<TimerId, CmdError>;
    pub fn cancel_timer(&mut self, id: TimerId);
    pub fn send(&mut self, o: &OrderSpec) -> Result<OrderId, CmdError>;
    pub fn modify(&mut self, id: OrderId, c: &OrderChange) -> Result<(), CmdError>;
    pub fn modify_position(&mut self, id: PositionId, sl: Option<Level>, tp: Option<Level>) -> Result<(), CmdError>;
    pub fn cancel(&mut self, id: OrderId) -> Result<(), CmdError>;
    pub fn close(&mut self, id: PositionId) -> Result<OrderId, CmdError>;
    pub fn stop(&mut self);
    pub fn now(&self) -> Ms;                          pub fn quote(&self) -> Option<Quote>;      pub fn row(&self) -> usize;
    pub fn bar(&self, sub: BarSub) -> &Bar;           pub fn bars(&self, sub: BarSub, n: usize) -> (&[Bar], &[Bar]);
    pub fn fill(&self, seq: u64) -> &Fill;            pub fn order_event(&self, seq: u64) -> &OrderEvent;
    pub fn order(&self, id: OrderId) -> Option<&Order>;       pub fn position(&self, id: PositionId) -> Option<&Position>;
    pub fn orders(&self) -> &[Order];                 pub fn positions(&self) -> &[Position];    // open ones, ascending id
    pub fn balance(&self) -> f64;  pub fn equity(&self) -> f64;  pub fn used_margin(&self) -> f64;  pub fn free_margin(&self) -> f64;
    pub fn swap_size(&self, side: Side) -> f64;       pub fn state_version(&self) -> u64;
    pub fn into_output(self) -> Output;               // output.rs: tables as named typed columns, and the counters
}
```

`Order`, `Position`, `Fill`, `OrderEvent` are plain structs whose fields are the columns of the `orders`,
`trades` and `order_events` tables of section 10; WP0 writes them out in `types.rs` from that section.

### 19.3 Contract: the compiled module `backtester._engine` (`_engine.pyi`)

```python
class Core:
    def __init__(self, config_json: str, store_dir: str, source: str,          # source: "ticks" | "bar_opens"
                 r_ms, mult, long_pt, short_pt, source_codes) -> None: ...      # buffers: int64, int32, float64, float64, uint8
    def next_event(self) -> int: ...          # code | (arg << 8); codes: 0 start 1 bar 2 timer 3 fill 4 order 5 tick 6 end
    def subscribe_bars(self, period_ms: int) -> int: ...
    def subscribe_ticks(self, on: bool) -> None: ...
    def subscribe_orders(self, on: bool) -> None: ...
    def timer_at(self, time_ms: int) -> int: ...
    def timer_every(self, period_ms: int, offset_ms: int) -> int: ...
    def cancel_timer(self, timer_id: int) -> None: ...
    def send(self, kind: int, side: int, size: float, limit: int | None, stop: int | None, sl: int | None, tp: int | None,
             sl_dist: int | None, tp_dist: int | None, expire_ms: int | None, position: int | None, tag: int) -> int: ...
    def modify(self, order_id: int, limit=None, stop=None, sl=None, tp=None, expire_ms=None) -> None: ...
    def modify_position(self, position_id: int, sl=None, tp=None) -> None: ...
    def cancel(self, order_id: int) -> None: ...
    def close(self, position_id: int) -> int: ...
    def stop(self) -> None: ...
    def now(self) -> int: ...
    def quote(self) -> tuple[int, int, int] | None: ...            # time_ms, bid, ask
    def row(self) -> int: ...
    def bar(self, sub: int) -> tuple: ...                          # open_ms, period_ms, 4 bid, 4 ask, ticks
    def bars(self, sub: int, n: int) -> bytes: ...                 # n records of 10 little-endian int64 (as bar(), ticks last)
    def fill(self, seq: int) -> tuple: ...
    def order_event(self, seq: int) -> tuple: ...
    def orders(self) -> list[tuple]: ...
    def positions(self) -> list[tuple]: ...
    def account(self) -> tuple[float, float, float, float]: ...    # balance, equity, used margin, free margin
    def swap_size(self, side: int) -> float: ...
    def state_version(self) -> int: ...
    def tables(self) -> dict[str, dict[str, tuple[str, bytes]]]: ...   # table -> column -> (numpy dtype string, raw bytes)
    def counters(self) -> dict[str, int]: ...
def run_native(name: str, params_json: str, config_json: str, store_dir: str, source: str, r_ms, mult, long_pt, short_pt,
               source_codes) -> tuple[dict, dict]: ...             # tables, counters
def build_info() -> dict[str, str]: ...                            # version, git commit, rustc, pyo3, profile
```

Command errors raise `ValueError`; a Rust panic raises `RuntimeError`. The tuple layouts of `fill`, `order_event`,
`orders`, `positions` are the column orders of section 10.

### 19.4 Packages

| Package | Depends on | Can run in parallel with |
|---|---|---|
| WP0 repository skeleton (lead; the owner chooses the licence) | nothing: the repository exists | |
| WP1 stores in Rust | WP0 | WP2, WP3, WP4, WP6, WP7a |
| WP2 Python data layer | WP0 | WP1, WP3, WP4, WP6, WP7a |
| WP3 matching and account arithmetic | WP0 | WP1, WP2, WP4, WP6, WP7a |
| WP4 bars and scheduler | WP0 | WP1, WP2, WP3, WP6, WP7a |
| WP7a reference implementation (separate agent, from the document only) | WP0 | everything |
| WP6 Python API, written against `_engine.pyi` | WP0 (finished after WP5b) | WP1 – WP5 |
| WP5a engine | WP1, WP3, WP4 | WP2, WP6, WP7a |
| WP5b Python binding | WP5a | WP9 |
| WP9 native strategies and benchmarks | WP5a | WP5b, WP6 |
| WP7b verifier run: check (c) | WP5b, WP6, WP7a | WP8 |
| WP8 check (b), in the closed repository | WP5b, WP6, a wheel | WP7b |
| Acceptance of phase 1 (lead) | WP7b passed, checks (a), (e) passed, WP8 passed before any use in the closed repository | |

**WP0, repository skeleton (lead).** The repository exists and is empty. The owner chooses the licence (open
point 2); until he does, the skeleton is committed without a `LICENSE` file and the README says "licence to be
decided". WP0 creates exactly these files and nothing else:

| File | Content |
|---|---|
| `README.md` | the outline of 3.4 with the sections that can be written now (what it is, status, how it is verified, limits); the rest as headings |
| `LICENSE` | when the owner has chosen (for the dual default: `LICENSE-MIT` and `LICENSE-APACHE`) |
| `CHANGELOG.md` | one entry: the skeleton, with the resolved crate versions and the Rust version |
| `.gitignore` | the rules of section 14 |
| `Cargo.toml` | the workspace (`members = ["crates/engine", "crates/pyext"]`, `resolver = "2"`), the release profile of section 14 |
| `Cargo.lock` | written by the first dependency resolution (needs the network once) and committed |
| `rust-toolchain.toml` | the Rust version used for that resolution |
| `pyproject.toml` | build backend maturin; `[project]` name `backtester`, version `0.1.0.dev0`, `requires-python = ">=3.11"`, dependencies `numpy`, `pandas`; `[tool.maturin]` as in section 14 |
| `crates/engine/Cargo.toml` | package `backtester-engine`, library `backtester_engine`, binary `btbench`; dependencies `memmap2`, `serde`, `serde_json` |
| `crates/engine/src/lib.rs` | the module declarations and re-exports |
| `crates/engine/src/types.rs` | 19.2 in full, with `Order`, `Position`, `Fill`, `OrderEvent` and the error types written out from section 10 |
| `crates/engine/src/store.rs`, `sched.rs`, `bars.rs`, `book.rs`, `account.rs`, `engine.rs`, `output.rs`, `strategy.rs`, `rng.rs`, `strategies/mod.rs`, `strategies/noop.rs`, `bin/btbench.rs` | stubs: the public signatures of 19.2 with `todo!()` bodies and the module's doc comment naming the sections of this document it implements. From here on each file belongs to its package |
| `crates/engine/tests/hand_cases.rs`, `tests/determinism.rs` | empty test files with a doc comment |
| `crates/pyext/Cargo.toml` | package `backtester-py`, `crate-type = ["cdylib"]`, dependencies `pyo3` and `backtester-engine` |
| `crates/pyext/src/lib.rs` | the module `_engine` with `build_info()` only |
| `python/backtester/__init__.py` | the version and the names the package will export (imports guarded until the modules exist) |
| `python/backtester/_engine.pyi` | 19.3 in full |
| `python/backtester/__main__.py` | prints `build_info()` |
| `reference/README.md` | the rule of independence of this folder (15 (c)) |
| `examples/README.md`, `tests/data/README.md` | one paragraph each: what will be here; no real quotes |
| `docs/DESIGN.md` | this file, moved |
| `.github/workflows/ci.yml` | the workflow of 3.3; the steps whose inputs do not exist yet are present and skipped with a condition, not left out |

Done when, on a fresh clone: `cargo check --workspace` succeeds, `cargo test -p backtester-engine` runs (no tests
yet), `maturin develop --release` builds and `python -m backtester` prints the build information, and the workflow
is green. Nothing of any closed repository is in the commit.

**WP1, stores in Rust.**
- Owns: `crates/engine/src/store.rs`.
- Contract: 5.2 – 5.4; `TickStore`, `BarStore`, `Quotes`, `first_at_or_after` of 19.2. Files are opened read-only;
  a size mismatch, a wrong `kind` or `format_version` is an error with the path in it; the hour index is used when
  present, a binary search otherwise.
- Tests (in the module): a store written into a temporary folder by the test (plain `std::fs::write` of the
  columns and a manifest), opened and compared; both lookups at both ends, on duplicate times, with and without
  the hour index; refusal of a truncated file.
- Done when the tests pass and a store written by WP2's `write_store` opens (cross-test added by WP5a).

**WP2, Python data layer.**
- Owns: `python/backtester/store.py`, `barstore.py`, `calendar.py`, `swap.py`, `symbols.py`, `synthetic.py`,
  `tests/data/`.
- Contract: 5.2 – 5.8, 3.2. Only numpy, pandas and the standard library.
- Tests: `python -m backtester.store --selftest` and the same for the other modules: the store and calendar
  rows of check (a); `SwapTable` constructors on hand numbers (step function, `before_first`, round trip through
  CSV); the synthetic generator is reproducible from its seed.
- Done when the self-tests pass and a store built from the committed CSV sample has the counts written by hand
  in the test.

**WP3, matching and account arithmetic.**
- Owns: `crates/engine/src/book.rs`, `account.rs`.
- Contract: 7.2, 8.2 – 8.4, 9; the pure functions of 19.2, plus the containers of working orders and positions
  that `engine.rs` drives (their interface is agreed with WP5a through the stubs of WP0; a change goes through
  the lead).
- Tests (in the modules): every row of the table of 7.2 on both sides, first row and later rows, both
  `LimitFill` values, levels exactly at the quote and one point either side; `Bounds::wakes` against a brute-force
  check of all orders on random quotes (seeded): a row that would fill something always wakes; the money and bp
  rows of check (a).
- Done when the tests pass.

**WP4, bars and scheduler.**
- Owns: `crates/engine/src/bars.rs`, `sched.rs`, `rng.rs`.
- Contract: 6.3, 6.5, 6.6; `BarBuilder` of 19.2; the scheduler gives the time of the next scheduled instant and,
  for an instant, its items in the order of 6.3; the request queue of 6.2 (applied in send order when effective).
- Tests: the bar rows of check (a); bars against a brute-force aggregation on seeded quotes; timers in creation
  order, periodic timers, a timer set for the current instant; the request queue with latency 0 and above.
- Done when the tests pass.

**WP5a, engine.**
- Owns: `crates/engine/src/engine.rs`, `output.rs`, `strategy.rs`, `strategies/noop.rs`,
  `crates/engine/tests/hand_cases.rs`, `tests/determinism.rs`.
- Contract: section 6 as a whole (the step loop), section 10 (tables and counters), the `Engine` signatures of
  19.2, the trait of section 12.
- Tests: every case of check (a) that needs no Python, as native strategies on in-memory `Quotes`; check (e) for
  a native strategy.
- Done when the tests pass and a full pass over a synthetic store of 10 million rows meets the per-row rate of
  section 13 (or the profile is reported).

**WP5b, Python binding.**
- Owns: `crates/pyext/src/lib.rs`.
- Contract: 19.3. The GIL is released inside `next_event` and `run_native`. No logic of its own: every method is a
  call of `Engine`.
- Tests: through WP6's self-test.
- Done when `maturin develop --release` builds and `python -m backtester selftest` passes.

**WP6, Python API.**
- Owns: `python/backtester/api.py`, `config.py`, `result.py`, `stats.py`, `selftest.py`, `cli.py`,
  `__main__.py`, `__init__.py` (after WP0), `examples/`.
- Contract: sections 10 and 11; the driver loop over `Core` of 19.3. Until WP5b delivers, it is developed against
  a small fake `Core` of its own tests.
- Tests: `python -m backtester selftest`: every case of check (a) through the Python API; the three examples
  on the synthetic data set; `Result.save` byte-identical in two runs (check (e)); the statistics on a hand
  ledger.
- Done when the self-test passes with the compiled module and the three examples run.

**WP7, independent reference implementation and verifier.** A separate agent that reads only this document.
- Owns: `reference/` (all four files). Must not import `backtester` or read `crates/` and
  `python/backtester/`.
- Part a (parallel to everything): `reference_engine.py`, `random_strategies.py`, `hand_cases.py` (every case of
  check (a) run on the reference: the document checked against itself; a case the reference cannot reproduce is a
  report to the lead).
- Part b (after WP5b and WP6): `verify.py`, check (c), and the bars part of check (d).
- Done when a table of every compared window, table and column with the count of differences is delivered and
  the verdict is stated per check.

**WP8, check (b), in the closed repository** (a developer of that repository; not part of the open repository).
- Owns, there: one script and its report. Inputs: the wheel of the tester, the closed simulator's trade lists,
  stores, swap tables and stored ledger.
- Contract: 15 (b). The script joins the tester's ledger to the trade list by `tag`.
- Done when the comparison table (per scenario, source and column: rows compared, differences, largest float
  difference) is delivered with the list of exceptions.

**WP9, native strategies and benchmarks.**
- Owns: `crates/engine/src/strategies/` (all but `noop.rs`), `src/bin/btbench.rs`, `python/backtester/bench.py`.
- Contract: sections 12 and 13: `ReplayTradeList` as a native strategy (the same outputs as example 1, compared
  byte for byte), the seeded benchmark strategies, the measurements of the table of section 13.
- Done when the timings are reported against the targets, with the profile where a target is missed.
