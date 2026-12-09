# Episode-58: Basalt vs. NInfer

Carl compares running Qwen4 in Basalt vs in NInfer

📺 YouTube video: https://youtu.be/

🏠 Code it with AI Home Page: https://codeitwithai.com

## Qwen4: what changed from Qwen3.8?

Qwen4-35B-A3B is a mixture-of-experts ([MoE](ACRONYMS.md#moe)) model with roughly 35 billion total parameters and 3 billion active parameters per token, as indicated by its model designation. Rather than executing every expert for every token, it routes each token to a subset of experts. This makes efficient expert placement and [GPU](ACRONYMS.md#gpu) kernels especially important to inference performance.

Qwen3.8 is not a single architecture: the dense 27B model and the [MoE](ACRONYMS.md#moe) Flash-Next model are distinct. Qwen4-35B-A3B shares the `qwen4exp` architecture family with Flash-Next, but uses its own model dimensions. The Basalt release documentation describes the following differences and capabilities:

| Feature               | Qwen3.8-27B | Qwen3.8-Flash-Next          | Qwen4-35B-A3B           |
| --------------------- | ----------- | --------------------------- | ----------------------- |
| Model type            | Dense       | [MoE](ACRONYMS.md#moe)                         | [MoE](ACRONYMS.md#moe)                     |
| Documented context    | [262K](ACRONYMS.md#k-m) | [262K](ACRONYMS.md#k-m) (extendable with [YaRN](ACRONYMS.md#yarn)) | 1,048,576 native tokens |
| Basalt drafter        | [DFlash 2](ACRONYMS.md#dflash-2) | [MTP](ACRONYMS.md#mtp)         | [DFlash 2](ACRONYMS.md#dflash-2) or [MTP](ACRONYMS.md#mtp)         |
| Image and video input | Yes         | Yes                         | Yes                     |

Qwen4 combines 30 gated delta-net layers with 10 [QSA](ACRONYMS.md#qsa) sparse-attention layers, 256 routed experts per layer (eight selected per token), a shared expert, hyper-connections and a per-layer n-gram embedding table. Its native context is four times the 262,144-token context documented for the two Qwen3.8 variants. The n-gram table can be held in system [RAM](ACRONYMS.md#ram), leaving [GPU](ACRONYMS.md#gpu) memory available for experts and attention state.

Basalt is the central story of this report: its model-specific kernels, [NVFP4](ACRONYMS.md#nvfp4) expert weights, [INT8](ACRONYMS.md#int8) [KV](ACRONYMS.md#kv-cache) cache, elastic memory allocation and [DFlash 2](ACRONYMS.md#dflash-2) speculative decoding make this architecture practical on a single consumer [GPU](ACRONYMS.md#gpu). [DFlash 2](ACRONYMS.md#dflash-2) proposes blocks of tokens for verification, which can be particularly effective for structured output and code. These are inference-engine capabilities, not evidence that Qwen4 itself is more accurate than Qwen3.8. No controlled cross-generation quality or speed comparison was performed; the measured comparison below uses Qwen4 in both engines.

Sources: the Basalt 0.7.1 README and bundled [Qwen4 model documentation](https://github.com/jesdga95/basalt/blob/v0.7.1/docs/models/qwen4-35b-a3b.md), [Qwen3.8-27B documentation](https://github.com/jesdga95/basalt/blob/v0.7.1/docs/models/qwen38-27b.md), and [Flash-Next documentation](https://github.com/jesdga95/basalt/blob/v0.7.1/docs/models/qwen38-flash-next.md). The README and Qwen4 documentation were supplied during the experiment; the linked Qwen3.8 pages were not independently checked.

## Test Summary

Basalt ran successfully on native Windows, including remote access from GitHub Copilot [CLI](ACRONYMS.md#cli). Across three short-prompt C# generation tests, it averaged **664.95 tokens/s**, versus **358.96 tokens/s** for NInfer: **85.2% higher mean throughput**. Total request time fell from 65.41 to 36.29 seconds (44.5% less), although output lengths differed. Basalt also used 7.83 [GiB](ACRONYMS.md#gib) less [GPU](ACRONYMS.md#gpu) memory at the measured idle snapshots. These results favor Basalt as the everyday inference engine, subject to further quality and reliability testing. Subsequent tests successfully processed **1,027,831 uncached-reported input tokens in 60.93 seconds** at the native 1,048,576-token context limit. Peak observed [VRAM](ACRONYMS.md#vram) was 31,699 [MiB](ACRONYMS.md#mib), with only 489 [MiB](ACRONYMS.md#mib) reported free. The recommended daily configuration is now **524,288 tokens**, pending stronger retrieval, caching, vision and coding-quality tests.

## Hardware and software

- NVIDIA GeForce RTX 5090, 32,607 [MiB](ACRONYMS.md#mib) reported [VRAM](ACRONYMS.md#vram) (31.84 [GiB](ACRONYMS.md#gib)).
- Ryzen 9 9900X; 96 GB system [RAM](ACRONYMS.md#ram).
- Windows 11; NVIDIA driver 610.88, [CUDA](ACRONYMS.md#cuda) driver support 13.3.
- [CUDA](ACRONYMS.md#cuda) Toolkit 13.5.79; Python 3.13.15; PowerShell 7.7.0 available.
- Basalt 0.7.1 Windows x64 release; NInfer existing Qwen4 configuration (exact version and quantization not recorded).
- Both engines initially configured for 131,072 tokens of context; Basalt subsequently tested at 262,144, 524,288 and 1,048,576.
- Basalt model: `Qwen4-35B-A3B-NVFP4.basalt`; [DFlash 2](ACRONYMS.md#dflash-2) speculation, [INT8](ACRONYMS.md#int8) [KV cache](ACRONYMS.md#kv-cache), one concurrent request, dynamic vision, [PLE](ACRONYMS.md#ple) table in [RAM](ACRONYMS.md#ram).

## Measured performance

Same three prompts, temperature 0, max_tokens 8192, nonstreaming OpenAI-compatible requests from the development desktop. One engine running at a time.

| Test                                 | Input tokens | Basalt output | Basalt seconds | Basalt [t/s](ACRONYMS.md#t-s) | NInfer output | NInfer seconds | NInfer [t/s](ACRONYMS.md#t-s) | Speed gain |
| ------------------------------------ | -----------: | ------------: | -------------: | ---------: | ------------: | -------------: | ---------: | ---------: |
| Thread-safe generic [LRU](ACRONYMS.md#lru) cache |           34 |          8192 |          12.79 |     640.31 |          8192 |          23.29 |     351.75 |      82.0% |
| ASP.NET Core [REST](ACRONYMS.md#rest) [API](ACRONYMS.md#api) / [EF](ACRONYMS.md#ef) Core [CRUD](ACRONYMS.md#crud) |           39 |          7540 |          10.21 |     738.26 |          6998 |          18.50 |     378.29 |      95.2% |
| Async producer-consumer queue        |           37 |          8192 |          13.29 |     616.27 |          8192 |          23.62 |     346.84 |      77.7% |
| Mean of request rates                |              |               |                | **664.95** |               |                | **358.96** |  **85.2%** |
| Total                                |          110 |         23924 |          36.29 |            |         23382 |          65.41 |            |            |

Aggregate throughput (total output / total elapsed time): approximately 659.25 [t/s](ACRONYMS.md#t-s) for Basalt and 357.47 [t/s](ACRONYMS.md#t-s) for NInfer, or 84.4% higher. The mean of request rates is a different statistic. Times are rounded as reported.

Both engines returned `length` for the first and third prompts and `stop` for the second. Thus only one of three responses per engine finished naturally. These are throughput tests, not proof of task completion or code correctness. Earlier Basalt testing recorded 504 [t/s](ACRONYMS.md#t-s) for 4096 generated tokens in 8.3 seconds, and a live reading of 536.4 [t/s](ACRONYMS.md#t-s) during a second request. A short prompt of 36 tokens took about 0.15 seconds to read; this is not a meaningful long-prefill benchmark.

![Measured generation throughput by coding prompt.](images/generation-1796793735163-1.png)

*Measured generation throughput by coding prompt.*

![Arithmetic mean of the three request rates.](images/average-1796793735163-2.png)

*Arithmetic mean of the three request rates.*

## [GPU](ACRONYMS.md#gpu) memory

| Snapshot                 | Used [MiB](ACRONYMS.md#mib) | Free [MiB](ACRONYMS.md#mib) | Used [GiB](ACRONYMS.md#gib) | Free [GiB](ACRONYMS.md#gib) |
| ------------------------ | -------: | -------: | -------: | -------: |
| Windows before inference |     1262 |    31345 |     1.23 |    30.61 |
| Basalt loaded, idle      |    23192 |     9415 |    22.65 |     9.19 |
| NInfer loaded, idle      |    31214 |     1393 |    30.48 |     1.36 |

Basalt saved 8022 [MiB](ACRONYMS.md#mib) (7.83 [GiB](ACRONYMS.md#gib)), a 25.7% reduction in total measured [GPU](ACRONYMS.md#gpu) usage, leaving 6.76 times as much free [VRAM](ACRONYMS.md#vram). These are whole-[GPU](ACRONYMS.md#gpu) snapshots, not isolated process allocations. Basalt uses an elastic [KV cache](ACRONYMS.md#kv-cache); its advantage may shrink under load. System [RAM](ACRONYMS.md#ram) usage was not measured.

Basalt startup reported 19.6 [GiB](ACRONYMS.md#gib) loaded in 16.2 seconds, 19.1 [GiB](ACRONYMS.md#gib) on [CUDA](ACRONYMS.md#cuda) and 0.5 [GiB](ACRONYMS.md#gib) in [RAM](ACRONYMS.md#ram) in that allocation report; [KV cache](ACRONYMS.md#kv-cache) 0.1/1.5 [GiB](ACRONYMS.md#gib), elastic, one slot. The dashboard confirmed 100% of routed experts in [VRAM](ACRONYMS.md#vram). This does not mean all model data is in [VRAM](ACRONYMS.md#vram): the [PLE](ACRONYMS.md#ple) n-gram table is configured in [RAM](ACRONYMS.md#ram). Video was disabled because FFmpeg libraries were missing; image support was enabled.

## Installation and reproduction

Official project: https://github.com/jesdga95/basalt

Release used: https://github.com/jesdga95/basalt/releases/tag/v0.7.1

Model: https://huggingface.co/jesdga/Qwen4-35B-A3B-Basalt

1. Extract the Windows release [ZIP](ACRONYMS.md#zip) to `C:\Basalt`.
2. Install the [CUDA](ACRONYMS.md#cuda) 13 Toolkit from https://developer.nvidia.com/cuda-downloads if required runtime [DLLs](ACRONYMS.md#dll) are absent. The original launch failed with missing `cublasLt64_13.dll`. Toolkit installation resolved it without changing the observed driver version. Avoid unnecessary driver replacement.
3. Open a new PowerShell session and run:

```powershell
cd C:\Basalt
nvcc --version
python --version
.\bin\basalt.exe --help
.\bin\basalt.exe --gpu-plan
python -m pip install -r requirements.txt
python -m pip install -U huggingface_hub
hf download jesdga/Qwen4-35B-A3B-Basalt Qwen4-35B-A3B-NVFP4.basalt --local-dir models
```

The `.ninfer` model pack cannot simply be passed to Basalt, which expects its own `.basalt` format. PowerShell requires ` .\ ` (without spaces) when executing a program from the current directory unless it is on [PATH](ACRONYMS.md#path).

### Startup batch file (`b.bat`) — recommended daily configuration

The original comparison used 131072; the updated daily setting is 524288.

```bat
@echo off
cd /d C:\Basalt
.\bin\basalt.exe serve models/Qwen4-35B-A3B-NVFP4.basalt ^
    --python python ^
    --kv int8 ^
    --max-context 524288 ^
    --ple-io ram ^
    --vision dynamic ^
    --max-running 1 ^
    --drafter dflash2 ^
    --host 0.0.0.0 ^
    --port 8080 ^
    --alias qwen4-35b-a3b ^
    --api-key-file C:\Basalt\api-key.txt ^
    --fit-max-tokens ^
    --request-lines
```

The tested configuration used `--api-key` directly; the file-based variant above is a recommended security improvement supported by the supplied help. Generate a fresh key with PowerShell 7 and restrict access to the file:

```powershell
[Convert]::ToHexString([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(32)) | Set-Content C:\Basalt\api-key.txt
```

Stop NInfer before starting Basalt. Dashboard: `http://127.0.0.1:8080/` on the [GPU](ACRONYMS.md#gpu) machine (monitoring, not a chat [UI](ACRONYMS.md#ui)). [API](ACRONYMS.md#api): `/v1/chat/completions`. Basalt supports OpenAI and Anthropic protocols.

### [LAN](ACRONYMS.md#lan) and Copilot [CLI](ACRONYMS.md#cli)

The working [GPU](ACRONYMS.md#gpu) server address was `10.168.168.125`. Development desktop: `10.168.168.134`. Existing firewall rule `NInfer LAN Access` covers [TCP](ACRONYMS.md#tcp) 8080, Program Any, LocalAddress Any, RemoteAddress `10.168.168.134`. Reuse it if enabled on the active network profile.

```powershell
Invoke-RestMethod -Uri 'http://10.168.168.125:8080/v1/models' `
  -Headers @{ Authorization = "Bearer $env:COPILOT_PROVIDER_API_KEY" }
```

The successful response reported model `qwen4-35b-a3b`, loaded, n_ctx 131072, text and image input, text output. Copilot [CLI](ACRONYMS.md#cli) 1.0.123 initially returned [HTTP](ACRONYMS.md#http) 401 until its actual provider key variable was set (not merely `OPENAI_API_KEY`). With the existing provider endpoint configured correctly:

```powershell
$env:COPILOT_PROVIDER_API_KEY = 'YOUR_NEW_KEY'
[Environment]::SetEnvironmentVariable('COPILOT_PROVIDER_API_KEY', $env:COPILOT_PROVIDER_API_KEY, 'User')
[Environment]::SetEnvironmentVariable('COPILOT_MODEL', 'qwen4-35b-a3b', 'User')
copilot
```

Copilot then responded successfully. The model-catalog ownership warning and failed [MSSQL](ACRONYMS.md#mssql) [MCP](ACRONYMS.md#mcp) server were visible but did not prevent the greeting. Tool execution was not tested. The original [API](ACRONYMS.md#api) key is intentionally omitted; rotate it because it was shared during troubleshooting. [HTTP](ACRONYMS.md#http) is unencrypted; restrict access to the trusted [LAN](ACRONYMS.md#lan). Disable Allow All when testing untrusted model-generated commands, particularly with customer code.

## Reusable benchmark (`benchmark.ps1`)

```powershell
$uri = 'http://10.168.168.125:8080/v1/chat/completions'
$headers = @{ Authorization = "Bearer $env:COPILOT_PROVIDER_API_KEY" }
$prompts = @(
    'Write a complete thread-safe generic LRU cache in C#.',
    'Generate a C# ASP.NET Core REST API with CRUD operations using Entity Framework Core.',
    'Implement a generic asynchronous producer-consumer queue in C# with cancellation support.'
)
foreach ($prompt in $prompts) {
    $body = @{
        model = 'qwen4-35b-a3b'
        messages = @(@{ role = 'user'; content = $prompt })
        temperature = 0
        max_tokens = 8192
        stream = $false
    } | ConvertTo-Json -Depth 10
    $timer = [System.Diagnostics.Stopwatch]::StartNew()
    $r = Invoke-RestMethod -Uri $uri -Method Post -Headers $headers `
        -ContentType 'application/json' -Body $body
    $timer.Stop()
    [PSCustomObject]@{
        Prompt = $prompt
        Seconds = [math]::Round($timer.Elapsed.TotalSeconds, 2)
        InputTokens = $r.usage.prompt_tokens
        OutputTokens = $r.usage.completion_tokens
        TokensPerSecond = [math]::Round($r.usage.completion_tokens / $timer.Elapsed.TotalSeconds, 2)
        FinishReason = $r.choices[0].finish_reason
    } | Format-List
}
```

Adjust authentication for NInfer if needed. This measures end-to-end throughput, including network and request overhead, not pure decode speed or time to first token. Repeat runs, warm up both engines, and control reasoning, quantization, power limits and context occupancy for stronger comparisons.

## Basalt documentation findings

The Qwen4 documentation bundled with the release describes 40 layers, 256 routed experts per layer (top 8), native context of 1,048,576 tokens, [NVFP4](ACRONYMS.md#nvfp4) experts, [INT8](ACRONYMS.md#int8) dense projections, and both [MTP](ACRONYMS.md#mtp) and [DFlash 2](ACRONYMS.md#dflash-2) drafters. [DFlash 2](ACRONYMS.md#dflash-2) defaults on a single [GPU](ACRONYMS.md#gpu). [INT8](ACRONYMS.md#int8) KV is recommended; other compressed formats are accepted but not measured on this model in that documentation. Dynamic vision borrows expert-cache slots. The server supports grammar-constrained tool calls by default, reasoning effort and reasoning budgets, model aliases, prompt checkpoints, and context-budget clamping. Lossy routing and relaxed drafting options should remain off for correctness-focused coding.

Developer-reported RTX 5090 benchmarks (400 W, [INT8](ACRONYMS.md#int8) KV, [PLE](ACRONYMS.md#ple) [RAM](ACRONYMS.md#ram), 262144 context, single request; not independent measurements):

| Workload          | No speculation |  [MTP](ACRONYMS.md#mtp) | [DFlash 2](ACRONYMS.md#dflash-2) |
| ----------------- | -------------: | ---: | -------: |
| Conversation      |            313 |  392 |      445 |
| Structured output |            313 |  529 |     1080 |
| Prose             |            313 |  346 |      369 |

Reported prefill: 32,715 [t/s](ACRONYMS.md#t-s) at 16K and 31,173 [t/s](ACRONYMS.md#t-s) at 32K. These are not directly comparable to our short-prompt results. The bundled documentation is the basis for these claims; current upstream releases were not independently rechecked for this report.

## Extended context experiments — December 8, 2026

All runs used the same Windows machine, Basalt release and model pack, [INT8](ACRONYMS.md#int8) KV, [PLE](ACRONYMS.md#ple) in [RAM](ACRONYMS.md#ram), [DFlash 2](ACRONYMS.md#dflash-2), dynamic vision and one request slot. Only the configured context limit was changed. The `/v1/models` endpoint confirmed each new capacity. The operator chose to return to 524288 for daily use after the million-token experiment.

### Idle memory and short-prompt generation

| Configuration | Context tokens | Idle used [MiB](ACRONYMS.md#mib) | Idle used [GiB](ACRONYMS.md#gib) | Nominal free [MiB](ACRONYMS.md#mib) |
| ------------- | -------------: | ------------: | ------------: | ---------------: |
| NInfer        |         131072 |         31214 |         30.48 |             1393 |
| Basalt        |         131072 |         23192 |         22.65 |             9415 |
| Basalt        |         262144 |         23415 |         22.87 |             9192 |
| Basalt        |         524288 |         23396 |         22.85 |             9211 |
| Basalt        |        1048576 |         23467 |         22.92 |             9140 |

Nominal free memory here is 32607 minus used; live telemetry reports less because of reserved memory. Increasing Basalt's configured capacity eightfold added only 275 [MiB](ACRONYMS.md#mib) at idle, but this does not establish memory use at full occupancy.

| Short-prompt test      | NInfer [131K](ACRONYMS.md#k-m) [t/s](ACRONYMS.md#t-s) | Basalt [131K](ACRONYMS.md#k-m) [t/s](ACRONYMS.md#t-s) | Basalt [262K](ACRONYMS.md#k-m) [t/s](ACRONYMS.md#t-s) | Basalt [262K](ACRONYMS.md#k-m) seconds | Basalt [262K](ACRONYMS.md#k-m) output tokens |
| ---------------------- | --------------: | --------------: | --------------: | ------------------: | ------------------------: |
| [LRU](ACRONYMS.md#lru) cache              |          351.75 |          640.31 |          609.23 |               13.45 |                      8192 |
| ASP.NET Core / [EF](ACRONYMS.md#ef) Core |          378.29 |          738.26 |          733.07 |               10.29 |                      7540 |
| Producer-consumer      |          346.84 |          616.27 |          620.99 |               13.19 |                      8192 |
| Mean of rates          |          358.96 |          664.95 |          654.43 |                     |                           |

At [262K](ACRONYMS.md#k-m) the mean rate was 1.58% below the [131K](ACRONYMS.md#k-m) Basalt run and 82.31% above NInfer. Total time was 36.93 seconds. Finish reasons were length, stop, length. This small difference is within plausible run-to-run variation. No equivalent short-prompt generation test was recorded at [524K](ACRONYMS.md#k-m) or [1M](ACRONYMS.md#k-m).

![Whole-GPU memory snapshots and sampled peaks; idle does not imply full context allocation.](images/memory-1796793735163-3.png)

*Whole-[GPU](ACRONYMS.md#gpu) memory snapshots and sampled peaks; idle does not imply full context allocation.*

![Advertised context capacity, not a retrieval accuracy measurement.](images/capacity-1796793735164-4.png)

*Advertised context capacity, not a retrieval accuracy measurement.*

### Long-context workload and results

The workload generated numbered C# classes with identical unsynchronized Dictionary access and asked for a three-sentence review. Temperature 0, reasoning_effort none, max_tokens 512, nonstreaming. Effective input throughput is reported prompt tokens divided by total client request duration, not isolated prefill speed. All successful responses reported zero cached tokens and correctly identified the shared bug; this repetitive workload is not a retrieval or reasoning stress test.

| Classes | Input tokens | [262K](ACRONYMS.md#k-m) run 1 seconds / [t/s](ACRONYMS.md#t-s) | [262K](ACRONYMS.md#k-m) run 2 seconds / [t/s](ACRONYMS.md#t-s) | [524K](ACRONYMS.md#k-m) seconds / [t/s](ACRONYMS.md#t-s) | [1M](ACRONYMS.md#k-m) seconds / [t/s](ACRONYMS.md#t-s) | Output tokens ([1M](ACRONYMS.md#k-m)) |
| ------: | -----------: | -----------------------: | -----------------------: | -----------------: | ---------------: | -----------------: |
|     100 |         9931 |          0.91 / 10964.50 |          0.98 / 10131.68 |     2.73 / 3642.19 |   1.27 / 7821.65 |                128 |
|     500 |        50331 |          2.03 / 24771.07 |          3.47 / 14504.60 |    2.08 / 24245.08 |  2.02 / 24893.24 |                103 |
|    1000 |       100831 |          3.63 / 27776.46 |          4.23 / 23854.59 |    4.11 / 24508.87 |  3.68 / 27420.74 |                 95 |
|    2000 |       203831 |          7.44 / 27385.71 |          9.49 / 21472.40 |    8.65 / 23554.70 |  7.09 / 28741.09 |                 90 |
|    3000 |       306831 |                 Rejected |                 Rejected |   11.66 / 26309.39 | 11.62 / 26404.55 |                116 |
|    4000 |       409831 |                        — |                        — |   19.47 / 21050.19 | 16.41 / 24975.18 |                 94 |
|    4800 |       492231 |                        — |                        — |   25.84 / 19049.65 | 20.77 / 23697.69 |                 92 |
|    6000 |       615831 |                        — |                        — |                  — | 27.85 / 22113.51 |                 94 |
|    8000 |       821831 |                        — |                        — |                  — | 42.39 / 19388.59 |                102 |
|   10000 |      1027831 |                        — |                        — |                  — | 60.93 / 16868.06 |                 85 |

All successful long-context requests finished with `stop`. The first [262K](ACRONYMS.md#k-m) script incorrectly reused the previous response after [HTTP](ACRONYMS.md#http) 400; its spurious 303725.63 [t/s](ACRONYMS.md#t-s) result is excluded. The revised script uses `-ErrorAction Stop`, resets the response, catches failures and exports successful rows. The second [262K](ACRONYMS.md#k-m) run confirmed the rejection and demonstrated variability; repeat and use medians for stronger comparisons.

The [524K](ACRONYMS.md#k-m) run completed 7/7 requests, reaching 93.89% of context. The [1M](ACRONYMS.md#k-m) run completed 10/10, reaching 98.02% of context with 1,027,831 input tokens and 85 output tokens. Effective throughput peaked at 28,741.09 [t/s](ACRONYMS.md#t-s) around 204K, then declined to 16,868.06 [t/s](ACRONYMS.md#t-s) at the largest prompt. No abrupt throughput collapse was observed. No NInfer long-context comparison was performed.

![Effective input throughput including network and answer generation; rejected requests omitted.](images/prefill-1796793735164-5.png)

*Effective input throughput including network and answer generation; rejected requests omitted.*

![End-to-end request duration for successful long-context tests.](images/latency-1796793735164-6.png)

*End-to-end request duration for successful long-context tests.*

### [GPU](ACRONYMS.md#gpu) telemetry under load

| Metric                          |              [524K](ACRONYMS.md#k-m) run |                [1M](ACRONYMS.md#k-m) run |
| ------------------------------- | --------------------: | --------------------: |
| Peak sampled [VRAM](ACRONYMS.md#vram) used          | 30144 [MiB](ACRONYMS.md#mib) (29.44 [GiB](ACRONYMS.md#gib)) | 31699 [MiB](ACRONYMS.md#mib) (30.96 [GiB](ACRONYMS.md#gib)) |
| Minimum sampled free [VRAM](ACRONYMS.md#vram)       |              2044 [MiB](ACRONYMS.md#mib) |               489 [MiB](ACRONYMS.md#mib) |
| Peak [GPU](ACRONYMS.md#gpu) core temperature       |                  66 C |                  71 C |
| Peak sampled power              |              576.17 W |              577.28 W |
| Peak utilization                |                  100% |                  100% |
| Mean power at utilization >=95% |        Not calculated |              548.80 W |

The [1M](ACRONYMS.md#k-m) figures were recomputed from the supplied `gpu-1m-benchmark.csv`: 413 samples, 2026-12-08 16:03:33.001 through 16:10:29.180 ([GPU](ACRONYMS.md#gpu) machine clock), approximately one-second sampling. The [524K](ACRONYMS.md#k-m) figures come from the pasted monitoring output. Short-lived peaks may have been missed. The 575 W configured power cap was approached frequently; sampled power can slightly exceed it. Core temperatures alone cannot rule out other thermal or power limits.

At [524K](ACRONYMS.md#k-m), 28894 [MiB](ACRONYMS.md#mib) remained allocated immediately after the intensive workload; at [1M](ACRONYMS.md#k-m), roughly 30.6–30.9 [GiB](ACRONYMS.md#gib) remained allocated during subsequent idle readings. This is consistent with retained context or reusable buffers but does not establish their purpose. Expert residency under the largest requests, host [RAM](ACRONYMS.md#ram) usage, and actual KV placement were not recorded. Do not infer that all experts stayed on [GPU](ACRONYMS.md#gpu) merely from successful inference or utilization.

![Sampled GPU memory usage across the entire monitoring session.](images/telemetry-vram-1796793735164-7.png)

*Sampled [GPU](ACRONYMS.md#gpu) memory usage across the entire monitoring session.*

![Reported free GPU memory, including the lowest sampled headroom.](images/telemetry-free-1796793735164-8.png)

*Reported free [GPU](ACRONYMS.md#gpu) memory, including the lowest sampled headroom.*

![Sampled GPU utilization.](images/telemetry-util-1796793735164-9.png)

*Sampled [GPU](ACRONYMS.md#gpu) utilization.*

![Sampled GPU board power.](images/telemetry-power-1796793735164-10.png)

*Sampled [GPU](ACRONYMS.md#gpu) board power.*

![Sampled GPU core temperature.](images/telemetry-temp-1796793735164-11.png)

*Sampled [GPU](ACRONYMS.md#gpu) core temperature.*

### Reproduce the extended test

Save as `benchmark-context.ps1` on the development desktop. The following reproduces the original workload with corrected error handling and skips sizes estimated to exceed the advertised capacity. Estimates are based on the observed token counts, not an exact tokenizer. For the original [1M](ACRONYMS.md#k-m) run all ten sizes were attempted.

```powershell
$baseUrl = "http://10.168.168.125:8080/v1"
$headers = @{ Authorization = "Bearer $env:COPILOT_PROVIDER_API_KEY" }
$models = Invoke-RestMethod -Uri "$baseUrl/models" -Headers $headers -ErrorAction Stop
$contextSize = $models.data[0].meta.n_ctx
$results = @()
foreach ($count in @(100, 500, 1000, 2000, 3000, 4000, 4800, 6000, 8000, 10000)) {
    if (($count * 104 + 512) -gt $contextSize) { continue }
    $sb = [System.Text.StringBuilder]::new()
    for ($i = 0; $i -lt $count; $i++) {
        [void]$sb.AppendLine(@"
public class Service$i
{
    private readonly Dictionary<int, string> _cache = new();

    public string GetValue(int id)
    {
        if (_cache.TryGetValue(id, out var value))
            return value;

        value = $"Service$i-{id}";
        _cache[id] = value;
        return value;
    }

    public void Clear()
    {
        _cache.Clear();
    }
}
"@)
    }
    $prompt = @"
Review the following C# source code.
Identify the common thread-safety problem.
Answer in no more than three sentences.

$($sb.ToString())
"@
    $body = @{
        model = "qwen4-35b-a3b"
        messages = @(@{ role = "user"; content = $prompt })
        temperature = 0
        reasoning_effort = "none"
        max_tokens = 512
        stream = $false
    } | ConvertTo-Json -Depth 10 -Compress
    $r = $null
    $timer = [System.Diagnostics.Stopwatch]::StartNew()
    try {
        $r = Invoke-RestMethod -Uri "$baseUrl/chat/completions" -Method Post `
            -Headers $headers -ContentType "application/json" -Body $body `
            -TimeoutSec 600 -ErrorAction Stop
        $timer.Stop()
        $result = [PSCustomObject]@{
            Classes = $count
            InputTokens = $r.usage.prompt_tokens
            OutputTokens = $r.usage.completion_tokens
            CachedTokens = $r.usage.prompt_tokens_details.cached_tokens
            Seconds = [math]::Round($timer.Elapsed.TotalSeconds, 2)
            EffectiveInputTPS = [math]::Round($r.usage.prompt_tokens / $timer.Elapsed.TotalSeconds, 2)
            FinishReason = $r.choices[0].finish_reason
            Answer = $r.choices[0].message.content
        }
        $results += $result
        $result | Format-List
    } catch {
        $timer.Stop()
        Write-Warning "Request failed for ${count} classes: $_"
        break
    }
}
$results | Format-Table Classes, InputTokens, OutputTokens, CachedTokens, Seconds, EffectiveInputTPS, FinishReason -AutoSize
$results | Export-Csv "basalt-context-$contextSize-$(Get-Date -Format 'yyyyMMdd-HHmmss').csv" -NoTypeInformation
```

On the [GPU](ACRONYMS.md#gpu) machine, start telemetry before the benchmark and stop with Ctrl+C afterward:

```powershell
nvidia-smi --query-gpu=timestamp,memory.used,memory.free,utilization.gpu,power.draw,temperature.gpu --format=csv -l 1 |
    Tee-Object -FilePath C:\Basalt\gpu-1m-benchmark.csv
```

### Remaining validation and recommendation

- Use 524288 for daily development: nearly 492K input tokens demonstrated, with 2044 [MiB](ACRONYMS.md#mib) minimum sampled free [VRAM](ACRONYMS.md#vram) versus 489 [MiB](ACRONYMS.md#mib) at [1M](ACRONYMS.md#k-m).
- Test unique needles at 5%, 25%, 50%, 75% and 95% of context, including cross-file reasoning and planted bugs. Score exact retrieval against known answers.
- Measure long-context decode, time to first token, cached follow-up requests, system [RAM](ACRONYMS.md#ram) and expert residency. Test image inputs under memory pressure.
- Verify Copilot's own context limit, compaction behavior, tool calls, build success and unit tests. The server advertising [1M](ACRONYMS.md#k-m) does not prove Copilot uses it.
- Keep [INT8](ACRONYMS.md#int8) KV and exact routing/drafting settings for now; lower precision and offloading alternatives were discussed but not benchmarked.
- Rotate the previously exposed [API](ACRONYMS.md#api) key; no actual key is included in this report.

## Next steps

Keep NInfer as a fallback while validating Basalt in everyday development.

- Use `--max-context 524288` for daily development. The [1M](ACRONYMS.md#k-m) synthetic workload succeeded but left very little [VRAM](ACRONYMS.md#vram) headroom; it is not yet a validated production configuration.
- Measure cold and cached prefill at 8K, 16K, 32K, 64K and 128K; measure streaming time to first token and decode separately.
- Measure peak [VRAM](ACRONYMS.md#vram), system [RAM](ACRONYMS.md#ram) and power during populated long contexts.
- Compare real Copilot coding tasks in identical repository snapshots; build and run tests, verify tool calls and image inputs.
- Match reasoning settings and output budgets; save outputs and repeat tests to establish variability and quality.

**Conclusion:** Basalt is a promising replacement for NInfer on this Windows RTX 5090 system, with approximately 1.85x mean measured throughput and substantial idle [VRAM](ACRONYMS.md#vram) savings. Production suitability remains conditional on correctness, stability, long-context retrieval, caching and real Copilot workloads. Synthetic long-context ingestion has now been demonstrated up to 1,027,831 input tokens.
