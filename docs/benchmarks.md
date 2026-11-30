# Benchmark results and methods

## Benchmarks

**Original agent-loop comparison:** every tool was measured **sequentially** -
one tool at a time, one page open at a time - against the same Chrome 147 binary
and the same local page (a 30-row table with 60 links). Nothing runs in parallel,
so the numbers are not distorted by machine load. 30 iterations per tool, 0
failures, 0 leaked browser processes. Token estimate: 1 token = 4 characters.

The comparison below is an earlier baseline, not a matched v1.5.0 release
comparison. The v1.4.0 measurements and v1.5.0 development soaks later in this
section use separate runs and should not be read as proof of a p95 change
between those versions.

### Agent loop (the real workload: one browser, N pages)

| | min | median | p95 | max | agent payload |
|---|---|---|---|---|---|
| **flashbrowse** | **490 ms** | **524 ms** | **568 ms** | 1579 ms | **1215 tokens** |
| Puppeteer | 538 ms | 564 ms | 666 ms | 731 ms | 21817 tokens |
| Playwright | 541 ms | 579 ms | 786 ms | 843 ms | 8589 tokens |

**flashbrowse is 1.08x faster than Puppeteer, 1.10x faster than Playwright,
and uses 18.0x / 7.1x fewer tokens.** (The single 1579 ms outlier is the very
first open of a session, which spawns Chromium.)

> The payload grew from an earlier 813 tokens to 1215 because the compressor
> stopped **dropping table cells**. The old number was smaller because the
> table content was missing, not because it was compressed better.

### Cold open (a fresh browser per page)

| | min | median | p95 | tokens |
|---|---|---|---|---|
| flashbrowse | 1066 ms | 2066 ms | 2490 ms | 1215 |
| Puppeteer | 827 ms | 896 ms | 1008 ms | 21555 |
| Playwright | 884 ms | 1059 ms | 1291 ms | 8589 |

Cold open is a browser-startup benchmark more than a page benchmark: everyone
pays the Chrome spawn, and flashbrowse additionally waits for the page to be
*complete* (see below). The agent loop is where flashbrowse is designed to win.

### Real sites (tokens, observed)

| URL | flashbrowse | Puppeteer | Playwright | raw HTML |
|---|---|---|---|---|
| example.com | **272 t** | 1358 t | 814 t | 145 t |
| news.ycombinator.com | **2143 t** | 47 930 t | 19 269 t | 8620 t |
| github.com | **1719 t** | 40 137 t | 17 102 t | 131 319 t |

> The Puppeteer and Playwright columns are much larger than in earlier
> revisions of this table because they are measured with
> `interestingOnly: false` - the full accessibility tree, which is what an
> agent actually has to sift through. The flashbrowse column is the
> compressed action tree, which is what flashbrowse returns.

### Stress suite (`cargo test --workspace`)

| Test | Result |
|---|---|
| 50k-node synthetic AXTree | **98.8%** reduction (34.4 MB -> 408 KB) |
| 20x sequential `open` | avg **234 ms**, p95 283 ms |
| 100x action storm | avg **286 ms**, p95 347 ms, zero stale IDs |
| 5x parallel sessions | 1.94 s total |
| MCP x50 tool calls | 11.5 s (~4.3/s serial) |
| Truncation guard | 20 opens each of a hydration page and three fixtures, exact tree equality on every repeat |

### Soak / load test

`scripts/soak.mjs` drives a long-running MCP session the way an agent would
(open -> act -> scroll -> markdown -> screenshot) and watches for the failure
modes that only show up after hours: memory growth, latency drift, error
creep, and leaked browsers.

```sh
cargo build --release
node scripts/soak.mjs --minutes 30 \
  --url http://localhost:8099/ --url https://example.com \
  --interval 300 --out soak-report.json
```

