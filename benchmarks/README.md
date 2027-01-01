# QQ 9.3.55: query time and memory

[English README](../README.md) · [中文 README](../README.zh-CN.md) · [Measurements](qq-9.3.55-expanded.json) · [Runner](harness/expanded.py)

> See also: [replay of a real MCP reverse-engineering session](agent-audit/README.md) on Douyin 40.7.0 (DexSQL 0.2.0 pre-release and rust_ASC, 17 goals).

We measured query time and process memory for DexSQL, JADX API, JADX-MCP, Python ASC, rust_ASC, RDX, DexDec, ddc and garlic. The eight queries locate classes and methods in DEX files. Java output quality and model inference time are outside the benchmark.

**January 1, 2027.** We reran the queries on Windows 11 with the published [DexSQL 0.2.0 pre-release](https://github.com/LSPosed/dexsql-release/releases/tag/v0.2.0) and current releases of the comparison tools. The [October 2026 results](https://github.com/LSPosed/dexsql-release/blob/de84cc5d9f92c57467c35c89e30304562d920318/benchmarks/README.md) used a different computer and a different APK hash for the same QQ version. All eight reference result sets have the same counts and SHA-256 digests as in October.

## Query time

![Class, method-name, and string-reference queries](charts/warm.svg)

![Direct and two-hop callers](charts/calls.svg)

![Compound queries](charts/compound.svg)

Each chart starts at zero. Arrows mark clipped bars, with the actual time printed on each bar. The deadline is **60 seconds per query**, including all subprocesses. Gray labels explain missing or non-equivalent results. Hatching marks a query that hit the deadline. The operating system file cache was retained.

Each round starts a fresh backend, runs each supported query once and then repeats it three times. The chart shows the median across those repeats. Earlier queries can populate caches used later.

- DexSQL, Python ASC, ddc and DexDec rotated order over three rounds. We also ran three separate rounds of rust_ASC. These bars each use nine repeats. Each rust_ASC query includes CLI startup and APK loading.
- RDX, garlic and the JADX API each ran one round with three repeats per query. garlic spent 353.50 s building the graph and 24.43 s importing it. Both steps count toward startup.
- We report the 10 GiB heap run for the JADX API. A separate 8 GiB heap run with compact object headers also matched all eight reference sets. Its 32 measurements are in `supplementary_records` and excluded from the plots.
- JADX-MCP did not signal readiness within 420 s at 8 GiB. With a 10 GiB heap, compact object headers, Parallel GC and a 512 MiB young generation, it returned the first class in 174.87 s. Its three repeats had a median of 272 ms. The method search hit the 60 s deadline. We stopped that process and did not time later queries.

All 404 retained samples in the main comparison matched the reference count and SHA-256 digest. The table compares the first direct caller query after the class, method and string queries with its repeats, in milliseconds. Each column reports its own median.

| Tool | First direct caller query | Repeated query |
|---|---:|---:|
| DexSQL | 24.06 | 1.18 |
| DexDec | 1,709.26 | 0.48 |
| RDX | 33,364.12 | 31.74 |
| Python ASC | 1,135.86 | 1,077.58 |
| JADX API | 1,443.87 | 1,068.95 |
| ddc | 482.18 | 469.57 |
| garlic | 319.74 | 966.92 |

DexDec caches references. RDX builds its call graph on the first request. Comparing only the repeated queries omits these costs.

Each garlic tool call starts a separate MCP process. Query time includes that process and its DuckDB subprocesses. Graph generation and import count toward preparation and the first answer.

Timing includes result decoding, exact filtering, composition and sorting. Checksums and disk writes of the results are outside the timer. The deadline applies to the whole query, including all subprocesses.

### Fresh process to the first answer

![Startup, preparation and first class lookup combined](charts/startup.svg)

This includes starting the process, preparing the backend and returning the first exact class result. It makes the loading costs visible alongside repeated-query times. It does not imply that all tools have finished the same amount of indexing or decompilation.

## Memory

![Process-tree resident-memory measurements](charts/memory.svg)

![Process-tree private committed-memory measurements](charts/private-memory.svg)

The harness polls the entire backend process tree with a **50 ms wait between passes**. Sampling work and OS scheduling add to the actual gap. That includes DexSQL child processes, ASC's worker pool, garlic's graph extractor and DuckDB subprocesses, and the JVM processes. The harness itself is excluded. The JSON also records memory at readiness and after the first query. garlic and rust_ASC have no resident process between CLI invocations. Their workflow peaks include the short-lived processes.

The light bars show the peak during startup and class queries, including the three repeats. The dark bars cover every query executed in the round. Different tools support different subsets. Both series use the median of per-round peaks for tools measured more than once.

**RSS** is the sum of process working sets: shared pages can be counted more than once. **Private Bytes** is Windows private committed memory, which includes nonresident pages and is not the same as physical RAM. These are sampled peaks, so short-lived peaks between samples can be missed. They exclude the OS file cache.

Both JVMs exited during loading at 6 GiB. The 10 GiB API run returned the first class after 99.85 s. With compact object headers and an 8 GiB heap the same workflow took 110.94 s. Heap limits only cover the Java heap, so the entire process can use more committed memory.

## Interfaces and limitations

- **[DexSQL 0.2.0 pre-release](https://github.com/LSPosed/dexsql-release/releases/tag/v0.2.0)** runs over stdio MCP with `initialize`, `open_dataset` and `query`. The server uses `--max-dex-bytes 2147483648 --timeout-ms 120000`. The harness applies its 60-second query limit and rejects truncated results.
- **[JADX 1.5.7](https://github.com/skylot/jadx/releases/tag/v1.5.7) API**. The [adapter](harness/JadxProbe.java) uses indexed class lookup, declared-method metadata and DEX instruction visitors. Calls are matched by full descriptors. Compound searches first narrow candidates by strings or signature, then inspect calls, fields and constants. It does not decompile the whole APK to answer metadata questions or add an external search index.
- **[JADX-MCP v6.5.0](https://github.com/zinja-coder/jadx-ai-mcp/releases/tag/v6.5.0):** the official unmodified plugin and matching Python server, with a real JADX `MainWindow`. The adapter hides its window, disables automatic background decompilation, and waits for the [input-load event](https://github.com/skylot/jadx/blob/v1.5.7/jadx-gui/src/main/java/jadx/gui/ui/MainWindow.java#L627-L642). Class substring search is followed by an exact filter. Source-text search is broader than a DEX string-reference query. The method-reference route matches names and includes overrides. Its returned caller identities omit prototypes. Both [method search](https://github.com/zinja-coder/jadx-ai-mcp/blob/9f4fce6f49902e95c62479c02d985d1eb0b3cbe1/src/main/java/com/zin/jadxaimcp/server/routes/MethodRoutes.java#L135-L165) and [keyword search in method names](https://github.com/zinja-coder/jadx-ai-mcp/blob/9f4fce6f49902e95c62479c02d985d1eb0b3cbe1/src/main/java/com/zin/jadxaimcp/server/routes/ClassRoutes.java#L822-L851) call [JavaClass.getMethods()](https://github.com/skylot/jadx/blob/v1.5.7/jadx-core/src/main/java/jadx/api/JavaClass.java#L330-L333). This can [trigger decompilation](https://github.com/skylot/jadx/blob/v1.5.7/jadx-core/src/main/java/jadx/api/JavaClass.java#L133-L146) on the first access to class members.
- **[Python ASC 0.1.2.post6](https://pypi.org/project/droidasc/0.1.2.post6/):** a small JSON-lines adapter calls its unmodified APK loader and reference-search workers with eight workers. `get_class_dex` handles exact class lookup. Reference search uses non-aggregated output to preserve prototypes, filters exact matches, and composes result sets in Python. ASC scans compressed input again on a new query. The tested adapter does not implement a global declaration search or the two richer compound predicates.
- **[DexDec 1.0.2](https://github.com/asLody/dexdec/releases/tag/v1.0.2):** the official Windows `dexdec-mcp` binary, `open_project`, `search_symbols`, and exact `find_references`. The search cap is checked. Its MCP reference tool exposes class, field and method targets, but no const-string target. No decompile-and-parse substitute was used for the string cases.
- **[ddc 0.1.35](https://github.com/ejfkdev/ddc/releases/tag/v0.1.35)** returns groups by default. We request all class names over MCP with `full=true` and `limit=0`. For declarations and references we use the CLI with `--full --limit 0 --format json` to retain the complete descriptors. Each CLI invocation is timed. Two-hop queries share one deadline across all target classes.
- **[garlic 1.8](https://github.com/neocanable/garlic/releases/tag/v1.8-release):** the official `garlic-win64.exe`, with [DuckDB CLI 2.0.1](https://github.com/duckdb/duckdb/releases/tag/v2.0.1). The [adapter](harness/garlic.py) uses `call_graph` → `cg_import` → `cg_query`, without Java decompilation. Class and method searches project owners from graph method descriptors; this is not a complete declaration index, so the result checks establish equivalence for these selected cases. String and call queries join the imported tables using full descriptors. Field-access and numeric-constant references are absent from this schema, and call edges are deduplicated, so the two richer predicates are not measured. In the October benchmark a diagnostic with two consecutive `cg_query` calls completed the first and exited with Windows status `0xC0000005` on the second. The fresh-process workaround is timed; the binary is unmodified. APK graph extraction is serial in this release. Import uses the server's fixed four threads and 4 GB DuckDB memory limit; measured SQL queries request eight threads.
- **[rust_ASC 0.1.2-post1](https://github.com/MG1937/rust_ASC/releases/tag/v0.1.2-post1)** uses the official Windows x64 CLI. We filter `listclass --prefix` to an exact class, project distinct owners from `listmethod --filter`, and match the full string from `findrefs`. Its [reference formatter](https://github.com/MG1937/rust_ASC/blob/0daddfb832b24bd0e43e76a9365eab4673db0cec/src/asc_client/asc_handler.rs#L47-L60) omits both caller and target prototypes. QQ contains a caller class declaring both `invoke()V` and `invoke()Ljava/lang/Object;`. We show the median of three name-only probes in gray. The adapter cannot reliably compose full call edges from those names.
- **[RDX 1.2.0](https://github.com/Ch0pin/rdx/releases/tag/v1.2.0)** runs a headless MCP project with the large load profile. We wait for the project to report `Running`, then use `get_all_classes` and follow declaration scan cursors until coverage is complete. Literal lookups keep only instruction references. Caller queries use exact declared edges from `get_call_graph_batch`. Compound queries inspect the candidate methods in RDX's DEX disassembly. The adapter rejects incomplete pages.

Gray labels describe limitations of the tested adapters and interfaces. Additional scripting or decompiled-code analysis may support further queries.

## The eight cases

Queries come from the existing `qq_9_2_90` corpus and are applied here to QQ 9.3.55. This is a deliberate set of reverse-engineering tasks, not a random or exhaustive benchmark. The exact [SQL is included in the JSON](qq-9.3.55-expanded.json).

1. **Class lookup:** `round104/q03_splash_activity_exact.sql`, unchanged. Find `Lcom/tencent/mobileqq/activity/SplashActivity;`. Result: **1 class**.
2. **Method name:** `round105/q03_match_payload.sql`, adapted from exact method names to case-insensitive substring matching and distinct owner classes. This aligns with the JADX-MCP result shape. Result: **43 classes**.
3. **String reference:** the anchor from `round2/q_seed_info.sql`, projected to distinct owners of methods that load the exact string `closeQuietly(): Exception when connHttp.getInputStream()!,There may be no network, or no INTERNET permission`. Result: **1 class**. The JADX-MCP source search would cover a different query.
4. **Direct callers:** the structure of `round1/q07_call_direct.sql`, with target changed to the corpus's byte-unit helper, `Liu3/a;->a(JZ)Ljava/lang/String;`, and the result limit removed. The internal target can also be located by GUI-backed tools. Result: **15 methods**.
5. **Two-hop callers:** `round1/q09_two_hop_calls.sql`, with the same target substitution and no 50-row limit. Return methods that call any direct caller. Full prototypes are retained at both hops. Result: **16 methods**.
6. **String + call:** [round12/exact_string_call.sql](harness/queries/string_call.sql), unchanged. Find methods loading `gifFilePath gifPath:` and invoking `Bitmap.getWidth()I`. Result: **1 method**.
7. **Four facts:** [round12/four_fact_exists.sql](harness/queries/four_fact.sql), unchanged. Add access to `Point.x:I` and the numeric constant `99`. The comparison projects the method descriptor from the SQL's method-and-class result. Result: **1 method**.
8. **Complex search:** [round13/complex_full.sql](harness/queries/complex.sql), unchanged. Require `(JZ)String`, all four byte-unit strings, `Math.round(D)J`, `RoundingMode.HALF_UP`, at least two matching call sites, and the original exclusion predicates. The SQL exercises CTEs, `INTERSECT`, `EXCEPT`, `UNION`, aggregation and correlated subqueries. Result: **1 method**.

Class results normalize descriptor/dotted names and inner-class presentation before sorting and hashing. Method results keep canonical DEX owner, name and full prototype. Hashing uses sorted, deduplicated, compact UTF-8 JSON. The checks compare result identities, not instruction offsets or the quality of reconstructed Java.

## Machine and provenance

- AMD Ryzen 7 7840H, 8 cores / 16 threads, 32 GiB RAM, Windows 11 Home 10.0.26300. Java 25.0.5.1, CPython 3.12.0 and psutil 7.2.2. See [Python packages](python-packages.txt) for the JADX-MCP environment.
- [QQ 9.3.55](https://www.wandoujia.com/apps/566489/history_v15900), version code 15900. The signed APK is 389,727,209 bytes with 41 DEX entries totaling 411,819,364 uncompressed bytes. SHA-256 `a1a57b306c3abcfb1837941d0c3a6b27110c8a8d187a097340424be8e8c059a7`.
- Official Windows x64 DexSQL 0.2.0 pre-release, December 30 build. SHA-256 `6325cfb0ab5eb4d4055a4910c659e5f0f6905ee8fac3d5ac534d469546564126`.
- We requested eight workers where supported. RDX uses its default headless settings. The [measurements](qq-9.3.55-expanded.json) include tool hashes, SQL, per-run measurements, result counts and hashes. They exclude APK contents and answer lists. The [earlier three-tool experiment](qq-9.3.55.json) is separate.

## Reproduce

Use a fresh working directory outside the repository. Install the pinned tools and supply your own matching APK. The runner needs `psutil`. Python ASC needs its own Python environment. The official JADX-MCP server also needs its release requirements. For garlic, provide the paths to both the release executable and `duckdb.exe`; the adapter adds DuckDB to the child process's PATH without changing the user's environment.

Compile [JadxProbe.java](harness/JadxProbe.java) against the JADX 1.5.7 all-in-one JAR. Install the v6.5.0 plugin in an isolated `JADX_CONFIG_DIR`, and use the matching server archive. A graphical Windows session is still needed for its hidden GUI. Do not run another instance of the plugin on the same port.

```powershell
python -m pip install psutil==7.2.2
uv venv C:\bench\asc-venv --python 3.12
uv pip install --python C:\bench\asc-venv\Scripts\python.exe droidasc==0.1.2.post6
javac -cp C:\tools\jadx-1.5.7-all.jar -d C:\bench\classes .\harness\JadxProbe.java
```

Copy [config.example.json](harness/config.example.json) outside the repository and replace its paths. Run the following commands sequentially in the benchmarks directory.

```powershell
$env:PYTHONUTF8 = "1"
$env:DDC_LANG = "en"
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\main --backends dexsql,asc,ddc,dexdec --trials 3 --warm 3
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\garlic --backends garlic --trials 1 --warm 3
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\rasc --backends rasc --trials 3 --warm 3
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\rdx --backends rdx --trials 1 --warm 3
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\jadx --backends jadx-core --trials 1 --warm 3
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\mcp --backends jadx-mcp --trials 1 --warm 3 --cases class,method,callers,twohop,string_call,four_fact,complex
```

For the supplementary API measurement only, run the following command in a fresh PowerShell session with the same Python environment. The Java launcher applies `_JAVA_OPTIONS` after the command-line arguments.

```powershell
$env:_JAVA_OPTIONS = "-Xmx8g -XX:+UseCompactObjectHeaders"
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\jadx-compact --backends jadx-core --trials 1 --warm 3
```

Each output directory must be new. The harness gives garlic up to 600 s per preparation step and retains the 60 s deadline for queries. A timeout ends that backend's current process; later cases in that process are not silently marked as timed out. For a quick DexSQL-only check, use `--backends dexsql --trials 1 --warm 1`.

To run the full DexSQL benchmark independently, point the config's `dexsql` path to the release executable identified above:

```powershell
python .\harness\expanded.py --config C:\bench\config.json --out C:\bench\dexsql --backends dexsql --trials 3 --warm 3
```

Charts are generated in English from the recorded compact JSON by [render_charts.py](render_charts.py). It needs Matplotlib; `--preview-dir` writes PNG previews outside the repository. The benchmark code is an adapter and does not contain DexSQL engine source.

These benchmark materials are licensed under [MIT](LICENSE). The compared tools and input APK retain their own licenses and are not included here.
