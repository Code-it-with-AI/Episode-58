# Basalt vs. llama.cpp on a 16 GB RTX 5080

Rocky's companion measurements to the [episode report](README.md). Carl's report runs Qwen4-35B-A3B on a 32 GB RTX 5090 and compares Basalt with NInfer. This one runs the same model on a 16 GB RTX 5080, where the model does not fit in [VRAM](ACRONYMS.md#vram), and compares Basalt with llama.cpp. It also covers what it took to get Qwen4 running in each engine on Windows.

## Summary

- **Basalt finished the 34-task quality suite 4.7× faster than llama.cpp** (4.0 vs. 18.7 minutes), scoring 65/68 against 67/68. With two samples per task at temperature 1.0, that gap is within noise.
- **Generation speed:** 328 vs. 69 [t/s](ACRONYMS.md#t-s) on prose and 451 vs. 71 [t/s](ACRONYMS.md#t-s) on code (thinking off).
- **Prompt reading:** 7,016 vs. 1,206 [t/s](ACRONYMS.md#t-s) at [32K](ACRONYMS.md#k-m) tokens. Later the same evening, live prompts of 80–[104K](ACRONYMS.md#k-m) read at 16,000–18,700 [t/s](ACRONYMS.md#t-s).
- **Load time:** about 30 seconds for Basalt, about 2 minutes for llama.cpp.
- **Why:** on a 16 GB card neither engine can keep all the experts in [VRAM](ACRONYMS.md#vram). llama.cpp moves whole layers of experts to the [CPU](ACRONYMS.md#cpu), so every token pays for system [RAM](ACRONYMS.md#ram). Basalt keeps the experts each conversation actually uses in [VRAM](ACRONYMS.md#vram), and over 90% of expert lookups (usually 96–99%) were served from the card. Its [DFlash 2](ACRONYMS.md#dflash-2) drafter then multiplies the speed.
- **Parallel requests:** 2 slots worked well under live agent traffic at [128K](ACRONYMS.md#k-m). 4 slots made long, uncached prompts collapse (547 [t/s](ACRONYMS.md#t-s) and client timeouts).
- **[256K](ACRONYMS.md#k-m) context works, once Basalt leaves room for it.** A [250K](ACRONYMS.md#k-m)-token prompt read at 17,635 [t/s](ACRONYMS.md#t-s), and the fact planted in it was found. But Basalt's [KV cache](ACRONYMS.md#kv-cache) pool grows as conversations get longer, and when it outgrew the [VRAM](ACRONYMS.md#vram) Basalt had left free at start, Windows quietly backed the rest with system [RAM](ACRONYMS.md#ram). Prompt reading fell to about 600–1,400 [t/s](ACRONYMS.md#t-s) and generation to about 40 [t/s](ACRONYMS.md#t-s), with no error anywhere. Leaving 5,300 [MiB](ACRONYMS.md#mib) free (`--vram-reserve-mib 5300`) fixed it for 2 slots of [256K](ACRONYMS.md#k-m) each, at a cost of about 17–35% in generation speed. A 4-bit [KV cache](ACRONYMS.md#kv-cache) format (`--kv q4_0`) then shrank the pool enough to need only 3,000 [MiB](ACRONYMS.md#mib) free, which won most of that speed back with no measured quality loss. The same spill probably explains the 4-slot collapse.

## Hardware and software

- NVIDIA GeForce RTX 5080, 16,303 [MiB](ACRONYMS.md#mib) [VRAM](ACRONYMS.md#vram), on a [PCIe](ACRONYMS.md#pcie) 4.0 board.
- AMD Ryzen 9 5900X (Zen 3, no [AVX-512](ACRONYMS.md#avx-512)); 64 GB [DDR4](ACRONYMS.md#ddr4) running at 2666 (about 42.7 GB/s theoretical).
- Windows 11; NVIDIA driver 621.47, [CUDA](ACRONYMS.md#cuda) 13.5. Nobody logged in to the console during the tests, so the desktop took no [VRAM](ACRONYMS.md#vram).
- **Basalt** 0.7.1 Windows x64 release, `Qwen4-35B-A3B-NVFP4.basalt` (32.0 [GiB](ACRONYMS.md#gib)), [INT8](ACRONYMS.md#int8) [KV cache](ACRONYMS.md#kv-cache), [DFlash 2](ACRONYMS.md#dflash-2), [PLE](ACRONYMS.md#ple) table in [RAM](ACRONYMS.md#ram).
- **llama.cpp** build b13077 (Windows [CUDA](ACRONYMS.md#cuda) 13.5), unsloth `Qwen4-35B-A3B-UD-IQ4_XS` [GGUF](ACRONYMS.md#gguf): 19.1 [GiB](ACRONYMS.md#gib) of model plus a 10.7 [GiB](ACRONYMS.md#gib) n-gram table, q8_0 [KV cache](ACRONYMS.md#kv-cache).
- Both at 131,072 ([128K](ACRONYMS.md#k-m)) tokens of context, one request at a time unless noted. [Going to 256K context](#going-to-256k-context) lists its own settings.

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

**2 slots held up** in the same situation: two uncached long prompts sent together ([104K](ACRONYMS.md#k-m) and [32K](ACRONYMS.md#k-m) tokens), a third forcing a conversation out to [RAM](ACRONYMS.md#ram), and 4 minutes of live agent traffic (27 requests, prompts up to [96K](ACRONYMS.md#k-m), both slots busy). Prompts read at 16,000–19,000 [t/s](ACRONYMS.md#t-s), follow-up turns started in 0.1–0.3 seconds, and nothing was cancelled. Why 4 slots broke down where 2 did not was not determined at the time; [the hidden spill](#the-hidden-spill), found the next day at [256K](ACRONYMS.md#k-m), is the likely reason. The lesson: test slot counts with long, uncached prompts arriving together, not short ones.

## Going to [256K](ACRONYMS.md#k-m) context

Qwen4's native context is 262,144 ([256K](ACRONYMS.md#k-m)) tokens, and Basalt reaches it without [YaRN](ACRONYMS.md#yarn). Two things work differently from llama.cpp:

- **`--max-context` is per conversation.** Every slot can reach all of it. In llama.cpp, `-c` is a total divided among the slots.
- **The [KV cache](ACRONYMS.md#kv-cache) pool is elastic.** It holds only what conversations use and grows as they get longer. Basalt's start log shows its ceiling: with [INT8](ACRONYMS.md#int8) entries, 1.5 [GiB](ACRONYMS.md#gib) for one slot of [128K](ACRONYMS.md#k-m), 3.0 [GiB](ACRONYMS.md#gib) for one slot of [256K](ACRONYMS.md#k-m), and 6.0 [GiB](ACRONYMS.md#gib) for two.

### One request at a time

The same planted-fact prompts as above, plus two longer ones:

| Prompt | Read, [t/s](ACRONYMS.md#t-s) | Time to first token | Found the planted fact |
| -----: | --------: | ------------------: | :--------------------- |
| [32K](ACRONYMS.md#k-m) | 17,758 | 1.9 s | yes |
| [100K](ACRONYMS.md#k-m) | 18,136 | 5.9 s | yes |
| 190,467 tokens | 17,859 | 10.9 s | yes |
| **250,467 tokens** | **17,635** | **15.2 s** | **yes** |

Reading speed did not fall with length: a [250K](ACRONYMS.md#k-m) prompt read as fast as a [32K](ACRONYMS.md#k-m) one. Short replies generated as fast as at [128K](ACRONYMS.md#k-m) (254–278 [t/s](ACRONYMS.md#t-s) on the essay, 467 on code).

### The hidden spill

After about 40 minutes of real use at [256K](ACRONYMS.md#k-m) with 1 slot, an opencode session felt stalled. It was not: every request finished, but prompts read at 570–1,400 [t/s](ACRONYMS.md#t-s) instead of about 18,000, and generation ran at 34–48 [t/s](ACRONYMS.md#t-s) instead of about 300. Nothing looked wrong. The [GPU](ACRONYMS.md#gpu) showed 100% busy at only 80 W with normal clocks and no throttling, 95% of expert lookups still hit the card, no experts were crossing [PCIe](ACRONYMS.md#pcie), and no log had an error.

**The cause:** Basalt sizes its expert cache when it starts and leaves `--vram-reserve-mib` free (700 [MiB](ACRONYMS.md#mib) in this setup). The [KV cache](ACRONYMS.md#kv-cache) pool then grows into that space. 700 [MiB](ACRONYMS.md#mib) plus a little slack covered [128K](ACRONYMS.md#k-m)'s 1.5 [GiB](ACRONYMS.md#gib) ceiling, but not [256K](ACRONYMS.md#k-m)'s 3.0 [GiB](ACRONYMS.md#gib). When a conversation outgrew the free space, the Windows driver did not refuse the memory; it backed it with system [RAM](ACRONYMS.md#ram), and every step then paid [PCIe](ACRONYMS.md#pcie) speed for it. This is the same invisible spill llama.cpp suffers when its expert offload is set too low (the [128K](ACRONYMS.md#k-m), 12-layer row above), from a different source.

**How to see it:** the card's memory just reads as nearly full. Windows' per-process counters show the spill: `\GPU Process Memory(*)\Shared Usage` for the Basalt process. Shared usage also counts Basalt's deliberate copies in [RAM](ACRONYMS.md#ram) (about 20.7 GB here: pinned experts plus the n-gram table), so compare it with the value just after start:

| Left free | When | Shared, [MiB](ACRONYMS.md#mib) | On the card, [MiB](ACRONYMS.md#mib) | Prompt read / generation |
| --------: | ---- | ----------: | ---------------: | ------------------------ |
| 700 [MiB](ACRONYMS.md#mib) | just started | 20,737 | 15,080 | |
| 700 [MiB](ACRONYMS.md#mib) | conversation grows from [120K](ACRONYMS.md#k-m) to [132K](ACRONYMS.md#k-m) | **21,019** | | next prompt read at **1,394 [t/s](ACRONYMS.md#t-s)** |
| 700 [MiB](ACRONYMS.md#mib) | 40 minutes in | **21,357** | 15,209 | 570 [t/s](ACRONYMS.md#t-s) / 40 [t/s](ACRONYMS.md#t-s) |
| 2,300 [MiB](ACRONYMS.md#mib) | just started | 20,737 | 13,480 | |
| 2,300 [MiB](ACRONYMS.md#mib) | 5 minutes of opencode, conversations up to [140K](ACRONYMS.md#k-m) | **20,737** | 13,480 | 16,800–18,600 [t/s](ACRONYMS.md#t-s) / 168–277 [t/s](ACRONYMS.md#t-s) |

2 slots at [256K](ACRONYMS.md#k-m) with 700 [MiB](ACRONYMS.md#mib) free also wedged under live traffic: two agent conversations of about [110K](ACRONYMS.md#k-m) plus two test prompts. Reads fell to about 300 [t/s](ACRONYMS.md#t-s), a cancelled request kept its slot, and only a restart cleared it. The 4-slot collapse at [128K](ACRONYMS.md#k-m) (a 6.3 [GiB](ACRONYMS.md#gib) ceiling) fits the same pattern, though it was not re-tested.

### Sizing the reserve

Leave about 700 [MiB](ACRONYMS.md#mib) plus whatever the pool's ceiling exceeds 1.5 [GiB](ACRONYMS.md#gib) by. Every [MiB](ACRONYMS.md#mib) reserved comes out of the expert cache, which costs generation speed.

| Context | Slots | Pool ceiling | `--vram-reserve-mib` |
| ------: | ----: | -----------: | -------------------: |
| [128K](ACRONYMS.md#k-m) | 1 or 2 | 1.5 or 3.1 [GiB](ACRONYMS.md#gib) | 700 (held up under live traffic) |
| [256K](ACRONYMS.md#k-m) | 1 | 3.0 [GiB](ACRONYMS.md#gib) | 2,300 |
| **[256K](ACRONYMS.md#k-m)** | **2** | **6.0 [GiB](ACRONYMS.md#gib)** | **5,300 (chosen)** |

A middle value would spill only when the conversations together outgrow it. With 3,800 [MiB](ACRONYMS.md#mib), for example, that happens past about [390K](ACRONYMS.md#k-m) tokens in total, which two long conversations at once can reach.

### Two slots at [256K](ACRONYMS.md#k-m)

An agent such as opencode switches between conversations (here about [41K](ACRONYMS.md#k-m) and [100K](ACRONYMS.md#k-m)–[140K](ACRONYMS.md#k-m) tokens). With 1 slot only one stays cached, so nearly every turn re-read its whole prompt: 2.5–7.6 seconds even at full speed. With 2 slots, follow-up turns started in about 0.5 seconds. The configuration settled on 2 slots of [256K](ACRONYMS.md#k-m) each, so two long conversations can run at once (two coding agents, or an agent and a chat), with 5,300 [MiB](ACRONYMS.md#mib) left free.

Compared with 2 slots at [128K](ACRONYMS.md#k-m) and 700 [MiB](ACRONYMS.md#mib) free, generation is slower, because the expert cache is about 3 GB smaller:

| | 2 slots, [128K](ACRONYMS.md#k-m), 700 [MiB](ACRONYMS.md#mib) free | 2 slots, [256K](ACRONYMS.md#k-m), 5,300 [MiB](ACRONYMS.md#mib) free |
| - | ----------------------------: | -----------------------------: |
| Essay, generation | 254–278 [t/s](ACRONYMS.md#t-s) | 209–231 [t/s](ACRONYMS.md#t-s) (−17%) |
| Code, generation | 390–467 [t/s](ACRONYMS.md#t-s) | 279 [t/s](ACRONYMS.md#t-s) (−35%) |
| Agent turns, generation | mostly 240–300 [t/s](ACRONYMS.md#t-s) | 169–205 [t/s](ACRONYMS.md#t-s) (about −30%) |
| Expert lookups served from the card | 93–99% | 80–87% |
| Uncached prompt read | 16,000–18,600 [t/s](ACRONYMS.md#t-s) | 18,100 [t/s](ACRONYMS.md#t-s) |
| Follow-up turn, time to first token | 0.1–0.3 s | about 0.5 s |
| Longest conversation | [128K](ACRONYMS.md#k-m) | [256K](ACRONYMS.md#k-m), in both slots at once |

The agent-turn row compares different traffic: conversations up to [96K](ACRONYMS.md#k-m) at [128K](ACRONYMS.md#k-m) against [135K](ACRONYMS.md#k-m)–[158K](ACRONYMS.md#k-m) at [256K](ACRONYMS.md#k-m), and longer conversations generate somewhat slower anyway. The essay and code rows are the clean comparison. Over 6 minutes of opencode with a conversation growing from [135K](ACRONYMS.md#k-m) to [158K](ACRONYMS.md#k-m), shared usage stayed flat (20,570 to 20,588 [MiB](ACRONYMS.md#mib)).

**Both slots long at once:** with two earlier agent conversations still held in the slots, a [250K](ACRONYMS.md#k-m) and a [190K](ACRONYMS.md#k-m) prompt sent at the same moment both found their planted facts, with no spill and no lockup. The two reads competed, though: each ran at about 3,000–4,000 [t/s](ACRONYMS.md#t-s), and the pair took 64 seconds. When only one prompt arrived at a time, each read ran at about 17,000.

### Smaller [KV cache](ACRONYMS.md#kv-cache) formats

The 5,300 [MiB](ACRONYMS.md#mib) reserve exists to hold a 6.0 [GiB](ACRONYMS.md#gib) [INT8](ACRONYMS.md#int8) pool. Basalt also accepts smaller [KV cache](ACRONYMS.md#kv-cache) formats for Qwen4 (`--kv nvfp4`, `q4_0` and `k8v5`), which its documentation lists as accepted but not measured on this model. Each was run with 2 slots at [256K](ACRONYMS.md#k-m), the reserve sized from its own start-log ceiling, and the quality suite at 4 samples per task instead of 2:

| `--kv` | Pool ceiling | Left free | Essay, [t/s](ACRONYMS.md#t-s) | Code, [t/s](ACRONYMS.md#t-s) | Prompt read, [t/s](ACRONYMS.md#t-s) | [250K](ACRONYMS.md#k-m) + [190K](ACRONYMS.md#k-m) at once | Quality |
| ------ | -----------: | --------: | ---------: | --------: | ---------------: | ----------------------------------: | ------: |
| int8 | 6.0 [GiB](ACRONYMS.md#gib) | 5,300 [MiB](ACRONYMS.md#mib) | 187–257 | 268–270 | **16,700–18,100** | 64.5 s | 133/136 |
| k8v5 | 5.4 [GiB](ACRONYMS.md#gib) | 4,700 [MiB](ACRONYMS.md#mib) | 171–249 | 284–301 | 12,000–12,600 | 43 s | 132/136 |
| nvfp4 | 3.7 [GiB](ACRONYMS.md#gib) | 3,000 [MiB](ACRONYMS.md#mib) | 236–321 | 355–364 | 9,700–10,600 | 43 s | **134/136** |
| **q4_0** | 3.7 [GiB](ACRONYMS.md#gib) | 3,000 [MiB](ACRONYMS.md#mib) | 206–317 | **393–394** | 12,600–13,500 | **35 s** | 132/136 |

- **Quality held up.** All four scored 132–134 of 136, with scattered code misses and full marks on long documents; 4 samples at temperature 1.0 cannot separate them. Every format found the fact planted [250K](ACRONYMS.md#k-m) tokens deep. The suite's own long-document tasks are much shorter than that, so a subtle loss at great depth would not show here.
- **The 4-bit formats free about 2.4 GB for the expert cache.** Code generation was about 45% faster with `q4_0` than with int8, and prose about 15–25% faster, close to the 2-slot [128K](ACRONYMS.md#k-m) figures above.
- **Prompt reading is slower.** int8 has the fastest kernel for reading prompts. A [250K](ACRONYMS.md#k-m) prompt took 19.4 seconds with `q4_0` against 15.0 with int8.
- **Slots still batch.** Basalt's documentation says that with these formats, another model's slots take turns instead of running together. With Qwen4 they did not: two code requests at once generated 326 [t/s](ACRONYMS.md#t-s) combined with `q4_0`, against 250 with int8.

After these tests the server was left running `--kv q4_0` with 3,000 [MiB](ACRONYMS.md#mib) free.

## Caveats

- Basalt is a few weeks old and has shipped releases every few days, several of them fixing regressions from the release before. These results are for 0.7.1 only.
- Basalt runs only its own `.basalt` packs. [GGUF](ACRONYMS.md#gguf) files cannot be reused, and the dense Qwen3.8-27B pack (19.7 [GiB](ACRONYMS.md#gib)) does not fit on a 16 GB card.
- All measurements were taken with nobody logged in to the console. A Windows desktop session takes [VRAM](ACRONYMS.md#vram); llama.cpp's fixed expert offload would then need re-tuning, while Basalt sizes its expert cache to the free [VRAM](ACRONYMS.md#vram) at start. The latter was not tested.
- The llama.cpp baseline here offloads experts to slow [DDR4](ACRONYMS.md#ddr4). On a card that holds the whole model, the gap would be smaller. Carl's 5090 results against NInfer are the better guide for that case.