The 30-minute run is the local release soak. Keep the machine idle for a
representative latency comparison. It is **strictly sequential** (one tool call
at a time) so it measures flashbrowse, not machine contention. The report
contains throughput, per-tool latency percentiles, first-tenth vs last-tenth
drift, RSS of the flashbrowse process and of the browser, the orphan-browser
count, and the error list.
CI runs a 5-minute version of the same harness on every push.

Observed 90-minute mixed soak (`5,401 s`, 7 local + public URLs):
- **Throughput:** 3,366 iterations, 13,152 tool calls (`2.435/s`), **0 errors** (`0.00%`)
- **Latency & drift:** `p50 = 255 ms`, `p95 = 1,288 ms`, `drift_ratio = 0.985` (first-tenth `259 ms` -> last-tenth `255 ms`)
- **Memory & cleanup:** `leak_gate.ok = true` (post-warmup `119,804 kB` -> `116,340 kB`, ratio `0.971`), **0** leaked Chrome processes at exit

Observed v1.3.0 settle improvements (matched Chrome 147, sequential warm opens):
- **Complex & nested pages (p95):** `a11y.html` `1,370 ms -> 445 ms` (-67.5%), `forms.html` `1,365 ms -> 454 ms` (-66.7%), `nested-depth.html` `15,194 ms -> 1,364 ms` (-91.0%)
- **Simple pages (p50 / p95):** `table.html` `499 / 551 ms -> 502 / 526 ms` (p95 -25 ms), synthetic table `506 / 564 ms -> 507 / 522 ms` (p95 -42 ms)
- **v1.3.0 release-gate 5-minute soak:** 451 tool calls (`148` iterations), **0 errors** (`0.00%`), `p50 = 257 ms`, `drift_ratio = 1.004`, steady-state RSS `+242 kB`, **0** leaked Chrome processes at exit

Observed v1.4.0 transport and action improvements (sequential 15-iteration release benchmark):
- **Cold open (`p50 / p95`):** `1,183.7 / 1,285.7 ms -> 835.2 / 908.0 ms` (p95 -29.4%)
- **Warm open (`p50 / p95`):** `455.8 / 522.8 ms -> 427.2 / 435.2 ms` (p95 -16.8%)
- **Warm action (`p50 / p95`):** `414.0 / 445.2 ms -> 60.7 / 63.3 ms` (p95 -85.8%)
- **v1.4.0 release-gate 5-minute soak:** 512 tool calls (`168` iterations), **0 errors** (`0.00%`), `p50 = 33 ms`, `p95 = 1,395 ms`, `drift_ratio = 1.065`, steady-state RSS `+200 kB`, **0** leaked Chrome processes at exit
- **v1.5.0 development 5-minute mixed-page soak** ([report](../eval/results/soak-v1.5.0-panic-hardening-smoke.json)): 863 calls across a local fixture and `example.com`, **0 errors**, `p50 = 39 ms`, `p95 = 1,356 ms`, `max = 1,436 ms`, `drift_ratio = 0.975`, leak gate passed (ratio `1.009`), and **0** Chrome processes remained at exit.
- **v1.5.0 development 5-minute all-tool soak** (`--suite v15`, all 18 tools, [report](../eval/results/soak-v1.5.0-panic-hardening-v15.json)): 923 calls on a local fixture, **0 errors**, `p50 = 32 ms`, `p95 = 1,344 ms`, `max = 1,640 ms`, `drift_ratio = 0.939`, leak gate passed (ratio `1.005`), and **0** Chrome processes remained at exit.
- **v1.5.0 development 45-minute mixed-page soak** ([report](../eval/results/soak-v1.5.0-panic-hardening-heavy.json)): 7,522 calls across a local fixture and `example.com`, **0 errors**, `p50 = 40 ms`, `p95 = 1,358 ms`, `max = 2,267 ms`, `drift_ratio = 1.077`, leak gate passed (ratio `0.991`), and **0** Chrome processes remained at exit.
- **Initial v1.5.0 build, 5-minute all-tool smoke** ([report](../eval/results/soak-v1.5.0-final-smoke.json)): 923 calls, **0 errors**, `p50 = 32 ms`, `p95 = 1,345 ms`, `max = 1,715 ms`, `drift_ratio = 0.97`, flashbrowse RSS growth `+148 kB`, and **0** Chrome processes at exit.

