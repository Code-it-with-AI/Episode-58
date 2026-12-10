# Basalt vs. llama.cpp on a 16 GB RTX 5080

Rocky's companion measurements to the [episode report](README.md). Carl's report runs Qwen4-35B-A3B on a 32 GB RTX 5090 and compares Basalt with NInfer. This one runs the same model on a 16 GB RTX 5080, where the model does not fit in [VRAM](ACRONYMS.md#vram), and compares Basalt with llama.cpp. It also covers what it took to get Qwen4 running in each engine on Windows.

## Summary

- **Basalt finished the 34-task quality suite 4.7× faster than llama.cpp** (4.0 vs. 18.7 minutes), scoring 65/68 against 67/68. With two samples per task at temperature 1.0, that gap is within noise.
- **Generation speed:** 328 vs. 69 [t/s](ACRONYMS.md#t-s) on prose and 451 vs. 71 [t/s](ACRONYMS.md#t-s) on code (thinking off).
- **Prompt reading:** 7,016 vs. 1,206 [t/s](ACRONYMS.md#t-s) at [32K](ACRONYMS.md#k-m) tokens. Later the same evening, live prompts of 80–[104K](ACRONYMS.md#k-m) read at 16,000–18,700 [t/s](ACRONYMS.md#t-s).
- **Load time:** about 30 seconds for Basalt, about 2 minutes for llama.cpp.
- **Why:** on a 16 GB card neither engine can keep all the experts in [VRAM](ACRONYMS.md#vram). llama.cpp moves whole layers of experts to the [CPU](ACRONYMS.md#cpu), so every token pays for system [RAM](ACRONYMS.md#ram). Basalt keeps the experts each conversation actually uses in [VRAM](ACRONYMS.md#vram), and over 90% of expert lookups (usually 96–99%) were served from the card. Its [DFlash 2](ACRONYMS.md#dflash-2) drafter then multiplies the speed.
- **Parallel requests:** 2 slots worked well under live agent traffic. 4 slots made long, uncached prompts collapse (547 [t/s](ACRONYMS.md#t-s) and client timeouts), so the configuration went back to 1 slot by default, with 2 being tried.

## Hardware and software

- NVIDIA GeForce RTX 5080, 16,303 [MiB](ACRONYMS.md#mib) [VRAM](ACRONYMS.md#vram), on a [PCIe](ACRONYMS.md#pcie) 4.0 board.
- AMD Ryzen 9 5900X (Zen 3, no [AVX-512](ACRONYMS.md#avx-512)); 64 GB [DDR4](ACRONYMS.md#ddr4) running at 2666 (about 42.7 GB/s theoretical).
- Windows 11; NVIDIA driver 621.47, [CUDA](ACRONYMS.md#cuda) 13.5. Nobody logged in to the console during the tests, so the desktop took no [VRAM](ACRONYMS.md#vram).
- **Basalt** 0.7.1 Windows x64 release, `Qwen4-35B-A3B-NVFP4.basalt` (32.0 [GiB](ACRONYMS.md#gib)), [INT8](ACRONYMS.md#int8) [KV cache](ACRONYMS.md#kv-cache), [DFlash 2](ACRONYMS.md#dflash-2), [PLE](ACRONYMS.md#ple) table in [RAM](ACRONYMS.md#ram).
- **llama.cpp** build b13077 (Windows [CUDA](ACRONYMS.md#cuda) 13.5), unsloth `Qwen4-35B-A3B-UD-IQ4_XS` [GGUF](ACRONYMS.md#gguf): 19.1 [GiB](ACRONYMS.md#gib) of model plus a 10.7 [GiB](ACRONYMS.md#gib) n-gram table, q8_0 [KV cache](ACRONYMS.md#kv-cache).
- Both at 131,072 ([128K](ACRONYMS.md#k-m)) tokens of context, one request at a time unless noted.

## Getting Qwen4 running in llama.cpp

1. **A new build was required.** Qwen4's architecture (`qwen4exp`) arrived in llama.cpp pull request #33626, merged December 3, 2026. Older builds cannot load the model, so this needed build b13077.
2. **The [GGUF](ACRONYMS.md#gguf) comes in two files.** The second file is the 10.7 [GiB](ACRONYMS.md#gib) n-gram table. llama.cpp finds it automatically when given the first file. Memory-mapped, lazy loading plus an override that keeps the table off the [GPU](ACRONYMS.md#gpu) (`--load-mode mmap --lazy-mode on -ot per_layer_token_embd=CPU`) reads only the table rows a prompt touches.
3. **Expert offload had to be tuned by hand.** On 16 GB, `--n-cpu-moe N` moves the experts of N layers to the [CPU](ACRONYMS.md#cpu). Too few and [VRAM](ACRONYMS.md#vram) fills; too many and generation slows. [VRAM](ACRONYMS.md#vram) use alone does not show which, so each setting was measured:

| Context | Layers on [CPU](ACRONYMS.md#cpu) | Short replies, [t/s](ACRONYMS.md#t-s) | Long prompt: read / generate, [t/s](ACRONYMS.md#t-s) | [VRAM](ACRONYMS.md#vram) used |
| ------: | ------------: | -----------------: | --------------------------------: | --------: |
| [64K](ACRONYMS.md#k-m) | 14 | 72 | 1,283 / 69 ([32K](ACRONYMS.md#k-m) prompt) | 14.7 GB |
| [64K](ACRONYMS.md#k-m) | 12 | 80 | 1,427 / 74 ([32K](ACRONYMS.md#k-m) prompt) | 15.5 GB |
| [64K](ACRONYMS.md#k-m) | 11 | 83 | 1,481 / 77 ([32K](ACRONYMS.md#k-m) prompt) | 15.9 GB (370 [MiB](ACRONYMS.md#mib) free) |
| [128K](ACRONYMS.md#k-m) | 12 | 77 | **206** / 57 ([100K](ACRONYMS.md#k-m) prompt) | 15.9 GB, at the limit |
| [128K](ACRONYMS.md#k-m) | 14 | 74 | 1,316 / 65 ([100K](ACRONYMS.md#k-m) prompt) | 15.8 GB |
| **[128K](ACRONYMS.md#k-m)** | **15** | **72** | **1,232 / 62** ([100K](ACRONYMS.md#k-m) prompt) | **15.4 GB (chosen)** |

   The [128K](ACRONYMS.md#k-m), 12-layer row looks fine on short replies, but long prompts collapse because memory sits at the card's limit.

4. **[MTP](ACRONYMS.md#mtp) made llama.cpp slower.** The [GGUF](ACRONYMS.md#gguf) includes an [MTP](ACRONYMS.md#mtp) head. It got about 53% of its drafts accepted, and with experts on the [CPU](ACRONYMS.md#cpu) verifying the drafts cost more than they saved: short replies fell from 80 to 64 [t/s](ACRONYMS.md#t-s) and prompt reading roughly halved. It stayed off.

## Getting Qwen4 running in Basalt

1. **Download:** the 32.0 [GiB](ACRONYMS.md#gib) pack from Hugging Face, plus the 114 MB Windows release [ZIP](ACRONYMS.md#zip). Both were checked against their published [SHA-256](ACRONYMS.md#sha-256) hashes. The pack came down at about 10 MiB/s from a single connection, so roughly 50 minutes.
2. **The release [ZIP](ACRONYMS.md#zip) has no [CUDA](ACRONYMS.md#cuda) runtime.** Basalt needs `cudart64_13.dll`, `cublas64_13.dll` and `cublasLt64_13.dll` on the [PATH](ACRONYMS.md#path). The copies shipped with llama.cpp's [CUDA](ACRONYMS.md#cuda) 13.5 build worked.
3. **Python environment:** `python -m venv .venv` and `pip install -r requirements.txt`. The requirements are light (no PyTorch). On Windows, pass the virtual environment's interpreter explicitly with `--python .venv\Scripts\python.exe`.
4. **Use a fast disk.** The n-gram table's default `--ple-io direct` reads rows straight from disk during generation. The first download target was a budget [SATA](ACRONYMS.md#sata) [SSD](ACRONYMS.md#ssd), so the pack moved to an [NVMe](ACRONYMS.md#nvme) drive and ran with `--ple-io ram`, which locks the 10.7 [GiB](ACRONYMS.md#gib) table in [RAM](ACRONYMS.md#ram).
5. **It loads in 28–38 seconds:** 13.1 [GiB](ACRONYMS.md#gib) onto the [GPU](ACRONYMS.md#gpu) and 6.5 [GiB](ACRONYMS.md#gib) of experts into [RAM](ACRONYMS.md#ram). The server process held about 32 GB of system [RAM](ACRONYMS.md#ram) in total.
6. **Wait for `"loaded": true`.** Basalt's `/health` endpoint answers `"status": "ok"` as soon as its web server starts, while the weights are still loading. A script that waits for "ok" will send requests too early.
7. **Remote clients got [HTTP](ACRONYMS.md#http) 403 at first.** Basalt's [DNS](ACRONYMS.md#dns)-rebinding protection refuses requests whose Host header is a name it does not know. IP addresses and `localhost` pass, but a [VPN](ACRONYMS.md#vpn) host name or a Kubernetes Service name does not. Each such name needs `--allowed-host NAME`, or set an [API](ACRONYMS.md#api) key, which turns the check off.
8. **Any model name works.** With one model configured, Basalt answers whatever `model` a request names, as llama.cpp does.
9. **Thinking is capped automatically.** Basalt limits thinking so a reply keeps room for its answer: at a 16,000-token limit, thinking stops at 11,984 tokens. llama.cpp has no such cap. It did not affect these tests, where the longest llama.cpp reply was 9,289 tokens.
10. **A Windows launch pitfall.** Starting Basalt in the background with PowerShell's `Start-Process -RedirectStandardOutput` lets it inherit the caller's output handle, so a script whose output is piped never finishes. Redirecting inside `cmd.exe /s /c "... > log 2>&1"` under a plain `Start-Process` avoids it.

## Measured speed

The same requests to each engine, timed by a client that streams each reply. On llama.cpp the client's figures matched the server's own timings to within 0.1 [t/s](ACRONYMS.md#t-s).

| Request | llama.cpp | Basalt, no drafter | **Basalt, [DFlash 2](ACRONYMS.md#dflash-2)** |
| ------- | --------: | -----------------: | -------------------: |
| 200-word essay, generation | 69 | 198 | **328** |
| Code, thinking off, generation | 71 | 193 | **451** |
| [32K](ACRONYMS.md#k-m) prompt: read | 1,206 | **14,826** | 7,016 |
| [32K](ACRONYMS.md#k-m) prompt: generation | 68 | 145 | 150 |
| [100K](ACRONYMS.md#k-m) prompt: read | 1,221 | **7,030** | 4,208 |
| [100K](ACRONYMS.md#k-m) prompt: generation | 65 | 95 | 216 |
| Found the fact planted in the [32K](ACRONYMS.md#k-m) and [100K](ACRONYMS.md#k-m) prompts | yes, yes | yes, yes | yes, yes |
| Load time | ~2 min | 28 s | 38 s |

All figures are [t/s](ACRONYMS.md#t-s) except the last two rows. The answers to the long prompts were only 26–37 tokens, so those generation figures are noisy; the essay and code rows are the generation figures to trust.

**Why Basalt is faster on the same card,** from its own per-request log:

- **Expert cache instead of layer offload.** Qwen4 routes each token to 8 of 256 experts per layer, and the same experts keep coming up. Basalt keeps those in [VRAM](ACRONYMS.md#vram): 97–99% of expert lookups hit on short prompts and 87–95% on long ones. Without any drafting it generated about 195 [t/s](ACRONYMS.md#t-s) against llama.cpp's 70.
- **Drafting that pays off.** [DFlash 2](ACRONYMS.md#dflash-2) drafts 7 tokens at a time; 67–88% of drafts were accepted, for 2.6–4.7 tokens per step. Code gained most (2.3×) and prose less (1.65×). By comparison, llama.cpp's [MTP](ACRONYMS.md#mtp) reached only 53% here and was a net loss.
- **The drafter costs prompt-reading speed.** It takes about 1 [GiB](ACRONYMS.md#gib) of [VRAM](ACRONYMS.md#vram) from the expert cache, which halved long-prompt reading in this test (14,826 vs. 7,016 [t/s](ACRONYMS.md#t-s) at [32K](ACRONYMS.md#k-m)). For long-document work without much output, `--spec 0` turns it off.
- **Prompt-reading speed varied a lot between runs.** The first [100K](ACRONYMS.md#k-m) test read at 4,208 [t/s](ACRONYMS.md#t-s), but later the same evening prompts of 80–[104K](ACRONYMS.md#k-m) read at 16,000–18,700 [t/s](ACRONYMS.md#t-s) with the drafter on. The difference was not investigated.

## Measured quality

The same 34 machine-graded tasks for every run (code with hidden unit tests, reasoning, instruction following, tool calls and long-document lookup), 2 samples each, a 16,000-token limit, thinking on, and each engine's default sampling (temperature 1.0, top-p 0.95, top-k 20). Qwen3.8-27B is the dense model this machine served before.

| | Qwen3.8-27B (llama.cpp) | Qwen4 (llama.cpp) | **Qwen4 (Basalt)** |
| - | ----------------------: | ----------------: | -----------------: |
| Code | 16/28 | 27/28 | 26/28 |
| Reasoning | 16/16 | 16/16 | 16/16 |
| Instruction following | 10/10 | 10/10 | 10/10 |
| Tool calls | 10/10 | 10/10 | 9/10 |
| Long document | 4/4 | 4/4 | 4/4 |
| **Total** | 56/68 (82%) | 67/68 (99%) | **65/68 (96%)** |
| Wall time | 60.0 min | 18.7 min | **4.0 min** |
| Replies cut off at the limit | 11 | 0 | 0 |

Basalt's three misses look like normal model variance rather than engine problems. Two were finished code with ordinary logic errors. The third was a tool task where the model made one correct call instead of two in parallel; the other sample of the same task made both. The two runs also used different 4-bit formats (Basalt's [NVFP4](ACRONYMS.md#nvfp4) vs. the [GGUF](ACRONYMS.md#gguf)'s [IQ4_XS](ACRONYMS.md#iq4-xs)). Basalt's documentation notes that quality is not measured on Windows upstream; this suite is the only Windows check here, and it passed.

## Parallel requests

Basalt serves several requests at once from one [GPU](ACRONYMS.md#gpu): continuous batching up to `--max-running N` slots, with a shared, elastic [KV cache](ACRONYMS.md#kv-cache) pool.

With short prompts (800-token code or 600-token essays), more slots never slowed a single request, and combined throughput rose:

| Slots | Requests at once | Combined [t/s](ACRONYMS.md#t-s) (code / essay) | Each request, [t/s](ACRONYMS.md#t-s) (code / essay) |
| ----: | ---------------: | --------------------------: | -------------------------------: |
| 1 | 1 | 356 / 239 | 390 / 259 |
| 4 | 4 | 522 / 487 | 139–145 / 138–139 |
| 8 | 8 | 581 / 603 | 76–84 / 83–90 |

**Long prompts told a different story.** With 4 slots, a real agent workload sending uncached prompts of about [80K](ACRONYMS.md#k-m) tokens slowed to 547 [t/s](ACRONYMS.md#t-s): 147 seconds per prompt. The client timed out and retried indefinitely. Basalt's log showed other conversations' [KV cache](ACRONYMS.md#kv-cache) moving in and out of [VRAM](ACRONYMS.md#vram) while two long prompts were being read. With 1 slot, the same kind of prompt read in 4.8 seconds (17,894 [t/s](ACRONYMS.md#t-s)).

**2 slots held up** in the same situation: two uncached long prompts sent together ([104K](ACRONYMS.md#k-m) and [32K](ACRONYMS.md#k-m) tokens), a third forcing a conversation out to [RAM](ACRONYMS.md#ram), and 4 minutes of live agent traffic (27 requests, prompts up to [96K](ACRONYMS.md#k-m), both slots busy). Prompts read at 16,000–19,000 [t/s](ACRONYMS.md#t-s), follow-up turns started in 0.1–0.3 seconds, and nothing was cancelled. Why 4 slots break down where 2 do not was not determined. The lesson: test slot counts with long, uncached prompts arriving together, not short ones.

## Caveats

- Basalt is a few weeks old and has shipped releases every few days, several of them fixing regressions from the release before. These results are for 0.7.1 only.
- Basalt runs only its own `.basalt` packs. [GGUF](ACRONYMS.md#gguf) files cannot be reused, and the dense Qwen3.8-27B pack (19.7 [GiB](ACRONYMS.md#gib)) does not fit on a 16 GB card.
- All measurements were taken with nobody logged in to the console. A Windows desktop session takes [VRAM](ACRONYMS.md#vram); llama.cpp's fixed expert offload would then need re-tuning, while Basalt sizes its expert cache to the free [VRAM](ACRONYMS.md#vram) at start. The latter was not tested.
- The llama.cpp baseline here offloads experts to slow [DDR4](ACRONYMS.md#ddr4). On a card that holds the whole model, the gap would be smaller. Carl's 5090 results against NInfer are the better guide for that case.
