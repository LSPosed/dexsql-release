# Douyin 40.7.0 session replay

[QQ benchmark](../README.md) · [Harness](harness/) · [Measurements](data/) · [Chart script](render_chart.py)

**January 1, 2027.** We replayed 17 goals from a real DexSQL MCP session on the same Douyin APK as the [October 2026 run](https://github.com/LSPosed/dexsql-release/blob/de84cc5d9f92c57467c35c89e30304562d920318/benchmarks/agent-audit/README.md). All tools shown below ran on the same Windows laptop. The [archived measurements](data/2026-10/) are from the earlier Apple M3 Pro run.

## Ten shared goals

![First-pass times and evidence counts for ten goals, with a log time axis.](charts/total.svg)

Each tool opens or prepares the APK once if its interface requires it. Then we measure the first attempt at each goal. The score counts goals where all expected strings appear in the output. Different wording in Java and smali can change the score even when the output expresses the same operation.

| Tool | Interface | Start and prepare | Queries | External calls | Total | Token hits |
|---|---|---:|---:|---:|---:|---:|
| DexSQL 0.2.0 pre | MCP session | 0.014 s | 0.398 s | — | **0.411 s** | 9/10 |
| rust_ASC 0.1.2-post1 | CLI process per step | — | 2.716 s | — | **2.716 s** | 8/10 |
| Python ASC 0.1.2.post6 | CLI process per step | — | 16.964 s | — | **16.964 s** | 8/10 |
| DexDec 1.0.2 | MCP session | 9.820 s | 34.067 s | — | **43.887 s** | 8/10 |
| RDX 1.2.0 | headless MCP | 70.347 s | 63.525 s | — | **133.873 s** | 9/10 |
| JADX 1.5.7 API | Resident JVM | 133.920 s | 14.237 s | — | **148.157 s** | 9/10 |
| ddc 0.1.35 | MCP | 0.441 s | 210.429 s | — | **210.870 s** | 8/10 |
| garlic 1.8 | MCP + prepared DuckDB | 992.865 s | 2.509 s | 33.673 s | **1,029.047 s** | 9/10 |

DexSQL and rust_ASC use the ten common goals from their first pass over the original session. Other tools run only these ten goals. Earlier goals can affect later ones. Each tool uses its own interface and may need a different number of calls. Totals use unrounded measurements. DexSQL's total uses the measured first-pass query times plus the median MCP initialization and open times. This differs from timing an entire fresh session in a single run.

[JADX-MCP 6.5.0](https://github.com/zinja-coder/jadx-ai-mcp/releases/tag/v6.5.0) loaded the APK with a 10 GiB heap, but a tool call exceeded the 60 s limit. The run stopped before completing all ten goals. It has no total or token score in the chart. The [QQ report](../README.md) describes the GUI and plugin configuration.

### Missing tokens

- **DexSQL** missed `lmhttp_tls_setup` (`return true`).
- **rust_ASC** and **Python ASC** both missed `ttdownloader_provider_db` (`SQLiteDatabase`), `lmhttp_tls_setup` (`return true`).
- **DexDec** missed `ttdownloader_provider_db` (`downloadUrl TEXT`), `luckycat_ssl_error_handling` (`LuckyCatAuthBridge`).
- **ddc** missed `ttdownloader_provider_db` (`downloadUrl TEXT`, `SQLiteDatabase`), `luckycat_ssl_error_handling` (`LuckyCatAuthBridge`).
- **RDX** missed `manifest_exported_components` (`TTDownloaderProvider`, `MicroGameContentProvider`, `DataUnionActivity`).
- **JADX API** missed `cjpay_webview_config` (`JS2NativeBridge`).
- **garlic** missed `ttdownloader_provider_db` (`downloadUrl TEXT`).

DexSQL returns smali. A literal Java phrase such as `return true` need not appear in smali. All tools use the same token checks. A token match alone does not establish that an analysis is correct. Both ASC CLIs returned empty output on the first step of `luckycat_ssl_error_handling`. The other two steps supplied the expected tokens.

## Seventeen goals in one session

![Observed session totals, goal times and cumulative first pass.](charts/session.svg)

| Measurement | DexSQL 0.2.0 pre-release | rust_ASC 0.1.2-post1 |
|---|---:|---:|
| **Complete session**, median of seven new runs | **484.8 ms** | **4,629.0 ms** |
| First pass per goal, geometric mean | 22.3 ms | 255.4 ms |
| Repeated goal, geometric mean | 3.0 ms | 292.1 ms |
| Process startup | 10.7 ms once | ~10.4 ms per step |
| Open APK | 2.8 ms once | Each command reads the APK |

The full session uses one fresh DexSQL MCP process and 47 tool calls, or 47 fresh rust_ASC CLI processes. The harness alternates which tool goes first. DexSQL spent a median of 451.8 ms on the goals themselves. The first pass includes work deferred until a query runs, so adding the repeated-query medians to the open time would understate the full session cost.

The separate first pass captures output for validation. DexSQL goal times start after opening the APK. The cumulative chart adds the median initialization and opening costs once. CLI startup is estimated from the median of 30 `--help` invocations. Session totals use observed wall time without that subtraction.

### Per goal

![Median times by goal. DexSQL shows startup separately.](charts/goals.svg)

The table shows seven timed repeats in seeded random order, after the validation pass. DexSQL keeps its dataset open. rust_ASC runs a new command for each step, including process start and APK reads. The CLI is one of rust_ASC's supported interfaces. Its MCP interface was not timed.

| Goal | DexSQL calls | rust_ASC processes | DexSQL ms | rust_ASC ms |
|---|---:|---:|---:|---:|
| `manifest_exported_components` | 1 | 1 | 15.6 | 168.7 |
| `ttdownloader_provider_db` | 2 | 2 | 3.1 | 229.8 |
| `microgame_fileprovider_io` | 4 | 2 | 4.6 | 211.1 |
| `gameres_uri_permissions` | 3 | 2 | 4.3 | 217.8 |
| `secshare_provider_paths` | 3 | 4 | 2.9 | 363.2 |
| `appwidget_install_state` | 2 | 2 | 1.1 | 284.3 |
| `honor_feedback_file_write` | 2 | 2 | 1.6 | 229.6 |
| `data_union_prefs_read` | 2 | 2 | 1.6 | 373.4 |
| `aic_gzip_decode_limits` | 3 | 3 | 2.8 | 309.7 |
| `widget_confirm_action` | 4 | 3 | 3.8 | 303.1 |
| `redbadge_update_path` | 3 | 3 | 2.6 | 309.0 |
| `crossover_token_handling` | 3 | 4 | 4.0 | 385.6 |
| `account_sync_adapter` | 3 | 3 | 1.8 | 330.0 |
| `luckycat_ssl_error_handling` | 3 | 3 | 2.7 | 309.9 |
| `lmhttp_tls_setup` | 5 | 5 | 3.9 | 409.3 |
| `cjpay_webview_config` | 3 | 3 | 2.7 | 293.1 |
| `dynamic_loading_census` | 1 | 3 | 2.3 | 380.0 |

## Setup

- Windows 11 Home 10.0.26300, Ryzen 7 7840H (8 cores / 16 threads), 32 GiB RAM and CPython 3.12.0. The OS file cache was retained.
- [Douyin 40.7.0](https://www.wandoujia.com/apps/7461948/history_v400701), version code 400701, 359,908,938 bytes. SHA-256 `99c4a66daa3d7cb8d1ca3caa47e7f9b46dcde5825d0d2f694bb479a249bd2a2a`. We counted 55 top-level `classes*.dex` files and 551,080 class definitions from their DEX headers. The rust_ASC inventory also returned 551,080 entries. This count excludes nested archives.
- [DexSQL 0.2.0 pre-release](https://github.com/LSPosed/dexsql-release/releases/tag/v0.2.0), December 30 Windows x64 binary, SHA-256 `6325cfb0ab5eb4d4055a4910c659e5f0f6905ee8fac3d5ac534d469546564126`. MCP over stdio with compact responses. The thread sweep selected 16 using open time plus the first provider lookup. The candidates were automatic, 1, 2, 4, 8, 12 and 16 threads.
- [rust_ASC 0.1.2-post1](https://github.com/MG1937/rust_ASC/releases/tag/v0.1.2-post1), official Windows x64 binary, SHA-256 `3fe246491b08dc7e6335ef188090a8b1a3347ad0588c1e28c5d7db09676c3268`. The CLI uses 16 threads. We timed three `findrefs --thread N <apk> string ttdownloaderClickId` calls per candidate (1, 2, 4, 8, 12, 16), then chose the lowest median. This release uses `getmanifest`, `listclass` and `--thread`. Short class filters use `--fuzzy-class`.
- The rust_ASC class inventory remains outside the common suite. Raw output stays local. Published measurements contain timing samples, command descriptions and token checks.
- [DexDec 1.0.2](https://github.com/asLody/dexdec/releases/tag/v1.0.2) uses one MCP project for resource reads, symbol lookup and class decompilation. [ddc 0.1.35](https://github.com/ejfkdev/ddc/releases/tag/v0.1.35) uses one MCP session with manifest, reference and class requests.
- [RDX 1.2.0](https://github.com/Ch0pin/rdx/releases/tag/v1.2.0) uses the official Windows x86-64 release, SHA-256 `02aaacd45b9cae8923145ab04ca2025ded3c3578fb51d67436c9cfd9ee715976` for `rdx.exe`. We opened a headless MCP project with the large profile and timed loading until the project reported ready. Searches collect the first result page and class reads follow all pages. The manifest call returned `Invalid XML typed value`. The elapsed time includes this failed attempt.
- [JADX 1.5.7 API](https://github.com/skylot/jadx/releases/tag/v1.5.7) completed all ten goals after we raised the heap from 6 GiB to 8.5 GiB. We used Java 25, compact object headers, Parallel GC, a 512 MiB young generation and 12 workers. The API returned 551,220 entries from `getClassesWithInners()`. The APK size figure above uses only top-level DEX class definitions. The 27 requests include one manifest read, metadata and string searches, and source reads for the selected classes.
- [Python ASC 0.1.2.post6](https://pypi.org/project/droidasc/0.1.2.post6/) replays the same 28 CLI steps as rust_ASC across the ten common goals. Both use 16 workers where supported. Python interpreter startup, process creation and APK reads are included.
- [garlic 1.8](https://github.com/neocanable/garlic/releases/tag/v1.8-release) uses `analyze` once, then a fresh MCP process for each tool call. Preparation includes Java decompilation and graph import. SQL uses DuckDB CLI 2.0.1. The external column includes ripgrep 16.0.0 calls to read decompiled files and look for missing tokens. A follow-up search can scan the entire output tree, so a token may occur outside the originally selected class.

## Reproduce

Use an isolated working directory. Put the tools on PATH (including `rdx`, `garlic-win64`, `duckdb` and `rg`) and set the paths below. Run each command sequentially. The [QQ setup](../README.md#reproduce) lists the binaries and Python environments.

```powershell
$env:PYTHONUTF8 = "1"
$env:DDC_LANG = "en"
$env:APK = "C:\inputs\douyin-40.7.0.apk"
$env:DEXSQL = "C:\tools\dexsql.exe"
$env:RASC = "C:\tools\rust_ASC-windows-x86_64.exe"
$env:RASC_THREADS = "16"
$env:DEXSQL_THREADS = "16"
python .\harness\dexsql_replay.py
python .\harness\rasc_replay.py
python .\harness\whole_suite.py
python .\harness\tools\replay_audit.py dexdec --trials 0
python .\harness\tools\replay_audit.py ddc --trials 0
python .\harness\tools\replay_audit.py rdx --trials 0
$env:ASC_PYTHON = "C:\bench\asc-venv\Scripts\python.exe"
python .\harness\tools\replay_audit.py asc --trials 0
python .\harness\tools\garlic_replay.py --trials 0
$env:JADX_JAR = "C:\tools\jadx-1.5.7-all.jar"
javac -cp $env:JADX_JAR .\harness\tools\JadxAuditProbe.java
python .\harness\tools\replay_audit.py jadx-api --trials 0
$env:BENCH_CONFIG = "C:\bench\config.json"
python .\harness\tools\replay_audit.py jadx-mcp --trials 0
```

For JADX-MCP, use the QQ probe classes and isolated plugin configuration from the [QQ setup](../README.md#reproduce). The runner replaces the QQ input path with `APK`. The first three scripts write to `harness/results/`. Other tools write to `harness/tools/results/`. A repeat count of zero keeps the first pass only. Run `python render_chart.py` with Matplotlib to regenerate the charts from the published JSON.