Historical v1.6.0 render-fidelity measurements (run notes identify Chrome 147,
a local fixture and `example.com`). The reports named `final` are records
associated with the published v1.6.0 build that was later withdrawn;
`pre-fontfix` names earlier measurements from before font recovery. The soak
reports do not include a source revision, binary checksum, host identity, or
browser version, so those names cannot independently prove which exact
executable produced each result. These are historical observations, not release
evidence for the corrected source.

- **Withdrawn-build 60-minute soak** ([report](../eval/results/soak-v1.6.0-final-60min.json)): 10,131 calls (`2,854` iterations, `2.813 calls/s`), **0 errors** (`0.00%`), `p50 = 42 ms`, `p95 = 1,362 ms`, `max = 2,279 ms`, `drift_ratio = 1.049` (first-tenth `41 ms` -> last-tenth `43 ms`), leak gate passed (steady-state `15,096 kB` -> `15,164 kB`, ratio `1.005`, trend `+108 kB/h`, `r2 = 0.047` over an `885 s` window, projected `15,272 kB` against a `22,644 kB` limit), and **0** Chrome processes at exit. Post-warmup RSS stayed inside a `912 kB` band (`14,948` to `15,860 kB`); total growth (`+68 kB`) is an order of magnitude inside that jitter, so the fit is noise rather than accumulation.
- **Withdrawn-build 10-minute soak** ([report](../eval/results/soak-v1.6.0-final-10min.json)): 1,753 calls (`494` iterations, `2.914 calls/s`), **0 errors** (`0.00%`), `p50 = 39 ms`, `p95 = 1,351 ms`, `max = 1,418 ms`, `drift_ratio = 0.975`, leak gate passed (steady-state `15,400 kB` -> `15,508 kB`, ratio `1.007`, trend `+1,165 kB/h`). The trend estimate is unreliable at this duration: the fit window is only `135 s`, so it can capture run-to-run RSS noise. The ratio gate is the meaningful signal here.
- **Earlier build, 30-minute soak** ([report](../eval/results/soak-v1.6.0-pre-fontfix-30min.json)): 5,197 calls (`1,464` iterations, `2.885 calls/s`), **0 errors** (`0.00%`), `p50 = 39 ms`, `p95 = 1,352 ms`, `max = 1,450 ms`, `drift_ratio = 0.951` (first-tenth `41 ms` -> last-tenth `39 ms`), leak gate passed (steady-state `15,460 kB` -> `15,200 kB`, ratio `0.983`, trend `-455 kB/h`), and **0** Chrome processes at exit.
- **Earlier build, 5-minute smoke** ([report](../eval/results/soak-v1.6.0-pre-fontfix-smoke.json)): 866 calls (`244` iterations), **0 errors** (`0.00%`), `p50 = 39 ms`, `p95 = 1,351 ms`, `max = 1,430 ms`, `drift_ratio = 1.000`, leak gate passed, and **0** Chrome processes at exit.
- **Earlier build, 60-minute soak** ([report](../eval/results/soak-v1.6.0-pre-fontfix-60min.json)): 10,500 calls (`2,958` iterations, `2.916 calls/s`), **0 errors** (`0.00%`), `p50 = 39 ms`, `p95 = 1,351 ms`, `max = 1,438 ms`, `drift_ratio = 1.000`, leak gate passed (steady-state `15,384 kB` -> `15,428 kB`, ratio `1.003`, trend `+131 kB/h`, `r2 = 0.104`), and **0** Chrome processes at exit.

