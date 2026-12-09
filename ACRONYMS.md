# Acronyms and initialisms

Definitions of the acronyms, initialisms and shorthand used in the [episode report](README.md). The report links each term here at its first use.

### Model and inference terms

| Term      | Meaning                                                                                                                                                                                                                                          |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| <a name="moe"></a>MoE       | Mixture-of-experts: an architecture that routes each token to a subset of many expert sub-networks, so only part of the model runs per token.                                                                                                   |
| <a name="qsa"></a>QSA       | Qwen Sparse Attention: Qwen4's sparse-attention layer type. An indexer selects the relevant context cells per token instead of attending to the whole window.                                                                                   |
| <a name="ple"></a>PLE       | Per-layer embedding: Basalt's shorthand for Qwen4's per-layer n-gram embedding table (the "n-gram table"), configured here to live in system RAM.                                                                                                |
| <a name="mtp"></a>MTP       | Multi-token prediction: a small drafter module that proposes several tokens ahead for the main model to verify, speeding up generation. One of Basalt's two drafters.                                                                          |
| <a name="dflash-2"></a>DFlash 2  | A proper name rather than an acronym: RadixArk's block-drafting module, Basalt's default speculative-decoding drafter on a single GPU.                                                                                                         |
| <a name="kv-cache"></a>KV cache  | Key-value cache: the attention keys and values stored for everything processed so far. Its size grows with context length; `--kv int8` stores it as 8-bit integers.                                                                              |
| <a name="int8"></a>INT8      | 8-bit integer quantization: storing values as 8-bit integers instead of larger floating-point numbers to save memory.                                                                                                                           |
| <a name="nvfp4"></a>NVFP4     | NVIDIA's 4-bit floating-point format: the low-precision weight format used for Qwen4's routed experts.                                                                                                                                          |
| <a name="yarn"></a>YaRN      | A technique for extending a model's context beyond its documented length. The name stands for "Yet another RoPE extensioN"; RoPE (rotary position embedding) is the position-encoding scheme the model uses.                                    |

### Units and shorthand

| Term      | Meaning                                                                                                                                    |
| --------- | ------------------------------------------------------------------------------------------------------------------------------------------ |
| <a name="t-s"></a>t/s       | Tokens per second, the throughput unit used throughout.                                                                                   |
| <a name="gib"></a><a name="mib"></a>MiB, GiB  | Mebibyte and gibibyte: 1024-based memory units (1 GiB = 1024³ bytes). The decimal MB and GB are 1000-based; GPU readings here use MiB/GiB. |
| <a name="k-m"></a>K, M      | Thousands and millions of tokens in context shorthand (131K, 262K, 524K, 1M).                                                             |

### General computing and networking terms

| Term  | Meaning                                                                                                                                |
| ----- | -------------------------------------------------------------------------------------------------------------------------------------- |
| <a name="api"></a>API   | Application programming interface: how one program uses another; here, the HTTP endpoints Basalt serves.                               |
| <a name="cli"></a>CLI   | Command-line interface: a program run from a text terminal, such as GitHub Copilot CLI.                                                |
| <a name="cuda"></a>CUDA  | Compute Unified Device Architecture: NVIDIA's platform and toolkit for general GPU computing.                                          |
| <a name="gpu"></a>GPU   | Graphics processing unit: the graphics card performing the inference.                                                                  |
| <a name="vram"></a>VRAM  | Video RAM: the GPU's own high-speed memory.                                                                                            |
| <a name="ram"></a>RAM   | Random access memory: the computer's main memory.                                                                                      |
| <a name="dll"></a>DLL   | Dynamic link library: a Windows shared-library file that programs load at run time.                                                   |
| <a name="zip"></a>ZIP   | A common compressed archive format.                                                                                                    |
| <a name="path"></a>PATH  | The list of folders the shell searches when running a program by name.                                                                |
| <a name="rest"></a>REST  | Representational state transfer: an API style built on standard HTTP requests.                                                        |
| <a name="crud"></a>CRUD  | Create, read, update, delete: the four basic operations on stored data.                                                               |
| <a name="ef"></a>EF    | Entity Framework: Microsoft's .NET data-access library; "EF Core" is its current cross-platform version.                               |
| <a name="lru"></a>LRU   | Least recently used: a cache policy that discards the entry that has not been used for the longest time.                              |
| <a name="lan"></a>LAN   | Local area network: the small network shared by the development desktop and the GPU machine.                                          |
| <a name="tcp"></a>TCP   | Transmission Control Protocol: the standard network connection protocol behind the API port.                                          |
| <a name="http"></a>HTTP  | HyperText Transfer Protocol: the protocol the API speaks; unencrypted here, hence the trusted-LAN restriction.                         |
| <a name="ui"></a>UI    | User interface: what a user sees and interacts with.                                                                                  |
| <a name="mcp"></a>MCP   | Model Context Protocol: an open standard for connecting AI assistants to external tools and data.                                      |
| <a name="mssql"></a>MSSQL | Microsoft SQL Server: Microsoft's relational database system.                                                                          |
| <a name="csv"></a>CSV   | Comma-separated values: a plain-text table format, used for the telemetry export.                                                     |