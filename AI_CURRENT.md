# AI Current — Episode-58

Checkpoint of the current and last task only. Keep small.

## Last task (2026-12-09) — done

Carl changed his mind: link ALL instances of defined terms in README, not just first occurrence. Added 152 links (185 total) case-sensitively with word boundaries, protecting fenced code blocks, inline code, URLs and existing links. Variants linked: DLLs→#dll, "KV cache" phrase→#kv-cache, 131K/262K/524K/1M→#k-m. Also linked inside "Copilot CLI" and "MoE Flash-Next" (told Carl; he can veto). Scan quirk: PowerShell `@($a, $b + $c)` parses as `@($a,$b)+$c` — parenthesize sums.

## Earlier task (2026-12-09) — done

Made README term links jump to their definition: added GitHub custom anchors `<a name="slug"></a>` at the start of each ACRONYMS.md term cell and gave all 33 README links `#slug` fragments (e.g. `ACRONYMS.md#kv-cache`, `#k-m` for 262K/1M, `#gib`/`#mib` in one cell). Verified via the GitHub /markdown API that anchors survive inside table cells (they render as `user-content-`-prefixed names; `#slug` links still resolve per GitHub docs).

## Earlier task (2026-12-09) — done

Moved the acronym/initialism definitions from README.md into a new ACRONYMS.md (three tables) and linked each term at its FIRST prose occurrence in the README (file-level `[Term](ACRONYMS.md)` links, no anchors; Carl chose first-occurrence-only scope and to include units/shorthand). 33 links across 20 lines; CSV unlinked (no prose occurrence, filenames only). Scan quirks: PowerShell `-match` is case-insensitive (use `-cmatch`); strip inline code/URLs before matching.