Why the historical soak trend is quoted from the 60-minute runs: the 10-minute
report fits its slope over a `135 s` window, while the 60-minute report uses an
`885 s` window. The longer window is the more useful estimate; the two 60-minute
reports have different observed source snapshots by filename and agree within
`23 kB/h`, below the `1.5x` projection threshold. The report data do not prove
their executable identities.
- **Warm open, matched pages** ([report](../eval/results/settle-v1.6.0.json)): 15 fixtures x 30 opens (`450` opens, `379 s`), **0 errors**, overall `p50 = 487 ms`, **no unstable pages**, and `distinct_hashes = 1` on every page (byte-identical trees across all 30 opens). Its source-tree hash differs from the current checkout, so it is historical evidence only.
- **Fidelity, local fixture and `example.com`** ([report](../eval/results/fidelity-v1.6.0.json)): **0** missing visible text on both pages, tree reduction `93.2%` (75.3 KB -> 5.1 KB, 35 static-text nodes) and `90.4%` (11.5 KB -> 1.1 KB).

Run notes for the soaks, warm-open run, and fidelity check describe a desktop
session with background services active, unlike the earlier sequential
benchmark. They describe load as quiet at the start, but the machine was not
dedicated. The JSON reports do not preserve host or load metadata, so treat
their latency numbers as indicative rather than matched to the idle-machine
baseline.

### Corrected-source local verification

The strict workspace test run on 2026-11-29 passed with `256` tests, `0`
failures, and `1` intentionally ignored CDP documentation example. The v1.6.1
fixes add `18` tests, for `274` total: the `select` tests assert the option's
value instead of trusting a success code, the compressor tests lock that a
duplicate `nodeId` on layout noise no longer drops every action ID, and a CLI
test locks that `dump --format axtree` is flat and `axtree-nested` is indented.
The bug shipped because `select` had no test at all: its two defects made the
action fail with `-32602 Invalid parameters` on every page, which any test would
have caught. It used managed Chrome on Linux, with no environment skip lines.
Formatting and Clippy also passed on the corrected source. Native macOS and
Windows CI were not run; this local result does not establish those platform
results.

The corrected-source Linux reliability soak ([report](../eval/results/soak-v1.6.0-corrected-30min.json)) ran for `1,810 s` and completed `200` iterations with `5,249` calls, **0 errors**, `p50 = 35 ms`, `p95 = 1,387 ms`, `max = 5,337 ms`, and `drift_ratio = 0.971`. The flashbrowse steady-state RSS check passed at `9,952` to `9,944 kB`. The run took place on a loaded desktop, so its latency is not an idle-machine benchmark. Run notes identify Manjaro `7.3.4-3-MANJARO`, an i7-7700K with 8 CPUs and 31 GiB RAM, and Chrome for Testing `158.0.8127.36`; load varied and was often high. The executable SHA-256 was `fdef5c986c9ed4722eecd86b84b85d5cd2166f253dc4fb7f1a2222be711443f2`.

It used the `v15` suite, which serves an internal localhost fixture and ignores
the report's default URL list; the report `urls` field records those defaults,
not the pages used. The suite calls all 18 browser tools and requests a PDF
every 20 iterations, but does not validate the PDF bytes. The report's
`chrome_processes_end = 1` value matched launcher shell arguments; an
independent process scan and post-soak `flashbrowse doctor` both found zero
browser processes.

### What is blocked, and why

Measured byte shares of a real page load (Chrome `Network.loadingFinished`):

| resource | share | blocked? | why |
|---|---|---|---|
| JS | 9-55% | **no** | it hydrates the page we read - blocking it breaks everything |
| images | 17-42% | **yes** | useless to an LLM agent, and the AX tree keeps the `alt` text either way |
| fonts | 2-12% | **yes** | no rendering for us |
| trackers | ~5% | **yes** | noise + latency |
| CSS | **1-3%** (18% on HN) | **no** | see below |

**`full-render` policy:** tracker URLs stay blocked; images and fonts load
for faithful screenshots while the compressed AX tree stays the same size as
agent-default.

