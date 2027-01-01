# DexSQL

[English](README.md) | 简体中文

**用 SQL 查 APK。**

查询 APK 和 DEX 中的类、方法、字符串和调用关系。可以通过 MCP 交给 AI 使用，也可以直接在命令行里查。

[Playground](https://dexsql.lsposed.org) · [文档](https://dexsql.lsposed.org/docs) · [下载](https://github.com/LSPosed/dexsql-release/releases/latest) · [安装 Skill](skills/install-dexsql/SKILL.md) · [性能测试](benchmarks/README.md)

## Why DexSQL?

AI agent 可以用一条 SQL 组合签名、字符串、调用关系等线索，跨 DEX 筛选代码，只返回需要的结构化结果。查询可动态生成、逐步细化，也能保存到脚本中复用。

DexSQL 直接读取 DEX，复用已加载的数据，以低延迟和较小的内存开销支持反复查询。具体实测见[性能测试](benchmarks/README.md)。

内置 MCP，直接接入 agent，无需启动 GUI。

```mermaid
flowchart LR
    A["AI client"] -->|stdio MCP| D["DexSQL"]
    D --> F["APK / DEX"]
    A -->|stdio MCP| P["JADX-MCP · Python"]
    P -->|HTTP| J["JADX GUI + plugin · JVM"]
    J --> F
```

## 接入 AI

DexSQL 已在[官方 MCP 注册表](https://registry.modelcontextprotocol.io/v0/servers?search=org.lsposed/dexsql)登记为 `org.lsposed/dexsql`。支持从注册表安装的客户端可以直接添加；Claude Desktop 可以打开 [Releases](https://github.com/LSPosed/dexsql-release/releases/latest) 中的 `dexsql.mcpb`。该安装包支持 macOS、x86_64 Linux 和 x86_64 Windows，其他平台请使用下面的 Skill 或手动配置。

通过 [Skills CLI](https://github.com/vercel-labs/skills) 安装配置 Skill：

```sh
npx skills add LSPosed/dexsql-release --skill install-dexsql
```

然后让 AI 使用 `install-dexsql` 安装 DexSQL，并配置 MCP 连接。Codex 中可以直接调用 `$install-dexsql`。

Skill 会从 [Releases](https://github.com/LSPosed/dexsql-release/releases/latest) 下载适合当前系统的二进制，校验 SHA-256，添加配置并验证连接，也支持使用已有的本地程序。上面的命令只安装 Skill，调用后才开始安装 DexSQL。

<details>
<summary>手动配置 MCP</summary>

前往 [Releases](https://github.com/LSPosed/dexsql-release/releases/latest)，根据自己的操作系统和 CPU 架构选择对应的可执行文件或压缩包。可用安装包及系统要求以所选 Release 的附件和说明为准。如为压缩包，先解压，再将可执行文件在 Windows 下重命名为 `dexsql.exe`，macOS/Linux 下重命名为 `dexsql`，并运行 `chmod +x /path/to/dexsql`。

将同一 [Release](https://github.com/LSPosed/dexsql-release/releases/latest) 中的 `LICENSE` 和 `LICENSE-AUXILIARY` 保存到可执行文件旁，再使用可执行文件的绝对路径注册。Codex：

```sh
codex mcp add dexsql -- /absolute/path/to/dexsql mcp
```

使用 `mcpServers` JSON 的客户端：

```json
{
  "mcpServers": {
    "dexsql": {
      "command": "/absolute/path/to/dexsql",
      "args": ["mcp"]
    }
  }
}
```

Windows 使用 `dexsql.exe`，JSON 路径中的反斜杠要转义，例如 `"D:\\Tools\\dexsql.exe"`。配置后按客户端要求重新加载 MCP 连接。Codex 的设置见[官方文档](https://learn.chatgpt.com/docs/extend/mcp?surface=cli)。

</details>

连上后可以这样问：

> 打开 `/path/to/app.apk`，找到引用这句日志的方法，列出调用者，再显示相关 Smali。

表结构和使用文档由服务通过 MCP 资源提供。APK 在本地解析，输入文件不会被修改；哪些查询结果会发给模型，取决于 AI 客户端的设置。

## 性能

### 一次真实的 MCP 会话

2027 年 1 月 1 日，我们在同一台 Windows 电脑上重放了一次 AI agent 分析 **抖音 40.7.0** 的会话。完成全部 17 项任务，[DexSQL 0.2.0 预发布版](https://github.com/LSPosed/dexsql-release/releases/tag/v0.2.0) 用一个 MCP 进程，耗时 **485 毫秒**。[rust_ASC 0.1.2-post1](https://github.com/MG1937/rust_ASC/releases/tag/v0.1.2-post1) 每一步都启动一个 CLI 进程，47 步共用 **4.63 秒**。两者均取 7 轮中位数。

![抖音 40.7.0 上首次完成 10 项共同任务的耗时和预期字样命中情况。](benchmarks/agent-audit/charts/total.svg)

其中 10 项任务也在其他工具上重放过。首次执行这 10 项任务，DexSQL 用时 **0.41 秒**，rust_ASC 用时 **2.72 秒**，Python ASC 用时 **16.96 秒**。DexSQL 有 9 项输出包含全部预期字样，两个版本的 ASC 都命中相同的 8 项。新增的 [RDX 1.2.0](https://github.com/Ch0pin/rdx/releases/tag/v1.2.0) 用时 **133.87 秒**，其中读取清单失败，其余 9 项均命中。JADX API 的堆上限调到 8.5 GiB 后，耗时 **148.16 秒**，命中 9 项。JADX-MCP 有一次调用超过 60 秒，未完成全部任务，未计入图表。

Java 和 smali 对同一操作的写法可能不同。各工具的版本、缺失的字样、逐项耗时和复现步骤见[重放报告](benchmarks/agent-audit/README.md)。

### QQ 上的固定查询

在 **QQ 9.3.55**（约 372 MiB，41 个 DEX）上测试了 8 条查询，覆盖类和方法定位、字符串引用、直接调用者、两跳调用链和组合条件。本次下载的原版安装包签名验证通过。整包哈希与旧样本不同，8 组 DexSQL 查询的结果数量和哈希均与旧记录一致。

![各工具从进程启动、加载准备到首次类定位的总耗时。](benchmarks/charts/startup.svg)

从启动进程到首次精确定位一个类，rust_ASC 用时 **78 毫秒**，DexSQL 用时 **161 毫秒**，JADX API 用时 **99.85 秒**。加载后再次查询同一个类，DexSQL 用时 **0.64 毫秒**，JADX API 用时 **23.17 毫秒**。rust_ASC CLI 每次查询都重新启动进程。

![QQ 9.3.55：各工具的类、方法名和字符串引用查询耗时。](benchmarks/charts/warm.svg)

查询取重复执行的中位数。garlic 每次调用都重启 MCP，耗时已计入。每项查询只用一张从零开始的线性图，超出范围的柱子截断，用箭头标记并注明实际耗时。 JADX-MCP 的方法名搜索在 60 秒时超时，用斜线标出。灰字注明缺少可比结果的原因。

<details>
<summary>调用链和组合条件</summary>

![直接调用者和两跳调用者查询耗时。](benchmarks/charts/calls.svg)

![字符串与调用交集、四条件筛选和复杂集合查询耗时。](benchmarks/charts/compound.svg)

直接调用者和两跳调用者分别返回 15、16 个方法。三条组合查询各返回 1 个方法。所有已完成并绘柱的结果集合都经过核对。JADX 原生测试直接读元数据和 DEX 指令，没有为了查引用而反编译整个 APK。

</details>

![加载与类定位流程、整轮查询的进程树内存峰值。](benchmarks/charts/memory.svg)

内存按 50 ms 轮询间隔采样，包含整个进程树。浅色柱是统一的“加载并定位一个类”流程，深色柱是各工具实际执行用例的峰值。RSS 汇总工作集时可能重复计算共享页。私有提交内存、加载完成时的占用也保存在结果里。

查询直接调用者时，DexDec 首次用时 1,709 毫秒，命中缓存后只需 0.48 毫秒。RDX 首次用时 33.36 秒，重复查询用时 31.74 毫秒。DexSQL 分别为 24.06 毫秒和 1.18 毫秒。各工具的版本、首次耗时、缺测原因、结果哈希和复现脚本见[QQ 测试报告](benchmarks/README.md)。

## CLI

```sh
dexsql query --input app.apk --sql "SELECT DISTINCT method FROM method_strings WHERE value = 'https://api.example.com'"
dexsql query --input app.apk --interactive
dexsql extract licenses --output THIRD_PARTY_NOTICES
dexsql --help
```

重复 `--input` 可同时查询多个文件。同一个可执行文件提供 CLI 和 MCP 服务。

## 许可证

DexSQL 是 **LSPosed** 的闭源软件，采用 [DexSQL Binary License 1.1](LICENSE)，允许按许可免费用于个人和商业用途、集成及二进制分发。网页引擎只能通过 DexSQL 网站使用。除许可或适用法律允许的情形外，不得对它们进行逆向工程。

公开的安装 Skill、基准测试材料和文档采用 [MIT 许可证](LICENSE-AUXILIARY)。

第三方材料保留各自许可证，可运行 `dexsql extract licenses` 查看相关声明。