**Why CSS is not blocked:** `display:none` / `visibility:hidden` elements are
excluded from the accessibility tree *because of CSS*. Measured on a local page:
with CSS blocked, `SECRET HIDDEN CONTENT` (a `display:none` div) appears in the
tree - content the user cannot see would be exposed to the agent, and the agent
could click invisible elements. For 1-3% of bytes that is a bad trade.

**Why images are blocked:** a blocked image still exposes its `alt` text as the
accessible name (verified against Chromium 147), so the AX tree is unchanged -
the page is just 20-40% lighter. `browser_screenshot` lifts the block for the
capture so pixels are still real.

### Why flashbrowse is faster (and still complete)

Playwright/Puppeteer snapshot after `domcontentloaded` + 500 ms. That is fast
because it can catch a half-rendered page - measured on Hacker News, a
`domcontentloaded` snapshot yields **65 tokens instead of 1770**.

flashbrowse waits for a stable accessibility tree before returning it:

1. cheap poll (one `Runtime.evaluate`) every 100 ms - `readyState`, DOM size,
   `innerText` length;
2. the DOM must be quiet (250 ms for a provably static page or a large tree,
   600 ms after observed changes, and 1200 ms for a small page that may still
   hydrate);
3. the browser must report `readyState == "complete"` or the network must be
   idle;
4. the AX tree must not be obviously empty while the DOM has content
   (Chromium fills the AX tree ~400 ms after the DOM is final);
5. the AX content fingerprint must match the previous sample.

The settle loop allows up to 15 seconds. If it cannot verify a stable,
non-empty tree by then, `browser_open` returns an error and invalidates stale
action IDs instead of returning its latest partial snapshot. The repeatability
test checks exact tree equality across 20 opens of a hydration page and three
fixtures. That result applies to those test pages, not to every dynamic site.

### What is measured vs not measured

Fidelity and pilot task checks live in [`EVAL.md`](../EVAL.md) (dev-only harness
under [`eval/`](../eval/)):
- **Fidelity oracle:** the current test corpus contains 14 local fixture pages.
  A 17-URL development sweep (14 fixtures and 3 public pages) reported 0 failed
  pages and 0 missing strings, with 90.1% to 98.5% byte reduction versus raw
  AXTree JSON ([report](../eval/results/fidelity-v1.5.0-panic-hardening.json)).
- **Pilot task eval (10 tasks):** 8/10 read-only oracle pass; 8/10 LLM pilot
  pass with nested/full observation arms (`nvidia/nemotron-3.5-super-vl:free`)
  vs 5/10 flat.

There is no WebArena, Mind2Web or WebVoyager run in this repo yet, so broad
external benchmark claims are not made.

Known limits of the text tree:

- **Nesting is approximate.** Output is indented by semantic depth up to 128
  levels. This suggests containment, but does not provide exact DOM ancestry
  or geometry.
- **No geometry.** No bounding boxes or coordinates. `browser_screenshot`
  returns pixels on the same session, but no set-of-marks overlay, so a vision
  model can look and still has to act through the text tree's IDs.
- **Spatial and visual tasks are out of scope** for the text tree: canvas,
  charts, color, drag distance, map clicks.
- **Truncation.** Names longer than 120 characters and extras longer than 80
  are elided with an ellipsis.
- **Repeated identical text may appear once** because layout containers are
  folded. The text survives; the count of duplicates does not.
- **Images without alt text contribute nothing**, because they have no
  accessible name.

Task-level numbers (when they exist) live in [`EVAL.md`](../EVAL.md). The
dev-only harness is under [`eval/`](../eval/).

`dump --format raw` prints the uncompressed CDP AX tree, which is the ground
truth the compressor is measured against.

`dump --format fidelity` prints the raw AX nodes and rendered tree from the
same accepted open. It supports fidelity diagnostics on pages whose text can
change between navigations.

### Where the rivals still win

- Cross-browser (Firefox/WebKit), trace viewer, visual regression tooling.
- Pixel-perfect rendering, WebGL, extensions - flashbrowse is an agent layer
  on top of Chrome, not a replacement for it.
- A one-off snapshot where a partially rendered page is acceptable.
